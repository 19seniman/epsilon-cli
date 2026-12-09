# epsilon.js — CLI Epsilon Miner (mining.epsilons.io)

# Register : https://t.me/Epsiloncrypto_bot/Epsilon?startapp=EPS-C9392EB9

```
┌──────────────────────────────────────────────┐
│  E P S I L O N   miner companion             │
│  project  Epsilon Miner · mining.epsilons.io │
│  author   19Seniman                          │
│  build    v1.0.0                             │
└──────────────────────────────────────────────┘
```

## Instalasi

```bash
git clone https://github.com/19seniman/epsilon-cli.git
cd epsilon-cli
npm install
nano .env 
```

`epsilon.js` tanpa dependency — cukup Node 18+. `npm install` di atas hanya untuk `get-initdata.js` (paket `telegram`).

## Ambil initData

### Cara otomatis — `get-initdata.js` (login nomor + OTP)

1. Ambil `api_id` + `api_hash` di `https://my.telegram.org` → **API development tools**
2. Isi `.env`:

```ini
TG_API_ID=1234567
TG_API_HASH=0123456789abcdef0123456789abcdef
TG_BOT=Epsiloncrypto_bot
```

3. Ambil initData sekaligus tulis ke `.env`:

```bash
node get-initdata.js init --env
```

Alurnya: nomor Telegram → OTP dari aplikasi → (password 2FA kalau ada) → script memanggil
`messages.requestWebView` ke bot, membaca `tgWebAppData` dari URL yang dikembalikan, lalu
menulis `INIT_DATA=` ke `.env`. Sesi disimpan di `tg-session.txt` (mode 600) sehingga
pemanggilan berikutnya tidak minta OTP lagi.

```bash
node get-initdata.js init --json          # keluaran JSON (akun, auth_date, hash, initData)
node get-initdata.js init --out id.txt    # simpan initData ke file
node get-initdata.js init --quiet > id.txt  # mode pipe: hanya baris initData
node get-initdata.js me                   # cek sesi tersimpan
node get-initdata.js logout               # cabut sesi + hapus file sesi
node get-initdata.js self-test            # uji parser & penulisan .env, tanpa jaringan
```

`tg-session.txt` setara login penuh akun Telegram — jangan dibagikan, dan pakai `logout`
kalau sudah tidak dipakai.

**Bot lain:** script ini tidak terikat Epsilon. Ganti bot dengan `--bot <username>` (atau `TG_BOT`
di `.env`). Syaratnya bot itu punya Mini App aktif dan akunmu sudah pernah membuka app-nya.
Kalau bot tidak punya menu button, sebut URL web app-nya langsung: `--url https://…`; kalau
link-nya memakai `?startapp=`, tambahkan `--start-param <nilai>`.

### Cara manual — DevTools

1. Buka `https://web.telegram.org/k/` (Telegram Web), login
2. Jalankan bot **@Epsiloncrypto_bot** → **Epsilon**
3. **F12** → tab **Network** → filter `auth/telegram`
4. Klik request itu → **Payload** → copy nilai **`initData`**
   (string panjang diawali `query_id=...` diakhiri `&hash=...`)
5. Tempel ke `.env`:

```ini
INIT_DATA=query_id=AAF...&user=...&auth_date=...&hash=...
```

## API yang dipakai

Base: `https://api.epsilons.io/api/v1` · auth `Authorization: Bearer <JWT>`

| Fitur | Method | Path | Body |
|---|---|---|---|
| Tukar initData | POST | `/auth/telegram` | `{initData}` → `{token, user}` |
| Profil | GET | `/auth/me`, `/auth/profile` | — |
| Status mining | GET | `/mining` | — |
| Mulai | POST | `/mining/start` | `{}` |
| Klaim | POST | `/mining/claim` | `{}` → `{balance}` |
| Task | GET | `/tasks` | — |
| Selesaikan task | POST | `/tasks/{id}/complete` | `{}` atau `{code}` |
| Referral | GET | `/referral` | — |
| Klaim fiat (manual) | GET/POST | `/claims/current`, `/claims/open`, `/claims/pay` | — |

Status mining: `IDLE` → `MINING` → `READY`. Reward per sesi `rewardEps` (default 0,2 EPS).

## Claim & task otomatis

**Claim mining** — `/mining` memberi status `IDLE` / `MINING` / `READY`:

- `claim` langsung memanggil `/mining/claim`, hanya berhasil saat `READY`
- `claim --wait` memantau sampai `READY` (kalau `IDLE`, dia memulai sesi dulu), lalu klaim — cocok ditinggal
- loop `auto` melakukan hal yang sama tanpa henti

**Auto task** — membaca `GET /tasks`, lalu `POST /tasks/{id}/complete`:

| Kondisi task | Perilaku |
|---|---|
| Sudah `COMPLETED`/`APPROVED` | dilewati |
| `verifyMode: "code"` | dilewati kecuali diberi `--code XXXX` |
| Butuh bukti (`submit`) | dilewati, dicatat alasannya |
| Reward berhasil | dicatat `+X EPS · balance Y` |
| `alreadyDone` | dicatat, tidak dihitung dua kali |

## Catatan

- `initData` punya `auth_date`; kalau server menolak, ambil ulang dari Telegram.
- JWT hasil login disimpan di `.tokens.json` (mode 600, gitignored) — biasanya bertahan lebih lama dari initData.
- Task bertipe `VIDEO_WATCH` atau yang butuh `code` dilewati saat `--auto` karena butuh aksi manusia.
- Anti-bot: jeda acak 0,6–1,8 s antar request, poll diacak ±20%, retry 429/5xx maks 3×.
- `initData` adalah kredensial akun Telegram-mu — jangan dibagikan, dan jangan commit `.env`.
