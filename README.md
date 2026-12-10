<h1 align="center">KodeIn · Legal & Privasi</h1>

<p align="center">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-online-222222?style=for-the-badge&logo=github&logoColor=white">
  <img alt="Aplikasi" src="https://img.shields.io/badge/Aplikasi-KodeIn-3DDC84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Bahasa" src="https://img.shields.io/badge/Bahasa-ID%20%2F%20EN-0EA5E9?style=for-the-badge">
</p>

<p align="center"><b>Dokumen legal resmi untuk KodeIn, aplikasi coding transkrip untuk penelitian kualitatif.</b><br>Halaman ini dipakai di Google Play Console, di dalam aplikasi, dan untuk transparansi kepada pengguna.</p>

<p align="center"><a href="https://yeriksinggalen.github.io/KodeIn-Legal/"><b>🌐 Buka situs: https://yeriksinggalen.github.io/KodeIn-Legal/</b></a></p>

---

## 📄 Halaman Publik

| Dokumen | Tautan |
|---|---|
| 🔒 Kebijakan Privasi (Privacy Policy) | [https://yeriksinggalen.github.io/KodeIn-Legal/privacy-policy.html](https://yeriksinggalen.github.io/KodeIn-Legal/privacy-policy.html) |
| 📜 Syarat Layanan (Terms of Service) | [https://yeriksinggalen.github.io/KodeIn-Legal/terms-of-service.html](https://yeriksinggalen.github.io/KodeIn-Legal/terms-of-service.html) |
| 🗑️ Penghapusan Akun | [https://yeriksinggalen.github.io/KodeIn-Legal/account-deletion.html](https://yeriksinggalen.github.io/KodeIn-Legal/account-deletion.html) |
| 💬 Dukungan (Support) | [https://yeriksinggalen.github.io/KodeIn-Legal/support.html](https://yeriksinggalen.github.io/KodeIn-Legal/support.html) |
| 📦 Lisensi | [https://yeriksinggalen.github.io/KodeIn-Legal/licenses.html](https://yeriksinggalen.github.io/KodeIn-Legal/licenses.html) |
| 📦 Pemberitahuan Pihak Ketiga | [https://yeriksinggalen.github.io/KodeIn-Legal/third-party-notices.html](https://yeriksinggalen.github.io/KodeIn-Legal/third-party-notices.html) |
| 🏠 Beranda | [https://yeriksinggalen.github.io/KodeIn-Legal/](https://yeriksinggalen.github.io/KodeIn-Legal/) |

## 🧭 Cara Kerja

```mermaid
flowchart LR
    R["Repo ini<br/>(HTML/Markdown)"] -->|"push ke main"| GP["GitHub Pages"]
    GP --> W["Situs publik"]
    W --> PS["Google Play Console"]
    W --> APP["Menu Pengaturan di aplikasi"]
    W --> U["Pengguna"]
```

## 🛠️ Perawatan

- Ubah teks dokumen langsung di file halaman, lalu push ke branch `main`. GitHub Pages memperbarui situs otomatis.
- **Jangan** mengganti nama file atau nama repo: tautannya sudah dipakai di Play Console dan di dalam aplikasi.
- Perbarui tanggal berlaku setiap kali isi kebijakan berubah.

## 📝 Keterangan (English)

Public legal documents for the KodeIn Android application (`com.yerik.kodein`), developed by Yerik Afrianto Singgalen.

Contact: [singgalen.yerik@gmail.com](mailto:singgalen.yerik@gmail.com).

### Public links

| Document | URL |
| --- | --- |
| Privacy Policy | [Privacy Policy](https://yeriksinggalen.github.io/KodeIn-Legal/privacy-policy.html) |
| Terms of Service | [Terms of Service](https://yeriksinggalen.github.io/KodeIn-Legal/terms-of-service.html) |
| Account & Data Deletion | [Account & Data Deletion](https://yeriksinggalen.github.io/KodeIn-Legal/account-deletion.html) |
| Licenses | [Licenses](https://yeriksinggalen.github.io/KodeIn-Legal/licenses.html) |
| Support | [Contact & Support](https://yeriksinggalen.github.io/KodeIn-Legal/support.html) |

Use the Privacy Policy URL in Play Console's privacy policy field and the Account & Data Deletion URL in the account deletion field. No account or app installation is required to read these pages or initiate an email request.

### Android integration

`LegalLinks.kt` in the KodeIn application defines these URLs. Settings → Application links to all five pages. Registration provides clickable privacy and terms links in the required consent text. Login contains authentication controls; deletion and support remain available in Settings. Settings → Session contains the actual in-app deletion control in KodeIn 1.1.0.

### Maintenance

GitHub Pages publishes `docs/` from `main`. The site uses Jekyll, a custom accessible layout and local CSS, without analytics, cookies, external scripts or a public personal-data form.

Edit policy source in `scripts/write_documents.py`, then run it to regenerate bilingual pages and root Markdown. Edit `docs/licenses.md` for license presentation; use `scripts/generate_notices.py` with a current release runtime dependency report and a directory containing Maven POM files to regenerate dependency notices. Keep root Markdown links pointing to the public site and dates in the layout consistent.

Cloudinary image destruction requires administrative action; never put provider API secrets into the Android client. Monitor the published support mailbox and process verified account/data requests. See [Play Console guide](PLAY_CONSOLE_GUIDE.md).

---

<sub>© 2026 Yerik Afrianto Singgalen. Dokumen ini berlaku khusus untuk aplikasi KodeIn.</sub>
