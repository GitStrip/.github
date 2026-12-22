<img src="banner.png" alt="GitStrip: find and remove code that runs by itself, before you open the project." width="100%">

GitStrip is a free, open source macOS app that checks an archive or project folder for anything that would run code on your Mac on its own. Drag the file in, read what it finds, choose what to keep and save a cleaned copy.

### Why it exists

In the fake job-interview scam, a "recruiter" sends a take-home task as a zip with a malicious git hook inside. Cloning never copies hooks, but a zip carries the whole `.git` folder, so your first `git checkout` or `git commit` can run the attacker's code.

### What it looks for

- **Git:** hooks, and settings that run commands
- **Editors and AI assistants:** files that run commands when a project is opened
- **Hidden code:** payloads disguised as images, data or other files

Files are read as bytes and shown as plain text. Nothing from the archive runs during a check.

A cleaned project is not guaranteed to be safe. GitStrip cannot tell whether the project's own code is malicious, so read it before you run it.

### Availability

GitStrip is for macOS 14 or later, under the MIT licence. The source code and download will be published in this organisation.

Made by District5 Ltd.
