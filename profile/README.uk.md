<img src="banner.png" alt="GitStrip: знаходить і видаляє код, що запускається сам, ще до того, як ви відкриєте проєкт." width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · [हिन्दी](https://github.com/GitStrip/.github/blob/main/profile/README.hi.md) · Українська · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**Захист від шкідливого ПЗ із фальшивих співбесід.** GitStrip — безплатна програма для Mac з відкритим кодом, яка перевіряє тестове завдання від рекрутера, домашнє завдання чи репозиторій на все, що запустило б код саме (git-хуки, налаштування git, що запускають команди, завдання VS Code, скрипти npm install, налаштування AI-асистентів і прихований код), і вилучає це, перш ніж ви відкриєте проєкт.

[**Завантажити для Mac**](https://github.com/GitStrip/gitstrip/releases/latest) · [Вебсайт](https://gitstrip.github.io/uk/) · [Як працює шахрайство](https://gitstrip.github.io/uk/fake-job-interview-scam/) · [Якщо ви вже це запустили](https://gitstrip.github.io/uk/if-you-ran-it/)

### Навіщо це потрібно

«Рекрутер» пропонує добре оплачувану віддалену роботу й надсилає коротке тестове завдання. Воно надходить як zip, приватний репозиторій чи посилання, і вас просять відкрити його, запустити `npm install` або перемкнутися на іншу гілку. Усередині захований код, який викрадає SSH-ключі, паролі, сеанси браузера й криптогаманці. GitStrip показує вам цей код як простий текст, ніколи його не запускає і дає вам чисту копію.

### Що тут є

- [**gitstrip**](https://github.com/GitStrip/gitstrip): програма для Mac, сканер для командного рядка `gitstrip-scan` (macOS і Linux), GitHub Action для CI та розширення для VS Code й IDE від JetBrains
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): вебсайт

Помітили новий трюк? [Повідомте про нього](https://github.com/GitStrip/gitstrip/issues/new/choose): кожен стає правилом і тестовим прикладом.

Створено District5 Ltd. Ліцензія MIT.
