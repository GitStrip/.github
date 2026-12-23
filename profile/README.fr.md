<img src="banner.png" alt="GitStrip : trouvez et supprimez le code qui s’exécute de lui-même, avant d’ouvrir le projet." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · Français · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Une protection contre les logiciels malveillants des faux entretiens d’embauche.** GitStrip est une app Mac gratuite et open source qui vérifie le test de code d’un recruteur, un exercice à faire chez soi ou un dépôt, à la recherche de tout ce qui exécuterait du code de soi-même (hooks git, réglages git qui exécutent des commandes, tâches VS Code, scripts npm install, réglages d’assistants IA et code caché), et le retire avant que vous n’ouvriez le projet.

[**Télécharger pour Mac**](https://github.com/GitStrip/gitstrip/releases/latest) · [Site web](https://gitstrip.github.io/fr/) · [Comment fonctionne l’arnaque](https://gitstrip.github.io/fr/fake-job-interview-scam/) · [Si vous l’avez déjà exécuté](https://gitstrip.github.io/fr/if-you-ran-it/)

### Pourquoi il existe

Un « recruteur » propose un poste en télétravail bien payé et envoie un court test de code. Le test arrive sous forme de zip, de dépôt privé ou de lien, et on vous demande de l’ouvrir, de lancer `npm install` ou de passer sur une autre branche. À l’intérieur se cache du code qui vole les clés SSH, les mots de passe, les sessions de navigateur et les portefeuilles de cryptomonnaie. GitStrip vous montre ce code en texte brut, ne l’exécute jamais et vous donne une copie propre.

### Ce que vous trouverez ici

- [**gitstrip**](https://github.com/GitStrip/gitstrip) : l’app Mac, l’analyseur en ligne de commande `gitstrip-scan` (macOS et Linux), une GitHub Action pour la CI, et des extensions pour VS Code et les IDE JetBrains
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap) : `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io) : le site web

Vous avez repéré une nouvelle ruse ? [Signalez-la](https://github.com/GitStrip/gitstrip/issues/new/choose) : chacune devient une règle et un cas de test.

Créé par District5 Ltd. Licence MIT.
