<img src="banner.png" alt="GitStrip：在你打开项目之前，找出并移除会自行运行的代码。" width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · 简体中文 · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**防范虚假求职面试恶意软件。** GitStrip 是一款免费的开源 Mac 应用，它会检查招聘者发来的编程测试、带回家完成的任务或仓库中是否有任何会自行运行代码的内容（git 钩子、会运行命令的 git 设置、VS Code 任务、npm install 脚本、AI 助手设置和隐藏代码），并在你打开项目之前将其移除。

[**下载 Mac 版**](https://github.com/GitStrip/gitstrip/releases/latest) · [网站](https://gitstrip.github.io/zh-hans/) · [这种骗局是如何运作的](https://gitstrip.github.io/zh-hans/fake-job-interview-scam/) · [如果你已经运行了](https://gitstrip.github.io/zh-hans/if-you-ran-it/)

### 为什么要做 GitStrip

一位“招聘者”提供一份高薪的远程工作，并发来一份简短的编程测试。测试以 zip、私有仓库或链接的形式发来，对方要求你打开它、运行 `npm install`，或切换到另一个分支。里面藏着会窃取 SSH 密钥、密码、浏览器会话和加密货币钱包的代码。GitStrip 会以纯文本向你显示这些代码，从不运行它们，并给你一份干净的副本。

### 这里有什么

- [**gitstrip**](https://github.com/GitStrip/gitstrip)：Mac 应用、`gitstrip-scan` 命令行扫描器（macOS 和 Linux）、用于 CI 的 GitHub Action，以及 VS Code 和 JetBrains IDE 扩展
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap)：`brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io)：网站

发现了新的伎俩？[请报告](https://github.com/GitStrip/gitstrip/issues/new/choose)：每一个都会成为一条规则和一个测试用例。

由 District5 Ltd 制作。MIT 许可证。
