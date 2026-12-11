# HR Onboarding Document Check using FaceOnLive SDK React Native TypeScript

> Match a new hire's selfie to the identity document during onboarding.

**Engine:** React Native module, on device  
**Deployment:** Offline on device  
**Language:** TypeScript  
**SDK repo:** [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative)

## Run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module as described in its README.
3. Run `npx react-native run-android` or `run-ios`.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (TypeScript)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `App.tsx`
- `src/useVerification.ts`
- `package.json`

## About the use case

HR teams verify right-to-work checks in one step. Keep the process consistent for every new hire.

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative docs.
