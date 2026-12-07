# MOBILE: build a real phone app with Claude Code (React Native + Expo) and put it on the App Store

Keyword: **MOBILE**

> Resource for the video about building a mobile app with Claude Code and launching it on the App Store. Jonathan / Ai.SystemsByJon, 7 Dec 2026.

The stack from the video: **Claude Code** writes the code for you, **React Native** + **Expo** turn it into one app that runs on iPhone and Android, you test it in **Chrome** and on your own phone with **Expo Go**, and you send it to Apple through **App Store Connect**. You describe what you want in plain English; you don't need to know how to code. You do need a computer, a little patience, and two paid accounts (see Cost).

**The sources (checked 7 Dec 2026, America/Chicago, all live, HTTP 200):**

- Claude Code: [claude.com/product/claude-code](https://claude.com/product/claude-code) · setup docs [code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup) · plans [claude.com/pricing](https://claude.com/pricing)
- React Native: [reactnative.dev](https://reactnative.dev/) ("Learn once, write anywhere", free and open source)
- Expo: [expo.dev](https://expo.dev/) (the homepage now calls it "Agentic mobile infrastructure") · create a project [docs.expo.dev/get-started/create-a-project](https://docs.expo.dev/get-started/create-a-project/) · pricing [expo.dev/pricing](https://expo.dev/pricing)
- Expo Go (the phone app that scans the QR code): [expo.dev/go](https://expo.dev/go) (current: SDK 58) · [App Store listing](https://apps.apple.com/us/app/expo-go/id982107779)
- Chrome: [google.com/chrome](https://www.google.com/chrome/) · Expo on the web: [docs.expo.dev/workflow/web](https://docs.expo.dev/workflow/web/)
- Submitting to Apple: [docs.expo.dev/submit/ios](https://docs.expo.dev/submit/ios/) · [App Store Connect](https://developer.apple.com/app-store-connect/) · [App Review](https://developer.apple.com/distribute/app-review/) · [Apple Developer Program](https://developer.apple.com/programs/)
- None of these are my products and I'm not affiliated with any of them. If a page changes, the official page wins.

## What each piece does

- **Claude Code** is Anthropic's coding agent. It runs in your terminal (also desktop, IDE and web), reads your project, writes and edits the files, and runs commands for you after you approve them.
- **React Native** lets one codebase become a real native app for iPhone and Android.
- **Expo** is the framework and tool set on top of React Native: it creates the project, runs it on your phone and in the browser, and builds and submits it to the stores (EAS Build / EAS Submit).
- **Expo Go** is a free app for your phone. Scan the QR code from your terminal and your app opens on your phone while you build it.
- **Chrome**: Expo also runs your app as a web page, so you can test it in the browser on your computer.
- **App Store Connect** is Apple's site where you upload your app, fill in its page (name, description, screenshots) and submit it to App Review.

## How to use it, step by step

1. **Install Claude Code** (instructions on the setup page above) and sign in with a paid Claude plan. Install **Node.js (LTS)** if you don't have it.
2. Make an empty folder, open your terminal in it and type `claude`.
3. **Ask Claude to install React Native and Expo**, for example: *"Create a new Expo (React Native) app in this folder and install everything it needs."* It will run the official command `npx create-expo-app@latest`.
4. **Build the MVP first**: the simplest version of your idea (one screen, one main action). Ask for it in plain English and keep it small.
5. **Then add features slowly**, one request at a time: streaks, reminders, stats, dark mode, the small things that bring people back. Test after each one.
6. **Test in Chrome**: ask Claude to start the app (`npx expo start`), then press `w` to open it in the browser.
7. **Test on your phone**: install **Expo Go**, scan the QR code shown in the terminal (Android: inside Expo Go; iPhone: with the Camera app) and use the app on your real phone.
8. **Prepare the release**: join the **Apple Developer Program**, create the app in **App Store Connect**, and ask Claude to set up the production build and submission with Expo (`eas build --platform ios` then `eas submit --platform ios`, per Expo's submit docs). You don't need a Mac to build iOS apps with EAS.
9. **Submit for approval** in App Store Connect. Apple says it reviews at least 50% of submissions in under 24 hours and 90% in under 48 hours, and emails you every status change.
10. **When Apple approves it**, release it, and anyone in the countries you selected can download it.

## Honest limits

- **"Zero coding skills" is not "zero work".** Claude writes the code, but you still decide what to build, test every change, read error messages back to Claude, and fill in the App Store page. Expect a few evenings, not a few minutes.
- **Apple can reject your app.** App Review checks the App Review Guidelines (privacy, real usefulness, no broken features). A very thin app or a copy of an existing one can be rejected. Fix and resubmit.
- **"Anyone can download it"** means anyone in the countries and devices you choose in App Store Connect.
- **Expo Go is for testing.** It only supports the newest Expo SDK (58 right now) and not every custom native module; for some features you'll need a development build (Expo explains this on expo.dev/go).
- **Android** (Google Play) is a separate store with its own developer account and review; the video covers the App Store.
- **Keep secrets off the phone.** Don't paste API keys or passwords into the app's code; ask Claude to keep them on a server.

## Cost

- **Claude Code:** needs a paid Claude plan. The free plan does not include Claude Code (setup docs). Pro is $20/month billed monthly ($17/month on the annual plan); Max and higher give more usage.
- **React Native, Expo framework, Expo Go, Chrome:** free.
- **Expo EAS (cloud builds/submit):** Free plan $0 (includes 15 iOS and 15 Android builds a month, low priority); paid plans from $19/month + usage. Optional: you can also build locally.
- **Apple Developer Program:** **99 USD per membership year** (prices vary by region; fee waivers exist for some nonprofits, schools and government entities). Required to publish on the App Store.

## Credits

- Claude Code: Anthropic. React Native: Meta and the community (MIT). Expo and Expo Go: 650 Industries (Expo). Chrome: Google. App Store, App Store Connect, App Review: Apple.
- Format idea from a public short by Nick Saraev (@nickautomates).

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.
