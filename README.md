# AI Learning Platform desktop releases

This public repository contains installer binaries and checksums only. The
application source code and production credentials are not published here.

Download the current macOS or Windows build from the
[Releases](https://github.com/tony070926-sudo/ai-learning-platform-desktop-releases/releases)
page, or use the product
[download page](https://ai-learning-platform.tony070926.workers.dev/download).

## Beta signing notice

Version `1.0.0-beta.1` is a controlled testing release:

- The macOS DMG is ad-hoc signed and is not Apple-notarized.
- The Windows EXE is not Authenticode signed.

Gatekeeper or SmartScreen can therefore warn or reject these artifacts. Verify
the published file size and SHA-256 before installation. A release must be
Developer ID signed/notarized on macOS and Authenticode signed on Windows
before it is described as a trusted general-availability build.

The desktop client connects to the hosted AI Learning Platform and requires an
internet connection for login, AI features, cloud sync, and content updates.
