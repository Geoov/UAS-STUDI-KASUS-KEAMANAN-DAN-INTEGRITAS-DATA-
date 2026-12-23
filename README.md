# Log-Audit Koperasi Mahasiswa

Proyek UAS Keamanan dan Integritas Data, Semester Gasal 2026/2027, S1 Sains Data UNESA.
Dosen pengampu: Hasanuddin Al-Habib, M.Si.

Sistem log transaksi simpan-pinjam yang dapat mendeteksi baris yang diubah, dihapus, disisipkan,
ditukar, atau dipotong, serta membuktikan bahwa checkpoint diterbitkan bendahara.

## Anggota Kelompok 5

| Nama | NIM |
|---|---|
| Fathma Arziqa Putri Siswoyo | 25031554086 |
| Syabina Suwardhana Poetri | 25031554150 |
| Ignatius Geovand Taolin | 25031554151 |
| Lutfi Muhammad Irfansyach | 25031554200 |

## Primitif Kriptografi

| Primitif | Peran |
|---|---|
| Hash chain SHA-256 | Mengikat isi dan urutan entri |
| Merkle tree SHA-256 | Merangkum tiap 1.000 entri, bukti per entri |
| HMAC-SHA256 | Tag setiap entri (kunci simetris) |
| RSA-PSS 2048-bit | Tanda tangan bendahara pada tiap checkpoint |

## Struktur Repositori

```
kripto.py          fungsi hash, HMAC, Merkle
pencatat.py        pencatat log dan checkpoint bertanda tangan
verifikasi.py      verifikator auditor (hanya public key)
demo.py            simulasi serangan A1-A7
notebook/          eksperimen lengkap, tabel, dan grafik
data/              log sintetis, checkpoint, public key
laporan/           laporan evaluasi keamanan (PDF)
```

## Cara Menjalankan

Butuh Python 3.10 atau lebih baru.

```bash
pip install -r requirements.txt
python pencatat.py      # membuat data/
python verifikasi.py    # hasil: VALID
python demo.py          # menjalankan serangan A1-A7
python verifikasi.py --log data/serangan/A1.jsonl    # hasil: TIDAK VALID, baris 5000
```

Jalankan `demo.py` sebelum perintah terakhir. Setiap menjalankan `pencatat.py` atau `demo.py`,
pasangan kunci RSA baru dibuat dan isi `data/` diperbarui.

Eksperimen notebook: `jupyter notebook notebook/Audit_Log_KID_Kelompok5.ipynb`, lalu Run All.

## Konfigurasi

Seed 5678, 10.000 entri, batch 1.000, RSA-PSS. ID konfigurasi: `6b3d81af`.

## Hasil Deteksi (notebook)

| Serangan | V-hash | V-hmac | V-ttd |
|---|---|---|---|
| A1 ubah nilai | terdeteksi | terdeteksi | terdeteksi |
| A2 hapus | terdeteksi | terdeteksi | terdeteksi |
| A3 sisip | terdeteksi | terdeteksi | terdeteksi |
| A4 tukar | terdeteksi | terdeteksi | terdeteksi |
| A5 hitung ulang tanpa kunci | LOLOS | terdeteksi | terdeteksi |
| A6 hitung ulang dengan kunci HMAC | LOLOS | LOLOS | terdeteksi |
| A7 truncation | LOLOS | LOLOS | terdeteksi |

## Keterbatasan

- A5 dan A6 hanya dapat dilokalisasi sampai tingkat batch, bukan nomor baris persis.
- Jika entri terakhir **dan** checkpoint-nya dihapus bersamaan, verifikator tidak tahu kecuali auditor
  punya catatan jumlah entri dari sumber terpisah (`--min-entri`).
- Perubahan yang hanya mengenai field `hmac` tidak terlihat oleh verifikator public key.
- Kunci HMAC diturunkan dari seed agar eksperimen dapat diulang. Ini tidak aman untuk pemakaian nyata.
- Private key dibuat di memori dan tidak disimpan.

Referensi : Panduan Project Keamanan dan Integritas Data Semester Gasal 2026/2027
