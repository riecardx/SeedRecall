# SeedRecall

这是一个帮助你找回助记词的工具页面。所有计算均在本地浏览器中离线运行，不会联网传输任何数据，全部源代码公开可审阅。在最多遗忘 3 个助记词的情况下，本工具可协助找回对应地址。目前仅支持 ETH；如需支持其他区块链，请联系：riecardx@gmail.com。

根据实际测试，找回耗时上限约为：缺少 1 个助记词约 1 分钟，缺少 2 个助记词最多约 2,000 分钟，缺少 3 个助记词最多约 4,000,000 分钟。

This page helps you recover a seed phrase. All computations run offline in your local browser without network access, and the entire source code is open and readable. It can assist with recovery when up to three words are forgotten. Currently, only ETH is supported; to request support for other blockchains, contact: riecardx@gmail.com.

Based on benchmark tests, maximum recovery times are approximately 1 minute for 1 missing word, up to 2,000 minutes for 2 missing words, and up to 4,000,000 minutes for 3 missing words.

A lightweight, standalone browser toolkit for BIP39 mnemonic validation and Ethereum address derivation.

SeedRecall is designed for local use, education, and verification of wallet backups that you own. No server, installation, or external CDN is required.

## Files

| File | Description |
| --- | --- |
| `EthAddGenerate.html` | Generate a new mnemonic or derive an Ethereum address from an existing complete mnemonic. |
| `SeedRecall.html` | Wallet-backup verification interface with mnemonic inputs and local processing controls. |

## Features

- Built-in BIP39 English wordlist containing 2,048 words.
- Twelve mnemonic input fields with autocomplete and visual word validation.
- BIP39 checksum validation for complete mnemonic phrases.
- Cryptographically secure random mnemonic generation using browser Web Crypto.
- Ethereum address derivation and lowercase address display.
- Self-contained HTML with embedded JavaScript dependencies.

## Getting started

1. Download the HTML file and inspect its source.
2. Open it locally in a modern browser, preferably on a trusted offline computer.
3. Enter your own complete twelve-word mnemonic in the original order, or generate a new test mnemonic.
4. Select **Generate address** to validate the phrase and display the derived Ethereum address.
5. Select **Clear** when finished.

## Technical details

| Standard | Purpose |
| --- | --- |
| BIP39 | Mnemonic encoding and checksum |
| BIP32 / BIP44 | Hierarchical wallet derivation |
| `m/44'/60'/0'/0/0` | Default Ethereum derivation path |
| ethers.js 6.15.0 | Embedded cryptographic library |

The default derivation uses an empty BIP39 passphrase. Wallets using a different passphrase or derivation path may produce a different address.

## Security and privacy

- Never disclose a mnemonic or private key to anyone.
- Use only wallets you own or are explicitly authorized to manage.
- Prefer an offline device, disable unnecessary browser extensions, and avoid cloud-synced folders for sensitive material.
- The pages declare a restrictive Content Security Policy. This is not a substitute for independent source review or a security audit.
- Clearing fields does not guarantee secure erasure from browser or operating-system memory.
- A valid checksum does not establish wallet ownership or confirm an on-chain balance.

## License and disclaimer

The embedded ethers.js library is distributed under its MIT license; retain its copyright and license notices. No separate license for the original project code has been specified yet.

This project is provided for educational and personal wallet-backup verification purposes, without warranty. It has not been independently security-audited. Use at your own risk.
