# API Reference

> Reviewed 2026-12-24 against device-uuid 3.1.2.

The main public API is `DeviceUUID`:

- `get(customData?)` creates a synchronous UUID.
- `parse(source?)` returns parsed device and browser information.
- `getComponents()` returns the basic fingerprint components.
- `getAsync(options?)` and `getDetailedAsync(options?)` enable opt-in advanced fingerprinting.
- `DeviceUUID.isFeatureSupported(feature)` checks browser support.

The package also exports `getDeviceId(options?)`, a safe async helper that returns `Promise<string | null>`: a browser UUID when called in a browser and `null` on Node.js or during SSR. `options` accepts fingerprint options or the `minimal`, `standard`, or `comprehensive` preset; advanced fingerprinting remains opt-in.

Advanced fingerprinting is disabled by default. See the README [API Reference](https://github.com/biggora/device-uuid#api-reference) and [configuration options](https://github.com/biggora/device-uuid#configuration-options) for types and defaults.
