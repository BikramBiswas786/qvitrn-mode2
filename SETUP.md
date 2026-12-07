# Mode 2 reviewer walkthrough

Profile: `qvitrn-rev-3`. Midnight-native `persistentHash`, domain `qvitrn-rev-key3`.

This is not Mode 1. Mode 1 evidence does not make Mode 2 ready. Nothing here sends a transaction.

Preview contract already deployed: `7e676d25a54e02e9a2861e6ac010c50296412ee557c4ddf1142714527e6133d2`.

## 1. Compile this source

Needs Compact 0.37.0 (`compact compile --version` prints `0.37.0`). Verified 2026-12-07: exit 0.

```sh
git clone https://github.com/BikramBiswas786/qvitrn-mode2.git
cd qvitrn-mode2
compact compile --skip-zk contracts/qvitrn-rev-3.compact managed/mode2
test -f managed/mode2/contract/index.js && echo COMPILE_OK
```

`managed/` is local output. Do not commit it.

## 2. Read the live Preview contract

The indexer client and the evidence index live in the public review repo, because that is where `read-preview` and `check-evidence` already run.

```sh
git clone https://github.com/BikramBiswas786/qvitrn-mode1.git
cd qvitrn-mode1
npm install
npm run compile:mode2
npm run read-preview
npm run check-evidence
```

`read-preview` prints the Mode 2 maintenance committee for `7e676d25…`. On 2026-12-06 that committee length was 1 (threshold 1). That is a known limit, not an authority lock.

`check-evidence` last line, re-checked 2026-12-07: `found 83, missing 0, other-contract 0, unlisted 0`. Those 83 rows cover every listed profile in that file, including Mode 2. They are Preview rows. They are not Preprod and not mainnet.

## What this walkthrough does not prove

- It does not prove a new Mode 2 deploy. Do not deploy a second contract to "refresh" this one.
- It does not make Preprod, an institutional pilot, or mainnet READY.
- It does not replace the one-key maintenance committee.
