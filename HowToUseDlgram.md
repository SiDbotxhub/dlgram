# DLGram ko kaise use karein

DLGram Telegram ke MTProto API ke liye Python library hai. Isse Telegram **bot** ya apna **user account** connect karke messages handle, send, forward aur media download/upload kiya ja sakta hai.

DLGram package ka naam `dlgram` hai, lekin compatibility ke liye Python import `pyrogram` se hota hai:

```python
from pyrogram import Client, filters
```

DLGram Kurigram ka personal fork hai. General/community use aur latest upstream documentation ke liye [official Kurigram repo](https://github.com/kurigram-org/kurigram) aur [Kurigram docs](https://docs.kurigram.dev) dekhein.

## 1. Install karna

Is checkout ko install karne ke liye repo ke root se:

```bash
python -m pip install .
```

PyPI par DLGram ka stable release publish hone ke baad:

```bash
python -m pip install dlgram
```

Optional performance ya QR login dependencies:

```bash
python -m pip install 'dlgram[fast]'
python -m pip install 'dlgram[qrcode]'
```

`fast` extra mein `kuricrypt` aata hai; Linux/macOS par `uvloop` bhi. `qrcode` extra QR login ke liye hai. Dono chahiye toh `python -m pip install 'dlgram[fast,qrcode]'` chalayein.

## 2. API ID, API hash aur secret rakhna

Naye bot ya account session ke liye Telegram `api_id` aur `api_hash` chahiye. Ye `my.telegram.org` ke API development tools se milte hain. Bot ke liye BotFather se bot token bhi chahiye.

Credentials source code mein seedhe na likhein. Environment variables set karein:

```bash
export TG_API_ID="123456"
export TG_API_HASH="your_api_hash"
export TG_BOT_TOKEN="123456:your_bot_token"
```

Windows PowerShell:

```powershell
$env:TG_API_ID = "123456"
$env:TG_API_HASH = "your_api_hash"
$env:TG_BOT_TOKEN = "123456:your_bot_token"
```

Apne environment ke real values use karein. `.env` file use karte hain toh use Git mein commit na karein; `.gitignore` mein `.env` add rakhein. Bot token aur session file dono secret hain. Kisi ko mil gaye toh woh bot/account chala sakta hai.

## 3. Bot chalana

Bot ko Telegram par bheje gaye messages receive karne aur reply karne ka basic example:

```python
import os

from pyrogram import Client, filters

app = Client(
    "my_bot",
    api_id=int(os.environ["TG_API_ID"]),
    api_hash=os.environ["TG_API_HASH"],
    bot_token=os.environ["TG_BOT_TOKEN"],
)


@app.on_message(filters.private & filters.command("start"))
async def start_command(client, message):
    await message.reply_text("Bot chal raha hai.")


app.run()
```

`app.run()` connect karta hai, updates process karta hai, aur disconnect hone tak chalta rehta hai. Bot sirf un chats mein kaam karega jahan use add/start kiya gaya ho, aur group mein uski permissions Telegram settings par depend karti hain.

## 4. Apna Telegram account chalana

User account ke liye `bot_token` nahi dena hota:

```python
import os

from pyrogram import Client, filters

app = Client(
    "my_account",
    api_id=int(os.environ["TG_API_ID"]),
    api_hash=os.environ["TG_API_HASH"],
    ignore_text_updates=False,  # user-account profile mein text updates default se ignore hote hain
)


@app.on_message(filters.private)
async def private_message(client, message):
    print("Message aaya:", message.text or "[text nahi]")


app.run()
```

Pehli baar chalane par login code aur, agar enabled ho, 2-step verification password poocha jayega. Login ke baad `my_account.session` session file banegi. Use private rakhein, backup/repo/logs mein public na karein. Agli baar isi file se login session resume hoga.

Async application mein apna event loop ho toh `app.run()` ke bajaye context manager use kar sakte hain:

```python
async def main():
    async with app:
        await app.send_message("me", "Connected")


asyncio.run(main())
```

Is example ke liye file ke top par `import asyncio` bhi add karein. Account automation Telegram ke rules aur account ki allowed activity ke andar rakhein.

## 5. Messages bhejna aur receive karna

Message handler mein `message` received Telegram message hota hai. `client` se reply ya doosre chat mein naya message bhej sakte hain:

```python
@app.on_message(filters.text & filters.private)
async def echo(client, message):
    await client.send_message(message.chat.id, message.text)
```

Kuch common operations:

```python
await app.send_message(chat_id, "Namaste")
await app.forward_messages(to_chat_id, from_chat_id, message_id)
await app.copy_message(to_chat_id, from_chat_id, message_id)
await app.send_photo(chat_id, "photo.jpg", caption="Photo")
```

`chat_id` mein username, supported link ya numeric peer ID use kiya ja sakta hai. Channel/supergroup ID aksar `-100...` jaisa negative number hota hai.

### Negative `chat_id` string resolve karna

DLGram custom change ke saath negative numeric string ko bhi resolve kar sakta hai:

```python
peer = await app.resolve_peer("-1001234567890")
```

`resolve_peer()` raw Telegram API ke liye `InputPeer` deta hai. Normal convenience methods, jaise `send_message`, mein aam taur par original `chat_id` seedha pass karein.

## 6. DLGram ke update aur load options

Client banate waqt yeh options set kiye ja sakte hain:

```python
app = Client(
    "my_bot",
    api_id=int(os.environ["TG_API_ID"]),
    api_hash=os.environ["TG_API_HASH"],
    bot_token=os.environ["TG_BOT_TOKEN"],
    fetch_replies=False,
    fetch_topics=False,
    fetch_stories=False,
    fetch_stickers=False,
    ignore_sticker_updates=True,
    ignore_typing_updates=True,
)
```

- `fetch_replies`, `fetch_topics`, `fetch_stories`, `fetch_stickers` default `False` hain. `True` karne par parser zaroorat ke mutabik related reply/topic/story/sticker-set data extra Telegram requests se la sakta hai. `fetch_stickers=True` sticker set ka naam resolve karne mein madad karta hai.
- `ignore_sticker_updates=True` sticker messages ko parser/handler tak jaane se pehle skip karta hai. Bot ke liye default `True` hai.
- `ignore_text_updates`, `ignore_media_updates`, `ignore_service_updates`, `ignore_deleted_updates`, `ignore_callback_updates`, `ignore_chat_member_updates`, `ignore_group_call_updates`, `ignore_edited_updates`, `ignore_reaction_updates`, `ignore_typing_updates`, `ignore_read_updates`, `ignore_inline_updates`, aur `ignore_user_status_updates` bhi configure kar sakte hain.
- `ignore_*_updates` mein explicit `True` ya `False` dene se automatic default override hota hai. Example: bot ke sticker updates chahiye toh `ignore_sticker_updates=False`.
- In filters se updates Telegram se aana band nahi hote. DLGram unhe receive karta hai, phir selected updates ka local parsing/handler kaam skip karta hai.
- `max_message_cache_size` aur `max_topic_cache_size` defaults `5000` hain. Ye caches badhane se lookup reuse ho sakta hai, lekin memory use bhi badhta hai.

Default ignore behavior bot aur account profile ke hisaab se alag hai. Khaaskar **user account ke liye `ignore_text_updates=True` default hai**; text handlers chalane hain toh `ignore_text_updates=False` explicitly set karein. Baaki defaults aur har option ka exact behavior `pyrogram/client.py` aur `pyrogram/dispatcher.py` mein dekhein.

## 7. Media download karna

Handler se received message ka media download karein:

```python
@app.on_message(filters.photo | filters.document | filters.video)
async def save_media(client, message):
    saved_path = await message.download(file_name="downloads/")
    print("Save hua:", saved_path)
```

Client method se bhi kar sakte hain:

```python
saved_path = await app.download_media(message, file_name="downloads/")
```

Default mein file pehle `.temp` naam se likhi jaati hai aur download successful hone par final naam par move hoti hai. DLGram ka `no_temp=True` option seedha final path mein likhta hai:

```python
saved_path = await message.download(
    file_name="downloads/video.mp4",
    no_temp=True,
)
```

Direct write mein abrupt process termination se adhoori file final naam se reh sakti hai. Normal download error/stop par DLGram us partial file ko remove karta hai. Default temporary-file behavior download complete hone tak final filename ko untouched rakhta hai. `in_memory=True` se file disk ki jagah memory mein `BytesIO` object ke roop mein milti hai:

```python
file_obj = await message.download(in_memory=True)
```

Albums ya paid-media jaise cases mein download method multiple paths/objects ki list de sakta hai. Large files ko memory mein rakhne se RAM use badhega.

## 8. QR login

QR login use karne ke liye optional extra install karein:

```bash
python -m pip install 'dlgram[qrcode]'
```

Phir current Kurigram docs mein QR authorization flow follow karein: [QR login documentation](https://docs.kurigram.dev). Login QR ko sirf apne trusted device/session par scan karein. QR se authorized session bhi account access deta hai.

## 9. Fast extra

```bash
python -m pip install 'dlgram[fast]'
```

- `kuricrypt` AES cryptographic operations ke liye native Rust implementation deta hai. DLGram pehle ise use karta hai; optional backend na ho toh `pyaes` fallback hai.
- `uvloop` Linux/macOS par `asyncio` event loop ka faster alternative hai. DLGram ke `app.run()` aur synchronous wrappers ise use karte hain. Aap apna asyncio event loop khud manage karte hain toh `uvloop` automatically har loop ko replace nahi karta.

Exact dependencies `pyproject.toml` ke `[project.dependencies]` aur `[project.optional-dependencies]` sections mein hain. Locked example versions `uv.lock` mein dekhein; actual install versions allowed ranges aur platform ke hisaab se resolve hote hain.

## 10. Telegram raw API

Convenience method available na ho toh raw Telegram function call kar sakte hain:

```python
from pyrogram import raw

result = await app.invoke(
    raw.functions.help.GetConfig()
)
```

Raw API low-level hai: Telegram TL schema ke types aur required fields samajhna zaroori hai. [Kurigram documentation](https://docs.kurigram.dev) aur Telegram API reference se method verify karein.

## 11. Safety reminders

- Bot token aur `.session`/session string password jaisa secret hai. GitHub, logs, public paste ya kisi ko bheje message mein mat rakhein.
- Token/session galti se expose ho jaye toh bot token BotFather se rotate karein; account ke liye Telegram settings mein active session terminate karein.
- `filters` se incoming message select hota hai; har user/chat par sensitive actions allow karne se pehle apni authorization check lagayein.
- DLGram aur upstream framework Telegram limits, bot permissions, ya user-account restrictions bypass nahi karte.
- DLGram upstream Kurigram ka official package nahi; general use, latest updates aur community help ke liye [Kurigram](https://github.com/kurigram-org/kurigram) use karein.

