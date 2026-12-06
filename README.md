# خزنة المحمصة · Roastery Cash Lab

Static build of the «مختبر الكاش» event app: an offline cash-flow simulator for coffee-roastery owners.
Everything runs on the phone. No backend, no accounts, no analytics; owners' numbers stay in their browser's local storage.

Live: https://afoamsa-stack.github.io/cashlab/ · projector mode: `/cashlab/host`

This repository holds only the built files (`index.html`, `assets/`, service worker). `404.html` is a copy of
`index.html` so deep links such as `/cashlab/card/C2` open the app on GitHub Pages.
