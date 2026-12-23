<img src="banner.png" alt="GitStrip: find and remove code that runs by itself, before you open the project." width="100%">

English · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Protection from fake job interview malware.** GitStrip is a free, open source Mac app that checks a recruiter's coding test, take-home task or repository for anything that would run code by itself (git hooks, git settings that run commands, VS Code tasks, npm install scripts, AI-assistant settings and hidden code) and strips it out before you open the project.

[**Download for Mac**](https://github.com/GitStrip/gitstrip/releases/latest) · [Website](https://gitstrip.github.io) · [How the scam works](https://gitstrip.github.io/fake-job-interview-scam/) · [If you already ran it](https://gitstrip.github.io/if-you-ran-it/)

### Why it exists

A "recruiter" offers a well-paid remote job and sends a short coding test. The test arrives as a zip, a private repository or a link, and you are asked to open it, run `npm install`, or switch to another branch. Hidden inside is code that steals SSH keys, passwords, browser sessions and crypto wallets. GitStrip shows you that code as plain text, never runs it, and gives you a clean copy.

### What is here

- [**gitstrip**](https://github.com/GitStrip/gitstrip): the Mac app, the `gitstrip-scan` command-line scanner (macOS and Linux), a GitHub Action for CI, and extensions for VS Code and JetBrains IDEs
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): the website

Seen a new trick? [Report it](https://github.com/GitStrip/gitstrip/issues/new/choose): each one becomes a rule and a test case.

Made by District5 Ltd. MIT licence.
