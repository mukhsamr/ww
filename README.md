# Werewolf Moderator

Aplikasi SvelteKit khusus layar ponsel untuk moderator permainan Werewolf tatap muka. Tentukan jumlah pemain dan role yang tersedia, isi nama satu per satu atau tempel satu nama per baris, lalu pilih role setiap pemain sesuai kartu fisiknya.

## Pengembangan lokal

```sh
bun install
bun run dev
```

## Cloudflare Workers

Adapter Cloudflare membangun Worker SvelteKit dan aset web. Wrangler menjalankan build tersebut secara lokal dan mengunggahnya ke Cloudflare Workers.

```sh
bun run check
bun run build
bun run preview
```

Untuk menerbitkan aplikasi dari akun Cloudflare yang dituju, jalankan `bunx wrangler whoami` untuk memeriksa akun, lalu `bun run deploy`.

Draf susunan pemain disimpan di browser moderator. Cloudflare D1 bisa ditambahkan saat penyimpanan lintas perangkat dibutuhkan. Paket Android melalui Capacitor direncanakan untuk tahap berikutnya.
