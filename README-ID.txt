# GOLD SNIPER AI V4

Dashboard Android-friendly untuk sinyal XAUUSD M5 berbasis data historis/candle Dukascopy. Mode signal-only; eksekusi tetap manual di MT5.

## Isi paket
- `index.html`: dashboard.
- `scripts/build-signal.mjs`: unduh candle M5 Dukascopy dan hitung EMA20, EMA50, RSI14, ATR14.
- `.github/workflows/update-and-deploy.yml`: workflow terjadwal dan deploy GitHub Pages.
- `data/signal.json`: data awal WAIT.

## Pasang dari HP Android
1. Buka repository GitHub `anwarjatmiko17/Gold-sniper-ai`.
2. Tekan **Add file** > **Upload files**.
3. Ekstrak ZIP ini terlebih dahulu di HP. Upload seluruh isi folder, termasuk folder tersembunyi `.github` (jika file manager menyembunyikannya, aktifkan tampilkan file tersembunyi).
4. Commit perubahan ke branch `main`.
5. Buka tab **Settings** > **Pages**. Pada **Build and deployment**, pilih **Deploy from a branch** tidak diperlukan; workflow ini memakai GitHub Actions. Pastikan Pages dapat dideploy melalui Actions.
6. Buka tab **Actions**, pilih workflow **GOLD SNIPER AI V4 - update and deploy**, lalu tekan **Run workflow**.
7. Setelah workflow sukses, alamat dashboard biasanya `https://anwarjatmiko17.github.io/Gold-sniper-ai/`.

## Penting
- Jadwal cron 5 menit adalah permintaan minimum GitHub Actions, bukan jaminan pembaruan tepat setiap 5 menit.
- GitHub Actions/Pages memiliki batas dan kebijakan penggunaan gratis yang dapat berubah.
- Data Dukascopy bukan harga broker FINEX; spread, markup, dan slippage dapat berbeda.
- Aturan sinyal saat ini adalah filter awal teknis, belum terbukti mencapai win rate 60–70%. Uji backtest dan forward-test sebelum dipakai untuk keputusan uang riil.
- Risk 1% harus dihitung dari jarak entry–SL dan nilai kontrak/lot broker. Dashboard belum menghitung lot otomatis dan tidak mengirim order.
