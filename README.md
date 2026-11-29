# Habla — talk Spanish with Sol (Android)

A personal Android app for practicing Spanish by speaking. You talk, Sol (your AI tutor) talks back out loud, and you get a feedback report at the end of each conversation.

- Speech recognition: your phone's built-in Android speech recognizer
- Voice: your phone's built-in text-to-speech (Spanish voice)
- Brain: Claude (model `claude-haiku-5-5`) using **your own Anthropic API key**

## 1. Get an API key (once)

1. Go to https://console.anthropic.com and sign in.
2. Under **Billing**, add a little credit ($5 lasts a long time; one conversation usually costs about a cent).
3. Under **API keys**, create a key. It starts with `sk-ant-`. You paste it into the app the first time you open it.

## 2. Build the APK

### Easiest: let GitHub build it for you (no Android Studio)

1. Create a free account at https://github.com and click **New repository**. Name it `habla`, choose **Private**, and create it.
2. On the new repository page, click **uploading an existing file**. Drag in **everything inside** the `HablaApp` folder (including the hidden `.github` folder; on a Mac press Cmd+Shift+. in Finder to show it), then click **Commit changes**.
   - If the `.github` folder won't upload, click **Add file → Create new file**, name it `.github/workflows/build-apk.yml`, paste in the contents of that file from this zip, and commit.
3. Open the **Actions** tab. A "Build APK" run starts automatically and takes about 5 minutes.
4. When it shows a green check, click the run and download **Habla-apk** under Artifacts. Unzip it to get `app-debug.apk`, then go to step 3 below.

### Or: build it yourself in Android Studio

You need a computer (Windows, Mac or Linux).

1. Install **Android Studio** from https://developer.android.com/studio.
2. Unzip this folder, then in Android Studio choose **File → Open** and pick the `HablaApp` folder.
3. Wait for "Gradle sync" to finish. The first time, it downloads what it needs, which can take a few minutes. If it asks to install an SDK or update the Gradle plugin, click accept.
4. Choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
5. When it finishes, click **locate** in the popup. The file is
   `app/build/outputs/apk/debug/app-debug.apk`.

## 3. Install it on your phone

**Option A (cable):** Turn on Developer options and USB debugging on your phone, plug it in, and press the green ▶ Run button in Android Studio. It installs and opens the app.

**Option B (file):** Copy `app-debug.apk` to your phone (Google Drive, email, USB), tap it, and allow "Install unknown apps" when asked.

## Using it

- On first launch, paste your API key and tap **Save key**.
- Pick your level, topic, voice speed and accent, then tap **Start talking**.
- Tap the blue mic and speak. It sends automatically when you pause.
- **Repetir** replays Sol, **Más despacio** replays slower, **English** shows the translation, and the dashed buttons are suggested answers (tap one to hear it).
- Tap **End & get feedback** for your score, corrections, new words and a tip for next time.
- **Settings** on the home screen changes your API key.

## Troubleshooting

- **No mic button:** your phone has no speech recognizer. Install or update the **Google** app, and check that Spanish is available under Settings → System → Languages → Speech / Voice input.
- **Sol speaks with an English accent:** install a Spanish voice under Settings → Accessibility → Text-to-speech → Preferred engine (Google) → Install voice data → Spanish.
- **"Your API key isn't working":** check the key in Settings and that your Anthropic account has credit.

## Notes

- The API key is saved in the app's private storage on your phone and sent only to `api.anthropic.com`.
- Code: `app/src/main/assets/index.html` is the whole interface; `MainActivity.kt` connects it to the mic, the voice, and the Claude API.
