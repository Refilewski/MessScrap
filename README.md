<p align="center">
  <img src="docs/mark.svg" alt="MessScrap archive mark" width="72" height="72">
</p>

<h1 align="center">MessScrap</h1>

<p align="center"><strong>Save Messenger conversations to files you can browse, search, and keep offline.</strong></p>

<p align="center">
  <a href="https://github.com/Refilewski/MessScrap/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Refilewski/MessScrap?color=2563EB&label=release"></a>
  <a href="https://github.com/Refilewski/MessScrap/actions"><img alt="Build and tests" src="https://github.com/Refilewski/MessScrap/actions/workflows/verify.yml/badge.svg"></a>
  <a href="#license"><img alt="License: private use only" src="https://img.shields.io/badge/license-private%20use%20only-64748B"></a>
</p>

<p align="center">
  <img src="docs/screenshots/archive-viewer.png" alt="Offline archive viewer with a synthetic conversation" width="100%">
</p>

- **Capture** any conversation you can open in Messenger, with pause, resume, and checkpoints.
- **Export** to ZIP (viewer + media), HTML, JSON, CSV, or TXT.
- **Browse offline** with search, media, links, files, and statistics, on desktop and phone.
- **Local only.** Nothing leaves your device.

## Install

Download the ZIP for your browser from the **[latest release](https://github.com/Refilewski/MessScrap/releases/latest)** and extract it.

- **Chrome / Brave / Edge:** open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and pick the folder.
- **Firefox (desktop 140+):** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and pick `manifest.json`.

## Use

1. Open a conversation on messenger.com or facebook.com/messages.
2. Click the MessScrap icon, then **Open panel**.
3. Click **Start scan** and wait until it shows **Completed**.
4. Choose **ZIP**, click **Export**, extract the file, and open `index.html`.

To keep a long scan running, click the minimize button. A small button with the live count stays on the page.

## Command line (optional)

Requires Node.js 22.11+. Download `messscrap-<version>.tgz` from the release.

```sh
npm install -g ./messscrap-2.0.1.tgz
messscrap scan --format zip --media --output ./archives
messscrap search ./archives/conversation.zip "weekend"
```

Everything else is in the [CLI reference](docs/CLI.md).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Panel stays on "Initializing" | Scroll the conversation a little, or reload the page (F5) and open the panel again. |
| No messages found | Unlock the chat history in Messenger first. On a phone, use **Desktop site**. |
| Media missing in the viewer | Extract the whole ZIP and keep `media/` next to `index.html`. |
| An attachment is "unavailable" | Open it in Messenger once, then scan again. |

**Phones:** the archive viewer works in any mobile browser. Live capture on Android (Firefox) and iOS (Orion) is experimental.

## Development

```sh
npm ci && npm test
python3 extension/build.py --target all   # extension folders and ZIPs in bin/
npm run pack:cli                          # CLI tarball in bin/
```

More: [Architecture](docs/ARCHITECTURE.md) · [Releasing](docs/RELEASING.md) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/Refilewski/MessScrap/issues)

## License

**Private use only, no redistribution.** You may run and modify MessScrap for yourself. You may not republish, sell, or host it for others. This is not an open-source license. See [LICENSE](LICENSE). Your exported archives are yours.
