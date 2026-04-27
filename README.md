# 🛡️ Security Toolkit & Pre-Deploy Checklist

> Dokumentasi pribadi tools keamanan untuk Web, Jaringan, dan Mobile Application.  
> Dibuat oleh **Akhdan Fadhilillah** — selalu diupdate setiap ada tools atau temuan baru.

---

## 📋 Daftar Isi

- [Instalasi Semua Tools](#-instalasi-semua-tools)
- [Web Security Tools](#-web-security-tools)
  - [WhatWeb](#1-whatweb--deteksi-teknologi)
  - [Dirsearch](#2-dirsearch--enumerasi-direktori)
  - [FFUF](#3-ffuf--fuzzing-endpoint)
  - [wafw00f](#4-wafw00f--deteksi-waf)
  - [Shodan](#5-shodanio--reconnaissance-pasif)
- [Network Security Tools](#-network-security-tools)
  - [Nmap](#1-nmap--port-scanning)
  - [Masscan](#2-masscan--fast-port-scanning)
  - [Enum4linux](#3-enum4linux--smb-enumeration)
  - [SNMPwalk](#4-snmpwalk--snmp-enumeration)
- [Mobile Security Tools](#-mobile-security-tools)
  - [MobSF](#1-mobsf--mobile-security-framework)
- [Pre-Deploy Security Checklist](#-pre-deploy-security-checklist)
  - [Web App Checklist](#-web-application)
  - [API Checklist](#-api)
  - [Server & Jaringan Checklist](#-server--jaringan)
  - [Mobile App Checklist](#-mobile-application)
- [Quick Reference Commands](#-quick-reference-commands)

---

## ⚡ Instalasi Semua Tools

> Dijalankan di **Ubuntu Linux** (tidak perlu Kali Linux!)

```bash
# Update sistem
sudo apt update && sudo apt upgrade -y

# Install semua tools sekaligus
sudo apt install -y whatweb wafw00f nmap masscan dirsearch ffuf snmp samba smbclient

# Install wordlist untuk fuzzing
sudo apt install -y dirb
# atau download dari SecLists:
wget https://raw.githubusercontent.com/danielmiessler/SecLists/master/Discovery/Web-Content/common.txt -O ~/common.txt

# Install enum4linux (manual dari GitHub)
git clone https://github.com/CiscoCXSecurity/enum4linux.git
cd enum4linux && sudo cp enum4linux.pl /usr/local/bin/enum4linux
sudo chmod +x /usr/local/bin/enum4linux && cd ..

# Install MobSF via Docker
sudo apt install -y docker.io
sudo systemctl start docker && sudo systemctl enable docker
sudo docker pull opensecurity/mobile-security-framework-mobsf:latest
```

### Verifikasi Instalasi
```bash
whatweb --version
nmap --version
ffuf -V
wafw00f --version
masscan --version
```

---

## 🌐 Web Security Tools

### 1. WhatWeb — Deteksi Teknologi

**Fungsi:** Mendeteksi teknologi, framework, CMS, server, dan informasi yang diekspos website.

**Install:**
```bash
sudo apt install -y whatweb
```

**Penggunaan:**
```bash
# Basic scan
whatweb https://target.com

# Verbose (detail lebih lengkap)
whatweb -v https://target.com

# Scan multiple target
whatweb https://target1.com https://target2.com

# Output ke file
whatweb https://target.com -o hasil.txt
```

**Contoh Output & Cara Baca:**
```
https://target.com [200 OK] 
Cloudflare          → pakai CDN/WAF Cloudflare
PHP[8.x]            → versi PHP terdeteksi
Laravel             → framework yang digunakan
Email[x@gmail.com]  → ⚠️ email bocor di halaman publik
```

**Yang Perlu Diperhatikan:**
- Email yang terekspos → risiko phishing
- Versi software yang outdated → cek CVE-nya
- Header tidak biasa → bisa bocorkan info stack

---

### 2. Dirsearch — Enumerasi Direktori

**Fungsi:** Menemukan direktori dan file tersembunyi dengan brute-force wordlist.

**Install:**
```bash
sudo apt install -y dirsearch
```

**Penggunaan:**
```bash
# Basic scan
dirsearch -u https://target.com

# Dengan ekstensi file spesifik
dirsearch -u https://target.com -e php,html,js,txt,env,bak

# Dengan wordlist custom
dirsearch -u https://target.com -w /path/to/wordlist.txt

# Output ke file
dirsearch -u https://target.com -o hasil_dirsearch.txt

# Tambah delay (agar tidak kedeteksi WAF)
dirsearch -u https://target.com --delay=0.5
```

**Status Code yang Penting:**
| Status | Arti |
|--------|------|
| 200 | File/folder ada dan bisa diakses ✅ |
| 301/302 | Redirect — ikutin ke mana |
| 403 | Ada tapi diblokir — tetap catat! |
| 404 | Tidak ada |

**File Berbahaya yang Sering Ditemukan:**
```
/.git/          → source code exposed! 🔴
/.env           → credentials database/API key 🔴
/wp-config.php  → config WordPress 🔴
/.htaccess      → config server
/backup/        → file backup
/admin/         → halaman admin
```

**Pilih Extension Sesuai Teknologi Target:**

> Tips: deteksi dulu teknologinya pakai WhatWeb, baru tentukan ekstensinya!

| Teknologi | Command |
|-----------|---------|
| Laravel / PHP | `dirsearch -u https://target.com -e php,env,sql,bak,log,zip` |
| Next.js / React | `dirsearch -u https://target.com -e js,json,map,ts,env` |
| HTML Statis | `dirsearch -u https://target.com -e html,htm,css,js,txt` |
| WordPress | `dirsearch -u https://target.com -e php,bak,sql,zip,log,env,txt` |
| Tidak tau stack-nya | `dirsearch -u https://target.com -e php,html,js,json,txt,env,bak,sql,zip,log,xml,config` |

**Extension Paling Berbahaya kalau Ketemu:**

| Extension | Kenapa Berbahaya |
|-----------|-----------------|
| `.env` | Berisi DB password, API key, secret key |
| `.sql` | Dump database mentah |
| `.bak` | File backup source code |
| `.log` | Log error berisi info sistem |
| `.zip` | Backup project yang bisa didownload |
| `.xml` | Config file yang kadang berisi credentials |
| `.config` | File konfigurasi aplikasi |

---

### 3. FFUF — Fuzzing Endpoint

**Fungsi:** Fuzzing endpoint, parameter, subdomain, dan path dengan kecepatan tinggi.

**Install:**
```bash
sudo apt install -y ffuf
# atau download binary:
# https://github.com/ffuf/ffuf/releases
```

**Penggunaan:**
```bash
# Fuzzing path/direktori
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200,301,302

# Fuzzing dengan filter ukuran (hilangkan false positive)
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200 -fs 1234

# Fuzzing subdomain
ffuf -u https://FUZZ.target.com -w ~/subdomains.txt -mc 200

# Fuzzing parameter GET
ffuf -u https://target.com/page?id=FUZZ -w ~/numbers.txt

# Fuzzing dengan ekstensi
ffuf -u https://target.com/FUZZ -w ~/common.txt -e .php,.html,.bak,.txt

# Output JSON
ffuf -u https://target.com/FUZZ -w ~/common.txt -o hasil.json -of json

# Mode colorize + verbose
ffuf -u https://target.com/FUZZ -w ~/common.txt -c -v
```

**Tips:**
```bash
# Kalau terlalu banyak false positive, gunakan -ac (auto calibrate)
ffuf -u https://target.com/FUZZ -w ~/common.txt -ac

# Rate limit agar tidak kena block WAF
ffuf -u https://target.com/FUZZ -w ~/common.txt -rate 50
```

---

### 4. wafw00f — Deteksi WAF

**Fungsi:** Mendeteksi keberadaan dan jenis Web Application Firewall (WAF).

**Install:**
```bash
sudo apt install -y wafw00f
```

**Penggunaan:**
```bash
# Basic check
wafw00f https://target.com

# List semua WAF yang bisa dideteksi
wafw00f -l

# Scan agresif (lebih banyak request)
wafw00f -a https://target.com

# Multiple target
wafw00f https://target1.com https://target2.com
```

**WAF yang Umum Ditemukan:**
| WAF | Keterangan |
|-----|------------|
| Cloudflare | CDN + WAF populer |
| ModSecurity | WAF open source untuk Apache/Nginx |
| AWS WAF | WAF dari Amazon |
| Akamai | Enterprise CDN/WAF |
| Sucuri | WAF untuk WordPress |

**Implikasi Jika Ada WAF:**
- Scanning agresif bisa diblokir → gunakan delay
- Perlu bypass technique untuk pentest lebih dalam
- Bukan berarti aman 100% — lihat konfigurasinya

---

### 5. Shodan.io — Reconnaissance Pasif

**Fungsi:** Search engine untuk internet-connected devices. Tidak perlu scan langsung ke target.

**Cara Pakai (Web):**
1. Buka [shodan.io](https://shodan.io) → daftar gratis
2. Cari by IP: `104.21.28.150`
3. Cari by domain: `hostname:target.com`
4. Cari by teknologi: `http.title:"Login" country:ID`

**Query Shodan yang Berguna:**
```
hostname:target.com              → cari by domain
ip:104.21.28.150                 → cari by IP
org:"PT Nama Perusahaan"         → cari by organisasi
http.title:"Dashboard"           → cari halaman dengan title tertentu
http.status:200 country:ID       → web yang online di Indonesia
port:3306 country:ID             → MySQL yang terbuka di Indonesia
"default password" country:ID   → device dengan password default
```

**Install Shodan CLI (opsional):**
```bash
pip3 install shodan
shodan init YOUR_API_KEY
shodan host 104.21.28.150
```

---

## 🖧 Network Security Tools

### 1. Nmap — Port Scanning

**Fungsi:** Scanning port, deteksi service, versi software, dan OS fingerprinting.

**Install:**
```bash
sudo apt install -y nmap
```

**Penggunaan:**
```bash
# Scan port umum
nmap target.com

# Scan semua port dengan deteksi versi
nmap -sV -sC -p- target.com

# Scan cepat (top 1000 port)
nmap -F target.com

# Scan spesifik port
nmap -p 22,80,443,3306,8080 target.com

# Deteksi OS
sudo nmap -O target.com

# Scan UDP
sudo nmap -sU -p 161,53,123 target.com

# Output ke file
nmap -sV target.com -oN hasil_nmap.txt

# Scan dengan script NSE
nmap -sC target.com                    # script default
nmap --script vuln target.com          # cek vulnerability
nmap --script http-enum target.com     # enum web paths
```

**Flag Penting:**
| Flag | Fungsi |
|------|--------|
| `-sV` | Deteksi versi service |
| `-sC` | Jalankan script default |
| `-p-` | Scan semua 65535 port |
| `-F` | Fast scan (top 100 port) |
| `-O` | Deteksi OS |
| `-sU` | UDP scan |
| `-A` | Aggressive (OS + version + script + traceroute) |
| `-T4` | Timing agresif (lebih cepat) |

**Baca Hasil Nmap:**
```
PORT   STATE    SERVICE  VERSION
22/tcp filtered ssh              → diblokir firewall
80/tcp open     http     nginx   → web server nginx berjalan
443/tcp open    ssl/https        → HTTPS aktif
3306/tcp closed mysql           → MySQL tidak berjalan
```

---

### 2. Masscan — Fast Port Scanning

**Fungsi:** Scanning port sangat cepat (jutaan port/detik) menggunakan SYN stealth.

**Install:**
```bash
sudo apt install -y masscan
```

**Penggunaan:**
```bash
# Scan port spesifik
sudo masscan target-ip -p80,443,22,3306

# Scan range port
sudo masscan target-ip -p0-65535 --rate=1000

# Scan subnet
sudo masscan 192.168.1.0/24 -p80,443 --rate=500

# Output ke file
sudo masscan target-ip -p0-65535 --rate=1000 -oL hasil_masscan.txt
```

> ⚠️ **Hati-hati:** Rate tinggi bisa membebani server dan mudah terdeteksi. Gunakan `--rate=500` untuk lebih aman.

---

### 3. Enum4linux — SMB Enumeration

**Fungsi:** Enumerasi informasi dari jaringan Windows/SMB (user, share, domain, password policy).

**Install:**
```bash
sudo apt install -y samba smbclient
git clone https://github.com/CiscoCXSecurity/enum4linux.git
cd enum4linux && sudo cp enum4linux.pl /usr/local/bin/enum4linux
sudo chmod +x /usr/local/bin/enum4linux
```

**Penggunaan:**
```bash
# Full enumeration
enum4linux -a target-ip

# Cari users saja
enum4linux -U target-ip

# Cari share folder
enum4linux -S target-ip

# Cari info OS
enum4linux -o target-ip

# Cari password policy
enum4linux -P target-ip
```

**Kapan Digunakan:**
- Target adalah Windows Server
- Ada port 139 atau 445 yang terbuka
- Pentest jaringan korporat/kantor

---

### 4. SNMPwalk — SNMP Enumeration

**Fungsi:** Mengambil informasi dari perangkat jaringan (router, switch, server) via protokol SNMP.

**Install:**
```bash
sudo apt install -y snmp snmpd
```

**Penggunaan:**
```bash
# Basic walk (community string default: public)
snmpwalk -v 2c -c public target-ip

# Walk ke OID spesifik (system info)
snmpwalk -v 2c -c public target-ip 1.3.6.1.2.1.1

# Cari interface jaringan
snmpwalk -v 2c -c public target-ip 1.3.6.1.2.1.2

# SNMPv3 (lebih aman, butuh credentials)
snmpwalk -v 3 -u username -A password target-ip

# Coba community string lain
for community in public private community admin; do
  snmpwalk -v 2c -c $community target-ip 2>/dev/null && echo "Found: $community"
done
```

**Hasil yang Bisa Ditemukan:**
- Nama perangkat dan OS
- Interface jaringan dan IP
- Proses yang berjalan
- Software yang terinstall
- Uptime server

---

## 📱 Mobile Security Tools

### 1. MobSF — Mobile Security Framework

**Fungsi:** Static & dynamic analysis untuk APK Android dan IPA iOS.

**Install via Docker:**
```bash
sudo docker pull opensecurity/mobile-security-framework-mobsf:latest

# Jalankan MobSF
sudo docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
```

**Akses:** Buka browser → `http://localhost:8000`  
**Login:** `mobsf` / `mobsf`

**Cara Pakai:**
1. Jalankan Docker MobSF
2. Buka `http://localhost:8000`
3. Upload APK file
4. Tunggu analisis selesai (1-5 menit)
5. Review hasil di dashboard

**Yang Perlu Dicek di Hasil MobSF:**
```
Security Score       → semakin tinggi semakin aman (target: >70)
Certificate Analysis → cek signature scheme (harus v2/v3/v4)
Manifest Analysis    → cek exported activities, debuggable, backup
Permissions          → cek dangerous permissions yang tidak perlu
Code Analysis        → hardcoded secrets, API keys, credentials
Network Security     → cleartext traffic, certificate pinning
```

**APK Sample untuk Latihan:**
```bash
# InsecureBankv2 (banking app vulnerable)
wget https://github.com/dineshshetty/Android-InsecureBankv2/raw/master/InsecureBankv2.apk

# DIVA (Damn Insecure & Vulnerable App)
wget https://github.com/payatu/diva-android/raw/master/DivaApplication.apk
```

---

## ✅ Pre-Deploy Security Checklist

> Jalankan checklist ini setiap kali sebelum deploy aplikasi ke production!

### 🌐 Web Application

#### Source Code & File
- [ ] **Hapus `.git/` dari public directory** — jangan pernah expose folder ini
- [ ] **Hapus file `.env`** dari public directory, taruh di luar webroot
- [ ] **Hapus file backup** (`.bak`, `.old`, `.zip`, `.sql`) dari server
- [ ] **Hapus `README.md`** dan file dokumentasi dari production
- [ ] **Hapus `phpinfo.php`** atau file debug lainnya
- [ ] Pastikan tidak ada **hardcoded credentials** di source code

#### HTTP Headers
- [ ] Set header `X-Frame-Options: DENY` (cegah clickjacking)
- [ ] Set header `X-Content-Type-Options: nosniff`
- [ ] Set header `Content-Security-Policy` yang ketat
- [ ] Set header `Strict-Transport-Security` (HSTS)
- [ ] Set header `Referrer-Policy: strict-origin`
- [ ] **Sembunyikan versi server** (hapus `Server: nginx/1.x.x`, ganti jadi `Server: nginx`)

#### HTTPS & SSL
- [ ] Pastikan **redirect HTTP → HTTPS** aktif
- [ ] SSL certificate **valid dan tidak expired**
- [ ] Gunakan **TLS 1.2 atau 1.3** minimum
- [ ] Disable SSL versi lama (SSLv3, TLS 1.0, TLS 1.1)
- [ ] Test di [ssllabs.com/ssltest](https://ssllabs.com/ssltest) — target nilai A

#### Autentikasi & Sesi
- [ ] Password di-hash dengan **bcrypt/argon2** (bukan MD5/SHA1)
- [ ] Implementasi **rate limiting** pada login endpoint
- [ ] Session token **random dan unpredictable**
- [ ] Set cookie dengan flag `HttpOnly`, `Secure`, `SameSite`
- [ ] Implementasi **CSRF protection** pada form
- [ ] Logout berfungsi dan **invalidate session** di server

#### Input Validation
- [ ] Semua input divalidasi di **server-side** (jangan hanya client-side)
- [ ] Gunakan **prepared statement** untuk query database (cegah SQL injection)
- [ ] Escape output untuk cegah **XSS**
- [ ] Validasi tipe file upload (jangan hanya cek ekstensi)
- [ ] Batasi ukuran file upload

#### Informasi yang Bocor
- [ ] **Email tidak terekspos** di source HTML/meta tag
- [ ] Error message tidak menampilkan **stack trace** ke user
- [ ] Tidak ada **comment kode** berisi informasi sensitif di HTML
- [ ] `robots.txt` tidak membocorkan path sensitif

---

### 🔌 API

- [ ] Semua endpoint membutuhkan **autentikasi** (kecuali yang memang publik)
- [ ] Implementasi **rate limiting** per user/IP
- [ ] Gunakan **HTTPS only** — tidak ada endpoint HTTP
- [ ] API key / token disimpan di **environment variable**, bukan hardcode
- [ ] Response tidak bocorkan **informasi internal** (stack trace, versi, dll)
- [ ] Validasi **Content-Type** header pada request
- [ ] Implementasi **CORS** yang benar (jangan `*` untuk production)
- [ ] Gunakan **JWT** dengan expiry time yang wajar
- [ ] Log semua akses API yang gagal autentikasi

---

### 🖧 Server & Jaringan

- [ ] **Update OS dan package** secara berkala
- [ ] Hanya buka port yang **diperlukan** saja di firewall
- [ ] **Disable akses SSH dengan password** — gunakan SSH key
- [ ] Ganti port SSH default (22) ke port lain
- [ ] **Disable login root** via SSH
- [ ] Pasang **fail2ban** untuk proteksi brute force
- [ ] Backup data secara **berkala dan otomatis**
- [ ] Monitor log server secara rutin
- [ ] Gunakan **WAF** (Cloudflare, ModSecurity, dll)
- [ ] **SNMP disabled** atau dikonfigurasi dengan community string yang kuat
- [ ] **SMB tidak terekspos** ke internet publik

---

### 📱 Mobile Application

- [ ] Gunakan **v2/v3/v4 signature scheme** (jangan hanya v1)
- [ ] Set `android:debuggable="false"` di production build
- [ ] Set `android:allowBackup="false"` jika menyimpan data sensitif
- [ ] Set `android:exported="false"` untuk Activity yang tidak perlu diakses app lain
- [ ] Implementasi **certificate pinning** untuk koneksi ke server
- [ ] Tidak ada **hardcoded API key/URL** di kode — gunakan build config
- [ ] Data sensitif **tidak disimpan di SharedPreferences** tanpa enkripsi
- [ ] Tidak ada **log sensitif** di production build (hapus semua `Log.d()`)
- [ ] Target SDK minimal **Android 10 (API 29)**
- [ ] Gunakan **EncryptedSharedPreferences** untuk data sensitif
- [ ] Implementasi **root detection** (opsional, tapi direkomendasikan untuk banking)
- [ ] Jalankan **MobSF** sebelum release — target score > 70

---

## ⚡ Quick Reference Commands

```bash
# ============ WEB ============
whatweb https://target.com
dirsearch -u https://target.com -e php,html,js,txt,env
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200,301,302 -c
wafw00f https://target.com

# ============ NETWORK ============
nmap -sV -sC -p- target-ip
sudo masscan target-ip -p0-65535 --rate=500
enum4linux -a target-ip
snmpwalk -v 2c -c public target-ip

# ============ MOBILE ============
sudo docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
# lalu buka http://localhost:8000 dan upload APK

# ============ RECON ============
host target.com                    # cari IP dari domain
nslookup target.com               # DNS lookup
whois target.com                   # info registrasi domain
curl -I https://target.com         # cek HTTP headers
```

---

## 📚 Referensi

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [Shodan.io](https://shodan.io)
- [MobSF Documentation](https://mobsf.github.io/docs/)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)
- [HackTheBox](https://hackthebox.com) — platform latihan legal
- [TryHackMe](https://tryhackme.com) — platform latihan untuk pemula

---

> ⚠️ **Disclaimer:** Semua tools dan teknik di repository ini hanya untuk tujuan edukasi dan pengujian pada sistem yang dimiliki sendiri atau dengan izin tertulis. Penggunaan tanpa izin adalah ilegal.

---

*Last updated: April 2026 | by Akhdan Fadhilillah*
