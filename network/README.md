# Docker Network: PostgreSQL + Adminer

Folder ini berisi konfigurasi Docker Compose untuk menjalankan:
- PostgreSQL
- Adminer (web UI untuk mengelola database)

## File
- `docker-compose.yml`

## Service yang tersedia

### 1. postgres
- Image: `postgres:latest`
- Environment:
  - `POSTGRES_USER=Harrr`
  - `POSTGRES_PASSWORD=Harr0807`
  - `POSTGRES_DB=mydatabase`
- Network: `Postgresql`

### 2. Adminer
- Image: `adminer:latest`
- Port host: `8080`
- Network: `Postgresql`

Akses Adminer di browser:
- http://localhost:8080

## Cara menjalankan

Jalankan dari folder `network`:

```bash
docker compose up -d
```

Cek container:

```bash
docker compose ps
```

Lihat log:

```bash
docker compose logs -f
```

Stop service:

```bash
docker compose down
```

## Login Adminer
Gunakan data berikut saat login:
- System: `PostgreSQL`
- Server: `postgres`
- Username: `Harrr`
- Password: `Harr0807`
- Database: `mydatabase`

## Catatan
- Nama service database adalah `postgres`, jadi nilai **Server** di Adminer harus `postgres` (bukan `localhost`).
- Jika port `8080` sudah dipakai aplikasi lain, ubah mapping port di `docker-compose.yml`.
