# Portal Tryout CAT CPNS — SKD & SKB Guru IPA (`cpns-coach`)

Portal latihan mandiri CPNS berbasis **GitHub Pages** (statis, gratis, ringan di HP & laptop). Setiap paket berisi:

- **SKD (110 soal / 100 menit):** 30 TWK + 35 TIU + 45 TKP (mengacu format KepmenPANRB 674/2026: PG TWK ≥ 65, TIU ≥ 80, TKP ≥ 166).
- **SKB Guru IPA (100 soal / 90 menit):** 40 Pedagogik + 60 Profesional IPA (Fisika, Kimia, Biologi, IPBA & Lab).
- **Pembahasan Mendetail:** Konsep inti, trik/rumus cepat, dan catatan jebakan di setiap soal.
- **Mode Baca & Pembahasan** langsung tanpa timer + **Kalkulator Nilai Akhir (SKD 40% + SKB 60%)**.

## Cara Deploy ke GitHub Pages

1. Buat repositori baru di GitHub (contoh: `tryout-cpns`), atur visibilitas **Public**.
2. Upload seluruh isi folder ini (`index.html`, `ujian.html`, `style.css`, `README.md`, dan folder `data/`).
3. Buka **Settings → Pages**.
4. Di bagian **Build and deployment**, pilih **Source: Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`, klik **Save**.
5. Tunggu 1–2 menit, portal langsung aktif di `https://<username>.github.io/tryout-cpns/`.

## Cara Menambah Paket Baru

1. Upload file JSON baru ke folder `data/` (misalnya `paket-02-skd.json` dan `paket-02-skb.json`).
2. Tambahkan entri baru ke array `packages` di `data/manifest.json`. Tidak perlu mengubah `index.html` atau `ujian.html`.
