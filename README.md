# OWASP-Juice-Shop-Open-Redirection

Deskripsi: Open Redirection (Unvalidated Redirects and Forwards) adalah kerentanan keamanan web yang terjadi ketika aplikasi menerima masukan yang dikendalikan pengguna melalui parameter permintaan dan menggunakannya sebagai tujuan pengalihan URL tanpa validasi daftar izinkan (allowlist) atau verifikasi asal yang memadai. Pada OWASP Juice Shop, endpoint `/redirect?to=` mengalihkan permintaan ke URL eksternal yang ditentukan pada parameter kueri `to`, yang memungkinkan pengalihan ke domain luar apabila masukan tidak divalidasi secara ketat.

OWASP-Juice-Shop-Open-Redirect
Dokumentasi pengujian kerentanan Open Redirection pada endpoint `/redirect?to=` di OWASP Juice Shop (`http://172.17.0.1:3000`) di Kali Linux menggunakan peramban Firefox, Burp Suite Professional, dan `curl`.

Ringkasan Temuan

- Jenis Kerentanan: Open Redirection / Unvalidated Redirects and Forwards (CWE-601)
- Tingkat Keparahan Bug Ini: Low
- Aplikasi Target: OWASP Juice Shop (`http://172.17.0.1:3000`)
- Endpoint dan Parameter Terdampak: `GET /redirect?to=` (parameter kueri `to`)
- Payload Bukti Konsep: `https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop`
- Perilaku yang Diamati: Pengiriman parameter `to` berisi URL eksternal pada `GET /redirect?to=` menghasilkan respons HTTP `302 Found` dengan header `Location` mengarah ke URL tujuan yang dikendalikan pengguna, dan saat dibuka di peramban Firefox mengarahkan ke halaman tujuan tersebut.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas.
- Medium: Kerentanan yang memberikan dampak moderat atau memerlukan interaksi maupun kondisi tertentu seperti XSS atau akses objek tidak sah terbatas yang dampaknya bergantung pada kontrol keamanan lain.
- Low: Kerentanan dengan dampak kecil atau kelemahan seperti pengalihan URL terbuka mandiri (standalone open redirect) yang membutuhkan interaksi korban membuka tautan tanpa kebocoran token atau data sensitif secara langsung. Bug Open Redirection pada temuan ini berada pada tingkat Low.

Kesimpulan Tingkat Keparahan Temuan: Bug Open Redirection pada endpoint `/redirect?to=` diklasifikasikan sebagai Low karena bersifat pengalihan URL eksternal mandiri yang membutuhkan interaksi pengguna untuk membuka tautan dan tidak secara langsung mengekspos token sesi maupun data sensitif pengguna.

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
- Screenshot_2026-12-01_05_52_30(1).png: Tampilan lanjutan tab Proxy Intercept pada Burp Suite Professional untuk permintaan `GET / HTTP/1.1` ke `172.17.0.1:3000`.
- Screenshot_2026-12-01_05_53_03.png: Tab Repeater pada Burp Suite Professional yang menampilkan permintaan dasar `GET / HTTP/1.1` dan respons `HTTP/1.1 200 OK`.
- Screenshot_2026-12-01_05_53_36.png: Tab Repeater pada Burp Suite Professional untuk `GET /redirect?to=https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop` yang mengembalikan `HTTP/1.1 302 Found` beserta header `Location`.
- Screenshot_2026-12-01_05_53_50.png: Output terminal Kali Linux menggunakan `curl -I` terhadap `http://172.17.0.1:3000/redirect?to=https://github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop` yang menampilkan status `302 Found` dan header `Location`.
- Screenshot_2026-12-01_05_54_02.png: Tampilan peramban Firefox setelah pengalihan terbuka mengarah ke halaman `github.com/tuasikal?pwned=https://github.com/juice-shop/juice-shop`.

## Referensi

- Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
- CWE-601: URL Redirection to Untrusted Site ('Open Redirect') (https://cwe.mitre.org/data/definitions/601.html)
- OWASP Unvalidated Redirects and Forwards Cheat Sheet (https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- OWASP Testing Guide: Testing for Client-side URL Redirect (https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-side_Testing/04-Testing_for_Client-side_URL_Redirect)
- Dokumentasi OWASP Juice Shop (https://pwning.owasp-juice.shop/)
