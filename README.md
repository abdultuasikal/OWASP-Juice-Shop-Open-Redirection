# OWASP-Juice-Shop-Open-Redirection

Deskripsi: Open Redirection (Unvalidated Redirects and Forwards) adalah kerentanan keamanan web yang terjadi ketika aplikasi menerima masukan yang dikendalikan pengguna melalui parameter permintaan dan menggunakannya sebagai tujuan pengalihan URL tanpa validasi daftar izinkan (allowlist) atau verifikasi asal yang memadai. Pada OWASP Juice Shop, endpoint `/redirect?to=` mengalihkan permintaan ke URL eksternal yang ditentukan pada parameter kueri `to`, yang memungkinkan pengalihan ke domain luar apabila masukan tidak divalidasi secara ketat.

OWASP-Juice-Shop-Open-Redirect
Dokumentasi pengujian kerentanan Open Redirection pada endpoint `/redirect?to=` di OWASP Juice Shop (`http://172.17.0.1:3000`) di Kali Linux menggunakan peramban Firefox, Burp Suite Professional, dan `curl`.

Ringkasan Temuan

- Jenis Kerentanan: Open Redirection / Unvalidated Redirects and Forwards (CWE-601)
- Tingkat Keparahan Bug Ini: Medium
- Aplikasi Target: OWASP Juice Shop (`http://172.17.0.1:3000`)
- Endpoint dan Parameter Terdampak: `GET /redirect?to=` (parameter kueri `to`)
- Payload Bukti Konsep: `https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop`
- Perilaku yang Diamati: Pengiriman parameter `to` berisi URL eksternal pada `GET /redirect?to=` menghasilkan respons HTTP `302 Found` dengan header `Location` mengarah ke URL tujuan yang dikendalikan pengguna, dan saat dibuka di peramban Firefox mengarahkan ke halaman tujuan tersebut.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas.
- Medium: Kerentanan yang memberikan dampak moderat atau memerlukan interaksi maupun kondisi tertentu seperti mengarahkan korban membuka tautan pengalihan ke situs eksternal, paparan informasi terbatas, atau kelemahan yang dampaknya bergantung pada kontrol keamanan lain. Bug Open Redirection pada temuan ini berada pada tingkat Medium.
- Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug Open Redirection pada endpoint `/redirect?to=` diklasifikasikan sebagai Medium karena penyerang dapat memanfaatkan tautan pengalihan menuju tujuan eksternal dan memerlukan interaksi pengguna untuk membuka tautan tersebut, dengan dampak yang bergantung pada konteks penggunaan tautan serta rekayasa sosial.

## Catatan Teknis dan Rekognisi

- Perilaku Pengalihan HTTP 302: Permintaan `GET /redirect?to=https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop` pada Burp Suite Repeater maupun `curl -I` mengembalikan status `HTTP/1.1 302 Found` dengan header `Location` yang memuat nilai parameter `to` beserta header respons seperti `Access-Control-Allow-Origin: *` dan `X-Recruiting: /#/jobs`.
- Pengamatan Burp Suite Pro: Tab Proxy dan Repeater merekam lalu lintas HTTP terhadap `172.17.0.1:3000` dengan cookie preferensi seperti `language`, `welcomebanner_status`, dan `cookieconsent_status`.
- Verifikasi di Peramban Firefox: Membuka tautan pengalihan pada peramban Firefox menyelesaikan pengalihan menuju halaman tujuan di `github.com`.

## Dampak

- Risiko Phishing dan Rekayasa Sosial: Penyerang dapat menyamarkan tautan menuju situs eksternal atau halaman tiruan dengan memanfaatkan kepercayaan pengguna terhadap domain asal aplikasi.
- Pemanfaatan dalam Rantai Serangan: Tautan pengalihan terbuka dapat digabungkan dengan skema serangan berbasis tautan lainnya untuk meningkatkan tingkat keberhasilan mengarahkan korban ke lokasi yang dikendalikan penyerang.

## Log Bukti

- Screenshot_2026-12-01_05_52_25.png: Tampilan antarmuka OWASP Juice Shop pada `http://172.17.0.1:3000` di peramban Firefox.
- Screenshot_2026-12-01_05_52_30.png: Tab Proxy Intercept pada Burp Suite Professional yang menangkap permintaan `GET / HTTP/1.1` ke `172.17.0.1:3000`.
- Screenshot_202
