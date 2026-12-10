# API Reference

The main public API is `DeviceUUID`:

- `get(customData?)` creates a synchronous UUID.
- `parse(source?)` returns parsed device and browser information.
- `getComponents()` returns the basic fingerprint components.
- `getAsync(options?)` and `getDetailedAsync(options?)` enable opt-in advanced fingerprinting.
- `DeviceUUID.isFeatureSupported(feature)` checks browser support.

Advanced fingerprinting is disabled by default. See the README [API Reference](https://github.com/biggora/device-uuid#api-reference) and [configuration options](https://github.com/biggora/device-uuid#configuration-options) for types and defaults.
