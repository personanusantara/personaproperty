# TODO Security Checklist (Production & Critical App)

## 1. Session & Cookie Security
- [ ] Set `SESSION_SECURE=true` di `.env` production (wajib HTTPS).
- [ ] Set `SESSION_HTTPONLY=true` di `.env` (mencegah akses cookie via JavaScript / XSS).
- [ ] Gunakan `SESSION_SECRET` yang kuat dan unik per environment (minimal 32–64 karakter acak).
- [ ] Pastikan atribut `sameSite: 'lax'` (atau `'strict'`) aktif pada konfigurasi cookie session.
- [ ] Pastikan `SESSION_DOMAIN` di `.env` sesuai dengan domain production yang digunakan.
- [ ] Pastikan `session.save()` dipanggil secara eksplisit di `login_init` (dan saat regenerasi session) sebelum mengirim response agar tidak terjadi race condition dengan Redis.

## 2. Reverse Proxy & Network
- [ ] Aktifkan `trust proxy` di Express jika aplikasi berjalan di belakang reverse proxy (Nginx, Cloudflare, Load Balancer) agar cookie `Secure` dan IP client terbaca dengan benar.
- [ ] Pastikan `allowedOrigins` (CORS) hanya mengizinkan domain production yang valid.

## 3. Redis & Storage
- [ ] Gunakan autentikasi (password / ACL) pada Redis di production (`REDIS_URL`).
- [ ] Pastikan port Redis tidak terekspos ke jaringan publik (bind ke localhost / private network).

## 4. CSRF & Authentication
- [ ] Pastikan seluruh endpoint state-changing (POST/PUT/DELETE) memvalidasi `X-CSRF-Token` terhadap `req.session.csrfToken`.
- [x] Lakukan regenerasi session (`req.session.regenerate`) setelah login berhasil untuk mencegah *session fixation*.
