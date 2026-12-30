# KWQR App Dumper build package

This package contains the App Dumper source and a GitHub Actions workflow.

1. Create a new GitHub repository and upload the contents of this folder (including the hidden `.github` folder).
2. Open the repository's Actions tab.
3. Run `Build PS4 App Dumper` with `Run workflow`.
4. If the build succeeds, download the `ps4-app-dumper-bin` artifact.

Do not run the resulting payload on a PS4 until its firmware compatibility is confirmed. The workflow build succeeding does not by itself prove compatibility with firmware 14.05.
