# Soal dan Jawaban UAS
1. <strong>Metode query pencarian dan similarity search pada proyek pengembangan STBI.</strong><br>
Dalam proyek yang kami buat, metode pencarian yang kami gunakan adalah dengan menggunakan metode vector space model dengan perankingan cosine similarity.
Pada proyek ini, ketika user memasukkan query ke dalam sistem, sistem akan melakukan proses stemming dan stopwords removal. Setelah itu sistem akan melakukan tokenisasi yaitu proses untuk memisahkan setiap kata ke dalam variabel.
Setelah tokenisasi, perhitungan tf-idf antara query dengan dokumen dilakukan, selain itu perhitungan vektor pada query juga dilakukan. Sesuai dengan rumus cosine similarity:<br><img width="172" alt="Screenshot 2022-12-14 at 13 19 19" src="https://user-images.githubusercontent.com/66414734/207521663-3e461dcf-9db5-4952-aa76-ea75a80d1898.png"><br>Perhitungan dilakukan untuk setiap token query terhadap semua dokumen, dan pada akhirnya sesuai dengan rumus:<br><img width="295" alt="Screenshot 2022-12-14 at 13 25 21" src="https://user-images.githubusercontent.com/66414734/207522017-c6bf1334-7266-46c5-84a7-e1df43761ecc.png"><br>Akan dihasilkan nilai-nilai cosine similarity pada setiap dokumen. Nilai cosine similarity diurutkan dari terbesar ke terkecil sehingga muncul hasil pencarian dengan nilai similarity terbesar ada pada bagian atas.<br><br>
2. <strong>Metode evaluasi yang dilakukan dan hasil evaluasinya.</strong><br>Metode evaluasi yang kami lakukan adalah non-ranked IR system. Yaitu menggunakan precision dan recall. Menurut Manning et al, 2009 pada buku Introduction to Information Retrieval. Percision adalah:<br>
<img width="366" alt="Screenshot 2022-12-14 at 13 32 20" src="https://user-images.githubusercontent.com/66414734/207523248-07b46bbb-be34-4f06-b08d-86e96dbaa71f.png"><br>dan recall adalah:<br><img width="366" alt="Screenshot 2022-12-14 at 13 32 44" src="https://user-images.githubusercontent.com/66414734/207523305-b2aa2aa2-3b5e-46fa-b459-721b6a5801c5.png">
<br>Namun pada dasarnya untuk mendapatkan hasil precision dan recall dibutuhkan data yang telah berlabel agar supaya dapat men-judge apakah hasil yang didapatkan relevan atau tidak.<br>Pada proyek ini, kami belum melakukan pelabelan data tersebut. Oleh karena itu kami hanya menggunakan asumsi mengenai topik-topik yang ada pada setiap dokumen. Berikut adalah file asumsi topik pada setiap dokumen:<br>
[tutorial.ods](https://github.com/primadermawan/UAS-STBI-2022/files/10224973/tutorial.ods)
<br>Metode evaluasi yang kami lakukan belumlah menggunakan metode ranked yang seharusnya terdapat perhitungan mengenai feedback dari pengguna dan perhitungan-perhitungan lainnya.<br><br>Hasil evaluasi yang telah kami lakukan adalah rata-rata presisi 60,3 dan recall 50,83. Hasil evaluasi ini memang kurang memuaskan namun ada beberapa penyebab yang mungkin mengakibatkan kurangnya performa sistem ini.<br>* Pertama adalah sistem ini melakukan indexing stop word sehingga akan mempengaruhi nilai tf idf dan vector dari setiap dokumen<br> * Kedua, sistem ini memiliki vocabulary yang kurang luas sehingga ketika query diberikan, banyak yang tidak menghasilkan hasil pencarian.<br> * Ketiga kami belum melakukan pelabelan yang memadai pada setiap dokumen sehingga mungkin saja perhitungan precision dan recall masih terjadi error.<br><br>
3. <strong>Perbedaan antara sistem rekomendasi dan sistem tanya jawab.</strong><br>Sistem rekomendasi adalah sistem yang dapat memberikan rekomendasi atau saran kepada penggunanya berdasarkan preferensi atau kebiasaan pengguna yang telah terdeteksi sebelumnya. Sistem ini biasanya digunakan untuk membantu pengguna menemukan produk atau konten yang sesuai dengan minat mereka. Sementara itu, sistem tanya jawab adalah sistem yang dapat menjawab pertanyaan yang diajukan oleh pengguna. Sistem ini biasanya menggunakan teknologi Natural Language Processing (NLP) untuk memahami pertanyaan yang diajukan pengguna dan mencari jawaban yang paling sesuai dari sumber daya yang tersedia. Jadi, perbedaan utama antara kedua sistem ini adalah bahwa sistem rekomendasi memberikan saran kepada pengguna, sementara sistem tanya jawab menjawab pertanyaan yang diajukan pengguna.<br><strong>Sistem STBI ini masuk yang mana?</strong><br>Sistem STBI ini tidak masuk ke dalam keduanya karena kami membuat sistem mesin pencarian.<br><br>
4. <strong>Apakah proyek STBI ini adalah multimedia information retrieval system?</strong><br>
Sistem STBI ini bukanlah multimedia information retrieval system karena tidak memproses data selain data teks.<br><br>
<strong>Rangkuman lengkap dari proyek STBI kami</strong><br>
## Pendahuluan
Dataset Gamatutor merupakan kumpulan tutorial dengan materi yang banyak. Kami berupaya untuk mendesain sebuah mesin pencarian untuk dapat memudahkan pengguna mencari tutorial yang berguna bagi pengguna.<br><br>Dalam sistem temu kembali informasi, diperlukan per- ankingan hasil pencarian dokumen sesuai dengan tingkat rel- evansinya dengan kata kunci yang dimasukkan. Vector Space Model (VSM) merupakan salah satu model dalam sistem temu kembali informasi yang mampu melakukan perankingan terhadap dokumen – dokumen yang relevan terhadap kata kunci yang dimasukkan. Vector Space Model (VSM) adalah metode untuk mengetahui tingkat kesamaan (similarity) term dengan cara pembobotan term. Vector Space Model (VSM) merepresentasikan suatu dokumen dan query dalam sebuah bentuk vektor yang memiliki jarak (magnitude) dan arah (direction)
## Metode
Metode yang akan kami gunakan adalah metode pre-processing data, Inverted index, dan kemudian metode retrieval menggunakan Vector Space Model.
### Pre-processing data
Tahap ini dapat diilustrasikan pada gambar di bawah ini:<br><img width="701" alt="Screenshot 2022-12-14 at 14 16 34" src="https://user-images.githubusercontent.com/66414734/207530496-0dfd1518-5eb0-4362-9766-4245658175fc.png"><br>Proses case folding adalah proses untuk menyeragamkan huruf yang ada pada teks ke dalam huruf kecil. Selanjutnya adalah Tokenizing adalah proses untuk memisahkan kata dari string ke dalam string-string yang berisi satu kata. Selanjutnya adalah Stemming yaitu mengubah kata menjadi kata dasar dengan menggunakan [sastrawi](https://github.com/sastrawi/sastrawi/). 
### Inverted Index
Indexing yang kami lakukan adalah dengan menggunakan inverted index. Kami menggunakan basis data mysql untuk menyimpan inverted index. Desain basis data yang kami buat dapat dilihat pada gambar di bawah ini:<br>
<img width="1214" alt="Screenshot 2022-11-29 at 23 06 40" src="https://user-images.githubusercontent.com/66414734/207531500-20e89261-e4a0-47ab-b68c-c26a68d41f2c.png"><br>Pada basis data di atas, dapat dilihat terdapat tabel inverted index yang menyimpan semua token dipasangkan dengan ID dokumen dan dengan koordinat x dan y.
### Vector Space Model
Vector space model adalah sebuah representasi dari sekumpulan dokumen atau teks dalam bentuk vektor. Setiap dokumen atau teks akan diwakili oleh sebuah vektor yang terdiri dari sejumlah koefisien yang mewakili bobot atribut atau kata yang ada dalam dokumen tersebut. Vektor ini kemudian akan dibandingkan dengan vektor lain untuk menentukan kedekatan atau kemiripan antara dokumen atau teks tersebut. Model ruang vektor biasanya digunakan dalam Natural Language Processing (NLP) untuk mengukur kedekatan antara dokumen atau teks yang berbeda.<br><br>
## Hasil dan Pembahasan
Berikut adalah contoh tangkapan layar dari sistem yang kami buat.<br><img width="1214" alt="Screenshot 2022-11-29 at 23 03 46" src="https://user-images.githubusercontent.com/66414734/207533354-eb96e850-53cb-427f-9a70-5102092d668d.png"><br>Gambar di atas adalah gambar tampilan depan mesin pencarian.<br>
<img width="1214" alt="Screenshot 2022-11-29 at 23 03 26" src="https://user-images.githubusercontent.com/66414734/207533498-2062604e-3ac3-4def-9c13-f4bfb12c9ea1.png"><br>Gambar di atas adalah contoh hasil query yang telah dijalankan.<br>Terdapat dua jenis user pada sistem ini, user pertama adalah user biasa, tangkapan layarnya ada pada gambar-gambar di atas. Kedua adalah user admin dengan tangkapan layar terdapat di bawah:<br><img width="1214" alt="Screenshot 2022-11-29 at 23 04 06" src="https://user-images.githubusercontent.com/66414734/207533746-759ead22-f677-49c8-af4a-3ea644f0246e.png"><br>Ini adalah di mana admin dapat mengunggah dokumen yang akan di-index oleh sistem.<br>
## Diskusi
Berikut adalah hasil query dengan satu kata yang dijalankan:
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

No | Query | Runtime | Precision | Recall
-- | -- | -- | -- | --
1 | musik | 0.5921080 | 100 | 37.5
2 | huruf | 0.5898170 | 100 | 16.666666
3 | hiragana | 0.5847039 | 100 | 40
4 | masak | 0.5654931 | 0 | 0
5 | nasi | 0.5742459 | 100 | 50
6 | manusia | 0.6029548 | 75 | 15
7 | angka | 0.9094681 | 100 | 8.1779053
8 | ginjal | 0.5639269 | 100 | 50
9 | tabel | 0.9389278 | 100 | 9.433962
10 | rambut | 0.5675659 | 100 | 50
Rata-rata | 0.648 | 87.5 | 27.67

</html>
<br>
Berikut adalah hasil query dengan 2 kata:<br>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

No | Query | Runtime | Precision | Recall
-- | -- | -- | -- | --
1 | Musik jawa | 1.0879840 | 75 | 33.33
2 | Penyakit menular | 1.0182321 | 0 | 0
3 | Belajar matematika | 1.0522079 | 0 | 0
4 | Lambung manusia | 1.1111891 | 0 | 50
5 | Ikan laut | 1.0558810 | 100 | 50
6 | Lambang Indonesia | 1.0504291 | 50 | 50
7 | Batu ginjal | 1.0574929 | 50 | 50
8 | Bahasa jepang | 1.0798890 | 100 | 40
9 | Burung Garuda | 1.0464317 | 100 | 50
10 | Pesawat terbang | 1.1254491 | 100 | 50
Rata-rata | 1.068 | 57.5 | 37.33

</html>
<br>
Berikut adalah hasil query dengan tiga kata:<br>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

No | Query | Runtime | Precision | Recall
-- | -- | -- | -- | --
1 | Struktur virus covid | 1.5175569 | 33.33333333 | 50
2 | Budaya wayang jawa | 1.5313150 | 100 | 41.66667
3 | Alat music gamelan | 1.8257658 | 100 | 55.555556
4 | Nasi arab kebuli | 1.6307568 | 0 | 50
5 | Perkalian matematika sederhana | 1.5602569 | 83.33333 | 83.33333
6 | Transportasi udara pesawat | 1.5167338 | 100 | 50
7 | Pembuluh darah manusia | 1.5598120 | 83.33333333 | 27.77778
8 | Tumbuhan yang mengandung vitamin | 1.5462398 | 100 | 100
9 | Bahasa jepang susah | 1.5550308 | 0 | 0
10 | Anatomi mata manusia | 1.7289500 | 3.03030303 | 50
Rata-rata | 1.597 | 60.30 | 50.83

</html>
<br>
Dari hasil pengujian precision dan recall yang dilakukan pada query yang terdiri dari 2 kata memiliki nilai rata-rata precision sebesar 60.30 dan nilai rata-rata recall  sebesar 50.83. Untuk nilai rata-rata runtime sebesar 1.597.
<br>Berdasarkan hasil penelitian yang telah dilakukan mengenai metode Vector Space Model (VSM) pada sistem pencarian gambar tutorial Gamatutor menghasilkan nilai precision dan recall yang berbeda pada setiap jumlah kata query yang diinputkan. Untuk query dengan 1 kata, nilai precision dan recall yang dihasilkan sebesar 87.5 dan 27. 67. Untuk query dengan 2 kata, nilai precision dan recall yang dihasilkan sebesar 57.5 dan 37. 33. Untuk query dengan 3 kata, nilai precision dan recall yang dihasilkan sebesar 60.30 dan 50.83. Untuk nilai recall semakin banyak kata yang dimasukkan pada query semakin tinggi nilai recall yang diperoleh.
Untuk Hasil evaluasi sistem berdasarkan runtime diperoleh waktu tercepat untuk retrieve dokumen adalah query yang terdiri dari 1 kata dan runtime terlama yaitu query dengan 3 kata.

## Referensi
[1]	A. Bahrudin, P. Permata, and J. Jupriyadi, Optimasi Arsip Penyimpanan Dokumen Foto Menggunakan Algoritma Kompresi Deflate (Studi Ka- susStudio Muezzart), J. Ilm. Infrastruktur Teknol. Inf., vol. 1, no. 2, pp. 14–18, 2020, doi: 10.33365/jiiti.v1i2.582.<br>
[2]	Christioko, B. V., Daru, A. F, ”Sistem Temu Kembali Informasi Untuk Pencarian Judul Tugas Akhir Berbasis Kata Kunci”, Jurnal Pengemban- gan Rekayasa Dan Teknologi, 14(2), 41, 2019. Jurnal<br>
[3]	Musrifah. (2018). Strategi Pengembangan Sistem Temu Kembali Infor- masi Berbasis Gambar (Content Based Image Retrieval System) di Per- pustakaan Perguruan Tinggi Kedokteran. JIPI (Jurnal Ilmu Perpustakaan Dan iNformasi), 3(1), 18–37<br>
[4]	Sanjaya, F, ”Pemanfaatan Sistem Temu Kembali Informasi dalam Pen- carian Dokumen Menggunakan Metode Vector Space Model”, Journal of Information and Technology, 5(2), 147–153, 2018. Jurnal<br>
[5]	D. Soyusiawaty and Y. Zakaria, “Book data content similarity detector with cosine similarity (case study on digilib.uad.ac.id),” Proceeding 2018 12th Int. Conf. Telecommun. Syst. Serv. Appl. TSSA 2018, 2018, doi: 10.1109/TSSA.2018.8708758.<br>
[6]	M. Mhatre, D. Phondekar, P. Kadam, A. Chawathe, and K. Ghag, “Dimensionality Reduction for Sentiment Analysis using Pre-processing Techniques,” no. Iccmc, pp. 16–21, 2017.<br>
[7]	Asian J. 2007. Effective Techniques for Indonesian Text Retrieval. PhD thesis School of Computer Science and Information Technology RMIT University Australia<br>
[8]	Arifin, A.Z., I.P.A.K. Mahendra dan H.T. Ciptaningtyas. 2009. Enhanced Confix Stripping Stemmer and Ants Algorithm for Classifying News Document in Indonesian Language, Proceeding of International Conference on Information & Communication Technology and Systems (ICTS)<br>
[9]	A. D. Tahitoe, D. Purwitasari. 2010. Implementasi Modifikasi Enhanced Confix Stripping Stemmer Untuk Bahasa Indonesia dengan Metode Corpus Based Stemming, Institut Teknologi Sepuluh Nopember (ITS) – Surabaya, 60111, Indonesia<br>
[10]	D. K. Setiawan and H. Bunyamin, “Pemanfaatan Inverted Index Pada Proses Penelusuran Kesamaan Isi File Dokumen Pdf Tugas Akhir Mahasiswa,” SENTIKA, 2018<br>
[11]	Wicaksosno, V. B., Saptono, R., dan Sihwi, S. W, ”Analisis Perbandin- gan Metode Vector Space Model dan Weighted Tree Similarity dengan Cosine Similarity pada kasus Pencarian Informasi Pedoman Pengobatan Dasar di Puskesmas”, Jurnal Teknologi Informasi ITSmart, 4(2), 73, 2016. Jurnal<br>
[12]	A. R. Lahitani, A. E. Permanasari, and N. A. Setiawan, “Cosine similarity to determine similarity measure: Study case in online essay assessment,” Proc. 2016 4th Int. Conf. Cyber IT Serv. Manag. CITSM 2016, 2016, doi: 10.1109/CITSM.2016.7577578<br>
[13]	C. D. Manning, P. Raghavan, and H. Schutze, An Introduction to Information Retrieval. 2009<br>
[14]	N.P. Lestari, “Uji Recall and Precision Sistem Temu Kembali,” Univ. Airlangga, 2016.<br>
