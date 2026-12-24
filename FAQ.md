# FAQ

> Reviewed 2026-12-24 against device-uuid 3.1.2.

## Is advanced fingerprinting enabled by default?

No. Canvas, WebGL, audio, font, and other advanced methods are opt-in.

## Does the library send fingerprint data to a server?

No. Processing happens locally in the library. Applications should still explain fingerprinting to users and obtain consent where required.

## Which environments are supported?

Node.js 18 or newer and modern browsers. Browser API availability is checked before optional fingerprint methods run.
