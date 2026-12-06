# DLGram ke custom options

Yeh page sirf DLGram ke apne custom additions dikhata hai. Bot/account setup, installation aur Kurigram ke common features ismein cover nahi kiye gaye. DLGram `pyrogram` import name use karta hai.

## Client ke saare DLGram custom options

```python
import os

from pyrogram import Client

app = Client(
    "my_bot",
    api_id=int(os.environ["TG_API_ID"]),
    api_hash=os.environ["TG_API_HASH"],
    bot_token=os.environ["TG_BOT_TOKEN"],

    # Parsing ke waqt replies/topics/stories/sticker-set details ke extra fetch band.
    # Zaroorat ho toh kisi ko True karein.
    fetch_replies=False,       # Replies ko automatically fetch na kare.
    fetch_topics=False,        # Forum topic details automatically fetch na kare.
    fetch_stories=False,       # Missing story details automatically fetch na kare.
    fetch_stickers=False,      # Sticker-set ka naam automatically resolve/fetch na kare.

    # Update ignore flags: True hone par update local parsing/handlers se pehle skip hota hai.
    # Yeh Telegram se update aana band nahi karta. None dene par bot/account ke defaults lagte hain.
    ignore_text_updates=None,          # Bot default False; account default True.
    ignore_media_updates=None,         # Bot default False; account default True.
    ignore_sticker_updates=None,       # Bot/account default True; sticker messages skip.
    ignore_service_updates=None,       # Bot/account default False.
    ignore_deleted_updates=None,       # Bot default False; account default True.
    ignore_callback_updates=None,      # Bot default False; account default True.
    ignore_chat_member_updates=None,   # Bot/account default False.
    ignore_group_call_updates=None,    # Bot/account default False.
    ignore_edited_updates=None,        # Bot/account default True; edited-message updates skip.
    ignore_reaction_updates=None,      # Bot/account default True; reaction updates skip.
    ignore_typing_updates=None,        # Bot/account default True; typing updates skip.
    ignore_read_updates=None,          # Bot/account default True; read updates skip.
    ignore_inline_updates=None,        # Bot/account default True; inline-query/result updates skip.
    ignore_user_status_updates=None,   # Bot/account default True; user-status updates skip.

    # DLGram ke default message/topic cache limits 5,000 hain; yahan custom value bhi de sakte hain.
    max_message_cache_size=5000,
    max_topic_cache_size=5000,
)
```

`None` ka matlab profile default use karo. Apna explicit `True` ya `False` dene se woh default override hota hai. Misal ke liye, bot ko sticker messages chahiye toh `ignore_sticker_updates=False`; user account mein text handlers chahiye toh `ignore_text_updates=False` set karein.

Ignore filter update receive hone ke baad local parsing/handler kaam bachata hai; yeh incoming Telegram network traffic ko disable nahi karta.

## Media ko bina `.temp` file ke download karna

Normal download pehle temporary file mein likhta hai, phir successful hone par final naam deta hai. DLGram ka `no_temp=True` final path par seedha likhta hai:

```python
saved_path = await message.download(
    file_name="downloads/video.mp4",
    no_temp=True,
)
```

`Client.download_media()` se bhi:

```python
saved_path = await app.download_media(
    message,
    file_name="downloads/video.mp4",
    no_temp=True,
)
```

Abrupt process termination par direct-write file adhoori reh sakti hai. Normal download error ya stop par DLGram partial file ko remove karta hai. `no_temp` ko album/paid media downloads mein bhi har item tak pass kiya jata hai. `in_memory=True` use karne par data disk ke bajaye memory mein aata hai.

## Negative numeric `chat_id` string

DLGram `resolve_peer()` mein `"-100..."` jaise negative numeric ID string ko integer peer ID ke roop mein resolve karta hai:

```python
peer = await app.resolve_peer("-1001234567890")
```

Yeh raw API calls ke liye `InputPeer` deta hai. Aam send methods mein `chat_id` seedha pass karein.

## Credit

DLGram ka base [Kurigram](https://github.com/kurigram-org/kurigram) hai. Upstream ke latest features aur general use ke liye official Kurigram repo aur [documentation](https://docs.kurigram.dev) dekhein.
