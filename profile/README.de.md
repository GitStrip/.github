<img src="banner.png" alt="GitStrip: Code, der von selbst läuft, finden und entfernen – bevor du das Projekt öffnest." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · Deutsch · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Schutz vor Malware aus gefälschten Vorstellungsgesprächen.** GitStrip ist eine kostenlose Open-Source-App für den Mac, die den Programmiertest, die Probeaufgabe oder das Repository eines Recruiters auf alles prüft, was von selbst Code ausführen würde (Git-Hooks, git-Einstellungen, die Befehle ausführen, VS Code-Tasks, npm-Installationsskripte, Einstellungen von KI-Assistenten und versteckter Code), und es entfernt, bevor du das Projekt öffnest.

[**Für Mac laden**](https://github.com/GitStrip/gitstrip/releases/latest) · [Website](https://gitstrip.github.io/de/) · [So funktioniert der Betrug](https://gitstrip.github.io/de/fake-job-interview-scam/) · [Schon ausgeführt?](https://gitstrip.github.io/de/if-you-ran-it/)

### Warum es GitStrip gibt

Ein „Recruiter“ bietet einen gut bezahlten Remote-Job an und schickt einen kurzen Programmiertest. Der Test kommt als Zip, privates Repository oder Link, und du sollst ihn öffnen, `npm install` ausführen oder zu einem anderen Branch wechseln. Darin versteckt ist Code, der SSH-Schlüssel, Passwörter, Browsersitzungen und Krypto-Wallets stiehlt. GitStrip zeigt dir diesen Code als reinen Text, führt ihn nie aus und gibt dir eine bereinigte Kopie.

### Was es hier gibt

- [**gitstrip**](https://github.com/GitStrip/gitstrip): die Mac-App, der Befehlszeilen-Scanner `gitstrip-scan` (macOS und Linux), eine GitHub Action für die CI sowie Erweiterungen für VS Code und JetBrains-IDEs
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): die Website

Einen neuen Trick entdeckt? [Melde ihn](https://github.com/GitStrip/gitstrip/issues/new/choose): Aus jedem wird eine Regel und ein Testfall.

Entwickelt von District5 Ltd. MIT-Lizenz.
