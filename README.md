# FinanceBot: Automated Expense Recording System 🤖💰

Proyek ini adalah sistem asisten keuangan otomatis yang dikembangkan untuk menyederhanakan pencatatan pengeluaran harian melalui Telegram. Proyek ini merupakan bagian dari tugas magang dalam modul **3.3.2 Pengembangan Asisten Keuangan Otomatis Berbasis AI**.

## 🌟 Fitur Utama
- **Auto-OCR Struk:** Kirim foto struk belanja, dan AI akan otomatis mencatat item serta harganya.
- **Natural Language Input:** Mencatat transaksi cukup dengan mengetik pesan teks biasa.
- **Auto-Logging:** Semua data tersimpan secara real-time ke Google Sheets.
- **Monthly Report:** Fitur untuk meminta ringkasan pengeluaran bulan berjalan.

## 📁 Struktur Repositori
1. **`FinanceBot.json`**
   - File ekspor workflow n8n. Anda dapat mengimpor file ini langsung ke instance n8n Anda untuk mereplikasi sistem ini.
   - Menggunakan node: Telegram Trigger, Switch, AI Agent (Gemini), dan Google Sheets.
2. **`Dokumentasi & Demo – Automated Expense Recording System.pdf`**
   - Panduan lengkap cara kerja sistem.
   - Screenshot pengujian bot dan hasil integrasi data di Google Sheets.

## 🛠️ Tech Stack
- **n8n**: Workflow Automation & Orchestration.
- **Google Gemini AI**: Untuk ekstraksi data dari gambar dan pemrosesan teks.
- **Telegram Bot API**: Sebagai antarmuka (interface) pengguna.
- **Google Sheets API**: Sebagai database penyimpanan catatan keuangan.

## 🚀 Cara Instalasi
1. Buat bot melalui `@BotFather` di Telegram untuk mendapatkan API Token.
2. Instal n8n (lokal atau cloud).
3. Import file `FinanceBot.json` ke dalam n8n.
4. Hubungkan kredensial Google Sheets dan Telegram API Anda.
5. Jalankan workflow!
