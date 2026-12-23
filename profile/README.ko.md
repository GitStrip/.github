<img src="banner.png" alt="GitStrip: find and remove code that runs by itself, before you open the project." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · 한국어

**가짜 채용 면접 악성 코드로부터 보호합니다.** GitStrip은 채용 담당자가 보낸 코딩 테스트, 과제 또는 저장소에서 저절로 코드를 실행할 수 있는 모든 것(git 훅, 명령을 실행하는 git 설정, VS Code 작업, npm install 스크립트, AI 어시스턴트 설정 및 숨겨진 코드)을 확인하고, 프로젝트를 열기 전에 제거하는 무료 오픈 소스 Mac 앱입니다.

[**Mac용 다운로드**](https://github.com/GitStrip/gitstrip/releases/latest) · [웹사이트](https://gitstrip.github.io/ko/) · [사기 수법](https://gitstrip.github.io/ko/fake-job-interview-scam/) · [이미 실행했다면](https://gitstrip.github.io/ko/if-you-ran-it/)

### 만든 이유

"채용 담당자"가 보수가 좋은 원격 일자리를 제안하고 간단한 코딩 테스트를 보냅니다. 테스트는 zip, 비공개 저장소 또는 링크로 도착하며, 이를 열거나, `npm install`을 실행하거나, 다른 브랜치로 전환하라는 요청을 받습니다. 그 안에는 SSH 키, 암호, 브라우저 세션 및 암호화폐 지갑을 훔치는 코드가 숨어 있습니다. GitStrip은 그 코드를 일반 텍스트로 보여 주고, 절대 실행하지 않으며, 정리된 사본을 만들어 줍니다.

### 여기에 있는 것

- [**gitstrip**](https://github.com/GitStrip/gitstrip): Mac 앱, `gitstrip-scan` 명령줄 스캐너(macOS 및 Linux), CI용 GitHub Action, VS Code 및 JetBrains IDE용 확장 프로그램
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): 웹사이트

새로운 수법을 보셨습니까? [신고하십시오](https://github.com/GitStrip/gitstrip/issues/new/choose). 각각이 규칙과 테스트 사례가 됩니다.

District5 Ltd 제작. MIT 라이선스.
