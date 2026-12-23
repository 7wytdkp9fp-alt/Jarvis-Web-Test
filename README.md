# JARVIS Web Test

A public, web-only test copy of the JARVIS browser prototype.

- Responsive browser interface
- Foreground microphone activation, wake phrase detection, and double-clap controls where supported
- Browser speech synthesis for spoken replies
- PWA install support

This repository intentionally excludes the private native iOS project and original voice recording. It does not contain a connected AI backend. Microphone listening stops when the page is hidden or closed; iOS does not allow a normal web page to keep a custom wake phrase listener running while locked or in the background.

Open the deployed test from the GitHub Pages URL in Safari. To add it to the iPhone Home Screen, use Safari's Share menu and choose **Add to Home Screen**.
