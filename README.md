Systems engineer in Nashville, TN. I work mostly in Rust.

### Security and robustness

Most of my recent work is finding places where code trusts input it should not, and fixing them with a test that fails first.

- Merged in [anchorageoss/visualsign-parser](https://github.com/anchorageoss/visualsign-parser/pulls?q=is%3Apr+author%3ADefaultMo+is%3Amerged): Solana transactions over the packet size are rejected before decoding ([#567](https://github.com/anchorageoss/visualsign-parser/pull/567)), NEAR input that is not canonical borsh is rejected ([#607](https://github.com/anchorageoss/visualsign-parser/pull/607)), with tests that pin both and Permit2's edge values ([#608](https://github.com/anchorageoss/visualsign-parser/pull/608), [#623](https://github.com/anchorageoss/visualsign-parser/pull/623)).
- In review: fixes for [1Password/passkey-rs](https://github.com/1Password/passkey-rs/pull/131), [RustCrypto/elliptic-curves](https://github.com/RustCrypto/elliptic-curves/pull/1974), [trailofbits/sequencehash-rs](https://github.com/trailofbits/sequencehash-rs/pull/5) and the [ERC-7730 clear-signing registry](https://github.com/ethereum/clear-signing-erc7730-registry/pull/3148).
- [inject-guard](https://github.com/DefaultMo/inject-guard): escaping and Unicode normalization for Rust services that render untrusted text. No dependencies, no `unsafe`.

### AI and security

- [perpendis.com](https://perpendis.com): checks whether two machines running the same model computed the same numbers, and produces signed evidence when they did not. The [demo](https://perpendis.com/demo) runs in the browser; its client code is in [perpendis-referee-demo-web](https://github.com/DefaultMo/perpendis-referee-demo-web).

### Other work

- [mekbas](https://github.com/DefaultMo/mekbas): a lossless compressor for FASTQ genomic data. Its benchmark against SPRING is in the README.
- [nash-royalty-engine](https://github.com/DefaultMo/nash-royalty-engine): parses music royalty statements and checks that the rows add up to each statement's totals.

[LinkedIn](https://www.linkedin.com/in/m-moutasim-alali)
