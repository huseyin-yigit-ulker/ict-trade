# ict-trade – Cron Job ve Taşıma/Kurulum Raporu

Bu belge, `ict-trade` projesinin mevcut üretim VM'sindeki aktif cron job yapılandırmasını, bağımlılıklarını ve başka bir VM'de `git pull` / `git clone` sonrası hızlıca ayağa kaldırılabilmesi için gereken adımları içerir.

---

## 1. Proje & Ortam Bilgileri
- **Repo:** `https://github.com/huseyin-yigit-ulker/ict-trade.git` (`main` branch)
- **Python Sürümü:** `3.10.12` (`.venv` sanal ortamı)
- **Bağımlılıklar (`requirements.txt`):** `PyGithub`, `requests`, `pandas`, `sqlalchemy`, `psycopg2-binary`, `dotenv`, `pywebpush`, `matplotlib`

---

## 2. Aktif Cron Job'lar (19 Görev)

### A. Canlı Sinyal, İşlem Yürütme & Güvenlik (Dakikalık / Kısa Periyot)
| Zamanlama | Komut | Log Dosyası |
|---|---|---|
| `* * * * *` (`+20s`) | `sync/midas/canli.py --emit --lookback-min 3 --sl-step 0` | `~/ict-midas.log` |
| `* * * * *` (`+35s`) | `sync/midas_exec/executor.py` | `~/ict-midas-exec.log` |
| `* * * * *` (`+40s`) | `sync/users/verify_keys.py` | `~/ict-users.log` |
| `* * * * *` (`+45s`) | `sync/push_notify.py --drain` | `~/ict-users.log` |
| `* * * * *` (`+45s`) | `sync/talos_ichi/canli.py --emit --lookback-min 3 --sl-step 0` | `~/ict-talos-ichi.log` |
| `*/2 * * * *` (`+25s`) | `sync/live_exec/executor.py` | `~/ict-exec.log` |
| `*/3 * * * *` (`+50s`) | `sync/midas_exec/safety_sweep.py` | `~/ict-midas-exec.log` |
| `*/5 * * * *` (`+15s`) | `sync/positions_digest.py` | `~/ict-digest.log` |
| `*/5 * * * *` (`+50s`) | `sync/live_exec/safety_sweep.py` | `~/ict-exec.log` |

### B. Donchian Bar-Close Sinyalleri
| Zamanlama | Komut | Log Dosyası |
|---|---|---|
| `0 * * * *` (`+10s`) | `sync/donchian/canli.py --emit --no-telegram` | `~/ict-donchian.log` |
| `0,30 * * * *` (`+10s`) | `sync/donchian/canli.py --emit --tf 30m --confirm-htf 4h --name OPUS` | `~/ict-donchian.log` |
| `0,30 * * * *` (`+10s`) | `sync/donchian/canli.py --emit --tf 30m --confirm-htf 4h --rr 6 --no-telegram` | `~/ict-donchian.log` |

### C. Gecelik Resolve, Backfill & Özetler
| Zamanlama | Komut | Log Dosyası |
|---|---|---|
| `30 0 * * *` | `DCH_ENTRY_AT_CONFIRM=1 sync/sync_daily.py --stream all` | `~/ict-sync.log` |
| `45 0 * * *` | `DCH_ENTRY_AT_CONFIRM=1 DCH_SO_RUNNER_CAP=6 sync/sync_daily.py --stream d30_4h_so` | `~/ict-sync.log` |
| `0 1 * * *` | `DCH_ENTRY_AT_CONFIRM=1 DCH_SO_RUNNER_CAP=8 sync/sync_daily.py --stream d30_4h_so` | `~/ict-sync.log` |
| `20 1 * * *` | `sync/donchian/volgate_backfill.py --apply` | `~/ict-sync.log` |
| `30 1 * * *` | `sync/midas/backfill.py --apply` | `~/ict-midas.log` |
| `40 1 * * *` | `sync/talos/backfill.py --apply` | `~/ict-talos.log` |
| `50 1 * * *` | `sync/talos_ichi/backfill.py --apply` | `~/ict-talos-ichi.log` |
| `5 18 * * *` | `sync/newuser_digest.py` | `~/ict-users.log` |

---

## 3. Yeni VM'de Pull Sonrası Kurulum

```bash
git clone https://github.com/huseyin-yigit-ulker/ict-trade.git ~/ict-trade
cd ~/ict-trade
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Git Dışı Taşınması Gereken Dosyalar & `.env` Değişkenleri
`.env` dosyası (ve varsa `EXEC_PRIV_KEY_PATH` ile gösterilen özel anahtar dosyası) repoya dahil değildir; eski VM'den kopyalanmalıdır.

**Gerekli `.env` Değişken İsimleri:**
- **Veritabanı & Supabase:** `DB_CONNECTION_STRING`, `DB_TABLE`, `BACKTESTING_DB_CONNECTION_STRING`, `BACKTESTING_DB_TABLE`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY`, `BACKTESTING_VITE_SUPABASE_URL`, `BACKTESTING_VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY`
- **Genel & OPUS:** `LIVE_TRADING_ENABLED`, `LIVE_ENTRY_MODE`, `EXEC_DRY_RUN`, `EXEC_NAME`, `EXEC_VERSION`, `EXEC_ENABLED_SYMBOLS`, `EXEC_MULTI_USER`, `EXEC_PRIV_KEY_PATH`, `LEVERAGE`, `LEVERAGE_MAX`, `AUTO_LEVERAGE`, `MARGIN_TYPE`, `MAX_CONCURRENT_POSITIONS`, `MAX_TOTAL_RISK_USD`, `RISK_PER_TRADE_USD`, `CLOSE_FRAC`, `RUNNER_CAP_R`, `HORIZON_DAYS`, `DCH_ENTRY_AT_CONFIRM`, `DCH_SO_RUNNER_CAP`
- **Binance Testnet / Anahtarlar:** `BINANCE_TESTNET`, `BINANCE_TESTNET_API_KEY`, `BINANCE_TESTNET_API_SECRET`
- **MIDAS / TALOS / TALOS-ICHI:** `MIDAS_EXEC_ENABLED`, `MIDAS_EXEC_DRY_RUN`, `MIDAS_BINANCE_TESTNET`, `MIDAS_AUTO_LEVERAGE`, `MIDAS_LEVERAGE`, `MIDAS_LEVERAGE_MAX`, `MIDAS_MAKER_ENTRY`, `MIDAS_RISK_PER_TRADE_USD`, `MIDAS_EXEC_AFTER_LOSS_ONLY`, `TALOS_EXEC_ENABLED`, `TALOS_EXEC_DRY_RUN`, `TALOS_BINANCE_TESTNET`, `TALOS_RISK_PER_TRADE_USD`, `TALOS_ICHI_EXEC_ENABLED`, `TALOS_ICHI_EXEC_DRY_RUN`, `TALOS_ICHI_BINANCE_TESTNET`, `TALOS_ICHI_AUTO_LEVERAGE`, `TALOS_ICHI_LEVERAGE`, `TALOS_ICHI_LEVERAGE_MAX`, `TALOS_ICHI_MAKER_ENTRY`, `TALOS_ICHI_RISK_PER_TRADE_USD`, `TALOS_ICHI_TARGET_MARGIN_USD`, `TALOS_ICHI_EXEC_AFTER_LOSS_ONLY`
- **Bildirim & Auth:** `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `VAPID_PRIVATE_KEY`, `GITHUB_TOKEN`, `VITE_LOGIN_PASS_SHA256`

### Crontab Kurulumu
> **Uyarı:** Canlı işlem (`executor.py`) botlarını çifte çalıştırmamak için yeni VM'de cronları açmadan önce eski VM'deki `ict-trade` cronlarını devre dışı bırakın.

```cron
* * * * * sleep 20 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/midas/canli.py --emit --lookback-min 3 --sl-step 0 >> $HOME/ict-midas.log 2>&1
* * * * * sleep 35 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/midas_exec/executor.py >> $HOME/ict-midas-exec.log 2>&1
* * * * * sleep 40 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/users/verify_keys.py >> $HOME/ict-users.log 2>&1
* * * * * sleep 45 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/push_notify.py --drain >> $HOME/ict-users.log 2>&1
* * * * * sleep 45 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/talos_ichi/canli.py --emit --lookback-min 3 --sl-step 0 >> $HOME/ict-talos-ichi.log 2>&1
*/2 * * * * sleep 25 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/live_exec/executor.py >> $HOME/ict-exec.log 2>&1
*/3 * * * * sleep 50 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/midas_exec/safety_sweep.py >> $HOME/ict-midas-exec.log 2>&1
*/5 * * * * sleep 15 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/positions_digest.py >> $HOME/ict-digest.log 2>&1
*/5 * * * * sleep 50 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/live_exec/safety_sweep.py >> $HOME/ict-exec.log 2>&1
0 * * * * sleep 10 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/donchian/canli.py --emit --no-telegram >> $HOME/ict-donchian.log 2>&1
0,30 * * * * sleep 10 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/donchian/canli.py --emit --tf 30m --confirm-htf 4h --name OPUS >> $HOME/ict-donchian.log 2>&1
0,30 * * * * sleep 10 && cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/donchian/canli.py --emit --tf 30m --confirm-htf 4h --rr 6 --no-telegram >> $HOME/ict-donchian.log 2>&1
30 0 * * * cd $HOME/ict-trade && DCH_ENTRY_AT_CONFIRM=1 $HOME/ict-trade/.venv/bin/python sync/sync_daily.py --stream all >> $HOME/ict-sync.log 2>&1
45 0 * * * cd $HOME/ict-trade && DCH_ENTRY_AT_CONFIRM=1 DCH_SO_RUNNER_CAP=6 $HOME/ict-trade/.venv/bin/python sync/sync_daily.py --stream d30_4h_so >> $HOME/ict-sync.log 2>&1
0 1 * * * cd $HOME/ict-trade && DCH_ENTRY_AT_CONFIRM=1 DCH_SO_RUNNER_CAP=8 $HOME/ict-trade/.venv/bin/python sync/sync_daily.py --stream d30_4h_so >> $HOME/ict-sync.log 2>&1
20 1 * * * cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/donchian/volgate_backfill.py --apply >> $HOME/ict-sync.log 2>&1
30 1 * * * cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/midas/backfill.py --apply >> $HOME/ict-midas.log 2>&1
40 1 * * * cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/talos/backfill.py --apply >> $HOME/ict-talos.log 2>&1
50 1 * * * cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/talos_ichi/backfill.py --apply >> $HOME/ict-talos-ichi.log 2>&1
5 18 * * * cd $HOME/ict-trade && $HOME/ict-trade/.venv/bin/python sync/newuser_digest.py >> $HOME/ict-users.log 2>&1
```
