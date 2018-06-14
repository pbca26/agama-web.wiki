# Easy steps to add Komodo asset chain to Agama Web Wallet

The Agama desktop code comprises of two parts. Agama wallet library and Agama web wallet app. This assetchain adding guide will cover both. All the files needs changing are linked. If you want to add Bitcoin compatible coins follow [this guide](https://github.com/KomodoPlatform/Agama/wiki/Add-a-Bitcoin-Compatible-coin-to-Agama-Desktop).

### Agama wallet library
Please follow instructions here https://github.com/pbca26/agama-wallet-lib/tree/dev and submit a pr afterwards to the same repository.

### Agama wallet web
- Add asset chain entries to this file https://github.com/pbca26/agama-web/blob/dev/react/src/components/addcoin/payload.js
- Add an asset chain to UI coin helper file https://github.com/pbca26/agama-web/blob/dev/react/src/util/coinHelper.js#L8
- Drop a 100 x 100 px (better 200 x 200 px) logo into https://github.com/pbca26/agama-web/tree/dev/react/src/assets/images/cryptologo
- Add asset chain name to EN translation file https://github.com/pbca26/agama-web/dev/react/src/translate/en.js#L827, look for "ASSETCHAINS" block.
- Submit a PR

Please make sure an asset chain is working in Agama web before making a commit. Pull requests containing partial information or not working assets/servers will remain unmerged until all requirements are fulfilled.