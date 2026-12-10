# SVG on SOL

SVG on SOL (the `svg-on-sol` repository) is a static browser tool that wraps the text you type whole in a SHA-256 hashed JSON record as `content`, next to the fixed label `render: "svg-or-data-uri"`, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/svg-on-sol/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name and the old tagline ("minify, measure, preview, and package SVG art"), it does not minify or preview anything. There is no SVG parser, optimizer or image element in the code: an SVG you paste is stored as typed and counted as text, and `render` is a fixed label. Only the measuring and the packaging (a hashed JSON wrapper) are real. The built-in example is a one-line sentence, not an SVG.

## What it does

1. You edit a text box. Any text. The default is a one-line sample sentence.
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `svg-on-sol-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not minify or optimize SVG, validate or sanitize it, render a preview, rasterize it, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/svg-on-sol
cd svg-on-sol
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is SVG on SOL?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON object with a fixed label and shows how it sizes against Solana transaction v1.

### Does it minify SVG?

No. Nothing in the code rewrites the text. Whitespace, comments and attributes you paste come out unchanged in `content`. Minify with a tool such as SVGO first, then paste the result to see whether it fits.

### Does it preview the SVG?

No. The page shows the JSON as text and a size meter. It never injects your markup into the page, which also means pasted SVG cannot run scripts here.

### Will my SVG fit in one transaction?

The meter answers that roughly: it compares the JSON size (your text plus about 260 bytes of envelope, with JSON escaping of quotes and newlines) plus a fixed 320-byte allowance against 4,096 bytes. It is a rule of thumb, not a real transaction.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `content`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/svg-on-sol&type=Date)](https://www.star-history.com/#nirholas/svg-on-sol&Date)

<!-- three.ws:growth -->
## Support the project

If svg-on-sol saves you time, **[star it on GitHub](https://github.com/nirholas/svg-on-sol)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=svg-on-sol%3A%20Wrap%20SVG%20text%20in%20a%20hashed%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsvg-on-sol) · [Share on Bluesky](https://bsky.app/intent/compose?text=svg-on-sol%3A%20Wrap%20SVG%20text%20in%20a%20hashed%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fsvg-on-sol) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsvg-on-sol) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsvg-on-sol&t=svg-on-sol%3A%20Wrap%20SVG%20text%20in%20a%20hashed%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsvg-on-sol&title=svg-on-sol%3A%20Wrap%20SVG%20text%20in%20a%20hashed%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/svg-on-sol` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/svg-on-sol/issues) or [start a discussion](https://github.com/nirholas/svg-on-sol/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/svg-on-sol)](https://github.com/nirholas/svg-on-sol/graphs/contributors)

<!-- /three.ws:growth -->
