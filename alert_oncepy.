import os

import pandas as pd
import requests
import yfinance as yf

TOKEN = os.getenv("TELEGRAM_TOKEN")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")

PAIRS = {
    "EUR/USD": "EURUSD=X",
    "GBP/USD": "GBPUSD=X",
    "USD/JPY": "USDJPY=X",
}
FAST, SLOW, RSI_LEN = 9, 21, 14
CANDLE = pd.Timedelta(minutes=15)


def rsi(close, n=14):
    delta = close.diff()
    gain = delta.clip(lower=0).ewm(alpha=1 / n, adjust=False).mean()
    loss = (-delta.clip(upper=0)).ewm(alpha=1 / n, adjust=False).mean()
    return 100 - 100 / (1 + gain / loss)


def check_pair(ticker):
    df = yf.download(ticker, period="5d", interval="15m",
                     progress=False, auto_adjust=True)
    if df.empty:
        return None
    close = df["Close"].squeeze().dropna()
    if len(close) < SLOW + 5:
        return None

    fast = close.ewm(span=FAST, adjust=False).mean()
    slow = close.ewm(span=SLOW, adjust=False).mean()
    r = rsi(close, RSI_LEN)

    up = fast.iloc[-3] <= slow.iloc[-3] and fast.iloc[-2] > slow.iloc[-2]
    down = fast.iloc[-3] >= slow.iloc[-3] and fast.iloc[-2] < slow.iloc[-2]
    price, rsi_now, opened = close.iloc[-2], r.iloc[-2], close.index[-2]

    if opened.tzinfo is None:
        opened = opened.tz_localize("UTC")
    age = pd.Timestamp.now(tz="UTC") - (opened + CANDLE)
    if not (pd.Timedelta(0) <= age < CANDLE):
        return None

    if up and rsi_now < 70:
        return "BUY", price, rsi_now, opened
    if down and rsi_now > 30:
        return "SELL", price, rsi_now, opened
    return None


def send(text):
    if not TOKEN or not CHAT_ID:
        print(text)
        return
    url = f"https://api.telegram.org/bot{TOKEN}/sendMessage"
    requests.post(url, data={"chat_id": CHAT_ID, "text": text}, timeout=15)


def main():
    if os.getenv("SEND_TEST") == "true":
        send("Test alert: your forex alert bot is connected.")
    for name, ticker in PAIRS.items():
        try:
            result = check_pair(ticker)
            if result:
                signal, price, rsi_now, opened = result
                send(
                    f"{signal} signal: {name}\n"
                    f"Price: {price:.5f}\n"
                    f"RSI: {rsi_now:.1f}\n"
                    f"Candle: {opened:%Y-%m-%d %H:%M} UTC (15m)\n"
                    "Set your own stop-loss before acting."
                )
        except Exception as e:
            print(f"{name} error: {e}")


if __name__ == "__main__":
    main()
