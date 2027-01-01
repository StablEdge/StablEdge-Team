# StablEdge Edisi Pasukan

<p>
  <a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <b>Bahasa Melayu</b>
</p>

StablEdge Edisi Pasukan ialah pembantu desktop AI untuk pasukan dan perusahaan, kod sumber tersedia. Pekerja menggunakan Agent pada komputer sendiri untuk menulis kod, menyunting dokumen dan mencari maklumat; kerja yang perlu diambil alih oleh orang lain boleh terus diberikan kepada rakan sekerja. Pentadbir mengurus ahli, model, kebenaran, kuota dan kemas kini di web.

**Pelayan**: Linux x86_64, Docker Engine 24 atau lebih baharu, Docker Compose 2.18 atau lebih baharu, dan akses root. Port 80 dan 443 mesti kosong. Log masuk ke pelayan dan jalankan dalam terminal:

```
curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
```

Jika anda tidak dapat membuka alamat ini, gunakan skrip yang sama dari GitHub:

```
curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
```

[Pasang pada pelayan anda sendiri](#pasang-pada-pelayan-anda-sendiri) · [Keperluan untuk hos sendiri](#keperluan-untuk-hos-sendiri)

- **Pekerja menggunakan aplikasi desktop**: menyokong Windows, macOS dan Linux, log masuk dengan akaun syarikat. Model disediakan oleh syarikat, jadi tiada siapa perlu memohon API Key sendiri.
- **Pentadbir menggunakan web**: siapa boleh menggunakan model yang mana, berapa banyak digunakan setiap bulan dan data apa yang boleh dilihat, semuanya diurus dalam satu konsol.
- **Boleh dipasang pada pelayan anda sendiri**: akaun, rekod perbualan dan pangkalan pengetahuan dikongsi disimpan pada pelayan anda; model disambungkan kepada penyedia pilihan anda atau model dalam rangkaian dalaman anda.

[Ciri pasukan](#ciri-pasukan) · [Konsol pentadbir](#konsol-pentadbir) · [Agent desktop](#agent-desktop) · [Pasang pada pelayan anda sendiri](#pasang-pada-pelayan-anda-sendiri) · [Maklumat data](#di-mana-data-hos-sendiri-disimpan-dan-ke-mana-ia-dihantar)

Di bawah ini ialah ciri StablEdge versi hos sendiri 0.4.6.3.

## Ciri pasukan

### Memberi tugasan dan penerimaan di Papan

- **Berikan kepada Agent**: cipta tugasan baharu dan pilih satu perbualan untuk melaksanakannya. Setelah siap, anda menerima hasilnya, atau minta Agent lain menyemaknya dahulu.
- **Berikan kepada rakan sekerja**: pilih rakan sekerja dalam ruangan "Orang yang bertanggungjawab"; penerima boleh menerima atau menolak, melaporkan kemajuan sepanjang proses, dan menyerahkan semula hasil setelah siap. Anda boleh menerima atau memulangkan hasil kerja itu, serta menggesa atau membatalkannya.
- **Papan**: disusun dalam lajur mengikut status, sekali pandang kelihatan mana yang sedang berjalan, tersekat, menunggu jawapan anda atau menunggu penerimaan anda; boleh juga ditukar kepada paparan senarai. "Diberikan oleh saya" disenaraikan secara berasingan.
- **Tugasan yang diberi mempunyai had kebenaran**: bagi tugasan yang diberi oleh rakan sekerja, Agent paling banyak hanya boleh mengubah kod pada mesin ini; commit atau push memerlukan kelulusan anda setiap kali. Menjalankan arahan dan mengakses rangkaian tidak dibenarkan secara lalai, tetapi anda boleh membukanya secara berasingan untuk rakan sekerja yang anda percayai.
- **Sambung tugasan luaran**: boleh menerima tugasan daripada GitHub dan Feishu. Tugasan anda sendiri secara lalai tidak disegerakkan ke platform luaran.

<p align="center"><img src="../docs/images/team-board-en.png" alt="Papan tugasan" width="880" /></p>

### Bekerjasama dengan rakan sekerja

- **Majukan perbualan**: hantar kandungan perbualan dengan Agent kepada rakan sekerja, dengan nota dan lampiran. Penerima boleh membalas, atau menambahnya ke dalam senarai tugasan sendiri.
- **Minta Agent rakan sekerja mengendalikannya**: selepas penerima bersetuju, barulah Agent beliau mula bekerja; balasan dijana dahulu sebagai draf dan penerima sendiri yang menekan butang hantar.
- **Pusat mesej**: mesej rakan sekerja, sembang kumpulan, senarai tugasan, pemberitahuan dan pengumuman dikumpulkan di satu tempat.

<p align="center"><img src="../docs/images/team-share-en.png" alt="Majukan perbualan kepada rakan sekerja" width="880" /></p>

<p align="center"><img src="../docs/images/team-messages-en.png" alt="Pusat mesej" width="880" /></p>

### Pangkalan pengetahuan dikongsi

- Terdapat tiga jenis: syarikat, jabatan dan peribadi; folder boleh ditetapkan sebagai awam dalam syarikat atau peribadi.
- Aplikasi desktop dan web kedua-duanya boleh memuat naik dan melihat. Di web, anda juga boleh mencari, menanda kegemaran dan mencipta dokumen baharu, serta menyunting dan memadam dokumen yang anda cipta sendiri; dokumen yang dicipta oleh orang lain hanya boleh dilihat.
- Agent boleh mencari maklumat dalam skop yang anda dibenarkan, dan memetik teks asal semasa menjawab.

### Kemahiran syarikat

Tuliskan cara kerja yang berguna sebagai Kemahiran dan terbitkan kepada jabatan anda atau seluruh syarikat. Pentadbir boleh mengaktifkan, menyahaktifkan dan menyesuaikan skop keterlihatan.

### Pekerja AI (versi pratonton)

- **Cipta peranan**: tetapkan tanggungjawab untuk setiap pekerja AI, pilih model dan alat yang boleh digunakan, dan lampirkan bahan. Setiap peranan mempunyai memori dan pengalaman sendiri.
- **Bentuk pasukan**: pilih seorang ketua dan beberapa ahli. Tersedia templat pasukan untuk kod, reka bentuk produk, reka bentuk grafik dan lain-lain.
- **Bekerja di pejabat**: berikan tugasan kepada pasukan; ketua memecahkan tugasan, mengagihkan kerja dan menerima hasilnya, manakala kemajuan dan hasil ahli dipaparkan dalam sembang kumpulan dan Papan tugasan. Had Token boleh ditetapkan untuk setiap pusingan perbualan.

## Konsol pentadbir

<p align="center"><img src="../docs/images/web-overview-en.png" alt="Gambaran keseluruhan konsol pentadbir" width="880" /></p>

| Apa yang ingin diurus | Apa yang boleh dilakukan |
|---|---|
| Ahli | Tambah, jemput dan nyahaktif ahli, serta tetapkan peranan, jawatan dan nombor pekerja |
| Jabatan | Jabatan berbilang peringkat; setiap orang mempunyai satu jabatan utama dan boleh memegang jawatan di jabatan lain; setiap jabatan boleh mempunyai ketua |
| Peranan dan kebenaran | Tiga peranan: Pemilik organisasi, Ketua jabatan dan Ahli; kemudian gunakan dasar kebenaran untuk membenarkan atau menolak mengikut orang atau jabatan, dengan penolakan diutamakan; anda boleh pratonton kebenaran akhir seseorang |
| Model | Tambah penyedia dan Key, pilih model dan uji; tetapkan model lalai, model untuk sub-Agent dan model gantian jika gagal |
| Akses model | Tetapkan model yang boleh digunakan mengikut jabatan atau ahli |
| Kuota | Tetapkan jumlah kuota bulanan jabatan dan kuota bulanan ahli; secara lalai, beri peringatan apabila mencapai 80%; pekerja boleh memohon kenaikan kuota dengan kelulusan pihak atasan |
| Penggunaan | Lihat bilangan panggilan, Token dan kos mengikut ahli, model dan tarikh; boleh ditapis mengikut jabatan dan dieksport ke CSV |
| Senarai tugas pasukan | Lihat senarai tugas ahli mengikut sumber, jabatan dan status |
| Audit perbualan | Kandungan perbualan tidak dapat dilihat secara lalai; Pemilik organisasi yang menentukan sama ada untuk membukanya, dan selepas dibuka setiap paparan meninggalkan rekod |
| Pematuhan kandungan | Tetapkan kata kunci, kesan perbualan AI dan mesej rakan sekerja, dan tindak rekod yang cocok |
| Audit operasi | Lihat siapa mengubah apa dan bila; rekod Agent yang mengendalikan sistem luaran disimpan berasingan dan boleh dikekalkan |
| Jenama syarikat | Tukar kepada nama Agent, logo dan halaman log masuk sendiri, dan eksport sebagai tema desktop |

Kuota dikira dalam bentuk wang. Setelah kuota ditetapkan untuk seorang ahli, dia tidak boleh menggunakan model yang harganya belum ditetapkan; sila isi harga terlebih dahulu.

| | |
|---|---|
| <img src="../docs/images/web-members-en.png" alt="Ahli" /> **Ahli** | <img src="../docs/images/web-departments-en.png" alt="Struktur organisasi" /> **Struktur organisasi** |
| <img src="../docs/images/web-installers-en.png" alt="Pemasang desktop" /> **Pemasang desktop** | <img src="../docs/images/web-branding-en.png" alt="Jenama Agent" /> **Jenama Agent** |

### Terbit dan kemas kini aplikasi desktop

- **Dihantar dari pelayan anda**: pentadbir mendapatkan pemasang Windows, macOS dan Linux di web; selepas diterbitkan, pekerja memuat turunnya dari halaman muat turun syarikat sendiri. Pemasang boleh membawa tema syarikat dan alamat pelayan.
- **Pemberitahuan versi baharu**: pelayan menyemak versi baharu sekali sehari dan memberitahu pentadbir apabila ada versi baharu. Pentadbir menentukan bila ia diterbitkan.
- **Kemas kini dalam aplikasi**: selepas diterbitkan dengan "Terbitkan dan beritahu", pekerja melihat kotak dialog dan menekan sekali untuk mengemas kini dan memulakan semula.
- **Kemas kini paksa**: untuk versi penting, tandakan "Kemas kini paksa"; pekerja tidak boleh menangguhkannya. Jika pemasangan gagal, ia boleh terus digunakan buat sementara, dan akan muncul lagi kemudian.

## Agent desktop

<p align="center"><img src="../docs/images/hero-en.png" alt="Tetingkap utama aplikasi desktop" width="880" /></p>

**Menulis kod seperti mempunyai pasukan kejuruteraan.**
Agent membaca keseluruhan repositori dahulu sebelum bertindak: mengubah kod, menjalankan binaan dan ujian, membaca ralat dan terus membaikinya. Ia dilengkapi editor kod dan terminal terbina dalam; commit Git, cawangan dan penyelesaian konflik semuanya boleh dilakukan; setiap perbualan boleh membuka worktree sendiri tanpa mengusik perubahan anda. Apabila GitHub Actions atau GitLab CI gagal, ia boleh membaca log kegagalan, membaiki dan menjalankan semula. Ia juga boleh bekerja pada pelayan jauh melalui SSH.

**Bukan sekadar kod.**
Fail, pelayar serta fail Word, Excel dan PowerPoint juga boleh disunting terus. Setiap perubahan direkodkan mengikut perbualan dan boleh dibatalkan sepenuhnya atau sebahagiannya. Tindakan berisiko meminta kebenaran anda dahulu.

**Satu Agent mengetuai sepasukan sub-Agent.**
Tugasan besar boleh dipecahkan kepada sub-Agent untuk berjalan selari: jenis penyelidikan hanya membaca dan menulis laporan; jenis pelaksanaan mengubah kod pada cawangan git tersendiri yang berasingan, tanpa saling menimpa, dan digabungkan semula ke ruang kerja anda selepas disemak.

**Ia memanjangkan dirinya sendiri.**
Menyokong Skill, plugin, pelayan MCP dan tema. Agent boleh membantu anda menulis plugin atau Skill baharu. Perubahan yang melibatkan kod hanya dimuatkan selepas anda mengesahkannya, dan sentiasa boleh dikembalikan kepada versi sebelumnya.

**Ingat dan buat pada masanya.**
Memori jangka panjang mengingati keutamaan dan konvensyen projek anda, dan perbualan boleh dicari sepenuhnya. Ia boleh dijalankan secara berjadual dan automatik, atau membina aliran tetap dengan nod automasi. Tugasan berjadual berjalan pada komputer anda sendiri dan tidak dijalankan apabila komputer dimatikan atau tidur.

**Di luar meja pun boleh.**
Melalui Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack dan Discord, hantar tugasan kepada Agent pada komputer anda sendiri dan terima hasilnya; setiap akaun boleh diberi kebenaran secara berasingan.

Antara muka menyokong 15 bahasa, berbilang tetingkap, serta tema cerah dan gelap.

## Dua cara penggunaan

- **Guna perkhidmatan yang kami kendalikan**: selepas syarikat anda berdaftar, ahli hanya perlu log masuk dan tiada pelayan untuk diselenggara. Kami sambungkan model dan syarikat menjelaskan bil di satu tempat, jadi tiada siapa perlu mencari penyedia atau memohon API Key.
- **Hos sendiri**: pasang bahagian belakang pada pelayan anda sendiri dan sambungkan API penyedia model atau model dalam rangkaian dalaman anda. Pekerja memuat turun aplikasi desktop dari pelayan anda, dan pentadbir menentukan bila kemas kini diterbitkan. Lihat [Pasang pada pelayan anda sendiri](#pasang-pada-pelayan-anda-sendiri).

## Pasang pada pelayan anda sendiri

1. Sediakan pelayan Linux dengan [Docker](https://docs.docker.com/engine/install/) dipasang. Jika pelayan di tanah besar China tidak dapat mencapai laman web Docker, jalankan dahulu arahan dalam langkah 2: ia mencetak cara memasang Docker daripada cermin di China. Selepas Docker dipasang, jalankan sekali lagi.

2. Log masuk ke pelayan dan jalankan dalam terminal:

   ```
   curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
   ```

   Jika anda tidak dapat membuka alamat ini, gunakan skrip yang sama dari GitHub:

   ```
   curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
   ```

   Secara lalai, IP LAN pelayan menjadi alamat yang digunakan oleh pekerja, jadi tetapkan IP tetap untuk pelayan terlebih dahulu.

   Jika aplikasi VPN atau proksi pada komputer pekerja menghalang alamat syarikat, tambahkan alamat atau IP pelayan ke senarai sambungan terus (bypass) aplikasi itu.

3. Setelah selesai, tekan Enter seperti yang diminta, buka pautan yang dipaparkan pada skrin dalam pelayar dan sediakan akaun pentadbir.

Selepas memasang, jalankan `sudo stabledge backup-keys` sekali dan salin sandaran ke mesin lain. Jika kunci hilang, data yang disulitkan tidak akan dapat dibuka lagi.

Untuk menggunakan nama domain, port lain atau model dalaman, tambahkan pilihan di hujung arahan:

| Apa yang ingin dibuat | Pilihan |
|---|---|
| Guna nama domain, port 80 boleh diakses dari internet | `… \| sudo bash -s -- --domain se.example.com` |
| Guna nama domain yang hanya berfungsi pada rangkaian dalaman | `… \| sudo bash -s -- --domain se.example.com --tls-mode internal` |
| Guna port selain 443 | `… \| sudo bash -s -- --https-port 9443` |
| Sambung model dalaman | `… \| sudo bash -s -- --model-origin http://<host>:<port>` |

Pemahaman imej secara lalai memilih model pertama yang menyokong imej secara automatik. Untuk menetapkan satu model tertentu, tetapkan `SE_DAB_DEFAULT_VISION_MODEL` kepada ID modelnya dalam `/opt/stabledge/.env`, kemudian jalankan `sudo sh -c 'cd /opt/stabledge && docker compose up -d dab'`. Isikan hanya model yang menyokong imej: jika diisi dengan model teks sahaja, imej tetap akan dihantar kepadanya.

### Membantu pekerja bermula

1. Tambah penyedia model di web dan pilih model.
2. Buka **Kemas kini sistem → Pemasang desktop**, dapatkan dan terbitkan pemasang untuk platform yang hendak digunakan pekerja. Jika tidak diterbitkan, pekerja tidak dapat memuat turunnya.
   - Jika anda melihat "Sumber muat turun tidak dapat dicapai" atau muat turun sangat perlahan, pilih "Cermin rasmi China" dalam kotak dialog, kemudian klik "Dapatkan".
3. Tambah ahli dan hantar URL serta kaedah log masuk kepada mereka.
4. Pekerja log masuk ke web, memuat turun aplikasi desktop, kemudian log masuk dengan kod sambungan di web.

## Keperluan untuk hos sendiri

| | Minimum | Disyorkan (kira-kira 20 orang) |
|---|---|---|
| CPU | 4 teras | 4 teras |
| Memori | 8 GB | 16 GB |
| Cakera | 100 GB | 200 GB SSD |

Ini anggaran. Kami belum menjalankan ujian beban dengan 20 orang bekerja serentak.

- **Pelayan**: Linux x86_64, Docker Engine 24 atau lebih baharu, Docker Compose 2.18 atau lebih baharu, dan akses root. Port 80 dan 443 mesti kosong.
- **Diuji pada**: Ubuntu 24.04.
- **Komputer pekerja**: Windows (x64), macOS (Apple silicon, Intel), Linux (x64, deb, rpm).

## Had hos sendiri

- Pemasangan memerlukan sambungan internet. Pemasangan luar talian belum disokong lagi.
- Setiap pemasangan menyokong sehingga 50 ahli yang diaktifkan.
- Tiada sandaran berjadual. Sila sediakan sendiri.
- Pangkalan pengetahuan hanya boleh dicari mengikut kata kunci, belum boleh dicari mengikut maksud. "Pangkalan pengetahuan awan" pada aplikasi desktop tiada kotak carian; fail yang dimuat naik perlu dicari mengikut direktori, atau minta Agent mencarinya mengikut nama fail; di web, ia boleh dicari melalui teks di dalamnya.
- Aplikasi desktop belum menyokong input suara.
- Ahli belum boleh diimport daripada Feishu, DingTalk, WeCom atau direktori lain. Dalam langkah 3 persediaan awal, klik "Import kemudian".
- StablEdge Model Plan ialah perkhidmatan model yang kami sediakan, boleh digunakan oleh seluruh syarikat, sama seperti menyambungkan penyedia model lain. Perkhidmatan ini belum dibuka dalam versi ini; buat masa ini tiada pintu masuk di web, dan ini tidak menjejaskan anda untuk terus menyambungkan penyedia model lain sekarang.
- Sijil awam automatik untuk nama domain sebenar, dan naik taraf yang dimuat turun daripada alamat awam, belum diuji.
- Jika komputer asal tidak pernah dinaik taraf kepada versi ini, tugasan yang diberikan kepada rakan sekerja dalam versi lama tidak kembali ke "Diberikan oleh saya" selepas log masuk pada komputer baharu; ia hanya dipaparkan sebagai tugasan biasa, dan rekod pemberian serta sebab pemulangan juga tidak dipulihkan.

## Di mana data hos sendiri disimpan dan ke mana ia dihantar

- Perbualan dihantar kepada penyedia model yang anda konfigurasikan.
- Rekod perbualan ahli (mesej, proses pemikiran model, panggilan alat dan keputusan, lakaran kecil imej) disimpan pada pelayan anda sendiri. Ia tidak luput secara automatik buat masa ini, penyimpanan tidak boleh dimatikan, dan kandungannya tidak disulitkan secara berasingan.
- Secara lalai, pentadbir tidak dapat melihat tajuk dan kandungan perbualan di konsol; Pemilik organisasi perlu membukanya, dan selepas dibuka setiap paparan kandungan meninggalkan rekod. Apabila pengesanan kata kunci diaktifkan, pentadbir masih boleh melihat perkataan yang cocok.
- Kandungan yang dihantar oleh pekerja kepada rakan sekerja boleh dilihat oleh Pemilik organisasi, ketua jabatan berkenaan dan orang yang diberi kuasa oleh Pemilik organisasi, tanpa tertakluk kepada suis di atas, dan setiap paparan juga meninggalkan rekod.
- Apabila pekerja meminta Agent mengendalikan sistem luaran, keseluruhan kandungan perbualan secara lalai disimpan dalam satu salinan tambahan yang disulitkan. Pemilik organisasi dan orang yang diberi kuasanya tidak tertakluk kepada suis di atas, boleh melihatnya, dan setiap paparan juga meninggalkan rekod.
- Buat masa ini tiada cara untuk memadam rekod perbualan seorang ahli secara individu.
- Gerbang model meninggalkan sebahagian input dan balasan model dalam pangkalan data dan log pelayan anda. Bahagian dalam pangkalan data ini buat masa ini tidak dibersihkan secara automatik. Hadkan akses kepada pangkalan data, log dan sandaran.
- Aplikasi desktop pada setiap komputer berjaya menghantar statistik penggunaan tanpa nama kepada StablEdge paling banyak sekali sehari. Ia tidak termasuk akaun, perbualan atau fail, dan tidak boleh dimatikan. Pelayan tidak menghantar statistik ini. Untuk mengetahui apa yang dihantar, lihat [Statistik penggunaan tanpa nama](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- Secara lalai, pelayan memeriksa versi baharu secara automatik sekali sehari. Ia hanya membaca dua senarai versi bertandatangan, satu untuk suite pelayan dan satu untuk pemasang desktop, dan tidak memuat turun atau memasang apa-apa secara automatik. Ia mengakses GitHub dahulu dan beralih kepada `images.stabledge.cn` jika tidak dapat membaca senarai di sana. Permintaan tidak mengandungi akaun, perbualan atau butiran pemasangan, tetapi pihak yang diakses boleh melihat alamat IP awam pelayan ini.
- Untuk mematikan pemeriksaan automatik, tukar `SE_UPDATE_CHECK` kepada `false` dalam `/opt/stabledge/.env`, kemudian jalankan `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` untuk mencipta semula kontena updater; perubahan hanya berkuat kuasa selepas itu. Selepas dimatikan, anda juga tidak boleh menyemak kemas kini pelayan secara manual dalam konsol pentadbir.

## Kod

Repositori ini sekarang mengandungi arahan pemasangan dan notis lesen. Repositori kod sumber belum awam. Imej pemasangan mengandungi kod sumber bahagian belakang, dan penggunaannya tertakluk kepada [ringkasan lesen](../LICENSE-SUMMARY.txt).

## Lesen

StablEdge Edisi Pasukan menggunakan lesen StablEdge kod sumber tersedia. Percuma digunakan jika anda memenuhi kedua-dua syarat berikut:

- Tidak lebih daripada 50 akaun aktif, iaitu akaun yang log masuk atau menggunakan model dalam 30 hari lepas.
- Pendapatan tahunan tidak lebih daripada USD 2 juta.

Untuk kegunaan dalaman syarikat anda sendiri sahaja. Setiap syarikat hanya boleh menjalankan satu persekitaran pengeluaran secara percuma, dan tambahan satu persekitaran ujian.

Terma penuh akan diterbitkan kemudian. Sehingga itu, [ringkasan lesen](../LICENSE-SUMMARY.txt) terpakai.

Komponen pihak ketiga dan lesennya disenaraikan dalam [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) dan [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES/).

## Hubungi kami

- **Mendaftar atau bertanya**: e-mel [support@stabledge.com](mailto:support@stabledge.com).
- **Masalah hos sendiri**: jalankan `sudo stabledge status` pada pelayan, kemudian hantar output dan masa masalah kepada alamat yang sama. **Jangan hantar `.env` atau sebarang fail kunci.**

---

© 2026 杭州外脑知能科技有限公司
