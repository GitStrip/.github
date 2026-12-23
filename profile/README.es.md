<img src="banner.png" alt="GitStrip: encuentra y elimina el código que se ejecuta por sí solo, antes de abrir el proyecto." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · Español · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Protección contra el malware de las entrevistas de trabajo falsas.** GitStrip es una app gratuita y de código abierto para Mac que comprueba la prueba técnica de un reclutador, una prueba para hacer en casa o un repositorio en busca de cualquier cosa que ejecute código por sí sola (hooks de git, ajustes de git que ejecutan comandos, tareas de VS Code, scripts de npm install, ajustes de asistentes de IA y código oculto) y la elimina antes de que abras el proyecto.

[**Descargar para Mac**](https://github.com/GitStrip/gitstrip/releases/latest) · [Sitio web](https://gitstrip.github.io/es/) · [Cómo funciona la estafa](https://gitstrip.github.io/es/fake-job-interview-scam/) · [Si ya lo ejecutaste](https://gitstrip.github.io/es/if-you-ran-it/)

### Por qué existe

Un “reclutador” ofrece un trabajo en remoto bien pagado y envía una breve prueba técnica. La prueba llega como un zip, un repositorio privado o un enlace, y te piden que la abras, ejecutes `npm install` o cambies a otra rama. Dentro se esconde código que roba claves SSH, contraseñas, sesiones del navegador y carteras de criptomonedas. GitStrip te muestra ese código como texto sin formato, nunca lo ejecuta y te da una copia limpia.

### Qué hay aquí

- [**gitstrip**](https://github.com/GitStrip/gitstrip): la app para Mac, el escáner de línea de comandos `gitstrip-scan` (macOS y Linux), una GitHub Action para CI y extensiones para VS Code y los IDE de JetBrains
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): el sitio web

¿Has visto un truco nuevo? [Infórmanos](https://github.com/GitStrip/gitstrip/issues/new/choose): cada uno se convierte en una regla y un caso de prueba.

Creado por District5 Ltd. Licencia MIT.
