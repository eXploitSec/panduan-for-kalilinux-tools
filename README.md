# Panduan Penggunaan Kali Linux Tools

Repository ini berisi catatan pribadi dan *cheatsheet* praktis mengenai cara kerja serta penggunaan berbagai *tools* bawaan Kali Linux. Seluruh materi disusun sebagai referensi belajar *network security* dan *penetration testing*.

## Disclaimer

Seluruh perintah dan teknik yang didokumentasikan disini ditujukan khusus untuk keperluan edukasi, riset keamanan dan pengujian pada *environment* yang legal atau sudah memiliki izin resmi (*authorized testing*). Penulis tidak bertanggung jawab atas segala bentuk penyalahgunaan informasi dari repository ini.

---

## Table of Contents

1. [Nmap (Network Mapper)](#1-nmap-network-mapper)
2. [Upcoming Tools](#2-upcoming-tools)

---

## 1. Nmap (Network Mapper)

<p align="left">
  <img src="https://nmap.org" alt="Logo Nmap" width="220">
</p>

Nmap adalah *open-source tool* yang digunakan untuk *network discovery* dan *security auditing*. Cara kerjanya adalah mengirimkan paket data mentah (*raw packets*) ke sistem target untuk mendeteksi *host* yang aktif, *service* yang berjalan, versi *operating system* (OS), hingga konfigurasi *firewall*.

### Basic Commands

**Scan satu alamat IP atau domain:**
```bash
nmap 192.168.1.1
```

**Scan beberapa target sekaligus:**
```bash
nmap 192.168.1.1 192.168.1.5 192.168.1.10
```

**Scan satu rentang jaringan (subnet):**
```bash
nmap 192.168.1.0/24
```

### Common Flags & Parameters

| Parameter | Fungsi | Contoh Penggunaan |
| :--- | :--- | :--- |
| `-sS` | Menjalankan TCP SYN scan (*stealth scan*) tanpa menyelesaikan *three-way handshake*. | `nmap -sS 192.168.1.1` |
| `-sV` | Mendeteksi versi aplikasi atau *service* yang berjalan di balik *open port*. | `nmap -sV 192.168.1.1` |
| `-O` | Melakukan *OS detection* untuk menebak sistem operasi target. | `nmap -O 192.168.1.1` |
| `-p` | Menentukan nomor *port* spesifik yang ingin di-scan. | `nmap -p 22,80,443 192.168.1.1` |
| `-p-` | Melakukan *full port scan* (seluruh 65.535 *TCP ports*). | `nmap -p- 192.168.1.1` |
| `-A` | Mengaktifkan *aggressive scan* (mencakup *OS detection*, *version scanning*, *script scanning*, dan *traceroute*). | `nmap -A 192.168.1.1` |
| `-oN` | Menyimpan *output* hasil *scan* ke dalam *file* teks biasa (*normal format*). | `nmap -oN hasil_scan.txt 192.168.1.1` |

### Contoh Kombinasi Sehari-hari

Untuk melakukan *enumeration* awal pada sebuah *server* target secara menyeluruh:

```bash
sudo nmap -sS -sV -O -p- 192.168.1.10 -oN report_target.txt
```

*Catatan: Beberapa flag seperti `-sS` dan `-O` membutuhkan hak akses root (`sudo`) agar Nmap dapat membuat raw packets.*

---

## 2. Upcoming Tools

Dokumentasi untuk *tools* lainnya akan ditambahkan secara bertahap sesuai kategori berikut:

* **Information Gathering:** Whois, theHarvester, Recon-ng
* **Web Application Analysis:** Gobuster, Nikto, SQLMap
* **Password Attacks:** Hydra, John the Ripper
* **Sniffing & Spoofing:** Wireshark, Responder

---

## License

Seluruh isi repository ini berada dibawah naungan [MIT License](LICENSE).
