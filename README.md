# AI Video & Audio Enhancer (Android)

## Zero-Code Cloud Build (GitHub Actions)
1. Create a new repository on GitHub.
2. Upload all files from this ZIP to your repository.
3. Open the **Actions** tab on GitHub -> click **Build Android AI Video Enhancer APK**.
4. Wait ~2-3 minutes for the green checkmark, then download **AIVideoEnhancer-debug-apk** under **Artifacts**.
5. Unzip and install `app-debug.apk` on your Android phone.

## Optional: Adding a Custom LiteRT Super-Resolution Model
Place any quantized `.tflite` super-resolution model (e.g., `quicksrnet_2x_fp16.tflite`) inside `app/src/main/assets/` before pushing to GitHub.
