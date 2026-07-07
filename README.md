# 台股新聞 + AI 個股分析 Streamlit App

## GitHub 只需要保留這些檔案

- streamlit_app.py
- requirements.txt
- ACTIVE_ETF_SIGNAL_SAMPLE.csv
- README.md
- .gitignore

不要上傳 API key、.env、.streamlit/secrets.toml、舊版檔案或 zip 檔。

## Streamlit Cloud 設定

Main file path:

```text
streamlit_app.py
```

Secrets:

```toml
FINMIND_TOKEN = "你的 FinMind token"
GOOGLE_API_KEY = "你的 Google AI key"
```

如果你有固定的主動 ETF +/- 碼 CSV 網址，可加：

```toml
ACTIVE_ETF_SIGNAL_CSV_URL = "https://你的csv網址"
```

## 主動 ETF CSV 欄位

最少需要：

```text
date,stock_id,etf_id,action,shares_delta
```

action 可用 `+` / `-` / `buy` / `sell` / `加碼` / `減碼`。
