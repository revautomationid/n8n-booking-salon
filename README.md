<div align="center">

# Bot Booking Salon lewat WhatsApp

Pelanggan chat, bot yang mencatat booking. Otomatis 24 jam.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?logo=openai&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google-Calendar-4285F4?logo=googlecalendar&logoColor=white)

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

## Isi repo

| File | Gunanya |
|---|---|
| `salon-booking.json` | Bot utama: membaca chat dan membalas |
| `salon-booking-create.json` | Mencatat booking ke kalender dan database |
| `salon-booking-sync.json` | Mengikuti perubahan jadwal di Google Calendar |
| `notif-owner-salon.json` | Mengabari pemilik lewat WhatsApp |

## Yang dibutuhkan

- n8n (versi cloud atau dipasang sendiri)
- Database PostgreSQL
- Akun [Meta for Developers](https://developers.facebook.com/apps), untuk nomor WhatsApp bisnis
- Akun [Google Cloud](https://console.cloud.google.com), untuk Google Calendar
- API key [OpenAI](https://platform.openai.com/api-keys)

## Cara memasang

1. **Buat tabel** di PostgreSQL:
   ```sql
   CREATE TABLE booking_salon (
     id SERIAL PRIMARY KEY,
     tanggal DATE NOT NULL,
     waktu TIME NOT NULL,
     nama_pelanggan VARCHAR(150) NOT NULL,
     layanan VARCHAR(150) NOT NULL,
     no_hp VARCHAR(25) NOT NULL,
     google_event_id VARCHAR(255)
   );
   ```

2. **Import 4 file JSON** ke n8n lewat *Import from File*. Mulai dari `salon-booking-create.json`.

3. **Sambungkan ulang.** Di alur `salon-booking`, klik kotak **Create Booking**, lalu pilih `salon-booking-create`.

4. **Sambungkan akun.** Klik kotak yang berwarna merah, lalu masukkan akun Postgres, Google Calendar, WhatsApp, dan OpenAI Anda.

5. **Ganti data contoh:**
   - `YOUR_CALENDAR_ID`: alamat Gmail Anda
   - `OWNER_WA_NUMBER`: nomor WhatsApp pemilik, contoh `6281234567890`
   - `WHATSAPP_PHONE_NUMBER_ID`: dari dashboard Meta

6. **Aktifkan** keempat alur, lalu coba chat "halo" ke nomor WhatsApp bisnis Anda.

## Cara pakai

**Pelanggan:** chat seperti biasa, misalnya `mau creambath besok jam 10`, `booking saya kapan?`, atau `batalin booking saya`.

**Pemilik:** chat `cek booking hari ini` dari nomor pemilik. Untuk mengubah jadwal, geser saja di Google Calendar.

**Mengganti nama salon, layanan, dan harga:** buka alur `salon-booking`, klik kotak **AI Agent**, lalu ubah teksnya.
