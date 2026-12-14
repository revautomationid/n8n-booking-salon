<div align="center">

# Bot Booking Salon lewat WhatsApp

Pelanggan chat, bot yang mencatat booking. Otomatis 24 jam.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google-Calendar-4285F4?logo=googlecalendar&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

## Contoh

```
Pelanggan : Mau potong rambut besok jam 2, atas nama Budi
Bot       : Nomor HP-nya berapa Kak?
Pelanggan : Pakai nomor ini
Bot       : Cek dulu ya Kak:
            • Budi – Potong rambut
            • Selasa 15 Desember 2026, 14:00
            • 628123456789
            Sudah benar?
Pelanggan : Iya
Bot       : Booking berhasil ya Kak. Sampai jumpa di Salon Fitri.
```

Booking langsung masuk ke Google Calendar, dan pemilik salon dapat pesan WhatsApp.

## Fitur

- Booking lewat chat biasa, tanpa formulir
- Cek jadwal bentrok otomatis
- Tercatat di Google Calendar
- Pemilik dikabari setiap ada booking baru
- Pelanggan bisa cek, ganti jadwal, atau batal sendiri

## Yang dibutuhkan

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Akun [ngrok](https://dashboard.ngrok.com/signup), supaya pesan WhatsApp bisa sampai ke komputer Anda
- Akun [Meta for Developers](https://developers.facebook.com/apps), untuk nomor WhatsApp bisnis
- Akun [Google Cloud](https://console.cloud.google.com), untuk Google Calendar
- API key [OpenAI](https://platform.openai.com/api-keys), sebagai "otak" bot

## Cara memasang

1. **Unduh proyek ini.** Klik **Code → Download ZIP**, lalu ekstrak.

2. **Isi pengaturan.** Salin `.env.example` menjadi `.env`, lalu isi password database, token ngrok, dan alamat ngrok Anda.

3. **Nyalakan.** Buka terminal di folder proyek, lalu jalankan:
   ```bash
   docker compose up -d
   ```

4. **Buka n8n** di http://localhost:5678 dan buat akun.

5. **Masukkan alur bot.** Pilih *Import from File*, lalu masukkan 4 file dari folder [`workflows/`](workflows).

6. **Sambungkan akun.** Klik kotak yang berwarna merah, lalu masukkan akun Postgres, Google Calendar, WhatsApp, dan OpenAI Anda.

7. **Ganti data contoh:**
   - `YOUR_CALENDAR_ID`: alamat Gmail Anda
   - `OWNER_WA_NUMBER`: nomor WhatsApp pemilik, contoh `6281234567890`
   - `WHATSAPP_PHONE_NUMBER_ID`: dari dashboard Meta

8. **Aktifkan** keempat alur, lalu coba chat "halo" ke nomor WhatsApp bisnis Anda.

## Cara pakai

**Pelanggan:** chat seperti biasa, misalnya `mau creambath besok jam 10`, `booking saya kapan?`, atau `batalin booking saya`.

**Pemilik:** chat `cek booking hari ini` dari nomor pemilik. Untuk mengubah jadwal, geser saja di Google Calendar.

**Mengganti nama salon, layanan, dan harga:** buka alur `salon-booking`, klik kotak **AI Agent**, lalu ubah teksnya.

## Lisensi

[MIT](LICENSE). Bebas dipakai dan diubah.
