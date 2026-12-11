# Linux Docker Node.js starter: Gym Membership Face Check-In

Let members enter gyms and clubs with a face scan instead of a card or fob.

Use this template to explore gym membership face check-in with the FaceOnLive SDK on Linux Docker (Node.js).

## Why this starter

- Contactless member check-in at turnstiles
- Membership lookup by face match
- Liveness to prevent sharing of membership photos
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux), written in JavaScript
- Includes a browser capture page in `frontend/` and a backend in JavaScript

## Setup

1. Download the SDK files from [Face-Liveness-Detection-SDK-Linux releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Pass the license key as an environment variable at run time, never bake it into the image.

## Prerequisites

- Docker
- Node.js LTS
- The FaceOnLive liveness package or image

## Use case notes

Member check-in should take about a second. A single capture with an immediate answer works best, and the membership lookup should be cached so the turnstile does not wait on the network.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Files

```
face-gym-check-in-docker-node/
├── README.md
├── .gitignore
├── server.js
├── package.json
├── Dockerfile
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux).
