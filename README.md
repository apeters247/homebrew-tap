# apeters247/homebrew-tap

Homebrew formulae for Andrew Peters' tools.

## swadesh

```bash
brew install apeters247/tap/swadesh
```

Bit-exact sacreBLEU on the command line: the same BLEU, chrF, chrF++ and TER numbers as sacreBLEU
2.6.0, from a standalone Rust binary with no Python dependency.

```bash
swadesh ref.txt -i hyp.txt -m bleu chrf chrf ter
swadesh --version          # swadesh 2.6.0
```

The formula builds the CLI from the tagged source, so the install takes a minute (it needs the Rust
toolchain, which Homebrew fetches as a build dependency). `--HEAD` builds from `master` instead.

Source, docs and the evidence behind "bit-exact":
<https://github.com/apeters247/swadesh>

Licence: AGPL-3.0-or-later; a commercial licence is free for organisations below USD 5M annual revenue.