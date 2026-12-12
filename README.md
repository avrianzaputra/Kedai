# Remedial PAW: Manajemen Menu & Stok Kafe

Express + TypeORM + PostgreSQL + SvelteKit.

## Menjalankan

1. Buat database: `CREATE DATABASE kafe_db;`
2. Salin `.env.example` menjadi `.env` di kedua folder, sesuaikan `DB_PASSWORD`.
3. Backend: `cd remedial-api-kafe && npm install && npm run dev` (port 4000)
4. Frontend: `cd remedial-web-kafe && npm install && npm run dev` (port 5173)
5. Daftarkan akun admin lewat `POST /api/auth/register`.
