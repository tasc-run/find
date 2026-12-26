# Tasc Find contributors

Tasc Find contributors develop the open relay protocol, reference implementation, test packets and regional guides.

<!-- tasc:credits -->

## Commit contributors

[@frnwtr](https://github.com/frnwtr)

[GitHub contributors](https://github.com/tasc-run/find/graphs/contributors) · [Request credit for testing, design or review](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md#recognition)

<!-- /tasc:credits -->

## First contribution

Try documenting an expiry boundary in [the relay guide](find/README.md). Follow “Second hop and expiry boundaries” in [the synthetic vectors](find/vectors.json) and explain why a witness report aged 900 seconds is dropped while one aged 899 seconds can still be forwarded.

From the repository root with Node.js 22.23.4 or newer, run

```sh
node --test find/relay.test.ts
```

The test expects `drop policy` at 900 seconds and unchanged packet bytes on the second hop at 899 seconds. Use synthetic data only. This exercise runs offline and gives no evidence about radio range or delivery in the field.

## Share your work

Search [Tasc Find issues](https://github.com/tasc-run/find/issues) before opening one. Fork the repository, create a branch and send a focused pull request linking the issue or RFC. Include the command you ran and what you observed.

[All Tasc contributors](https://tasc.run/contributors/) · [Contribution guide](https://github.com/tasc-run/.github/blob/main/CONTRIBUTING.md) · [Report a vulnerability privately](https://github.com/tasc-run/.github/blob/main/SECURITY.md)
