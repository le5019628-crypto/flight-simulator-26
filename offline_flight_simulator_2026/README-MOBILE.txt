OFFLINE FLIGHT SIMULATOR 2026 - WINDOWS BUILD

This ZIP contains the Electron desktop-app project and a GitHub Actions workflow.
It is NOT itself the compiled Setup.exe. A Windows runner must compile it.

To build using GitHub from a phone:
1. Extract this ZIP on a computer if possible. GitHub's web interface does not
   reliably turn an uploaded ZIP into a repository with folders preserved.
2. Create a new GitHub repository and upload the project files, including the
   .github/workflows/build-windows.yml workflow.
3. Open the repository's Actions tab and run "Build Windows installer".
4. When the workflow finishes, open its run and download the artifact named
   Offline-Flight-Simulator-2026-Windows.
5. Extract the artifact. It contains the Setup installer and portable EXE.

Important: The supplied HTML currently loads Three.js from cdnjs.cloudflare.com,
so the game still needs an internet connection to load that library unless it is
bundled locally in a later update. The installer itself does not make that CDN
library offline.
