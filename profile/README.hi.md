<img src="banner.png" alt="GitStrip: प्रोजेक्ट खोलने से पहले, अपने-आप चलने वाला कोड ढूँढें और हटाएँ।" width="100%">

[English](https://github.com/GitStrip/.github/blob/main/profile/README.md) · [Español](https://github.com/GitStrip/.github/blob/main/profile/README.es.md) · [Português (Brasil)](https://github.com/GitStrip/.github/blob/main/profile/README.pt-BR.md) · [Français](https://github.com/GitStrip/.github/blob/main/profile/README.fr.md) · [Deutsch](https://github.com/GitStrip/.github/blob/main/profile/README.de.md) · हिन्दी · [Українська](https://github.com/GitStrip/.github/blob/main/profile/README.uk.md) · [简体中文](https://github.com/GitStrip/.github/blob/main/profile/README.zh-Hans.md) · [日本語](https://github.com/GitStrip/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/GitStrip/.github/blob/main/profile/README.ko.md)

**नकली जॉब इंटरव्यू मैलवेयर से सुरक्षा।** GitStrip एक मुफ़्त, open source Mac ऐप है जो recruiter के कोडिंग टेस्ट, take-home task या repository में ऐसी हर चीज़ जाँचता है जो अपने-आप कोड चलाती (git hooks, कमांड चलाने वाली git सेटिंग्ज़, VS Code tasks, npm install scripts, AI-असिस्टेंट सेटिंग्ज़ और छिपा कोड), और प्रोजेक्ट खोलने से पहले उसे हटा देता है।

[**Mac के लिए डाउनलोड करें**](https://github.com/GitStrip/gitstrip/releases/latest) · [वेबसाइट](https://gitstrip.github.io/hi/) · [स्कैम कैसे काम करता है](https://gitstrip.github.io/hi/fake-job-interview-scam/) · [अगर आप इसे पहले ही चला चुके हैं](https://gitstrip.github.io/hi/if-you-ran-it/)

### यह क्यों बना

एक “recruiter” अच्छी तनख़्वाह वाली remote नौकरी ऑफ़र करता है और एक छोटा कोडिंग टेस्ट भेजता है। टेस्ट एक zip, निजी repository या लिंक के रूप में आता है, और आपसे इसे खोलने, `npm install` चलाने, या दूसरी branch पर जाने को कहा जाता है। इसके अंदर ऐसा कोड छिपा होता है जो SSH keys, पासवर्ड, ब्राउज़र सेशन और crypto wallets चुरा लेता है। GitStrip वह कोड आपको सादे टेक्स्ट में दिखाता है, उसे कभी नहीं चलाता, और आपको एक साफ़ कॉपी देता है।

### यहाँ क्या है

- [**gitstrip**](https://github.com/GitStrip/gitstrip): Mac ऐप, `gitstrip-scan` command-line scanner (macOS और Linux), CI के लिए एक GitHub Action, और VS Code व JetBrains IDEs के लिए एक्सटेंशन
- [**homebrew-tap**](https://github.com/GitStrip/homebrew-tap): `brew install --cask gitstrip/tap/gitstrip`
- [**gitstrip.github.io**](https://github.com/GitStrip/gitstrip.github.io): वेबसाइट

कोई नई चाल देखी? [इसकी रिपोर्ट करें](https://github.com/GitStrip/gitstrip/issues/new/choose): हर एक एक नियम और एक test case बन जाती है।

District5 Ltd द्वारा बनाया गया। MIT लाइसेंस।
