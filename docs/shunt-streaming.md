# Shunt300 subscriptions

`ShuntBleClient` supports intermittent `read_device()` calls and sustained
subscriptions. Both use `ShuntNotificationDecoder` to reassemble notification
fragments, skip noise/history or implausible frames, and return normalized live
readings. An observed `61d2` prefix is skipped while locating the live header.
Coalesced notifications deliver each complete frame in order. Retained partial
data is bounded by the configured frame length and discarded on reconnect.

Readings include the existing `shunt_*`, `battery_temperature`, starter voltage,
`reading_verified`, `decode_confidence`, `raw_payload` (normalized frame hex),
`raw_words` (big-endian 16-bit words), and cumulative energy fields. There is no
known frame checksum; decoding retains the existing header and plausibility
checks. Energy is integrated in kWh using the current sample's power and a
monotonic timestamp. Non-positive intervals and intervals of ten hours or more
are ignored. Each device has independent totals, retained across connections and
subscriptions on the same client. Persistence/restoration belongs to the caller.

`battery_temperature` is the probe reading in degrees Celsius with 0.1 °C
resolution. It is `None` when the field is absent, the probe word is `0xFFFF`, or
the decoded temperature is outside −40 to 100 °C.

```python
import asyncio

from renogy_ble.shunt import ShuntBleClient

# device is a discovered RenogyBLEDevice.
client = ShuntBleClient()
subscription = client.subscribe(
    resolve_device=lambda: device,
    on_update=lambda reading: print(reading),
    on_error=lambda error: print(f"Shunt session error: {error}"),
)
task = asyncio.create_task(subscription.run())
try:
    await application_shutdown_event.wait()
finally:
    await subscription.close()
```

The application owns the task. `run()` may only be called once per subscription.
If `close()` happens before the first `run()` starts, that run returns normally
without connecting. A second `run()` still raises `RuntimeError`.
`close()` is idempotent, cancels retries, and waits for bounded notification and
connection cleanup. Cancelling `run()` also initiates cleanup and propagates
`CancelledError`; await `close()` when shutting down. Callbacks execute
synchronously on the event loop and must not block. Callback exceptions are sent
to `on_error` without breaking subsequent notification handling. Exceptions in
`on_error` are logged.

Cancelling connection setup, stopping notifications, and disconnecting each have
a five-second timeout by default (`ShuntBleClient(disconnect_timeout=...)` changes
each bound). A stalled backend cancellation cannot hold up transport cleanup.
If the application cancels `close()` itself, cancellation propagates and the retained
cleanup task continues; a later `close()` can await it. Cleanup errors still reach
`on_error` even after cancellation. Normal close waits for cleanup to finish.
A connection opened during service discovery is also released if setup fails or
is cancelled, even before notification subscription starts.

`resolve_device` runs before every attempt and may return `None` to defer
connection for discovery or an application cooldown. It should resolve one
subscription's device. The library clears the BlueZ cache before each sustained
attempt and disables the service cache. After a successful clear, the optional
`rediscover_device(address)` callback must return a fresh `BLEDevice` or `None` to
defer connection. Without that callback, the library uses BleakScanner on the
original BlueZ adapter when available. Once a handle has been invalidated, every
retry waits for rediscovery before connecting, even if a previous scan found
nothing. When no cache clear has invalidated the handle, cache clearing failures
fall back to it, as needed on other backends.
Retries wait ten seconds by default. Unexpected disconnects, connection failures,
notification failures, and cleanup failures reach `on_error`. Non-live data is
ignored. The optional `notification_timeout` argument to `subscribe()` sets the
maximum silence in seconds after notifications are enabled or after a complete live
reading. Repeated readings still reset the timer. If the deadline expires, the
library closes the connection, reports a `TimeoutError` to `on_error`, and retries
through normal device resolution and backoff. Omit the argument to disable the timer.

Do not run simultaneous reads or subscriptions for the same device on one client.
Create a new subscription after closing the old one, reusing the client to retain
energy state. For direct decoder use, keep one decoder per device, feed bytes in
arrival order, and call `reset_buffer()` at every connection boundary.
