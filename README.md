# 🛡️ Security Runbook

> Catatan pribadi tools keamanan buat ngecek web, jaringan, sama mobile app.
> Biar tiap bikin app baru nggak lupa dicek dulu sebelum naik production.
> — akhdnn

---

## 📋 Daftar Isi

- [Instalasi Semua Tools](#-instalasi-semua-tools)
- [Web Security Tools](#-web-security-tools)
- [Network Security Tools](#-network-security-tools)
- [Mobile Security Tools](#-mobile-security-tools)
- [Pre-Deploy Security Checklist](#-pre-deploy-security-checklist)
- [Quick Reference Commands](#-quick-reference-commands)

---

## ⚡ Instalasi Semua Tools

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

### Cek sudah keinstall semua belum
```bash
whatweb --version && nmap --version && ffuf -V && wafw00f --version
```

---

## 🌐 Web Security Tools

### 1. WhatWeb — Deteksi Teknologi

Buat ngecek website target pakai teknologi apa — framework, CMS, server, versi software, sampe info yang nggak sengaja keekspos.

**Install:**
```bash
sudo apt install -y whatweb
```

**Penggunaan:**
```bash
whatweb https://target.com           # basic scan
whatweb -v https://target.com        # verbose, lebih detail
whatweb https://t1.com https://t2.com # scan beberapa target
whatweb https://target.com -o hasil.txt
```

---

### 2. Dirsearch — Enumerasi Direktori

Buat nyari folder atau file tersembunyi di webserver. Cara kerjanya brute-force pakai wordlist.

**Install:**
```bash
sudo apt install -y dirsearch
```

**Penggunaan:**
```bash
dirsearch -u https://target.com
dirsearch -u https://target.com -e php,html,js,txt,env,bak
dirsearch -u https://target.com -w /path/to/wordlist.txt
dirsearch -u https://target.com -o hasil.txt
dirsearch -u https://target.com --delay=0.5  # tambah delay biar nggak keblokir WAF
```

**Status code yang perlu diperhatiin:**
| Status | Arti |
|--------|------|
| 200 | Ada dan bisa diakses ✅ |
| 301/302 | Redirect — ikutin ke mana |
| 403 | Ada tapi diblokir — tetap catat! |
| 404 | Nggak ada |

**File yang berbahaya kalau ketemu:**
```
/.git/          → source code exposed! 🔴
/.env           → credentials database/API key 🔴
/wp-config.php  → config WordPress 🔴
/.htaccess      → config server
/backup/        → file backup
/admin/         → halaman admin
```

**Sesuaikan ekstensi sama teknologi target:**

> Deteksi dulu pakai WhatWeb, baru tentuin ekstensinya!

| Teknologi | Command |
|-----------|---------|
| Laravel / PHP | `dirsearch -u https://target.com -e php,env,sql,bak,log,zip` |
| Next.js / React | `dirsearch -u https://target.com -e js,json,map,ts,env` |
| HTML Statis | `dirsearch -u https://target.com -e html,htm,css,js,txt` |
| WordPress | `dirsearch -u https://target.com -e php,bak,sql,zip,log,env,txt` |
| Nggak tau stack-nya | `dirsearch -u https://target.com -e php,html,js,json,txt,env,bak,sql,zip,log,xml,config` |

**Ekstensi paling berbahaya kalau ketemu:**
| Extension | Kenapa berbahaya |
|-----------|-----------------|
| `.env` | Isinya DB password, API key, secret key |
| `.sql` | Dump database mentah |
| `.bak` | File backup source code |
| `.log` | Log error berisi info sistem |
| `.zip` | Backup project yang bisa didownload |
| `.xml` | Config file yang kadang berisi credentials |
| `.config` | File konfigurasi aplikasi |

---

### 3. FFUF — Fuzzing Endpoint

Mirip dirsearch tapi lebih fleksibel dan cepet. Bisa fuzzing path, parameter, subdomain, bahkan header.

**Install:**
```bash
sudo apt install -y ffuf
```

**Penggunaan:**
```bash
# Fuzzing path
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200,301,302

# Filter false positive by size
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200 -fs 1234

# Fuzzing subdomain
ffuf -u https://FUZZ.target.com -w ~/subdomains.txt -mc 200

# Fuzzing parameter GET
ffuf -u https://target.com/page?id=FUZZ -w ~/numbers.txt

# Fuzzing dengan ekstensi
ffuf -u https://target.com/FUZZ -w ~/common.txt -e .php,.html,.bak

# Auto calibrate (biar false positive ilang otomatis)
ffuf -u https://target.com/FUZZ -w ~/common.txt -ac

# Rate limit biar nggak keblokir WAF
ffuf -u https://target.com/FUZZ -w ~/common.txt -rate 50
```

---

### 4. wafw00f — Deteksi WAF

Buat ngecek apakah website target dilindungi WAF atau nggak, dan WAF apa yang dipake.

**Install:**
```bash
sudo apt install -y wafw00f
```

**Penggunaan:**
```bash
wafw00f https://target.com        # basic check
wafw00f -l                        # list semua WAF yang bisa dideteksi
wafw00f -a https://target.com     # scan agresif
```

**WAF yang umum ditemukan:**
| WAF | Keterangan |
|-----|------------|
| Cloudflare | CDN + WAF paling populer |
| ModSecurity | WAF open source untuk Apache/Nginx |
| AWS WAF | WAF dari Amazon |
| Akamai | Enterprise CDN/WAF |
| Sucuri | WAF khusus WordPress |

**Yang perlu diinget kalau ada WAF:**
- Scanning agresif bisa keblokir → pakai delay
- Ada WAF bukan berarti aman 100% — tergantung konfigurasinya

---

### 5. Shodan.io — Reconnaissance Pasif

Search engine buat nyari info device/server yang konek ke internet. Enak karena nggak perlu scan langsung ke target.

**Cara pakai (web):**
1. Buka [shodan.io](https://shodan.io) → daftar gratis
2. Ketik IP atau domain target

**Query yang sering kepake:**
```
hostname:target.com              → cari by domain
org:"PT Nama Perusahaan"         → cari by organisasi
http.title:"Dashboard"           → cari halaman dengan title tertentu
port:3306 country:ID             → MySQL yang terbuka di Indonesia
"default password" country:ID    → device dengan password default
```

**Install CLI (opsional):**
```bash
pip3 install shodan
shodan init YOUR_API_KEY
shodan host 104.21.28.150
```

---

## 🖧 Network Security Tools

### 1. Nmap — Port Scanning

Tool paling dasar dan paling penting buat scanning jaringan. Bisa ngecek port mana yang terbuka, service apa yang jalan, versi software, sampe OS-nya.

**Install:**
```bash
sudo apt install -y nmap
```

**Penggunaan:**
```bash
nmap target.com                        # scan port umum
nmap -sV -sC -p- target.com           # semua port + deteksi versi
nmap -F target.com                     # fast scan (top 1000 port)
nmap -p 22,80,443,3306,8080 target.com # scan port tertentu aja
sudo nmap -O target.com                # deteksi OS
sudo nmap -sU -p 161,53,123 target.com # scan UDP
nmap -sV target.com -oN hasil.txt      # output ke file
nmap --script vuln target.com          # cek vulnerability
```

**Flag yang sering dipake:**
| Flag | Fungsi |
|------|--------|
| `-sV` | Deteksi versi service |
| `-sC` | Jalankan script default |
| `-p-` | Scan semua 65535 port |
| `-F` | Fast scan |
| `-O` | Deteksi OS |
| `-A` | Aggressive (semua sekaligus) |
| `-T4` | Lebih cepet |

**Cara baca hasilnya:**
```
22/tcp filtered ssh      → diblokir firewall
80/tcp open     http     → web server jalan
3306/tcp closed mysql    → MySQL nggak jalan
```

---

### 2. Masscan — Fast Port Scanning

Kalau Nmap terlalu lama, pakai ini. Jauh lebih cepet buat nemuin port terbuka, tapi hasilnya kurang detail. Biasanya dipake dulu, baru detail-nya pakai Nmap.

**Install:**
```bash
sudo apt install -y masscan
```

**Penggunaan:**
```bash
sudo masscan target-ip -p80,443,22,3306
sudo masscan target-ip -p0-65535 --rate=1000
sudo masscan 192.168.1.0/24 -p80,443 --rate=500
sudo masscan target-ip -p0-65535 -oL hasil.txt
```

> ⚠️ Rate tinggi bisa nge-hammer server dan gampang kedeteksi. Pakai `--rate=500` kalau mau lebih aman.

---

### 3. Enum4linux — SMB Enumeration

Khusus buat ngambil info dari jaringan Windows — user, share folder, domain, password policy, dll.

**Install:**
```bash
sudo apt install -y samba smbclient
git clone https://github.com/CiscoCXSecurity/enum4linux.git
cd enum4linux && sudo cp enum4linux.pl /usr/local/bin/enum4linux
sudo chmod +x /usr/local/bin/enum4linux
```

**Penggunaan:**
```bash
enum4linux -a target-ip   # full enumeration
enum4linux -U target-ip   # cari users aja
enum4linux -S target-ip   # cari share folder
enum4linux -P target-ip   # cari password policy
```

**Kapan dipake:** target Windows Server dengan port 139 atau 445 terbuka.

---

### 4. SNMPwalk — SNMP Enumeration

Buat ngambil info dari router, switch, atau server yang punya layanan SNMP aktif. Kalau community string-nya masih default (`public`), bisa dapat banyak info.

**Install:**
```bash
sudo apt install -y snmp snmpd
```

**Penggunaan:**
```bash
snmpwalk -v 2c -c public target-ip              # basic walk
snmpwalk -v 2c -c public target-ip 1.3.6.1.2.1.1  # info sistem aja

# Coba beberapa community string sekaligus
for community in public private community admin; do
  snmpwalk -v 2c -c $community target-ip 2>/dev/null && echo "Found: $community"
done
```

**Yang bisa ditemukan:** nama device, OS, interface jaringan, proses yang jalan, software terinstall, uptime.

---

## 📱 Mobile Security Tools

### 1. MobSF — Mobile Security Framework

Buat analisis APK Android secara static. Upload APK, nanti langsung dikasih tau celah-celahnya.

**Install via Docker:**
```bash
sudo docker pull opensecurity/mobile-security-framework-mobsf:latest
sudo docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
```

**Akses:** `http://localhost:8000` | **Login:** `mobsf` / `mobsf`

**Cara pakainya:** upload APK → tunggu 1-5 menit → cek dashboard.

**Yang perlu dicek:**
```
Security Score       → target minimal 70/100
Certificate Analysis → harus pakai v2/v3/v4 signature, jangan cuma v1
Manifest Analysis    → cek debuggable, allowBackup, exported activities
Permissions          → buang dangerous permission yang nggak diperlukan
Code Analysis        → hardcoded API key, credentials, secret
```

**APK sample buat latihan:**
```bash
wget https://github.com/dineshshetty/Android-InsecureBankv2/raw/master/InsecureBankv2.apk
```

---

## ✅ Pre-Deploy Security Checklist

Jalanin ini sebelum naik ke production. Jangan sampe lupa!

### 🌐 Web Application

#### Source Code & File
- [ ] Hapus `.git/` dari public directory — ini yang paling sering kelewat
- [ ] Hapus `.env` dari public directory, taruh di luar webroot
- [ ] Hapus file backup (`.bak`, `.old`, `.zip`, `.sql`) dari server
- [ ] Hapus `README.md` dan dokumentasi dari production
- [ ] Hapus `phpinfo.php` atau file debug lainnya
- [ ] Nggak ada hardcoded credentials di source code

#### HTTP Headers
- [ ] Set `X-Frame-Options: DENY` — cegah clickjacking
- [ ] Set `X-Content-Type-Options: nosniff`
- [ ] Set `Content-Security-Policy` yang ketat
- [ ] Set `Strict-Transport-Security` (HSTS)
- [ ] Set `Referrer-Policy: strict-origin`
- [ ] Sembunyiin versi server — hapus `Server: nginx/1.x.x`

#### HTTPS & SSL
- [ ] Redirect HTTP → HTTPS aktif
- [ ] SSL cert valid dan belum expired
- [ ] Pakai TLS 1.2 atau 1.3 minimal
- [ ] Test di [ssllabs.com/ssltest](https://ssllabs.com/ssltest) — target nilai A

#### Autentikasi & Sesi
- [ ] Password di-hash pakai bcrypt/argon2 — jangan MD5 atau SHA1
- [ ] Ada rate limiting di login endpoint
- [ ] Session token random dan nggak bisa ditebak
- [ ] Cookie pakai flag `HttpOnly`, `Secure`, `SameSite`
- [ ] Ada CSRF protection di form
- [ ] Logout beneran invalidate session di server

#### Input Validation
- [ ] Semua input divalidasi di server-side
- [ ] Pakai prepared statement buat query database
- [ ] Output di-escape buat cegah XSS
- [ ] Validasi tipe file upload — jangan cuma cek ekstensi
- [ ] Ada batasan ukuran file upload

#### Informasi yang bocor
- [ ] Email nggak keekspos di HTML/meta tag
- [ ] Error message nggak nampilin stack trace ke user
- [ ] Nggak ada comment kode yang bocolin info sensitif di HTML
- [ ] `robots.txt` nggak membocorkan path sensitif

---

### 🔌 API

- [ ] Semua endpoint butuh autentikasi (kecuali yang emang publik)
- [ ] Ada rate limiting per user/IP
- [ ] HTTPS only — nggak ada endpoint HTTP
- [ ] API key/token disimpen di env variable, bukan hardcode
- [ ] Response nggak bocolin info internal (stack trace, versi, dll)
- [ ] CORS dikonfigurasi bener — jangan `*` buat production
- [ ] JWT punya expiry time yang wajar
- [ ] Log semua request yang gagal autentikasi

---

### 🖧 Server & Jaringan

- [ ] OS dan package selalu diupdate
- [ ] Cuma buka port yang diperlukan di firewall
- [ ] SSH pakai key, bukan password
- [ ] Ganti port SSH dari default (22)
- [ ] Root login via SSH dimatiin
- [ ] Pasang fail2ban buat proteksi brute force
- [ ] Backup jalan otomatis dan berkala
- [ ] Log server dimonitor rutin
- [ ] Pakai WAF — Cloudflare, ModSecurity, dll
- [ ] SNMP dimatiin atau pakai community string yang kuat
- [ ] SMB nggak terekspos ke internet publik

---

### 📱 Mobile Application

- [ ] Pakai v2/v3/v4 signature scheme — jangan cuma v1
- [ ] `android:debuggable="false"` di production build
- [ ] `android:allowBackup="false"` kalau nyimpen data sensitif
- [ ] `android:exported="false"` buat activity yang nggak perlu diakses app lain
- [ ] Ada certificate pinning buat koneksi ke server
- [ ] Nggak ada hardcoded API key/URL di kode — pakai build config
- [ ] Data sensitif nggak disimpen di SharedPreferences tanpa enkripsi
- [ ] Semua `Log.d()` sudah dihapus di production build
- [ ] Target SDK minimal Android 10 (API 29)
- [ ] Jalanin MobSF sebelum release — target score > 70

---

## ⚡ Quick Reference Commands

```bash
# WEB
whatweb https://target.com
dirsearch -u https://target.com -e php,html,js,txt,env
ffuf -u https://target.com/FUZZ -w ~/common.txt -mc 200,301,302 -c
wafw00f https://target.com

# NETWORK
nmap -sV -sC -p- target-ip
sudo masscan target-ip -p0-65535 --rate=500
enum4linux -a target-ip
snmpwalk -v 2c -c public target-ip

# MOBILE
sudo docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
# buka http://localhost:8000 lalu upload APK

# RECON
host target.com
whois target.com
curl -I https://target.com
```

---

## 📚 Referensi

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [Shodan.io](https://shodan.io)
- [MobSF Docs](https://mobsf.github.io/docs/)
- [SecLists](https://github.com/danielmiessler/SecLists)
- [HackTheBox](https://hackthebox.com)
- [TryHackMe](https://tryhackme.com)

---

> ⚠️ Semua yang ada di sini cuma buat keperluan belajar dan testing di sistem sendiri atau yang udah ada izinnya.

*Last updated: April 2026 — akhdnn*
