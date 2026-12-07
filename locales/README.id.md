<!--START_SECTION:navbar-->
<div align="center">
  <a href="../README.md">🇺🇸 English</a> | <a href="README.de.md">🇩🇪 Deutsch</a> | <a href="README.es.md">🇪🇸 Español</a> | <a href="README.fr.md">🇫🇷 Français</a> | <a href="README.hi.md">🇮🇳 हिंदी</a> | <a href="README.id.md">🇮🇩 Bahasa Indonesia</a> | <a href="README.ja.md">🇯🇵 日本語</a> | <a href="README.ko.md">🇰🇷 한국어</a> | <a href="README.pt.md">🇵🇹 Português</a> | <a href="README.ru.md">🇷🇺 Русский</a> | <a href="README.zh.md">🇨🇳 中文</a>
</div>
<!--END_SECTION:navbar-->

---
> [!IMPORTANT]
> Kami sedang mencari penerjemah untuk proyek ini. \
> Bantuan dalam bentuk apa pun akan sangat kami hargai. \
> Silakan lihat issue <https://github.com/anmol098/waka-readme-stats/issues/23> jika Anda ingin membantu!

# Metrik Developer di README dengan Tambahan Feature Flag 🎌

![Pratinjau Proyek](https://user-images.githubusercontent.com/25841814/79395484-5081ae80-7fac-11ea-9e27-ac91472e31dd.png)

<p align="center">

  ![Pratinjau Proyek](https://user-images.githubusercontent.com/15426564/88030180-8e1c4780-cb58-11ea-8a8b-b3576dd73652.png)

  <h3 align="center">📌✨Awesome README Stats</h3>
</p>

---

<p align="center">
   <img src="https://img.shields.io/badge/language-python-blue?style"/>
   <img src="https://img.shields.io/github/license/anmol098/waka-readme-stats"/>
   <img src="https://img.shields.io/github/stars/anmol098/waka-readme-stats"/>
   <img src="https://img.shields.io/github/forks/anmol098/waka-readme-stats"/>
   <img src="https://img.shields.io/static/v1?label=%F0%9F%8C%9F&message=If%20Useful&style=style=flat&color=BC4E99" alt="Star Badge"/>
</p>

<p align="center">
   Apakah Anda tipe 🐤 pagi atau 🦉 malam?
   <br/>
   Kapan Anda paling produktif dalam sehari?
   <br/>
   Bahasa pemrograman apa saja yang Anda gunakan?
   <br/>
   Yuk, lihat semuanya di README profil Anda!
</p>

<p align="center">
    <a href="https://github.com/anmol098/waka-readme-stats/issues">Laporkan Bug</a>
    ·
    <a href="https://github.com/anmol098/waka-readme-stats/issues">Ajukan Fitur</a>
  </p>

## Persiapan

> [!IMPORTANT]
> **Pembaruan Autentikasi WakaTime API (Berlaku mulai 1 November 2026)**
>
> Mulai 1 November 2026, API key WakaTime hanya dapat digunakan oleh plugin yang didukung. Integrasi lain, termasuk GitHub Action ini, harus menggunakan **personal OAuth token** untuk mengakses statistik coding.
>
> Dapatkan token Anda dari [WakaTime OAuth](https://wakatime.com/oauth) lalu ganti nilai repository secret `WAKATIME_API_KEY` yang sudah ada. Nama secret dan konfigurasi workflow tidak perlu diubah.

1. Anda perlu memperbarui file markdown (`.md`) dengan 2 komentar. Lihat [di sini](#perbarui-readme-anda) untuk cara memperbaruinya.
2. Anda memerlukan **WakaTime OAuth Access Token** untuk mengambil statistik coding Anda. Lihat [Baru Mengenal WakaTime](#baru-mengenal-wakatime) untuk petunjuk penyiapan dan pembuatan token.
3. Anda memerlukan GitHub API Token dengan scope `repo` dan `user` dari [sini](https://github.com/settings/tokens) jika Anda menjalankan action ini untuk mendapatkan metrik commit.
   - Anda dapat menggunakan contoh [ini](#repositori-profil) sebagai panduan.

> [!NOTE]
> Mengaktifkan scope `repo` memang terlihat **BERBAHAYA**,\
> tetapi GitHub Action ini hanya mengakses timestamp commit Anda serta jumlah baris kode yang ditambahkan atau dihapus di repositori tempat Anda berkontribusi.

4. Anda perlu menyimpan WakaTime OAuth Access Token dan GitHub API Token di repository secrets Anda. Buka **Settings → Secrets and variables → Actions** lalu simpan sebagai berikut:
   - WakaTime OAuth Access Token sebagai `WAKATIME_API_KEY=<your WakaTime OAuth Access Token>`
   - GitHub Personal Access Token (PAT) sebagai `GH_TOKEN=<your GitHub Access Token>`

5. Anda dapat mengaktifkan dan menonaktifkan feature flag sesuai kebutuhan.

GitHub Action ini dapat diatur untuk berjalan kapan pun Anda mau menggunakan `cron`. Lihat [Crontab.guru](https://crontab.guru/) dan situs [ini](https://crontab.cronhub.io/) untuk membuat ekspresi `cron`.

## Perbarui README Anda

Tambahkan komentar ke `README.md` Anda seperti ini:

```md
<!--START_SECTION:waka-->
<!--END_SECTION:waka-->
```

`waka` dapat diganti dengan string apa pun yang ditentukan pada flag `SECTION_NAME`, sesuai [bagian flag yang tersedia](#flag-yang-tersedia).

Baris-baris ini akan menjadi titik masuk untuk metrik developer.

## Baru Mengenal WakaTime

WakaTime memberi Anda gambaran tentang waktu yang benar-benar Anda habiskan untuk coding. Ini membantu Anda meningkatkan produktivitas dan daya saing.

- Kunjungi <https://wakatime.com> dan buat akun.
- Dapatkan API Key WakaTime Anda dari [Account Settings di WakaTime](https://wakatime.com/settings/account).
- Pasang [plugin WakaTime](https://wakatime.com/plugins) di editor / IDE favorit Anda.
- Tempelkan API key Anda ke plugin WakaTime di editor / IDE untuk mulai melacak aktivitas coding.

Untuk mengambil statistik coding Anda dengan Action ini, dapatkan **WakaTime OAuth Access Token**:

- Masuk ke [akun WakaTime](https://wakatime.com) Anda.
- Buka [halaman WakaTime OAuth Token](https://wakatime.com/oauth).
- Buat dan salin personal OAuth Access Token Anda.
- **Penting:** Jangan gunakan API Key dari Account Settings WakaTime. API Key ditujukan untuk plugin editor dan tidak dapat digunakan untuk mengambil statistik coding. Lihat [dokumentasi WakaTime API](https://wakatime.com/developers#authentication) untuk detailnya.

### Repositori Profil

Anda perlu mendapatkan [GitHub Access Token](https://docs.github.com/en/actions/configuring-and-managing-workflows/authenticating-with-the-github_token) dengan scope `repo` dan `user`, lalu menyimpannya di Repo Secrets `GH_TOKEN = <Your GitHub Access Token>`

Berikut contoh file workflow untuk menjalankannya:

```yml
name: Waka Readme

on:
  schedule:
    # Berjalan pukul 00.00 IST
    - cron: '30 18 * * *'
  workflow_dispatch:
jobs:
  update-readme:
    name: Update Readme with Metrics
    runs-on: ubuntu-latest
    steps:
      - uses: anmol098/waka-readme-stats@master
        with:
          WAKATIME_API_KEY: ${{ secrets.WAKATIME_API_KEY }}
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
```

- Sekarang Anda dapat melakukan commit dan menunggu workflow berjalan otomatis, atau menjalankannya secara manual untuk langsung melihat hasilnya. Buka tab `Actions` di repo Anda, pilih workflow `Profile Readme Development Stats`, lalu klik `Run workflow`. Tunggu satu atau dua menit, dan perubahan Anda akan terlihat.

## Tambahan

Jika ingin menambahkan info lain ke statistik Anda, Anda dapat menambahkan beberapa `FLAGS` di file workflow. Secara default, semua flag aktif (kecuali flag lines of code karena prosesnya berat).

```yml
- uses: anmol098/waka-readme-stats@master
  with:
      WAKATIME_API_KEY: ${{ secrets.WAKATIME_API_KEY }}
      GH_TOKEN: ${{ secrets.GH_TOKEN }}
      SHOW_OS: "False"
      SHOW_PROJECTS: "False"
```

### Flag yang Tersedia

---

`LOCALE`  Flag ini dapat digunakan untuk menampilkan statistik dalam bahasa Anda. Default-nya adalah bahasa Inggris. Masukkan [kode singkat](https://saimana.com/list-of-country-locale-code/) locale ke variabel flag ini. Contoh hasil akhirnya dapat dilihat [di sini](https://github.com/anmol098/anmol098/blob/master/Readme-fr.md)

Flag `SECTION_NAME` dapat diisi dengan string apa pun, dan akan menjadi nama bagian yang diganti di README.

Flag `COMMIT_BY_ME` dapat diatur ke `True` untuk melakukan commit kode menggunakan nama dan email Anda.

Flag `COMMIT_MESSAGE` dapat diatur untuk pesan commit. Default-nya adalah "Updated with Dev Metrics"

Flag `COMMIT_USERNAME` dapat diatur sebagai username untuk melakukan commit kode. Default-nya adalah "readme-bot".

Flag `COMMIT_EMAIL` dapat diatur ke sebuah email untuk melakukan commit kode. Default-nya adalah "41898282+github-actions[bot]@users.noreply.github.com".

Flag `SHOW_UPDATED_DATE` dapat diatur ke `True` untuk menampilkan tanggal pembaruan di akhir paragraf.

Flag `UPDATED_DATE_FORMAT` dapat diatur untuk menentukan format tanggal pembaruan. Default-nya adalah `"%d/%m/%Y %H:%M:%S"`.

Flag `SHOW_LINES_OF_CODE` dapat diatur ke `True` untuk menampilkan jumlah baris kode yang telah ditulis hingga saat ini.

![Lines of Code](https://img.shields.io/badge/From%20Hello%20World%20I've%20written-1.3%20million%20Lines%20of%20code-blue)

Flag `SHOW_TOTAL_CODE_TIME` dapat diatur ke `False` untuk menyembunyikan *Code Time*.

![Code Time](http://img.shields.io/badge/Code%20Time-1%2C438%20hrs%2054%20mins-blue)

> [!NOTE]
> Flag `SHOW_AI_CODE_TIME` dan `SHOW_AI_CODING` di bawah ini mengharuskan fitur pelacakan AI coding WakaTime merekam aktivitas di akun Anda. Jika akun Anda tidak memiliki data AI sepanjang waktu, badge **AI Code Time** akan disembunyikan sepenuhnya; jika tidak ada data AI untuk minggu ini, blok mingguan tetap ditampilkan dengan pesan "No AI Coding Activity Tracked This Week" sebagai pengganti angka.

Flag `SHOW_AI_CODE_TIME` dapat diatur ke `False` untuk menyembunyikan badge **AI Code Time** sepanjang waktu.

![AI Code Time](http://img.shields.io/badge/AI%20Code%20Time-77%20hrs%2022%20mins-blue)

Flag `SHOW_AI_CODING` dapat diatur ke `False` untuk menyembunyikan rincian AI coding mingguan: waktu AI coding, perbandingan baris yang ditulis AI dan manusia, penggunaan token, estimasi biaya AI, sesi/prompt, rincian per model, dan beberapa insight yang disimpulkan.

**🤖 AI Coding This Week**

```text
⏱ AI Coding Time: 1 hr 53 mins (3.59%)

✍️ 1,245 lines written by AI, 3,120 lines written by hand (28.52% AI-written)

🔤 845,000 Input Tokens, 21,000 Output Tokens

💵 $12.48 Estimated AI Cost This Week

🧠 5 AI Sessions, 20 AI Prompts

Sonnet                   1,200 lines         ██████████████████████░░░   89.96 %
GPT-4                    134 lines           ███░░░░░░░░░░░░░░░░░░░░░░   10.04 %

🔎 AI Coding Insights:
🧑‍💻 Mostly Hands-On — 28.52% of written lines came from AI
📄 Detailed Prompter — average 925 characters per prompt
🔁 Iterative Prompter — average 4 prompts per session
🔍 Hands-On Reviewer — 73.29% of changed lines were hand-edited
```

Semua baris insight disimpulkan dari angka mentah di atas, bukan dari data API tambahan:
- **AI Reliance** (`🤖 AI-Driven` / `⚖️ Balanced with AI` / `🧑‍💻 Mostly Hands-On`) — dari persentase baris tambahan yang ditulis oleh AI.
- **Prompt Style** (`📝 Concise` / `📄 Detailed` / `📚 Verbose`) — dari rata-rata panjang prompt.
- **Session Style** (`🎯 One-Shot` / `🔁 Iterative`) — dari rata-rata jumlah prompt per sesi AI, yaitu apakah Anda cenderung mendapatkan hasil yang tepat dalam satu prompt atau mengandalkan prompt lanjutan.
- **Review Style** (`🔍 Hands-On Reviewer` / `🚀 High AI Trust`) — dari persentase seluruh baris yang diubah yang masih diedit secara manual, sebagai indikator seberapa banyak output AI yang ditinjau/dikerjakan ulang secara manual.

Jika tidak ada aktivitas AI coding pada minggu tersebut, blok ini tetap ditampilkan dengan pesan pengganti alih-alih menghilang:

```text
No AI Coding Activity Tracked This Week
```

Flag `SHOW_PROFILE_VIEWS` dapat diatur ke `False` untuk menyembunyikan **Profile Views**

![Profile Views](http://img.shields.io/badge/Profile%20Views-2189-blue)

Flag `SHOW_COMMIT` dapat diatur ke `False` untuk menyembunyikan statistik commit.

**I'm an early 🐤**

```text
🌞 Morning    95 commits     ███████░░░░░░░░░░░░░░░░░░   30.55% 
🌆 Daytime    78 commits     ██████░░░░░░░░░░░░░░░░░░░   25.08% 
🌃 Evening    112 commits    █████████░░░░░░░░░░░░░░░░   36.01% 
🌙 Night      26 commits     ██░░░░░░░░░░░░░░░░░░░░░░░   8.36%

```

Flag `SHOW_DAYS_OF_WEEK` dapat diatur ke `False` untuk menyembunyikan commit yang dibuat pada setiap hari dalam seminggu.

📅 **I'm Most Productive on Sundays**

```text
Monday       50 commits     ███░░░░░░░░░░░░░░░░░░░░░░   13.19% 
Tuesday      85 commits     █████░░░░░░░░░░░░░░░░░░░░   22.43% 
Wednesday    56 commits     ███░░░░░░░░░░░░░░░░░░░░░░   14.78% 
Thursday     44 commits     ███░░░░░░░░░░░░░░░░░░░░░░   11.61% 
Friday       28 commits     █░░░░░░░░░░░░░░░░░░░░░░░░   7.39% 
Saturday     30 commits     ██░░░░░░░░░░░░░░░░░░░░░░░   7.92% 
Sunday       86 commits     █████░░░░░░░░░░░░░░░░░░░░   22.69%

```

Flag `SHOW_LANGUAGE` dapat diatur ke `False` untuk menyembunyikan bahasa pemrograman yang Anda gunakan.

```text
💬 Languages:
JavaScript               5 hrs 26 mins       ███████████████░░░░░░░░░░   61.97%
PHP                      1 hr 35 mins        ████░░░░░░░░░░░░░░░░░░░░░   18.07%
Markdown                 1 hr 9 mins         ███░░░░░░░░░░░░░░░░░░░░░░   13.3%
Python                   22 mins             █░░░░░░░░░░░░░░░░░░░░░░░░   4.32%
XML                      8 mins              ░░░░░░░░░░░░░░░░░░░░░░░░░   1.62%
```

Flag `SHOW_OS` dapat diatur ke `False` untuk menyembunyikan detail OS Anda.

```text
💻 Operating Systems:
Windows                  8 hrs 46 mins       █████████████████████████   100.0%
```

Flag `SHOW_PROJECTS` dapat diatur ke `False` untuk menyembunyikan proyek yang Anda kerjakan.

```text
🐱‍💻 Projects:
ctx_connector            4 hrs 3 mins        ███████████░░░░░░░░░░░░░░   46.33%
NetSuite-Connector       1 hr 31 mins        ████░░░░░░░░░░░░░░░░░░░░░   17.29%
mango-web-master         1 hr 12 mins        ███░░░░░░░░░░░░░░░░░░░░░░   13.77%
cable                    54 mins             ██░░░░░░░░░░░░░░░░░░░░░░░   10.41%
denAPI                   40 mins             ██░░░░░░░░░░░░░░░░░░░░░░░   7.66%
```

Flag `SHOW_TIMEZONE` dapat diatur ke `False` untuk menyembunyikan zona waktu Anda.

```text
⌚︎ Timezone: Asia/Calcutta
```

Flag `SHOW_EDITORS` dapat diatur ke `False` untuk menyembunyikan daftar code editor/IDE yang digunakan.

```text
🔥 Editors:
WebStorm                 6 hrs 47 mins       ███████████████████░░░░░░   77.43%
PhpStorm                 1 hr 35 mins        ████░░░░░░░░░░░░░░░░░░░░░   18.07%
PyCharm                  23 mins             █░░░░░░░░░░░░░░░░░░░░░░░░   4.49%
```

Flag `SHOW_LANGUAGE_PER_REPO` dapat diatur ke `False` untuk menyembunyikan jumlah repositori dalam berbagai bahasa pemrograman dan framework.

**I mostly code in Vue**

```text
Vue          8 repos        ██████░░░░░░░░░░░░░░░░░░░   25.0% 
Java         6 repos        ████░░░░░░░░░░░░░░░░░░░░░   18.75% 
JavaScript   6 repos        ████░░░░░░░░░░░░░░░░░░░░░   18.75% 
PHP          3 repos        ██░░░░░░░░░░░░░░░░░░░░░░░   9.38% 
Python       2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25% 
Dart         2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25% 
CSS          2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25%

```

Flag `SHOW_SHORT_INFO` dapat diatur ke `False` untuk menyembunyikan info singkat berupa fakta menarik tentang pengguna.

> [!NOTE]
> Bagian ini memerlukan Personal Access Token (PAT) dengan scope `user`; jika tidak, data yang ditampilkan di sini tidak akan akurat.

**🐱 My GitHub Data**

> 🏆 433 Contributions in year 2020
 >
> 📦 Used 292.3 kB in GitHub's Storage
 >
> 💼 Opted to Hire
 >
> 📜 25 Public Repository
 >
> 🔑 15 Owned Private Repository

Flag `SHOW_LOC_CHART` dapat diatur ke `False` untuk menyembunyikan jumlah baris kode yang ditulis pada setiap kuartal di tahun-tahun yang berbeda.

Flag `IGNORED_REPOS` dapat diatur ke `"waka-readme-stats, my-first-repo"` (hanya contoh) untuk mengabaikan repo yang tidak ingin Anda hitung.

Flag `MAX_REPOS` dapat diatur untuk membatasi jumlah repositori GitHub yang diambil untuk dianalisis (default: `0` = tidak terbatas). Ini berguna untuk mempercepat proses pada akun yang memiliki banyak repo.

Jika Anda melihat contoh yang menggunakan `MAX_CAP`, itu adalah alias usang (deprecated) dari `MAX_REPOS`.

Flag `WAKATIME_API_URL` dapat diatur jika Anda meng-host backend sendiri yang kompatibel dengan wakatime, seperti [wakapi](https://github.com/muety/wakapi). Anda cukup memberikan base URL Anda seperti ini: `https://your-own-wakapi.dev/api/`

Flag `SYMBOL_VERSION` dapat diatur untuk memilih simbol progress bar (default: `1`).

| Versi | Blok terisi | Blok kosong |
| ------- | ---------- | ----------- |
|    1    |      █     |       ░     |
|    2    |      ⣿     |       ⣀     |
|    3    |      ⬛    |       ⬜    |

**Progress Bar SVG**

Anda dapat beralih dari bar teks Unicode ke bar SVG berwarna dengan flag berikut:

- `BAR_STYLE` — Atur ke `"svg"` untuk mengaktifkan bar SVG, atau `"text"` (default) untuk bar Unicode
- `BAR_COLOR` — Warna hex untuk bagian yang terisi (default: `"#90CAF9"` biru muda)
- `BAR_TRACK_COLOR` — Warna hex untuk track latar belakang (default: `"#172f45"` biru tua)
- `BAR_RADIUS` — Border radius untuk sudut membulat (default: `"0"` untuk kotak)
  - `"0"` = Tepi kotak yang tajam
  - `"4"` = Sudut yang sedikit membulat
  - Bilangan bulat positif apa pun dapat digunakan
- `TEXT_PRIMARY_COLOR` — Warna hex untuk teks utama daftar SVG, seperti nama bahasa/proyek (default: `"#c9d1d9"`)
- `TEXT_SECONDARY_COLOR` — Warna hex untuk teks sekunder daftar SVG, seperti waktu dan persentase (default: `"#8b949e"`)

Contoh workflow dengan bar SVG diaktifkan:

```yaml
- uses: anmol098/waka-readme-stats@master
  with:
    WAKATIME_API_KEY: ${{ secrets.WAKATIME_API_KEY }}
    GH_TOKEN: ${{ secrets.GH_TOKEN }}
    BAR_STYLE: "svg"
    BAR_COLOR: "#90CAF9"
    BAR_TRACK_COLOR: "#172f45"
    BAR_RADIUS: "4"
    TEXT_PRIMARY_COLOR: "#c9d1d9"
    TEXT_SECONDARY_COLOR: "#8b949e"
```

**Sebelum / sesudah**

Bar Unicode default (`BAR_STYLE: "text"`, atau tanpa `BAR_STYLE`):

```text
Vue          8 repos        ██████░░░░░░░░░░░░░░░░░░░   25.0%
Java         6 repos        ████░░░░░░░░░░░░░░░░░░░░░   18.75%
JavaScript   6 repos        ████░░░░░░░░░░░░░░░░░░░░░   18.75%
PHP          3 repos        ██░░░░░░░░░░░░░░░░░░░░░░░   9.38%
Python       2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25%
Dart         2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25%
CSS          2 repos        █░░░░░░░░░░░░░░░░░░░░░░░░   6.25%
```

Bar SVG, sudut kotak (`BAR_STYLE: "svg"`, `BAR_RADIUS: "0"`, `BAR_COLOR` / `BAR_TRACK_COLOR` default):

![Progress bar SVG (kotak)](https://i.imgur.com/eShKuJH.png)

Bar SVG, sudut membulat (`BAR_STYLE: "svg"`, `BAR_RADIUS: "4"`):

![Progress bar SVG (membulat)](https://i.imgur.com/dYOgG6I.png)

Flag `DEBUG_LOGGING` dapat diatur untuk meningkatkan detail output GitHub Action. Default-nya mengikuti properti debug internal runner.
Flag `BADGE_STYLE` menentukan gaya badge yang dihasilkan dan dapat diatur ke `flat`, `flat-square`, `plastic`, `for-the-badge`, atau `social`.
|    Gaya Badge    |                                             Pratinjau                                               |
| ----------------- | ------------------------------------------------------------------------------------------------- |
|       `flat`      | ![Badge Style `flat`](https://img.shields.io/badge/Badge-Style-blue?style=flat)                   |
|   `flat-square`   | ![Badge Style `flat-square`](https://img.shields.io/badge/Badge-Style-blue?style=flat-square)     |
|     `plastic`     | ![Badge Style `plastic`](https://img.shields.io/badge/Badge-Style-blue?style=plastic)             |
|  `for-the-badge`  | ![Badge Style `for-the-badge`](https://img.shields.io/badge/Badge-Style-blue?style=for-the-badge) |
|      `social`     | ![Badge Style `social`](https://img.shields.io/badge/Badge-Style-blue?style=social)               |

**Linimasa**

![Grafik Linimasa](https://raw.githubusercontent.com/anmol098/anmol098/master/charts/bar_graph.png)

## :sparkling_heart: Dukung Proyek Ini

Saya membuka kode sumber hampir semua hal yang saya bisa, dan saya berusaha membalas semua orang yang membutuhkan bantuan dalam menggunakan proyek-proyek ini. Tentu saja,
hal ini membutuhkan waktu. Anda dapat menggunakan layanan ini secara gratis.

Namun, jika Anda menggunakan proyek ini dan puas dengannya, atau sekadar ingin menyemangati saya untuk terus berkarya, ada beberapa cara yang bisa Anda lakukan :-

- Memberikan kredit yang layak saat Anda menggunakan action ini di readme Anda, dengan menautkan kembali ke proyek ini :D
- Memberi bintang dan membagikan proyek ini :rocket:
- [![paypal.me/aapreneur](https://ionicabizau.github.io/badges/paypal.svg)](https://www.paypal.me/aapreneur) - Anda dapat memberikan donasi satu kali melalui PayPal. Mungkin saya akan membeli ~~bir~~ wine 🍷.

Terima kasih! :heart:

---

# Berkontribusi

Kontribusi sangat diterima ♥!

Silakan bagikan fitur apa pun, dan tambahkan unit test! Gunakan sistem pull request dan issue untuk berkontribusi.

# Kontributor Pilihan

1. [Anmol Pratap Singh](https://github.com/anmol098): Maintainer
2. [Alexander Sergeev](https://github.com/pseusys): Maintainer
3. [DataBoySu](https://github.com/DataBoySu): Maintainer
4. [okcoder1](https://github.com/ok-coder1): Maintainer
5. [Aravind V. Nair](https://github.com/aravindvnair99): Maintainer
6. [Prabhat Singh](https://github.com/prabhatdev): Untuk grafik linimasa kode [#18](https://github.com/anmol098/waka-readme-stats/pull/18)
7. [Hedy Li](https://github.com/hedyhli): Untuk Pull Request [#34](https://github.com/anmol098/waka-readme-stats/pull/34) dan [#23](https://github.com/anmol098/waka-readme-stats/pull/23)
8. [Pedro Torres](https://github.com/Corfucinas): Untuk Pull Request [#29](https://github.com/anmol098/waka-readme-stats/pull/29)
9. [Aaron Meese](https://github.com/ajmeese7): Untuk Pull Request [#45](https://github.com/anmol098/waka-readme-stats/pull/45)
10. [Arnav Jindal](https://github.com/Daggy1234): Untuk Pull Request [#48](https://github.com/anmol098/waka-readme-stats/pull/48)
11. [Daniel Rowe](https://github.com/DanRowe): Untuk Pull Request [#57](https://github.com/anmol098/waka-readme-stats/pull/57)
12. [Ss5h](https://github.com/tlatkdgus1): Untuk menambahkan dukungan penulisan kalimat alami pada terjemahan [#136](https://github.com/anmol098/waka-readme-stats/pull/136)
13. [acheronx0577](https://github.com/acheronx0577): Untuk menambahkan dukungan progress bar SVG dengan opsi warna dan bentuk [#657](https://github.com/anmol098/waka-readme-stats/pull/657)

<details>

<summary>Apresiasi khusus untuk mereka yang saat ini sedang membuat README profilnya makin keren :smile: :tada:</summary>

- [Stanislas](https://github.com/angristan)
  
- [Pratik Kumar](https://github.com/pr2tik1)
  
- [Vladimir](https://github.com/sergeev-vn)

- [Pedro Torres](https://github.com/Corfucinas)
  
- [leverglowh](https://github.com/leverglowh)
  
- [patdc](https://github.com/patdc)
  
- [极客挖掘机](https://github.com/meteor1993)
  
- [Fan()](https://github.com/Fanduzi)
  
- [Miller Camilo Vega](https://github.com/minoveaz)
  
- [XLor](https://github.com/yjl9903)
  
- [Jesse Okeya](https://github.com/jesseokeya)
  
- [anaiel](https://github.com/anaiel)
  
- [Dipto Mondal](https://github.com/diptomondal007)
  
- [Jerry F. Zhang](https://github.com/JerryFZhang)
  
- [Karan Singh](https://github.com/karan06126)
  
- [Erwin Lejeune](https://github.com/guilyx)
  
- [Manuel Cepeda](https://github.com/mecm1993)
  
- [Jonathan S](https://github.com/TGTGamer)
  
- [Tsotne Gvadzabia](https://github.com/RockiRider)
  
- [Miray](https://github.com/MirayXS)
  
- [Varad Patil](https://github.com/varadp2000)
  
- [Prabhat Singh](https://github.com/prabhatdev)
  
- [Nikhil](https://github.com/nikhilgorantla)
  
- [大白](https://github.com/2720851545)
  
- [Du Yizhuo](https://github.com/dyzdyz010)
  
- [Manas Talukdar](https://github.com/manastalukdar)
  
- [Simranjeet Singh](https://github.com/smrnjeet222)
  
- [Aaron Meese](https://github.com/ajmeese7)
  
- [Prasad Narkhede](https://github.com/p014ri5)
  
- [Manish Kushwaha](https://github.com/tzmanish)
  
- [Hedy Li](https://github.com/hedythedev)
  
- [SHIMIZU Taku](https://github.com/takuan-osho)
  
- [Jude Wilson](https://github.com/mr-winson)
  
- [Daniel Rowe](https://github.com/DanRowe)
  
- [Muhammad Hassan Ahmed](https://github.com/hassan11196)
  
- [Alessandro Maggio](https://github.com/Tkd-Alex)
  
- [Siddharth Gupta](https://github.com/siddg97)
  
- [Dev-Mehta](https://github.com/Dev-Mehta/)
  
- [> EdgyCoder ✌](https://github.com/edgycoder)
  
- [Korel Kashri](https://github.com/korelkashri)
  
- [Gustavo Barbosa](https://github.com/gusbdev)

- [eagleanurag](https://github.com/eagleanurag)
  
- [Aravind V. Nair](https://github.com/aravindvnair99)
  
- [Raman Preet Singh](https://github.com/raman08)
  
- [Hayat Tamboli](https://github.com/hayat-tamboli)
  
- [Henry Boisdequin](https://github.com/henryboisdequin)

- [Raman Preet Singh](https://github.com/raman08)
  
- [Aadit Kamat](https://github.com/aaditkamat)

- [Subhalingam D](https://github.com/subhalingamd)
  
- [Adil Akhmetov](https://github.com/weeebdev)
  
- [Isaac Maldonado](https://github.com/einjunge99)
  
- [Syed Faateh Sultan Kazmi](https://github.com/faatehsultan)

- [Shreyam Maity](https://github.com/ShreyamMaity)

- [Sufiane](https://github.com/sufiane)

- [Muhammad Bilal](https://github.com/BilalJaved15)

- [Waterdev](https://github.com/UnrealValentin)
  
- [Aditya Prasad S](https://github.com/adityaprasad502)
  
- [C. Vinicius Santos](https://github.com/c-viniciussantos)
  
- [James Tufarelli](https://github.com/Minituff)
  
- [Muhammad Bilal](https://github.com/BilalJaved15)

- [Wyatt Walsh](https://www.github.com/wyattowalsh)

- [Nithin Balaji](https://github.com/thenithinbalaji)

- [John Cortés](https://github.com/johncortes117)

- [Taha Parker](https://github.com/tahayparker/)

- [Yang An Yi](https://github.com/yanganyi)

- [Mamdud Hasan](https://github.com/n8fury)

- [Satyam Vyas](https://github.com/SatyamVyas04)

- [Yash Naravade](https://github.com/yashnaravade)

- [Luicen Loua](https://github.com/lucien-loua)

- [DataBoySu](https://github.com/DataBoySu)

- [AcheronX.](https://github.com/acheronx0577)

</details>

- Dan Anda! Jika Anda sedang menggunakannya saat ini dan belum ada di daftar, beri tahu kami dengan mengirimkan issue [Special Mention](https://github.com/anmol098/waka-readme-stats/issues/new/choose)! :blush: \
  Kami akan dengan senang hati menambahkan Anda ke daftar.

Dibuat dengan :heart: dan Python 🐍.

# Terinspirasi Dari

> [Awesome Pinned Gists](https://github.com/matchai/awesome-pinned-gists) <br/>
> [athul/waka-readme](https://github.com/athul/waka-readme)

### Proyek ini membutuhkan **bintang** ⭐ dari Anda ♥

## Perkembangan Stargazer dari Waktu ke Waktu

[![Stargazers over time](https://starchart.cc/anmol098/waka-readme-stats.svg)](https://starchart.cc/anmol098/waka-readme-stats)

---

*Dokumen ini merupakan terjemahan mesin yang belum ditinjau baris per baris oleh penutur asli. Jika terdapat perbedaan, versi [bahasa Inggris](../README.md) yang berlaku.*
