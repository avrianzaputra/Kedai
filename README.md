# Remedial PAW: Manajemen Menu & Stok Kafe
Nama: Avrianza Putra Airlangga

Modul Remidi : Express + TypeORM + PostgreSQL + SvelteKit.

## Cara Menjalankan

1. Buat database: `CREATE DATABASE kafe_db;` contoh command = psql -U postgres -h localhost -c "CREATE DATABASE kafe_db;". lakukan pada folder ini
2. Salin `.env.example` menjadi `.env` pada kedua folder, sesuaikan `DB_PASSWORD` dengan punyamu.
3. Jalankan Backend: `cd remedial-api-kafe && npm install && npm run dev` (port 4000)
4. Jalankan Frontend: `cd remedial-web-kafe && npm install && npm run dev` (port 5173)
5. Daftarkan akun admin lewat `POST /api/auth/register`. atau lewat cli dengan command : curl -X POST http://localhost:4000/api/auth/register -H "Content-Type: application/json" -d "{\"email\":\"admin@kafe.com\",\"password\":\"rahasia123\"}"

## TERIMAKASIH SUDAH BERKUNJUNG
