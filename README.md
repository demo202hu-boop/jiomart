# JioMart Wallet & Auto-Firebase Telegram Bot

Standalone public Telegram bot supporting:
1. **Single Check** (`single.py` flow): Enter 10-digit mobile number -> receive OTP -> enter OTP -> get JioMart wallet breakdown.
2. **Multiple Check** (`jmauto.py` flow): Paste one or more `Firebase URL` + `Device ID` pairs (or upload a `.txt` file) -> auto-extracts number, polls Firebase for JioMart OTP SMS, verifies OTP, and fetches wallet balances concurrently.

## Features
- Public access (any Telegram user can use the bot concurrently).
- Every output field (URL, Device ID, Number, OTP, Total, Wallet, Promo) is wrapped in its own `<code>` tap-to-copy block with no auto-linked URLs.
- Live batch progress dashboard with instant **Abort** (`/cancel` or inline button).
- Full input validation, OTP retry / resend / change-number support, and post-scan **Try Again** & **Main Menu** navigation.

## VPS Setup & Run

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python bot.py
```

Optional environment variables:
- `BOT_TOKEN` — override the default bot token in `config.py`
- `OTP_WAIT_SECS` — Firebase OTP wait timeout in seconds (default `30`)
- `BATCH_CONCURRENCY` — parallel devices in Multiple Check (default `3`)
- `MAX_BATCH_SIZE` — max devices per batch (default `50`)
