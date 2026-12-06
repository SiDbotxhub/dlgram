# DLGram

DLGram is a personal fork of [Kurigram](https://github.com/kurigram-org/kurigram), a Python MTProto framework for Telegram accounts and bots. It keeps the `pyrogram` import namespace for compatibility and includes a small set of additional client controls and download options.

## Private-use project

This fork is maintained for the owner's private and personal use. If you need a maintained package for general or community use, please use the official [Kurigram project](https://github.com/kurigram-org/kurigram), its [documentation](https://docs.kurigram.dev), or install it with `pip install kurigram`.

## Install

```bash
python -m pip install dlgram
```

Optional extras:

```bash
python -m pip install 'dlgram[fast]'
python -m pip install 'dlgram[qrcode]'
```

The distribution is named `dlgram`; existing code continues to import it through `pyrogram`:

```python
from pyrogram import Client, filters

app = Client("my_bot", bot_token="123456:replace-with-your-token")


@app.on_message(filters.private)
async def hello(client, message):
    await message.reply("Hello from DLGram!")


app.run()
```

## DLGram additions

- Optional update filters, including skipping sticker messages before parsing and handler dispatch.
- Lower default message-enrichment fetches (`fetch_replies`, `fetch_topics`, `fetch_stories`, and `fetch_stickers` are disabled by default).
- Larger default message and topic caches.
- Negative numeric peer ID strings such as `"-100..."` can be resolved directly.
- `no_temp=True` downloads directly to the final file path.

## Credit and license

DLGram is based on Kurigram and Pyrogram. The Kurigram maintainers and upstream contributors deserve credit for the upstream project and its continuing work. See the [Kurigram repository](https://github.com/kurigram-org/kurigram) for the official project and its history.

This project retains the upstream **GNU LGPL v3 or later** license and copyright notices; see [COPYING](COPYING), [COPYING.lesser](COPYING.lesser), and [NOTICE](NOTICE). The private-use statement describes the intended maintenance scope of this fork and does not replace or add restrictions to the license.

DLGram is an independent fork and is not an official Kurigram release.
