# App releases (Google Play)

**Purpose:** get apps through Play review first time, under RJ Digital Solutions Ltd.

## Steps
1. **Build:** release-signed AAB (never debug-signed). `versionCode` higher than anything already uploaded.
2. **Verify:** package name, versionCode/versionName, permissions match the declarations.
3. **Archive:** save the AAB to Dropbox `/RJ-Digital-Solutions/`.
4. **Internal testing first;** James or testers check it on a real device.
5. **Listing:** describes only features that work in this build; developer shown as RJ Digital Solutions Ltd; price matches Play (e.g. SoundByte Pro £5.99).
6. **Screenshots:** real device captures only.
7. **App content:** privacy policy URL, data safety, content rating, target audience, and any sensitive permission declarations (foreground service demo video, media permissions) complete.
8. **Ask James** to approve sending for review (`sops/escalation.md`).

## Never do
- Never send for review or promote to production without James's OK.
- Never use AI mockups or iPhone frames as Play screenshots.
- Never commit keystores, passwords or keys; use GitHub secrets by name.
