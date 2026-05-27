# domoish — Minecraft Account Checker

> Dark · minimal · black / gray / white

---

## Setup

```bash
pip install -r requirements.txt
python main.py
```

---

## Startup flow

```
Threads  ›  how many parallel workers (100 recommended, ≤5 proxyless)

Proxy Type
  [1] HTTP
  [2] SOCKS4
  [3] SOCKS5
  [4] None (proxyless)
  [5] Auto-Scraper (fetches free proxies automatically)

Screen Mode
  [1] Dashboard  — refreshing stats panel
  [2] Log        — live per-result output

Combo file  ›  email:password list (.txt)
Proxy file  ›  ip:port list (.txt)  [skipped for None / Auto]
Ban proxy   ›  SOCKS5 list for Hypixel ban checking
```

---

## Results  (`results/<combo_name>/`)

| File | Contents |
|------|----------|
| `Hits.txt` | Valid Minecraft accounts |
| `Capture.txt` | Full capture data |
| `2fa.txt` | Accounts with 2FA |
| `Valid_Mail.txt` | Valid Microsoft accounts (no MC) |
| `XboxGamePass.txt` | XGP accounts |
| `XboxGamePassUltimate.txt` | XGPU accounts |
| `Other.txt` | Bedrock / Legends / Dungeons |
| `MFA.txt` | Full email access |
| `SFA.txt` | No email access |
| `Banned.txt` | Hypixel-banned accounts |
| `Unbanned.txt` | Hypixel-clean accounts |

---

## config.ini

| Key | Description |
|-----|-------------|
| `Webhook` | Discord webhook URL for hit notifications |
| `Max Retries` | Retry limit per combo |
| `Proxyless Ban Check` | Use no proxy for Hypixel ban check |
| `Auto Scrape Minutes` | Interval for proxy auto-scraper |
| `Hypixel *` | Toggle individual Hypixel captures |
| `Optifine Cape` | Check OptiFine cape |
| `Email Access` | Check mailbox access |
| `Name Change Availability` | Check if name change is allowed |
| `Last Name Change` | Show last name-change date |

---

## Theme

`domoish` — monochrome dark palette.  
White for hits, gray for info, red for bad, dim for noise.
