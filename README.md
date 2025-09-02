# Binance Client-only (Cards + Keterangan + Money Management)

Files:
- index.html, style.css, app.js

Features:
- Card-style result per coin (Chart, Keterangan modal >=100 words, Money Management modal).
- Client-side scan using Binance Futures public endpoints.
- Indicator calculations (EMA/RSI/MACD/Bollinger/ATR), scoring, and SR swing detection.
- Watermark WA link included.

Deployment:
- Upload files to GitHub repo and enable GitHub Pages (branch main, root).
- Open page, click "Scan Sekarang".
Notes:
- Scanning many symbols may hit Binance rate-limits. Lower Top N / concurrency if needed.
- Verifikasi manual sebelum trading.
