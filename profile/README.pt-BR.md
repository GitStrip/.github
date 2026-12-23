<img src="banner.png" alt="GitStrip: encontre e remova o código que é executado sozinho, antes de abrir o projeto." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · Português (Brasil) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Proteção contra o malware das entrevistas de emprego falsas.** O GitStrip é um app gratuito e de código aberto para Mac que verifica o teste de programação, a tarefa para fazer em casa ou o repositório enviado por um recrutador em busca de qualquer coisa que executaria código sozinha (hooks do git, configurações do git que executam comandos, tarefas do VS Code, scripts de npm install, configurações de assistentes de IA e código oculto) e a remove antes de você abrir o projeto.

[**Baixar para Mac**](https://github.com/GitStrip/gitstrip/releases/latest) · [Site](https://gitstrip.github.io/pt-br/) · [Como o golpe funciona](https://gitstrip.github.io/pt-br/fake-job-interview-scam/) · [Se você já executou](https://gitstrip.github.io/pt-br/if-you-ran-it/)

### Por que ele existe

Um "recrutador" oferece uma vaga remota bem paga e envia um pequeno teste de programação. O teste chega como um zip, um repositório privado ou um link, e pedem que você o abra, rode `npm install` ou mude para outro branch. Escondido lá dentro há um código que rouba chaves SSH, senhas, sessões do navegador e carteiras de criptomoedas. O GitStrip mostra esse código como texto simples, nunca o executa e entrega a você uma cópia limpa.

### O que há aqui

- [**gitstrip**](https://github.com/GitStrip/gitstrip): o app para Mac, o scanner de linha de comando `gitstrip-scan` (macOS e Linux), uma GitHub Action para CI e extensões para VS Code e IDEs JetBrains
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): o site

Viu um truque novo? [Relate](https://github.com/GitStrip/gitstrip/issues/new/choose): cada um vira uma regra e um caso de teste.

Feito pela District5 Ltd. Licença MIT.
