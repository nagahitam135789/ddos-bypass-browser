# EduDNS & DDoS Lab Toolkit (For Education Only)

> ⚠️ Tools ini dibuat **hanya untuk tujuan edukasi & riset di lingkungan lab pribadi**.  
> Dilarang keras digunakan untuk mengganggu, mengeksploitasi, atau menyerang sistem milik pihak lain.

## 🎯 Tujuan Proyek

Proyek ini dirancang untuk membantu pelajar, mahasiswa, dan praktisi pemula memahami:

- Konsep dasar **DDoS (Distributed Denial of Service)**
- Pola trafik tidak normal yang biasa muncul pada serangan DDoS
- Konsep dasar **penyalahgunaan DNS** (DNS abuse) dan cara mendeteksinya
- Cara membaca **log**, menganalisis pola, dan membuat rule sederhana untuk mitigasi

Tools ini **tidak** menyediakan fungsi untuk melakukan serangan ke sistem lain,  
melainkan fokus pada:

- simulasi trafik di lingkungan lokal
- analisis JSON config skenario
- pembelajaran cara mendeteksi pola berbahaya

---

## 🧩 Fitur Utama

- 📊 **Simulasi trafik** di environment lokal (dummy / virtual)
- 🔎 **Analisis pola trafik**: normal vs mencurigakan
- 🧱 **Deteksi sederhana**: threshold-based rule (jumlah request, pattern domain, dll.)
- 📝 **JSON-based scenario config** untuk memudahkan modifikasi skenario lab
