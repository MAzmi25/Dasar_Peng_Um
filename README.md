<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Ibukota Negara Indonesia?", "id": "Jakarta." },
  { "en": "Siapa Presiden Pertama Republik Indonesia?", "id": "Soekarno." },
  { "en": "Apa Mata Uang Resmi Negara Jepang?", "id": "Yen." },
  { "en": "Di Benua Mana Letak Negara Mesir?", "id": "Benua Afrika." },
  { "en": "Siapa Penemu Benua Amerika Pertama Kali?", "id": "Christopher Columbus." },
  { "en": "Planet Apa Yang Terdekat Dengan Matahari?", "id": "Merkurius." },
  { "en": "Apa Nama Sungai Terpanjang Di Dunia?", "id": "Sungai Nil." },
  { "en": "Negara Manakah Yang Memiliki Menara Eiffel?", "id": "Perancis." },
  { "en": "Siapa Yang Menulis Drama Romeo Dan Juliet?", "id": "William Shakespeare." },
  { "en": "Apa Gas Yang Paling Banyak Terdapat Di Atmosfer?", "id": "Nitrogen." },
  { "en": "Apa Kepanjangan Dari PBB (Perserikatan Bangsa-Bangsa)?", "id": "Perserikatan Bangsa-Bangsa." },
  { "en": "Gunung Tertinggi Di Dunia Adalah Gunung Apa?", "id": "Gunung Everest." },
  { "en": "Siapa Pelukis Terkenal Lukisan Monalisa?", "id": "Leonardo Da Vinci." },
  { "en": "Apa Nama Samudra Terluas Di Dunia?", "id": "Samudra Pasifik." },
  { "en": "Negara Apa Yang Dijuluki Negeri Tirai Bambu?", "id": "Tiongkok." },
  { "en": "Siapa Penemu Hukum Gravitasi Universal?", "id": "Isaac Newton." },
  { "en": "Apa Ibukota Dari Negara Australia?", "id": "Canberra." },
  { "en": "Lagu Kebangsaan Indonesia Raya Diciptakan Oleh Siapa?", "id": "Wage Rudolf Soepratman." },
  { "en": "Apa Nama Gurun Terbesar Di Dunia?", "id": "Gurun Antartika." },
  { "en": "Siapakah Manusia Pertama Yang Pergi Ke Bulan?", "id": "Neil Armstrong." },
  { "en": "Apa Warna Bendera Negara Amerika Serikat?", "id": "Merah Putih Dan Biru." },
  { "en": "Hewan Apa Yang Menjadi Lambang Negara Indonesia?", "id": "Burung Garuda." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Proklamator Indonesia?", "id": "Soekarno Dan Hatta." },
  { "en": "Apa Candi Buddha Terbesar Di Dunia?", "id": "Candi Borobudur." },
  { "en": "Negara Mana Yang Terkenal Dengan Piramidanya?", "id": "Mesir." },
  { "en": "Apa Kepanjangan Dari WHO (World Health Organization)?", "id": "World Health Organization." },
  { "en": "Siapa Penemu Telepon Pertama Kali?", "id": "Alexander Graham Bell." },
  { "en": "Apa Pulau Terbesar Di Negara Indonesia?", "id": "Kalimantan." },
  { "en": "Berapa Jumlah Provinsi Di Indonesia Saat Ini?", "id": "Tiga Puluh Delapan Provinsi." },
  { "en": "Siapa Perdana Menteri Pertama Negara India?", "id": "Jawaharlal Nehru." },
  { "en": "Apa Nama Benua Terkecil Di Dunia?", "id": "Australia." },
  { "en": "Negara Mana Yang Menjadi Tuan Rumah Olimpiade 2020?", "id": "Jepang." },
  { "en": "Siapa Yang Merancang Lambang Garuda Pancasila?", "id": "Sultan Hamid II." },
  { "en": "Apa Ibukota Dari Negara Bagian California?", "id": "Sacramento." },
  { "en": "Pada Tahun Berapa Tembok Berlin Runtuh?", "id": "Tahun 1989." },
  { "en": "Apa Senjata Tradisional Dari Daerah Aceh?", "id": "Rencong." },
  { "en": "Siapa Kaisar Pertama Dari Kekaisaran Romawi?", "id": "Augustus." },
  { "en": "Di Negara Mana Letak Tembok Besar Cina?", "id": "Tiongkok." },
  { "en": "Apa Sebutan Untuk Pemimpin Negara Vatikan?", "id": "Paus." },
  { "en": "Siapa Nama Presiden Amerika Serikat Ke-16?", "id": "Abraham Lincoln." },
  { "en": "Apa Nama Laut Yang Memisahkan Eropa Dan Afrika?", "id": "Laut Mediterania." },
  { "en": "Bunga Apa Yang Menjadi Simbol Negara Belanda?", "id": "Bunga Tulip." },
  { "en": "Siapa Penulis Novel Laskar Pelangi Yang Terkenal?", "id": "Andrea Hirata." },
  { "en": "Apa Kepanjangan Dari NASA (National Aeronautics and Space Administration)?", "id": "National Aeronautics And Space Administration." },
  { "en": "Danau Terbesar Di Indonesia Adalah Danau Apa?", "id": "Danau Toba." },
  { "en": "Siapakah Dewi Kebijaksanaan Dalam Mitologi Yunani?", "id": "Dewi Athena." },
  { "en": "Apa Ibukota Dari Negara Federasi Rusia?", "id": "Moskow." },
  { "en": "Berapa Lama Satu Tahun Cahaya Dalam Kilometer?", "id": "Sekitar 9,46 Triliun Kilometer." },
  { "en": "Siapa Arsitek Terkenal Dari Sagrada Familia?", "id": "Antoni Gaudi." },
  { "en": "Negara Mana Yang Memiliki Jumlah Penduduk Terbanyak?", "id": "India." },
  { "en": "Apa Makanan Khas Italia Yang Sangat Populer?", "id": "Pizza Dan Pasta." },
  { "en": "Siapa Yang Dijuluki Sebagai Raja Pop Dunia?", "id": "Michael Jackson." },
  { "en": "Di Kota Mana Letak Patung Liberty?", "id": "New York." },
  { "en": "Apa Unsur Kimia Dengan Simbol Fe?", "id": "Besi." },
  { "en": "Siapa Yang Pertama Kali Mengelilingi Dunia?", "id": "Ferdinand Magellan." },
  { "en": "Apa Ibukota Dari Provinsi Jawa Barat?", "id": "Bandung." },
  { "en": "Binatang Apa Yang Bisa Hidup Di Darat Dan Air?", "id": "Amfibi." },
  { "en": "Siapakah Firaun Terkenal Dari Mesir Kuno?", "id": "Tutankhamun." },
  { "en": "Apa Julukan Untuk Kota Yogyakarta Di Indonesia?", "id": "Kota Pelajar." },
  { "en": "Negara Manakah Yang Berbentuk Seperti Sepatu Bot?", "id": "Italia." },
  { "en": "Siapa Yang Menemukan Teori Relativitas?", "id": "Albert Einstein." },
  { "en": "Apa Nama Resmi Ibukota Negara Thailand?", "id": "Krung Thep Maha Nakhon." },
  { "en": "Kapan Hari Kemerdekaan Republik Indonesia Diperingati?", "id": "Tanggal 17 Agustus." },
  { "en": "Siapakah Bapak Pendidikan Nasional Negara Indonesia?", "id": "Ki Hadjar Dewantara." },
  { "en": "Apa Nama Matahari Dalam Tata Surya Kita?", "id": "Sol." },
  { "en": "Di Pulau Manakah Letak Kota Surabaya?", "id": "Pulau Jawa." },
  { "en": "Apa Kepanjangan Dari ASEAN (Association of Southeast Asian Nations)?", "id": "Association Of Southeast Asian Nations." },
  { "en": "Siapa Presiden Afrika Selatan Anti-Apartheid?", "id": "Nelson Mandela." },
  { "en": "Apa Nama Bahasa Resmi Negara Brasil?", "id": "Portugis." },
  { "en": "Dimanakah Letak Titik Terendah Di Bumi?", "id": "Palung Mariana." },
  { "en": "Siapakah Penulis Buku Harry Potter?", "id": "J.K. Rowling." },
  { "en": "Apa Alat Musik Tradisional Khas Jawa Barat?", "id": "Angklung." },
  { "en": "Negara Apa Yang Dijuluki Negeri Kincir Angin?", "id": "Belanda." },
  { "en": "Siapa Yang Menciptakan Karakter Mickey Mouse?", "id": "Walt Disney." },
  { "en": "Apa Ibukota Dari Negara Kanada?", "id": "Ottawa." },
  { "en": "Planet Apa Yang Memiliki Cincin Paling Jelas?", "id": "Saturnus." },
  { "en": "Siapa Yang Memimpin Revolusi Komunis Tiongkok?", "id": "Mao Zedong." },
  { "en": "Apa Nama Tarian Tradisional Dari Bali?", "id": "Tari Kecak." },
  { "en": "Dimana Letak Markas Besar Uni Eropa?", "id": "Brussels, Belgia." },
  { "en": "Siapa Yang Mengembangkan Vaksin Polio Pertama?", "id": "Jonas Salk." },
  { "en": "Apa Nama Selat Yang Menghubungkan Asia Dan Amerika?", "id": "Selat Bering." },
  { "en": "Kapan Perang Dunia Pertama Mulai Terjadi?", "id": "Tahun 1914." },
  { "en": "Siapa Dewa Tertinggi Dalam Mitologi Nordik?", "id": "Odin." },
  { "en": "Apa Komponen Utama Penyusun Bintang Bintang?", "id": "Hidrogen Dan Helium." },
  { "en": "Negara Manakah Yang Merupakan Produsen Kopi Terbesar?", "id": "Brasil." },
  { "en": "Siapa Yang Mempopulerkan Teori Evolusi?", "id": "Charles Darwin." },
  { "en": "Apa Nama Ibukota Provinsi Sumatera Utara?", "id": "Medan." },
  { "en": "Apa Nama Laut Mati Sebenarnya?", "id": "Danau Garam." },
  { "en": "Siapakah Ratu Terakhir Dari Kerajaan Mesir?", "id": "Cleopatra." },
  { "en": "Apa Kepanjangan Dari FBI (Federal Bureau of Investigation)?", "id": "Federal Bureau Of Investigation." },
  { "en": "Apa Nama Sirkuit Balap Di Mandalika?", "id": "Sirkuit Internasional Pertamina Mandalika." },
  { "en": "Siapa Sutradara Film Titanic Yang Terkenal?", "id": "James Cameron." },
  { "en": "Apa Nama Benua Yang Seluruhnya Es?", "id": "Antartika." },
  { "en": "Dimana Letak Candi Prambanan Yang Megah?", "id": "Jawa Tengah." },
  { "en": "Siapakah Aktivis Hak Sipil Amerika Terkenal?", "id": "Martin Luther King Jr." },
  { "en": "Apa Nama Resmi Dari Negara Belanda?", "id": "Kerajaan Belanda." },
  { "en": "Siapa Yang Menemukan Struktur DNA (Deoxyribonucleic Acid)?", "id": "Watson Dan Crick." },
  { "en": "Apa Mata Uang Yang Digunakan Di Inggris?", "id": "Poundsterling." },
  { "en": "Kapan Terjadi Peristiwa Reformasi Di Indonesia?", "id": "Tahun 1998." },
  { "en": "Apa Nama Ibukota Provinsi Jawa Timur?", "id": "Surabaya." },
  { "en": "Siapa Yang Menemukan Penisilin Secara Tidak Sengaja?", "id": "Alexander Fleming." },
  { "en": "Apa Satelit Alami Yang Mengorbit Planet Bumi?", "id": "Bulan." },
  { "en": "Negara Mana Yang Dikenal Sebagai Negeri Matahari Terbit?", "id": "Jepang." },
  { "en": "Siapa Yang Menulis Novel To Kill A Mockingbird?", "id": "Harper Lee." },
  { "en": "Apa Sebutan Garis Khayal Yang Membelah Bumi?", "id": "Khatulistiwa." },
  { "en": "Siapakah Pahlawan Nasional Wanita Dari Aceh?", "id": "Cut Nyak Dien." },
  { "en": "Apa Nama Alat Untuk Mengukur Suhu Udara?", "id": "Termometer." },
  { "en": "Di Kota Manakah Letak Gedung Opera Sydney?", "id": "Sydney, Australia." },
  { "en": "Apa Organ Tubuh Yang Berfungsi Memompa Darah?", "id": "Jantung." },
  { "en": "Siapakah Panglima Besar Pertama Tentara Indonesia?", "id": "Jenderal Soedirman." },
  { "en": "Apa Nama Mata Uang Resmi Negara Korea Selatan?", "id": "Won." },
  { "en": "Siapa Sutradara Film Trilogi The Lord of the Rings?", "id": "Peter Jackson." },
  { "en": "Berapa Jumlah Pemain Dalam Satu Tim Sepak Bola?", "id": "Sebelas Orang." },
  { "en": "Apa Nama Benua Yang Paling Dingin Dan Kering?", "id": "Antartika." },
  { "en": "Siapa Yang Melukis Langit-Langit Kapel Sistina?", "id": "Michelangelo." },
  { "en": "Apa Kepanjangan Dari SIM (Surat Izin Mengemudi)?", "id": "Surat Izin Mengemudi." },
  { "en": "Di Negara Mana Letak Kota Kuno Machu Picchu?", "id": "Peru." },
  { "en": "Apa Nama Vitamin Yang Baik Untuk Kesehatan Mata?", "id": "Vitamin A." },
  { "en": "Siapa Yang Menciptakan Sistem Operasi Linux?", "id": "Linus Torvalds." },
  { "en": "Apa Judul Lagu Kebangsaan Negara Inggris?", "id": "God Save The King." },
  { "en": "Siapakah Bapak Koperasi Indonesia?", "id": "Mohammad Hatta." },
  { "en": "Apa Nama Samudra Yang Terletak Di Kutub Utara?", "id": "Samudra Arktik." },
  { "en": "Dari Bahasa Apa Kata 'Robot' Berasal?", "id": "Bahasa Ceko." },
  { "en": "Siapa Presiden Amerika Serikat Yang Wajahnya Di Uang Dolar?", "id": "George Washington." },
  { "en": "Apa Nama Rumah Adat Dari Provinsi Sumatera Barat?", "id": "Rumah Gadang." },
  { "en": "Apa Unsur Kimia Dengan Simbol O?", "id": "Oksigen." },
  { "en": "Siapa Yang Menemukan Benih Teori Atom Modern?", "id": "John Dalton." },
  { "en": "Apa Nama Gurun Pasir Terbesar Di Afrika?", "id": "Gurun Sahara." },
  { "en": "Siapa Vokalis Utama Dari Band Legendaris Queen?", "id": "Freddie Mercury." },
  { "en": "Apa Ibukota Dari Negara Bagian Texas Amerika?", "id": "Austin." },
  { "en": "Berapa Banyak Sisi Yang Dimiliki Sebuah Kubus?", "id": "Enam Sisi." },
  { "en": "Apa Nama Proses Tumbuhan Membuat Makanan Sendiri?", "id": "Fotosintesis." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Genetika Modern?", "id": "Gregor Mendel." },
  { "en": "Di Pulau Manakah Letak Taman Nasional Komodo?", "id": "Nusa Tenggara Timur." },
  { "en": "Apa Kepanjangan Dari URL (Uniform Resource Locator)?", "id": "Uniform Resource Locator." },
  { "en": "Siapa Penulis Asli Cerita Dongeng Putri Salju?", "id": "Grimm Bersaudara." },
  { "en": "Apa Nama Jembatan Terkenal Di Kota San Francisco?", "id": "Jembatan Golden Gate." },
  { "en": "Siapa Yang Menemukan Kamera Praktis Pertama Kali?", "id": "George Eastman." },
  { "en": "Apa Sebutan Untuk Studi Tentang Gempa Bumi?", "id": "Seismologi." },
  { "en": "Apa Nama Patung Ikonik Negara Brasil?", "id": "Patung Kristus Penebus." },
  { "en": "Siapa Yang Menjadi Perdana Menteri Wanita Pertama Inggris?", "id": "Margaret Thatcher." },
  { "en": "Apa Nama Tulang Terpanjang Di Tubuh Manusia?", "id": "Tulang Paha (Femur)." },
  { "en": "Kapan Perang Dunia Kedua Berakhir Secara Resmi?", "id": "Tahun 1945." },
  { "en": "Apa Ibukota Dari Negara Spanyol?", "id": "Madrid." },
  { "en": "Siapa Yang Menciptakan Karakter Sherlock Holmes?", "id": "Arthur Conan Doyle." },
  { "en": "Apa Nama Unsur Paling Melimpah Di Kerak Bumi?", "id": "Oksigen." },
  { "en": "Di Kota Manakah Olimpiade Musim Panas 2012 Diadakan?", "id": "London, Inggris." },
  { "en": "Siapa Firaun Wanita Terkenal Dari Mesir Kuno?", "id": "Hatshepsut." },
  { "en": "Apa Nama Terusan Yang Menghubungkan Laut Merah Mediterania?", "id": "Terusan Suez." },
  { "en": "Apa Istilah Untuk Hewan Yang Aktif Di Malam Hari?", "id": "Nokturnal." },
  { "en": "Siapa Yang Merumuskan Teks Proklamasi Kemerdekaan Indonesia?", "id": "Soekarno, Hatta, Dan Achmad Soebardjo." },
  { "en": "Apa Makanan Utama Panda Raksasa Di Alam Liar?", "id": "Bambu." },
  { "en": "Siapa Komposer Terkenal Dari Karya 'Für Elise'?", "id": "Ludwig Van Beethoven." },
  { "en": "Apa Warna Medali Untuk Pemenang Juara Ketiga?", "id": "Perunggu." },
  { "en": "Planet Apa Yang Dikenal Sebagai Planet Merah?", "id": "Mars." },
  { "en": "Siapa Kaisar Perancis Yang Terkenal Dengan Topinya?", "id": "Napoleon Bonaparte." },
  { "en": "Apa Kepanjangan Dari CPU (Central Processing Unit)?", "id": "Central Processing Unit." },
  { "en": "Di Benua Mana Letak Pegunungan Andes?", "id": "Amerika Selatan." },
  { "en": "Siapakah Penulis Naskah Sumpah Pemuda Yang Asli?", "id": "Mohammad Yamin." },
  { "en": "Apa Nama Lautan Terkecil Di Dunia?", "id": "Samudra Arktik." },
  { "en": "Apa Nama Mamalia Darat Tercepat Di Dunia?", "id": "Citah (Cheetah)." },
  { "en": "Siapakah Dewa Petir Dalam Mitologi Yunani Kuno?", "id": "Zeus." },
  { "en": "Apa Nama Tarian Selamat Datang Dari Papua?", "id": "Tari Selamat Datang." },
  { "en": "Pada Tahun Berapa Manusia Pertama Mendarat Di Bulan?", "id": "Tahun 1969." },
  { "en": "Siapa Penemu Mesin Uap Yang Efisien?", "id": "James Watt." },
  { "en": "Apa Simbol Kimia Untuk Unsur Emas?", "id": "Au." },
  { "en": "Apa Julukan Untuk Negara Thailand Di Asia Tenggara?", "id": "Negeri Gajah Putih." },
  { "en": "Siapa Yang Mengemukakan Teori Heliosentris Pertama Kali?", "id": "Nicolaus Copernicus." },
  { "en": "Apa Nama Air Terjun Tertinggi Di Dunia?", "id": "Air Terjun Angel." },
  { "en": "Apa Ibukota Dari Negara Italia?", "id": "Roma." },
  { "en": "Siapa Yang Menemukan Bola Lampu Pijar Praktis?", "id": "Thomas Alva Edison." },
  { "en": "Apa Nama Kerajaan Hindu Pertama Di Indonesia?", "id": "Kerajaan Kutai." },
  { "en": "Apa Nama Lapisan Pelindung Bumi Dari Sinar UV?", "id": "Lapisan Ozon." },
  { "en": "Siapa Pemain Basket Yang Dikenal Dengan Nomor 23?", "id": "Michael Jordan." },
  { "en": "Apa Nama Bahan Bakar Fosil Berbentuk Cair?", "id": "Minyak Bumi." },
  { "en": "Di Mana Letak Tembok Ratapan Yang Suci?", "id": "Yerusalem." },
  { "en": "Siapa Ilmuwan Yang Mengembangkan Tabel Periodik Unsur?", "id": "Dmitri Mendeleev." },
  { "en": "Apa Kepanjangan Dari IT (Information Technology)?", "id": "Information Technology." },
  { "en": "Apa Nama Kepulauan Yang Menjadi Sengketa Inggris Argentina?", "id": "Kepulauan Falkland (Malvinas)." },
  { "en": "Siapa Yang Menulis Buku 'The Origin of Species'?", "id": "Charles Darwin." },
  { "en": "Apa Nama Ibu Kota Provinsi Sulawesi Selatan?", "id": "Makassar." },
  { "en": "Berapa Jumlah Huruf Dalam Alfabet Bahasa Inggris?", "id": "Dua Puluh Enam Huruf." },
  { "en": "Siapakah Dewa Perang Dalam Mitologi Romawi Kuno?", "id": "Mars." },
  { "en": "Apa Nama Alat Transportasi Tradisional Roda Tiga?", "id": "Becak." },
  { "en": "Di Samudra Mana Letak Segitiga Bermuda?", "id": "Samudra Atlantik." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Komputer Modern?", "id": "Alan Turing." },
  { "en": "Apa Nama Hewan Nasional Negara Australia?", "id": "Kanguru Merah." },
  { "en": "Siapa Yang Pertama Kali Menciptakan Pesawat Terbang?", "id": "Wright Bersaudara." },
  { "en": "Apa Nama Sistem Tulisan Mesir Kuno?", "id": "Hieroglif." },
  { "en": "Apa Ibukota Dari Negara Turki?", "id": "Ankara." },
  { "en": "Siapakah Dewi Cinta Dan Kecantikan Mitologi Yunani?", "id": "Aphrodite." },
  { "en": "Apa Warna Yang Dihasilkan Dari Campuran Merah Biru?", "id": "Ungu." },
  { "en": "Siapa Yang Menciptakan Lagu Nasional 'Padamu Negeri'?", "id": "Kusbini." },
  { "en": "Apa Nama Gurun Di Wilayah Mongolia Dan Tiongkok?", "id": "Gurun Gobi." },
  { "en": "Apa Unsur Kimia Utama Dalam Pembentukan Intan?", "id": "Karbon." },
  { "en": "Siapakah Pemimpin Uni Soviet Selama Perang Dunia II?", "id": "Joseph Stalin." },
  { "en": "Apa Nama Alat Untuk Melihat Benda Sangat Jauh?", "id": "Teleskop." },
  { "en": "Apa Nama Festival Warna Terkenal Dari India?", "id": "Holi." },
  { "en": "Apa Nama Ibukota Negara Vietnam?", "id": "Hanoi." },
  { "en": "Siapa Yang Menulis Novel 'Pride and Prejudice'?", "id": "Jane Austen." },
  { "en": "Apa Nama Proses Perubahan Air Menjadi Uap?", "id": "Evaporasi (Penguapan)." },
  { "en": "Di Pulau Mana Letak Gunung Rinjani?", "id": "Pulau Lombok." },
  { "en": "Siapakah Dewa Laut Dalam Mitologi Romawi?", "id": "Neptunus." },
  { "en": "Apa Nama Mata Uang Resmi Negara Swiss?", "id": "Franc Swiss." },
  { "en": "Siapa Yang Menciptakan Tokoh Detektif Hercule Poirot?", "id": "Agatha Christie." },
  { "en": "Apa Lapisan Terluar Dari Planet Bumi?", "id": "Kerak Bumi." },
  { "en": "Di Negara Mana Letak Colosseum Roma?", "id": "Italia." },
  { "en": "Apa Sebutan Untuk Pusat Tata Surya Kita?", "id": "Matahari." },
  { "en": "Siapakah Pahlawan Nasional Yang Dijuluki Ayam Jantan Dari Timur?", "id": "Sultan Hasanuddin." },
  { "en": "Apa Nama Alat Untuk Mengukur Tekanan Udara?", "id": "Barometer." },
  { "en": "Apa Kepanjangan Dari HTTP (Hypertext Transfer Protocol)?", "id": "Hypertext Transfer Protocol." },
  { "en": "Siapa Yang Melukis Karya 'The Starry Night'?", "id": "Vincent Van Gogh." },
  { "en": "Berapa Jumlah Negara Anggota Perserikatan Bangsa-Bangsa Saat Ini?", "id": "Seratus Sembilan Puluh Tiga Negara." },
  { "en": "Apa Nama Sungai Terpanjang Di Benua Amerika?", "id": "Sungai Amazon." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Bom Atom?", "id": "Robert Oppenheimer." },
  { "en": "Apa Istilah Untuk Garis Bujur 0 Derajat?", "id": "Garis Meridian Greenwich." },
  { "en": "Siapa Yang Menemukan World Wide Web (WWW)?", "id": "Tim Berners-Lee." },
  { "en": "Apa Nama Kerajaan Islam Pertama Di Indonesia?", "id": "Samudera Pasai." },
  { "en": "Apa Nama Bahasa Yang Paling Banyak Digunakan Dunia?", "id": "Bahasa Inggris." },
  { "en": "Siapakah Pendiri Dari Kekaisaran Mongol Yang Luas?", "id": "Jenghis Khan." },
  { "en": "Apa Unsur Kimia Yang Memiliki Simbol Na?", "id": "Natrium (Sodium)." },
  { "en": "Di Kota Mana Letak Universitas Harvard?", "id": "Cambridge, Massachusetts." },
  { "en": "Siapa Yang Menulis Buku 'The Wealth of Nations'?", "id": "Adam Smith." },
  { "en": "Apa Nama Gurun Terpanas Di Amerika Utara?", "id": "Gurun Mojave." },
  { "en": "Apa Nama Ibu Kota Provinsi Bali?", "id": "Denpasar." },
  { "en": "Siapa Penemu Vaksin Cacar Sapi Pertama?", "id": "Edward Jenner." },
  { "en": "Apa Sebutan Untuk Studi Tentang Fosil?", "id": "Paleontologi." },
  { "en": "Apa Nama Patung Kepala Singa Badan Ikan Singapura?", "id": "Merlion." },
  { "en": "Siapa Yang Menjadi Kanselir Pertama Negara Jerman?", "id": "Otto Von Bismarck." },
  { "en": "Apa Nama Benua Yang Hilang Dalam Legenda?", "id": "Atlantis." },
  { "en": "Apa Kepanjangan Dari RAM (Random Access Memory)?", "id": "Random Access Memory." },
  { "en": "Siapa Komposer Musik Klasik Yang Tuli?", "id": "Ludwig Van Beethoven." },
  { "en": "Apa Bagian Terkecil Dari Suatu Unsur Kimia?", "id": "Atom." },
  { "en": "Apa Nama Ibukota Dari Negara Swedia?", "id": "Stockholm." },
  { "en": "Siapa Yang Menulis Epik 'Mahabharata' Dari India?", "id": "Resi Vyasa." },
  { "en": "Apa Nama Angin Lokal Di Cirebon Jawa Barat?", "id": "Angin Gending." },
  { "en": "Di Negara Mana Letak Kuil Parthenon?", "id": "Yunani." },
  { "en": "Siapakah Pemimpin Revolusi Bolshevik Di Rusia?", "id": "Vladimir Lenin." },
  { "en": "Apa Nama Proses Perubahan Gas Menjadi Cair?", "id": "Kondensasi (Pengembunan)." },
  { "en": "Siapa Yang Memerankan Karakter James Bond Pertama Kali?", "id": "Sean Connery." },
  { "en": "Apa Nama Samudra Yang Mengelilingi Benua Antartika?", "id": "Samudra Selatan." },
  { "en": "Apa Nama Satuan Dasar Kehidupan Makhluk Hidup?", "id": "Sel." },
  { "en": "Siapakah Bapak Pramuka Dunia?", "id": "Robert Baden-Powell." },
  { "en": "Apa Nama Ibukota Negara Korea Utara?", "id": "Pyongyang." },
  { "en": "Siapa Yang Menulis Buku '1984' Yang Terkenal?", "id": "George Orwell." },
  { "en": "Apa Nama Pegunungan Tertinggi Di Benua Eropa?", "id": "Pegunungan Kaukasus." },
  { "en": "Apa Kepanjangan Dari GPS (Global Positioning System)?", "id": "Global Positioning System." },
  { "en": "Siapa Presiden Indonesia Yang Ketiga?", "id": "Bacharuddin Jusuf Habibie." },
  { "en": "Apa Warna Primer Dalam Seni Rupa?", "id": "Merah Kuning Dan Biru." },
  { "en": "Apa Nama Terusan Yang Menghubungkan Atlantik Dan Pasifik?", "id": "Terusan Panama." },
  { "en": "Siapa Yang Menciptakan Karakter Komik Tintin?", "id": "Hergé." },
  { "en": "Apa Bahan Utama Pembuatan Kaca?", "id": "Pasir Silika." },
  { "en": "Apa Nama Ibu Kota Negara Mesir?", "id": "Kairo." },
  { "en": "Siapa Yang Mengembangkan Bahasa Pemrograman Python?", "id": "Guido Van Rossum." },
  { "en": "Apa Nama Pulau Terpadat Penduduknya Di Dunia?", "id": "Pulau Jawa." },
  { "en": "Siapa Yang Menemukan Sinar-X Secara Tidak Sengaja?", "id": "Wilhelm Röntgen." },
  { "en": "Apa Nama Mata Uang Uni Eropa?", "id": "Euro." },
  { "en": "Siapakah Tokoh Utama Dalam Epos Ramayana?", "id": "Rama Dan Sinta." },
  { "en": "Apa Nama Organisme Yang Dapat Membuat Makanan Sendiri?", "id": "Autotrof." },
  { "en": "Di Negara Manakah Letak Kota Petra?", "id": "Yordania." },
  { "en": "Siapa Yang Menyutradarai Film 'Jurassic Park'?", "id": "Steven Spielberg." },
  { "en": "Apa Nama Gaya Renang Paling Cepat?", "id": "Gaya Bebas (Crawl)." },
  { "en": "Apa Kepanjangan Dari UNESCO (United Nations Educational, Scientific and Cultural Organization)?", "id": "Organisasi Pendidikan Keilmuan Kebudayaan PBB." },
  { "en": "Siapa Penjelajah Portugis Pertama Yang Sampai India?", "id": "Vasco Da Gama." },
  { "en": "Apa Nama Ibukota Provinsi Kalimantan Timur?", "id": "Samarinda." },
  { "en": "Apa Nama Laut Terbesar Di Dunia?", "id": "Laut Filipina." },
  { "en": "Siapa Yang Dikenal Sebagai 'The King of Rock and Roll'?", "id": "Elvis Presley." },
  { "en": "Apa Nama Alat Pernapasan Pada Ikan?", "id": "Insang." },
  { "en": "Apa Nama Ibukota Negara Argentina?", "id": "Buenos Aires." },
  { "en": "Siapa Pelukis Aliran Surealisme Yang Terkenal?", "id": "Salvador Dalí." },
  { "en": "Berapa Jumlah Tulang Pada Orang Dewasa Normal?", "id": "Dua Ratus Enam Tulang." },
  { "en": "Apa Nama Perang Antara Athena Dan Sparta?", "id": "Perang Peloponnesia." },
  { "en": "Siapakah Pahlawan Wanita Yang Terlibat Pertempuran Surabaya?", "id": "Bung Tomo." },
  { "en": "Apa Sebutan Untuk Studi Tentang Cuaca?", "id": "Meteorologi." },
  { "en": "Apa Nama Ibukota Negara Selandia Baru?", "id": "Wellington." },
  { "en": "Siapa Yang Mempopulerkan Istilah 'Big Bang'?", "id": "Fred Hoyle." },
  { "en": "Apa Unsur Kimia Pembentuk Air Bersama Oksigen?", "id": "Hidrogen." },
  { "en": "Siapakah Pemimpin Legendaris Suku Indian Apache?", "id": "Geronimo." },
  { "en": "Apa Nama Tarian Perang Dari Suku Maori?", "id": "Haka." },
  { "en": "Apa Kepanjangan Dari PDF (Portable Document Format)?", "id": "Portable Document Format." },
  { "en": "Siapa Penulis Buku 'The Diary of a Young Girl'?", "id": "Anne Frank." },
  { "en": "Apa Nama Danau Terdalam Di Dunia?", "id": "Danau Baikal." },
  { "en": "Di Kota Manakah Markas Google Berada?", "id": "Mountain View, California." },
  { "en": "Siapakah Arsitek Dari Museum Louvre Pyramids?", "id": "I. M. Pei." },
  { "en": "Apa Nama Burung Terkecil Di Dunia?", "id": "Burung Kolibri Lebah." },
  { "en": "Apa Nama Ibukota Negara Afrika Selatan?", "id": "Pretoria (Eksekutif)." },
  { "en": "Siapa Yang Merumuskan Tiga Hukum Gerak?", "id": "Isaac Newton." },
  { "en": "Apa Nama Jembatan Yang Menghubungkan Surabaya Dan Madura?", "id": "Jembatan Suramadu." },
  { "en": "Siapa Pendiri Perusahaan Teknologi Microsoft?", "id": "Bill Gates Dan Paul Allen." },
  { "en": "Apa Nama Kereta Api Tercepat Di Jepang?", "id": "Shinkansen." },
  { "en": "Apa Nama Tumbuhan Yang Bisa Menjebak Serangga?", "id": "Kantong Semar." },
  { "en": "Siapakah Penulis Lagu 'Imagine' Yang Ikonik?", "id": "John Lennon." },
  { "en": "Apa Nama Gunung Berapi Tertinggi Di Jepang?", "id": "Gunung Fuji." },
  { "en": "Apa Nama Ibukota Negara Filipina?", "id": "Manila." },
  { "en": "Siapa Yang Dikenal Sebagai 'Bapak Sejarah'?", "id": "Herodotus." },
  { "en": "Apa Nama Gelar Untuk Pemimpin Tibet?", "id": "Dalai Lama." },
  { "en": "Apa Nama Stadion Sepak Bola Terbesar Di Dunia?", "id": "Stadion Rungrado 1 Mei." },
  { "en": "Apa Nama Ibukota Negara Portugal?", "id": "Lisbon." },
  { "en": "Siapa Filsuf Yunani Kuno Murid Dari Plato?", "id": "Aristoteles." },
  { "en": "Apa Nama Istana Kepresidenan Republik Indonesia?", "id": "Istana Merdeka." },
  { "en": "Unsur Kimia Apa Yang Membuat Balon Udara Mengapung?", "id": "Helium." },
  { "en": "Siapa Penulis Novel 'Don Quixote' Yang Terkenal?", "id": "Miguel De Cervantes." },
  { "en": "Apa Nama Alat Transportasi Air Khas Venesia?", "id": "Gondola." },
  { "en": "Di Negara Mana Letak Taj Mahal?", "id": "India." },
  { "en": "Siapakah Bapak Evolusi Dalam Sejarah Sains?", "id": "Charles Darwin." },
  { "en": "Apa Nama Samudra Terkecil Dan Terdangkal Dunia?", "id": "Samudra Arktik." },
  { "en": "Siapa Yang Menemukan Baterai Listrik Pertama Kali?", "id": "Alessandro Volta." },
  { "en": "Apa Nama Bahasa Resmi Negara Argentina?", "id": "Spanyol." },
  { "en": "Siapa Yang Dijuluki 'The Iron Lady'?", "id": "Margaret Thatcher." },
  { "en": "Apa Nama Pulau Terbesar Di Dunia?", "id": "Greenland." },
  { "en": "Apa Kepanjangan Dari sonar (Sound Navigation and Ranging)?", "id": "Sound Navigation And Ranging." },
  { "en": "Siapakah Presiden Pertama Amerika Serikat?", "id": "George Washington." },
  { "en": "Apa Nama Tarian Yang Berasal Dari Spanyol?", "id": "Flamenco." },
  { "en": "Apa Satuan Ukuran Untuk Intensitas Suara?", "id": "Desibel." },
  { "en": "Siapa Yang Membangun Tembok Besar Tiongkok?", "id": "Qin Shi Huang." },
  { "en": "Apa Nama Gurun Pasir Di Wilayah Afrika Selatan?", "id": "Gurun Kalahari." },
  { "en": "Apa Nama Ibukota Negara Belgia?", "id": "Brussels." },
  { "en": "Siapa Yang Menulis 'The Communist Manifesto'?", "id": "Karl Marx Dan Friedrich Engels." },
  { "en": "Apa Nama Pakaian Tradisional Pria Skotlandia?", "id": "Kilt." },
  { "en": "Di Mana Letak Tujuh Keajaiban Dunia Kuno Petra?", "id": "Yordania." },
  { "en": "Siapa Yang Menciptakan Karakter James Bond 007?", "id": "Ian Fleming." },
  { "en": "Apa Nama Proses Pemecahan Atom Berat?", "id": "Fisi Nuklir." },
  { "en": "Apa Nama Ibukota Provinsi Papua?", "id": "Jayapura." },
  { "en": "Siapa Jenderal Kartago Yang Melawan Roma?", "id": "Hannibal Barca." },
  { "en": "Apa Nama Mata Uang Resmi Negara Rusia?", "id": "Rubel." },
  { "en": "Siapa Yang Menemukan Struktur Heliks Ganda DNA?", "id": "Watson Dan Crick." },
  { "en": "Apa Sebutan Untuk Pusat Gempa Bumi?", "id": "Episentrum." },
  { "en": "Siapa Yang Melukis Karya 'The Last Supper'?", "id": "Leonardo Da Vinci." },
  { "en": "Apa Nama Benua Yang Paling Padat Penduduknya?", "id": "Asia." },
  { "en": "Apa Kepanjangan Dari scuba (Self-Contained Underwater Breathing Apparatus)?", "id": "Self-Contained Underwater Breathing Apparatus." },
  { "en": "Siapa Yang Menjadi Firaun Saat Eksodus Israel?", "id": "Ramesses II (Menurut Teori)." },
  { "en": "Apa Nama Gunung Berapi Di Selat Sunda?", "id": "Gunung Krakatau." },
  { "en": "Apa Nama Ibukota Dari Negara Finlandia?", "id": "Helsinki." },
  { "en": "Siapakah Pahlawan Nasional Dari Maluku?", "id": "Kapitan Pattimura." },
  { "en": "Apa Nama Alat Musik Petik Dari Hawaii?", "id": "Ukulele." },
  { "en": "Di Negara Mana Letak Angkor Wat?", "id": "Kamboja." },
  { "en": "Siapa Yang Menemukan Hukum Termodinamika?", "id": "Sadi Carnot." },
  { "en": "Apa Nama Unsur Kimia Dengan Simbol K?", "id": "Kalium." },
  { "en": "Siapa Yang Memimpin Ekspedisi Pertama Mengelilingi Bumi?", "id": "Ferdinand Magellan." },
  { "en": "Apa Nama Sungai Suci Bagi Umat Hindu India?", "id": "Sungai Gangga." },
  { "en": "Apa Judul Buku Suci Agama Islam?", "id": "Al-Qur'an." },
  { "en": "Siapa Yang Menciptakan Karakter Winnie The Pooh?", "id": "A. A. Milne." },
  { "en": "Apa Nama Ibukota Provinsi Aceh?", "id": "Banda Aceh." },
  { "en": "Apa Kepanjangan Dari laser (Light Amplification by Stimulated Emission of Radiation)?", "id": "Light Amplification By Stimulated Emission Of Radiation." },
  { "en": "Siapa Yang Memenangkan Perang Dunia Pertama?", "id": "Blok Sekutu (Entente)." },
  { "en": "Apa Nama Mamalia Laut Terbesar Di Dunia?", "id": "Paus Biru." },
  { "en": "Di Mana Letak Menara Miring Pisa?", "id": "Pisa, Italia." },
  { "en": "Siapakah Dewi Keadilan Dalam Mitologi Yunani?", "id": "Themis." },
  { "en": "Apa Nama Ibukota Negara Denmark?", "id": "Kopenhagen." },
  { "en": "Siapa Yang Menulis 'The Art of War'?", "id": "Sun Tzu." },
  { "en": "Apa Nama Batuan Yang Berasal Dari Magma?", "id": "Batuan Beku." },
  { "en": "Apa Nama Kekaisaran Yang Dipimpin Julius Caesar?", "id": "Republik Romawi." },
  { "en": "Siapakah Dewa Matahari Dalam Mitologi Mesir Kuno?", "id": "Ra." },
  { "en": "Apa Nama Jembatan Ikonik Di London Inggris?", "id": "Tower Bridge." },
  { "en": "Siapa Yang Menciptakan Tokoh Alice in Wonderland?", "id": "Lewis Carroll." },
  { "en": "Apa Nama Alat Untuk Mengukur Kecepatan Angin?", "id": "Anemometer." },
  { "en": "Apa Nama Organisasi Negara Pengekspor Minyak?", "id": "OPEC." },
  { "en": "Siapakah Arsitek Yang Merancang Kota Brasilia?", "id": "Oscar Niemeyer." },
  { "en": "Apa Nama Ibukota Negara Yunani?", "id": "Athena." },
  { "en": "Siapa Yang Menemukan Gelombang Radio Pertama Kali?", "id": "Heinrich Hertz." },
  { "en": "Apa Bagian Otak Yang Mengatur Keseimbangan?", "id": "Otak Kecil (Cerebellum)." },
  { "en": "Siapa Yang Memerintah Kerajaan Inggris Paling Lama?", "id": "Ratu Elizabeth II." },
  { "en": "Apa Nama Ibukota Negara Irlandia?", "id": "Dublin." },
  { "en": "Apa Kepanjangan Dari HTML (HyperText Markup Language)?", "id": "HyperText Markup Language." },
  { "en": "Siapa Yang Melukis 'The Persistence of Memory'?", "id": "Salvador Dalí." },
  { "en": "Apa Nama Senjata Tradisional Khas Suku Dayak?", "id": "Mandau." },
  { "en": "Di Mana Letak Pulau Paskah (Easter Island)?", "id": "Chili." },
  { "en": "Siapakah Bapak Kedokteran Modern?", "id": "Hippocrates." },
  { "en": "Apa Nama Ibukota Negara Norwegia?", "id": "Oslo." },
  { "en": "Siapa Yang Menulis 'The Lord of the Rings'?", "id": "J. R. R. Tolkien." },
  { "en": "Apa Nama Selat Yang Memisahkan Inggris Dan Perancis?", "id": "Selat Inggris." },
  { "en": "Siapakah Penemu Benua Australia Secara Resmi?", "id": "James Cook." },
  { "en": "Apa Nama Hewan Nasional Negara Tiongkok?", "id": "Panda Raksasa." },
  { "en": "Siapa Yang Menciptakan Bahasa Pemrograman Java?", "id": "James Gosling." },
  { "en": "Apa Nama Ibukota Provinsi Riau?", "id": "Pekanbaru." },
  { "en": "Apa Nama Proses Penggabungan Inti Atom Ringan?", "id": "Fusi Nuklir." },
  { "en": "Siapa Yang Menjadi Kaisar Jepang Saat Perang Dunia II?", "id": "Kaisar Hirohito." },
  { "en": "Apa Nama Lautan Terhangat Di Dunia?", "id": "Samudra Hindia." },
  { "en": "Apa Kepanjangan Dari GIF (Graphics Interchange Format)?", "id": "Graphics Interchange Format." },
  { "en": "Siapakah Penulis Naskah Drama 'Hamlet'?", "id": "William Shakespeare." },
  { "en": "Apa Nama Istana Tempat Tinggal Raja Thailand?", "id": "Grand Palace." },
  { "en": "Di Mana Lokasi Pertempuran Waterloo Yang Terkenal?", "id": "Belgia." },
  { "en": "Siapa Yang Menemukan Telepon Genggam Pertama?", "id": "Martin Cooper." },
  { "en": "Apa Nama Gurun Terkering Di Dunia?", "id": "Gurun Atacama." },
  { "en": "Siapakah Dewa Kematian Dalam Mitologi Yunani?", "id": "Hades." },
  { "en": "Apa Nama Ibukota Negara Polandia?", "id": "Warsawa." },
  { "en": "Siapa Yang Mengemukakan Hukum Planet-Planet?", "id": "Johannes Kepler." },
  { "en": "Apa Nama Komponen Darah Untuk Pembekuan?", "id": "Trombosit." },
  { "en": "Apa Nama Perang Saudara Di Amerika Serikat?", "id": "Perang Sipil Amerika." },
  { "en": "Siapakah Pendiri Kerajaan Majapahit Di Indonesia?", "id": "Raden Wijaya." },
  { "en": "Apa Nama Makanan Khas Jepang Dari Nasi Ikan?", "id": "Sushi." },
  { "en": "Apa Nama Ibukota Negara Austria?", "id": "Wina." },
  { "en": "Siapa Yang Menciptakan Karakter Peter Pan?", "id": "J. M. Barrie." },
  { "en": "Apa Nama Galaksi Tempat Tata Surya Kita Berada?", "id": "Galaksi Bima Sakti." },
  { "en": "Siapa Yang Merancang Bendera Merah Putih Indonesia?", "id": "Fatmawati Soekarno." },
  { "en": "Apa Nama Alat Musik Tradisional Dari Irlandia?", "id": "Harpa." },
  { "en": "Apa Nama Ibukota Negara Hungaria?", "id": "Budapest." },
  { "en": "Apa Nama Ibukota Negara Republik Ceko?", "id": "Praha." },
  { "en": "Siapa Yang Melukis 'The Birth of Venus'?", "id": "Sandro Botticelli." },
  { "en": "Apa Nama Hormon Yang Mengatur Kadar Gula Darah?", "id": "Insulin." },
  { "en": "Siapakah Penulis 'The Chronicles of Narnia'?", "id": "C. S. Lewis." },
  { "en": "Apa Kepanjangan Dari VPN (Virtual Private Network)?", "id": "Virtual Private Network." },
  { "en": "Apa Nama Pakaian Tradisional Wanita Jepang?", "id": "Kimono." },
  { "en": "Di Negara Mana Letak Tikal, Reruntuhan Suku Maya?", "id": "Guatemala." },
  { "en": "Siapakah Bapak Taksonomi Modern?", "id": "Carolus Linnaeus." },
  { "en": "Apa Nama Palung Laut Terdalam Di Dunia?", "id": "Palung Mariana." },
  { "en": "Siapa Yang Menemukan Hukum Elektromagnetisme?", "id": "James Clerk Maxwell." },
  { "en": "Apa Nama Ibukota Provinsi Kalimantan Tengah?", "id": "Palangka Raya." },
  { "en": "Siapakah Ratu Mesir Yang Membangun Deir el-Bahari?", "id": "Hatshepsut." },
  { "en": "Apa Nama Mata Uang Resmi Negara Brasil?", "id": "Real Brasil." },
  { "en": "Siapa Yang Menciptakan Karakter Dracula?", "id": "Bram Stoker." },
  { "en": "Apa Sebutan Untuk Studi Tentang Serangga?", "id": "Entomologi." },
  { "en": "Apa Nama Ibu Kota Negara Maroko?", "id": "Rabat." },
  { "en": "Siapakah Arsitek Menara Eiffel Di Paris?", "id": "Gustave Eiffel." },
  { "en": "Apa Nama Skala Untuk Mengukur Kekuatan Gempa?", "id": "Skala Richter." },
  { "en": "Di Mana Letak Tembok Hadrian Yang Bersejarah?", "id": "Inggris." },
  { "en": "Siapakah Dewa Seni Dan Musik Mitologi Yunani?", "id": "Apollo." },
  { "en": "Apa Nama Senjata Tradisional Masyarakat Jawa?", "id": "Keris." },
  { "en": "Siapa Yang Menemukan Angka Nol (Konsep Modern)?", "id": "Brahmagupta (India)." },
  { "en": "Apa Nama Ibu Kota Negara Thailand?", "id": "Bangkok." },
  { "en": "Apa Kepanjangan Dari ROM (Read-Only Memory)?", "id": "Read-Only Memory." },
  { "en": "Siapa Yang Menulis Buku 'A Brief History of Time'?", "id": "Stephen Hawking." },
  { "en": "Apa Nama Titik Tertinggi Di Benua Afrika?", "id": "Gunung Kilimanjaro." },
  { "en": "Siapa Pelaut Yang Namanya Dipakai Untuk Benua Amerika?", "id": "Amerigo Vespucci." },
  { "en": "Apa Unsur Kimia Yang Paling Umum Di Alam Semesta?", "id": "Hidrogen." },
  { "en": "Di Negara Mana Letak Kremlin Moskow?", "id": "Rusia." },
  { "en": "Siapakah Bapak Kedokteran Indonesia?", "id": "Tjipto Mangoenkoesoemo." },
  { "en": "Apa Nama Ibukota Negara Chili?", "id": "Santiago." },
  { "en": "Siapa Yang Menulis Musik Untuk Balet 'The Nutcracker'?", "id": "Pyotr Ilyich Tchaikovsky." },
  { "en": "Apa Nama Proses Tumbuhan Kehilangan Air Melalui Daun?", "id": "Transpirasi." },
  { "en": "Siapakah Pemimpin Kuba Selama Krisis Misil Kuba?", "id": "Fidel Castro." },
  { "en": "Apa Nama Taman Nasional Tertua Di Dunia?", "id": "Taman Nasional Yellowstone." },
  { "en": "Siapa Yang Menciptakan Karakter Moby Dick?", "id": "Herman Melville." },
  { "en": "Apa Nama Ibukota Negara Kolombia?", "id": "Bogotá." },
  { "en": "Apa Unsur Kimia Dengan Simbol Ag?", "id": "Perak (Argentum)." },
  { "en": "Siapa Yang Melukis Karya 'Girl with a Pearl Earring'?", "id": "Johannes Vermeer." },
  { "en": "Apa Nama Ibukota Provinsi Sulawesi Utara?", "id": "Manado." },
  { "en": "Siapakah Bapak Sosiologi Modern?", "id": "Émile Durkheim." },
  { "en": "Apa Nama Satuan Ukuran Untuk Energi?", "id": "Joule." },
  { "en": "Siapa Yang Memerintahkan Pembangunan Hagia Sophia?", "id": "Kaisar Yustinianus I." },
  { "en": "Apa Nama Makanan Pokok Sebagian Besar Negara Asia?", "id": "Nasi." },
  { "en": "Apa Kepanjangan Dari Wi-Fi (Wireless Fidelity)?", "id": "Wireless Fidelity (Meskipun Diperdebatkan)." },
  { "en": "Siapa Yang Menulis 'The Adventures of Tom Sawyer'?", "id": "Mark Twain." },
  { "en": "Apa Nama Gurun Terbesar Di Australia?", "id": "Gurun Victoria Besar." },
  { "en": "Di Benua Mana Letak Sungai Volga?", "id": "Eropa." },
  { "en": "Siapa Yang Menciptakan Bahasa Pemrograman C++?", "id": "Bjarne Stroustrup." },
  { "en": "Apa Nama Ibu Kota Negara Peru?", "id": "Lima." },
  { "en": "Siapa Yang Dijuluki 'Bapak Sejarah Amerika'?", "id": "William Bradford." },
  { "en": "Apa Nama Cabang Matematika Tentang Segitiga?", "id": "Trigonometri." },
  { "en": "Di Manakah Lokasi Pertempuran Gettysburg?", "id": "Pennsylvania, Amerika Serikat." },
  { "en": "Siapakah Dewa Dunia Bawah Dalam Mitologi Mesir?", "id": "Osiris." },
  { "en": "Apa Nama Laut Yang Terkurung Daratan Di Asia Tengah?", "id": "Laut Kaspia." },
  { "en": "Siapa Yang Menulis 'Gulliver's Travels'?", "id": "Jonathan Swift." },
  { "en": "Apa Nama Ibu Kota Negara Nigeria?", "id": "Abuja." },
  { "en": "Siapakah Penemu Mesin Cetak Modern?", "id": "Johannes Gutenberg." },
  { "en": "Apa Sebutan Untuk Studi Tentang Burung?", "id": "Ornitologi." },
  { "en": "Siapakah Kaisar Romawi Yang Memeluk Kristen?", "id": "Konstantinus Agung." },
  { "en": "Apa Nama Alat Musik Gesek Terkecil?", "id": "Biola." },
  { "en": "Di Negara Mana Letak Pegunungan Alpen?", "id": "Beberapa Negara Eropa." },
  { "en": "Siapa Yang Mengemukakan Prinsip Ketidakpastian?", "id": "Werner Heisenberg." },
  { "en": "Apa Nama Ibukota Provinsi Nusa Tenggara Barat?", "id": "Mataram." },
  { "en": "Siapakah Penulis Lagu Kebangsaan Amerika Serikat?", "id": "Francis Scott Key." },
  { "en": "Apa Nama Seni Melipat Kertas Dari Jepang?", "id": "Origami." },
  { "en": "Apa Nama Perjanjian Yang Mengakhiri Perang Dunia I?", "id": "Perjanjian Versailles." },
  { "en": "Siapa Sutradara Film 'Pulp Fiction' Dan 'Kill Bill'?", "id": "Quentin Tarantino." },
  { "en": "Apa Nama Ibukota Negara Arab Saudi?", "id": "Riyadh." },
  { "en": "Apa Kepanjangan Dari WWW (World Wide Web)?", "id": "World Wide Web." },
  { "en": "Siapakah Bapak Psikologi Analitis?", "id": "Carl Jung." },
  { "en": "Apa Nama Bintang Paling Terang Di Langit Malam?", "id": "Sirius." },
  { "en": "Di Negara Mana Letak Kota Kuno Pompeii?", "id": "Italia." },
  { "en": "Siapa Yang Menulis Opera 'The Magic Flute'?", "id": "Wolfgang Amadeus Mozart." },
  { "en": "Apa Nama Bagian Bunga Yang Menghasilkan Serbuk Sari?", "id": "Benang Sari." },
  { "en": "Apa Nama Ibukota Negara Iran?", "id": "Teheran." },
  { "en": "Siapa Yang Dijuluki 'The Maid of Orléans'?", "id": "Joan Of Arc." },
  { "en": "Apa Nama Mata Uang Resmi Negara India?", "id": "Rupee India." },
  { "en": "Siapakah Penemu Teleskop Reflektor Pertama?", "id": "Isaac Newton." },
  { "en": "Apa Nama Alat Untuk Mengukur Kelembaban Udara?", "id": "Higrometer." },
  { "en": "Siapa Yang Melukis Karya 'American Gothic'?", "id": "Grant Wood." },
  { "en": "Apa Nama Ibukota Negara Pakistan?", "id": "Islamabad." },
  { "en": "Siapakah Bapak Tabel Periodik Modern?", "id": "Dmitri Mendeleev." },
  { "en": "Apa Nama Gletser Terbesar Di Dunia?", "id": "Gletser Lambert-Fisher." },
  { "en": "Di Benua Mana Letak Sungai Kongo?", "id": "Afrika." },
  { "en": "Siapa Yang Menulis 'The Little Prince'?", "id": "Antoine De Saint-Exupéry." },
  { "en": "Apa Nama Ibukota Provinsi Maluku?", "id": "Ambon." },
  { "en": "Apa Nama Perang Terpanjang Dalam Sejarah Inggris?", "id": "Perang Seratus Tahun." },
  { "en": "Siapa Yang Dijuluki 'Bapak Filsafat Barat'?", "id": "Socrates." },
  { "en": "Apa Nama Satuan Untuk Mengukur Hambatan Listrik?", "id": "Ohm." },
  { "en": "Siapakah Pahlawan Kemerdekaan Amerika Latin?", "id": "Simón Bolívar." },
  { "en": "Apa Nama Tarian Tradisional Dari Argentina?", "id": "Tango." },
  { "en": "Apa Nama Ibukota Negara Israel?", "id": "Yerusalem." },
  { "en": "Siapa Yang Menemukan Radioaktivitas?", "id": "Henri Becquerel." },
  { "en": "Apa Nama Lapisan Atmosfer Tempat Cuaca Terjadi?", "id": "Troposfer." },
  { "en": "Siapakah Pendiri Dinasti Mughal Di India?", "id": "Babur." },
  { "en": "Apa Nama Ibukota Negara Mesir?", "id": "Kairo." },
  { "en": "Siapa Yang Menulis Drama 'Death of a Salesman'?", "id": "Arthur Miller." },
  { "en": "Apa Nama Ibukota Negara Rumania?", "id": "Bukares." },
  { "en": "Siapa Yang Menulis Novel 'Frankenstein'?", "id": "Mary Shelley." },
  { "en": "Apa Sebutan Untuk Studi Tentang Jamur?", "id": "Mikologi." },
  { "en": "Siapakah Ratu Terakhir Monarki Hawaii?", "id": "Liliʻuokalani." },
  { "en": "Apa Kepanjangan Dari SSID (Service Set Identifier)?", "id": "Service Set Identifier." },
  { "en": "Di Negara Manakah Letak Kota Kuno Carthage?", "id": "Tunisia." },
  { "en": "Siapa Yang Mengembangkan Vaksin Rabies Dan Pasteurisasi?", "id": "Louis Pasteur." },
  { "en": "Apa Nama Garis Lintang Paling Utara?", "id": "Lingkar Arktik." },
  { "en": "Apa Nama Mata Uang Resmi Negara Turki?", "id": "Lira Turki." },
  { "en": "Siapa Yang Menulis Dan Mengarahkan Film 'Parasite'?", "id": "Bong Joon-ho." },
  { "en": "Apa Nama Ibukota Provinsi Bengkulu?", "id": "Bengkulu." },
  { "en": "Siapakah Penjelajah Viking Pertama Yang Mencapai Amerika?", "id": "Leif Erikson." },
  { "en": "Apa Gas Yang Memberi Warna Merah Pada Planet Mars?", "id": "Oksida Besi (Karat)." },
  { "en": "Di Kota Manakah Markas Besar PBB (Perserikatan Bangsa-Bangsa)?", "id": "New York." },
  { "en": "Siapa Yang Menulis 'The Republic' Dan 'Apology'?", "id": "Plato." },
  { "en": "Apa Nama Ibu Kota Negara Hungaria?", "id": "Budapest." },
  { "en": "Siapakah Bapak Revolusi Industri?", "id": "Richard Arkwright (Dianggap)." },
  { "en": "Apa Unsur Kimia Dengan Nomor Atom 1?", "id": "Hidrogen." },
  { "en": "Apa Nama Jembatan Gantung Tertua Di Dunia?", "id": "Jembatan Menai." },
  { "en": "Siapa Komposer Yang Menciptakan 'The Four Seasons'?", "id": "Antonio Vivaldi." },
  { "en": "Apa Nama Ibu Kota Negara Kuba?", "id": "Havana." },
  { "en": "Siapa Pemimpin Revolusi Prancis Yang Terkenal?", "id": "Maximilien Robespierre." },
  { "en": "Apa Nama Lapisan Tengah Struktur Bumi?", "id": "Mantel Bumi." },
  { "en": "Apa Kepanjangan Dari JPEG (Joint Photographic Experts Group)?", "id": "Joint Photographic Experts Group." },
  { "en": "Siapa Yang Menulis Novel 'One Hundred Years of Solitude'?", "id": "Gabriel García Márquez." },
  { "en": "Apa Nama Pegunungan Yang Memisahkan Eropa Dan Asia?", "id": "Pegunungan Ural." },
  { "en": "Siapa Yang Pertama Kali Mengamati Sel Menggunakan Mikroskop?", "id": "Robert Hooke." },
  { "en": "Apa Nama Ibu Kota Negara Austria?", "id": "Wina." },
  { "en": "Apa Sebutan Untuk Studi Tentang Masyarakat?", "id": "Sosiologi." },
  { "en": "Siapa Yang Dikenal Sebagai 'Bapak Geometri'?", "id": "Euclid." },
  { "en": "Apa Nama Ibu Kota Provinsi Jambi?", "id": "Jambi." },
  { "en": "Siapa Yang Menulis Musik Film 'Star Wars'?", "id": "John Williams." },
  { "en": "Apa Nama Proses Perubahan Zat Padat Menjadi Gas?", "id": "Menyublim (Sublimasi)." },
  { "en": "Siapakah Kaisar Romawi Yang Memecah Kekaisaran?", "id": "Diocletian." },
  { "en": "Apa Nama Taman Laut Terkenal Di Sulawesi Utara?", "id": "Taman Nasional Bunaken." },
  { "en": "Siapa Yang Menulis Novel 'The Great Gatsby'?", "id": "F. Scott Fitzgerald." },
  { "en": "Apa Nama Ibukota Negara Ekuador?", "id": "Quito." },
  { "en": "Apa Simbol Kimia Untuk Unsur Timbal?", "id": "Pb (Plumbum)." },
  { "en": "Siapa Yang Melukis Karya 'The Scream'?", "id": "Edvard Munch." },
  { "en": "Apa Nama Ibukota Negara Kamboja?", "id": "Phnom Penh." },
  { "en": "Siapakah Bapak Psikologi Pertama Kali?", "id": "Wilhelm Wundt." },
  { "en": "Apa Nama Satuan Ukuran Untuk Frekuensi?", "id": "Hertz." },
  { "en": "Siapa Yang Memimpin Pasukan Sparta Di Pertempuran Thermopylae?", "id": "Raja Leonidas I." },
  { "en": "Apa Nama Makanan Khas Korea Dari Sawi Fermentasi?", "id": "Kimchi." },
  { "en": "Apa Kepanjangan Dari LAN (Local Area Network)?", "id": "Local Area Network." },
  { "en": "Siapa Yang Menulis 'The Catcher in the Rye'?", "id": "J. D. Salinger." },
  { "en": "Apa Nama Gurun Berbatu Di Israel Selatan?", "id": "Gurun Negev." },
  { "en": "Di Benua Mana Letak Sungai Mekong?", "id": "Asia." },
  { "en": "Siapa Yang Menciptakan Bahasa Pemrograman Pascal?", "id": "Niklaus Wirth." },
  { "en": "Apa Nama Ibukota Negara Uruguay?", "id": "Montevideo." },
  { "en": "Siapakah Penemu Mesin Diesel?", "id": "Rudolf Diesel." },
  { "en": "Apa Nama Cabang Biologi Tentang Pewarisan Sifat?", "id": "Genetika." },
  { "en": "Di Manakah Olimpiade Kuno Pertama Kali Diadakan?", "id": "Olympia, Yunani." },
  { "en": "Siapakah Dewa Perdagangan Dan Perjalanan Mitologi Romawi?", "id": "Merkurius." },
  { "en": "Apa Nama Laut Pedalaman Terbesar Di Dunia?", "id": "Laut Kaspia." },
  { "en": "Siapa Yang Menulis 'The Odyssey' Dan 'The Iliad'?", "id": "Homer." },
  { "en": "Apa Nama Ibukota Negara Venezuela?", "id": "Caracas." },
  { "en": "Siapakah Penemu Partikel Elektron?", "id": "J. J. Thomson." },
  { "en": "Apa Sebutan Untuk Studi Tentang Batuan?", "id": "Petrologi." },
  { "en": "Siapakah Ratu Inggris Pada Zaman Shakespeare?", "id": "Ratu Elizabeth I." },
  { "en": "Apa Nama Alat Musik Tiup Dari Australia?", "id": "Didgeridoo." },
  { "en": "Di Negara Mana Letak Dataran Tinggi Tibet?", "id": "Tiongkok." },
  { "en": "Siapa Yang Mengembangkan Teori Kuantum Pertama?", "id": "Max Planck." },
  { "en": "Apa Nama Ibukota Provinsi Gorontalo?", "id": "Gorontalo." },
  { "en": "Siapakah Presiden Amerika Serikat Selama Perang Sipil?", "id": "Abraham Lincoln." },
  { "en": "Apa Nama Seni Bela Diri Asal Brasil?", "id": "Capoeira." },
  { "en": "Apa Nama Perang Antara Inggris Dan Tiongkok Abad 19?", "id": "Perang Candu." },
  { "en": "Siapa Sutradara Film 'The Godfather'?", "id": "Francis Ford Coppola." },
  { "en": "Apa Nama Ibukota Negara Aljazair?", "id": "Aljir." },
  { "en": "Apa Kepanjangan Dari ISBN (International Standard Book Number)?", "id": "International Standard Book Number." },
  { "en": "Siapakah Bapak Psikoanalisis?", "id": "Sigmund Freud." },
  { "en": "Apa Nama Galaksi Terdekat Dari Bima Sakti?", "id": "Galaksi Andromeda." },
  { "en": "Di Negara Mana Letak Kota Dubai?", "id": "Uni Emirat Arab." },
  { "en": "Siapa Yang Menulis Opera 'Carmen'?", "id": "Georges Bizet." },
  { "en": "Apa Nama Pigmen Hijau Pada Tumbuhan?", "id": "Klorofil." },
  { "en": "Apa Nama Ibukota Negara Ethiopia?", "id": "Addis Ababa." },
  { "en": "Siapa Yang Dijuluki 'Sang Penakluk' Dari Normandia?", "id": "William Sang Penakluk." },
  { "en": "Apa Nama Mata Uang Resmi Negara Afrika Selatan?", "id": "Rand." },
  { "en": "Siapakah Penemu Partikel Neutron?", "id": "James Chadwick." },
  { "en": "Apa Nama Alat Untuk Mengukur Curah Hujan?", "id": "Ombrometer." },
  { "en": "Siapa Yang Melukis 'The Garden of Earthly Delights'?", "id": "Hieronymus Bosch." },
  { "en": "Apa Nama Ibukota Negara Bangladesh?", "id": "Dhaka." },
  { "en": "Siapakah Bapak Ekonomi Modern?", "id": "Adam Smith." },
  { "en": "Apa Nama Danau Air Tawar Terbesar Di Dunia?", "id": "Danau Superior." },
  { "en": "Di Benua Mana Letak Air Terjun Victoria?", "id": "Afrika." },
  { "en": "Siapa Yang Menulis Novel 'Brave New World'?", "id": "Aldous Huxley." },
  { "en": "Apa Nama Ibukota Provinsi Kepulauan Riau?", "id": "Tanjungpinang." },
  { "en": "Apa Nama Perang Antara Roma Dan Kartago?", "id": "Perang Punisia." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Humanisme?", "id": "Francesco Petrarca." },
  { "en": "Apa Nama Satuan Untuk Mengukur Tekanan?", "id": "Pascal." },
  { "en": "Siapakah Pahlawan Nasional Yang Membuat Film 'Darah Dan Doa'?", "id": "Usmar Ismail." },
  { "en": "Apa Nama Tarian Kipas Tradisional Dari Korea?", "id": "Buchaechum." },
  { "en": "Apa Nama Ibukota Negara Kenya?", "id": "Nairobi." },
  { "en": "Siapa Yang Mengajukan Teori Pergeseran Benua?", "id": "Alfred Wegener." },
  { "en": "Apa Nama Lapisan Terluar Matahari?", "id": "Korona." },
  { "en": "Siapakah Pendiri Kekaisaran Persia Pertama?", "id": "Koresh Agung." },
  { "en": "Apa Nama Ibukota Negara Islandia?", "id": "Reykjavik." },
  { "en": "Siapa Yang Menulis 'The Divine Comedy'?", "id": "Dante Alighieri." },
  { "en": "Apa Nama Ibukota Negara Ghana?", "id": "Accra." },
  { "en": "Siapa Yang Menulis Novel 'Wuthering Heights'?", "id": "Emily Brontë." },
  { "en": "Apa Nama Proses Pemisahan Campuran Berdasarkan Titik Didih?", "id": "Distilasi." },
  { "en": "Siapakah Pendiri Perusahaan Teknologi Apple?", "id": "Steve Jobs, Steve Wozniak, Ronald Wayne." },
  { "en": "Apa Kepanjangan Dari API (Application Programming Interface)?", "id": "Application Programming Interface." },
  { "en": "Di Negara Mana Letak Tugu Kemenangan Brandenburg Gate?", "id": "Jerman." },
  { "en": "Siapa Ilmuwan Wanita Yang Menemukan Radium Dan Polonium?", "id": "Marie Curie." },
  { "en": "Apa Nama Garis Lintang Paling Selatan?", "id": "Lingkar Antartika." },
  { "en": "Apa Nama Mata Uang Resmi Negara Meksiko?", "id": "Peso Meksiko." },
  { "en": "Siapa Sutradara Film '2001: A Space Odyssey'?", "id": "Stanley Kubrick." },
  { "en": "Apa Nama Ibukota Provinsi Kalimantan Selatan?", "id": "Banjarbaru." },
  { "en": "Siapakah Conquistador Spanyol Yang Menaklukkan Kerajaan Aztec?", "id": "Hernán Cortés." },
  { "en": "Apa Nama Planet Terbesar Di Tata Surya Kita?", "id": "Jupiter." },
  { "en": "Di Kota Manakah Markas NATO (North Atlantic Treaty Organization)?", "id": "Brussels, Belgia." },
  { "en": "Siapa Yang Menulis Risalah Politik 'The Prince'?", "id": "Niccolò Machiavelli." },
  { "en": "Apa Nama Ibukota Negara Qatar?", "id": "Doha." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Penerbangan Modern?", "id": "George Cayley." },
  { "en": "Apa Unsur Kimia Dengan Simbol W?", "id": "Tungsten (Wolfram)." },
  { "en": "Apa Nama Patung Yunani Kuno Tanpa Lengan?", "id": "Venus De Milo." },
  { "en": "Siapa Komposer Yang Menciptakan 'Ride of the Valkyries'?", "id": "Richard Wagner." },
  { "en": "Apa Nama Ibukota Negara Uni Emirat Arab?", "id": "Abu Dhabi." },
  { "en": "Siapa Yang Memimpin Revolusi Kemerdekaan Amerika Serikat?", "id": "George Washington." },
  { "en": "Apa Nama Inti Pusat Dari Sebuah Atom?", "id": "Nukleus." },
  { "en": "Apa Kepanjangan Dari DNS (Domain Name System)?", "id": "Domain Name System." },
  { "en": "Siapa Yang Menulis Novel 'Crime and Punishment'?", "id": "Fyodor Dostoevsky." },
  { "en": "Apa Nama Pegunungan Terpanjang Di Dunia?", "id": "Pegunungan Andes." },
  { "en": "Siapa Yang Mengemukakan Hukum Kekekalan Energi?", "id": "James Prescott Joule." },
  { "en": "Apa Nama Ibukota Negara Panama?", "id": "Panama City." },
  { "en": "Apa Sebutan Untuk Studi Tentang Bahasa?", "id": "Linguistik." },
  { "en": "Siapakah Bapak Filsafat Modern?", "id": "René Descartes." },
  { "en": "Apa Nama Ibukota Provinsi Sulawesi Tenggara?", "id": "Kendari." },
  { "en": "Siapa Yang Menyutradarai Film 'Spirited Away'?", "id": "Hayao Miyazaki." },
  { "en": "Apa Nama Proses Perubahan Wujud Dari Cair Ke Padat?", "id": "Membeku." },
  { "en": "Siapakah Firaun Yang Membangun Piramida Agung Giza?", "id": "Khufu." },
  { "en": "Apa Nama Taman Nasional Di Ujung Barat Pulau Jawa?", "id": "Taman Nasional Ujung Kulon." },
  { "en": "Siapa Yang Menulis Novel 'Fahrenheit 451'?", "id": "Ray Bradbury." },
  { "en": "Apa Nama Ibukota Negara Aljazair?", "id": "Aljir." },
  { "en": "Apa Simbol Kimia Untuk Raksa Atau Merkuri?", "id": "Hg (Hydrargyrum)." },
  { "en": "Siapa Yang Memahat Patung 'David' Yang Terkenal?", "id": "Michelangelo." },
  { "en": "Apa Nama Ibukota Negara Guatemala?", "id": "Guatemala City." },
  { "en": "Siapakah Bapak Psikologi Behaviorisme?", "id": "John B. Watson." },
  { "en": "Apa Nama Satuan Ukuran Untuk Daya Listrik?", "id": "Watt." },
  { "en": "Siapa Yang Memimpin Perang Salib Ketiga Dari Inggris?", "id": "Raja Richard I." },
  { "en": "Apa Nama Hidangan Nasi Khas Dari Spanyol?", "id": "Paella." },
  { "en": "Apa Kepanjangan Dari IP (Internet Protocol)?", "id": "Internet Protocol." },
  { "en": "Siapa Yang Menulis Novel 'War and Peace'?", "id": "Leo Tolstoy." },
  { "en": "Apa Nama Gurun Dingin Terbesar Di Asia?", "id": "Gurun Gobi." },
  { "en": "Di Benua Mana Letak Sungai Danube?", "id": "Eropa." },
  { "en": "Siapa Yang Menciptakan Bahasa Pemrograman Perl?", "id": "Larry Wall." },
  { "en": "Apa Nama Ibukota Negara Bolivia?", "id": "Sucre (Konstitusional)." },
  { "en": "Siapakah Penemu Penisilin?", "id": "Alexander Fleming." },
  { "en": "Apa Nama Cabang Fisika Tentang Gerak Dan Gaya?", "id": "Mekanika." },
  { "en": "Di Manakah Pertempuran Hastings Terjadi Pada 1066?", "id": "Inggris." },
  { "en": "Siapakah Dewa Anggur Dan Pesta Mitologi Yunani?", "id": "Dionysus." },
  { "en": "Apa Nama Laut Yang Berbatasan Dengan Israel Dan Yordania?", "id": "Laut Mati." },
  { "en": "Siapa Yang Menulis 'The Canterbury Tales'?", "id": "Geoffrey Chaucer." },
  { "en": "Apa Nama Ibukota Negara Paraguay?", "id": "Asunción." },
  { "en": "Siapakah Penemu Partikel Proton?", "id": "Ernest Rutherford." },
  { "en": "Apa Sebutan Untuk Studi Tentang Racun?", "id": "Toksikologi." },
  { "en": "Siapakah Raja Babilonia Yang Membuat Kode Hukum?", "id": "Hammurabi." },
  { "en": "Apa Nama Alat Musik Petik Tradisional Jepang?", "id": "Koto." },
  { "en": "Di Negara Mana Letak Pegunungan Himalaya?", "id": "Beberapa Negara Asia." },
  { "en": "Siapa Yang Mengembangkan Teori Elektrodinamika Kuantum?", "id": "Richard Feynman." },
  { "en": "Apa Nama Ibukota Provinsi Kalimantan Utara?", "id": "Tanjung Selor." },
  { "en": "Siapakah Presiden Amerika Serikat Ke-26?", "id": "Theodore Roosevelt." },
  { "en": "Apa Nama Seni Bela Diri Tanpa Senjata Dari Jepang?", "id": "Karate." },
  { "en": "Apa Nama Perjanjian Damai Antara Mesir Dan Israel?", "id": "Perjanjian Camp David." },
  { "en": "Siapa Sutradara Film 'Citizen Kane'?", "id": "Orson Welles." },
  { "en": "Apa Nama Ibukota Negara Tanzania?", "id": "Dodoma." },
  { "en": "Apa Kepanjangan Dari ASCII (American Standard Code for Information Interchange)?", "id": "American Standard Code For Information Interchange." },
  { "en": "Siapakah Bapak Liberalisme Klasik?", "id": "John Locke." },
  { "en": "Apa Nama Bintang Terdekat Dengan Tata Surya?", "id": "Proxima Centauri." },
  { "en": "Di Negara Mana Letak Stonehenge?", "id": "Inggris." },
  { "en": "Siapa Yang Menulis Opera 'The Barber of Seville'?", "id": "Gioachino Rossini." },
  { "en": "Apa Nama Jaringan Pembuluh Darah Terkecil?", "id": "Kapiler." },
  { "en": "Apa Nama Ibukota Negara Uganda?", "id": "Kampala." },
  { "en": "Siapa Yang Dijuluki 'Bapak Turki Modern'?", "id": "Mustafa Kemal Atatürk." },
  { "en": "Apa Nama Mata Uang Resmi Negara Thailand?", "id": "Baht." },
  { "en": "Siapakah Penemu Generator Listrik?", "id": "Michael Faraday." },
  { "en": "Apa Nama Alat Untuk Mengukur Kekeruhan Air?", "id": "Turbidimeter." },
  { "en": "Siapa Yang Melukis Karya 'Guernica'?", "id": "Pablo Picasso." },
  { "en": "Apa Nama Ibukota Negara Afghanistan?", "id": "Kabul." },
  { "en": "Siapakah Bapak Metode Ilmiah Modern?", "id": "Galileo Galilei." },
  { "en": "Apa Nama Danau Terbesar Di Benua Afrika?", "id": "Danau Victoria." },
  { "en": "Di Benua Mana Letak Sungai Rhine?", "id": "Eropa." },
  { "en": "Siapa Yang Menulis Novel 'Moby Dick'?", "id": "Herman Melville." },
  { "en": "Apa Nama Ibukota Provinsi Papua Barat?", "id": "Manokwari." },
  { "en": "Apa Nama Perang Antara Yunani Dan Persia?", "id": "Perang Yunani-Persia." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Kapitalisme Modern?", "id": "Adam Smith." },
  { "en": "Apa Nama Satuan Untuk Mengukur Arus Listrik?", "id": "Ampere." },
  { "en": "Siapakah Pahlawan Yang Memimpin Perang Diponegoro?", "id": "Pangeran Diponegoro." },
  { "en": "Apa Nama Tarian Tradisional Dari Hawaii?", "id": "Hula." },
  { "en": "Apa Nama Ibukota Negara Lebanon?", "id": "Beirut." },
  { "en": "Siapa Yang Menemukan Teori Sel?", "id": "Theodor Schwann Dan Matthias Schleiden." },
  { "en": "Apa Nama Lapisan Atmosfer Paling Luar?", "id": "Eksosfer." },
  { "en": "Siapakah Pendiri Kekaisaran Ottoman?", "id": "Osman I." },
  { "en": "Apa Nama Ibukota Negara Kroasia?", "id": "Zagreb." },
  { "en": "Siapa Yang Menulis 'A Christmas Carol'?", "id": "Charles Dickens." },
  { "en": "Apa Nama Ibukota Negara Senegal?", "id": "Dakar." },
  { "en": "Siapa Yang Menulis 'The Old Man and the Sea'?", "id": "Ernest Hemingway." },
  { "en": "Apa Nama Proses Ketika Bintang Raksasa Meledak?", "id": "Supernova." },
  { "en": "Siapakah Dewa Pengrajin Dalam Mitologi Yunani?", "id": "Hephaestus." },
  { "en": "Apa Kepanjangan AM/FM Di Radio?", "id": "Amplitudo Modulasi / Frekuensi Modulasi." },
  { "en": "Di Negara Mana Letak Acropolis Athena?", "id": "Yunani." },
  { "en": "Siapa Yang Merumuskan Hukum Gerak Planet?", "id": "Johannes Kepler." },
  { "en": "Apa Nama Zona Di Antara Mars Dan Jupiter?", "id": "Sabuk Asteroid." },
  { "en": "Apa Nama Mata Uang Resmi Negara Swedia?", "id": "Krona Swedia." },
  { "en": "Siapa Sutradara Film 'Alfred Hitchcock Presents'?", "id": "Alfred Hitchcock." },
  { "en": "Apa Nama Ibukota Provinsi Bangka Belitung?", "id": "Pangkal Pinang." },
  { "en": "Siapakah Conquistador Spanyol Yang Menaklukkan Kerajaan Inka?", "id": "Francisco Pizarro." },
  { "en": "Apa Nama Planet Terkecil Di Tata Surya?", "id": "Merkurius." },
  { "en": "Di Kota Mana Markas Interpol Berada?", "id": "Lyon, Perancis." },
  { "en": "Siapa Yang Menulis Esai 'Civil Disobedience'?", "id": "Henry David Thoreau." },
  { "en": "Apa Nama Ibukota Negara Finlandia?", "id": "Helsinki." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Robotika?", "id": "Joseph Engelberger." },
  { "en": "Apa Unsur Kimia Dengan Simbol Au?", "id": "Emas (Aurum)." },
  { "en": "Apa Nama Patung Perunggu Terkenal Di Kopenhagen?", "id": "The Little Mermaid." },
  { "en": "Siapa Komposer Yang Menciptakan 'Blue Danube Waltz'?", "id": "Johann Strauss II." },
  { "en": "Apa Nama Ibukota Negara Kuwait?", "id": "Kuwait City." },
  { "en": "Siapa Yang Memimpin Gerakan Hak-Hak Sipil Di India?", "id": "Mahatma Gandhi." },
  { "en": "Apa Nama Partikel Subatomik Bermuatan Negatif?", "id": "Elektron." },
  { "en": "Apa Kepanjangan Dari SMTP (Simple Mail Transfer Protocol)?", "id": "Simple Mail Transfer Protocol." },
  { "en": "Siapa Yang Menulis Novel 'Anna Karenina'?", "id": "Leo Tolstoy." },
  { "en": "Apa Nama Rangkaian Pegunungan Di Amerika Utara?", "id": "Pegunungan Rocky." },
  { "en": "Siapa Yang Mengembangkan Teori Kognitif Sosial?", "id": "Albert Bandura." },
  { "en": "Apa Nama Ibukota Negara Oman?", "id": "Muskat." },
  { "en": "Apa Sebutan Untuk Studi Tentang Virus?", "id": "Virologi." },
  { "en": "Siapakah Bapak Empirisme?", "id": "John Locke." },
  { "en": "Apa Nama Ibukota Provinsi Sulawesi Tengah?", "id": "Palu." },
  { "en": "Siapa Sutradara Trilogi Film 'The Dark Knight'?", "id": "Christopher Nolan." },
  { "en": "Apa Nama Proses Gas Berubah Menjadi Padat?", "id": "Deposisi (Mengkristal)." },
  { "en": "Siapakah Ratu Yang Memimpin Kekaisaran Rusia Menjadi Besar?", "id": "Catherine Yang Agung." },
  { "en": "Apa Nama Semboyan Nasional Negara Indonesia?", "id": "Bhinneka Tunggal Ika." },
  { "en": "Siapa Yang Menulis 'The Picture of Dorian Gray'?", "id": "Oscar Wilde." },
  { "en": "Apa Nama Ibukota Negara Vietnam?", "id": "Hanoi." },
  { "en": "Apa Simbol Kimia Untuk Unsur Uranium?", "id": "U." },
  { "en": "Siapa Yang Memahat Patung 'The Thinker'?", "id": "Auguste Rodin." },
  { "en": "Apa Nama Ibukota Negara Mongolia?", "id": "Ulaanbaatar." },
  { "en": "Siapa Yang Mencetuskan Paham Eksistensialisme?", "id": "Søren Kierkegaard." },
  { "en": "Apa Nama Satuan Ukuran Untuk Tegangan Listrik?", "id": "Volt." },
  { "en": "Siapa Yang Memimpin Perang Kemerdekaan Skotlandia?", "id": "William Wallace." },
  { "en": "Apa Nama Roti Pipih Khas Italia?", "id": "Focaccia." },
  { "en": "Apa Kepanjangan Dari USB (Universal Serial Bus)?", "id": "Universal Serial Bus." },
  { "en": "Siapa Yang Menulis 'The Call of the Wild'?", "id": "Jack London." },
  { "en": "Apa Nama Gurun Pasir Terbesar Di Dunia?", "id": "Gurun Antartika." },
  { "en": "Di Benua Mana Letak Sungai Zambezi?", "id": "Afrika." },
  { "en": "Siapa Yang Menciptakan World Wide Web?", "id": "Tim Berners-Lee." },
  { "en": "Apa Nama Ibukota Negara Kazakhstan?", "id": "Astana." },
  { "en": "Siapakah Penemu Mesin Tenun Otomatis?", "id": "Edmund Cartwright." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Penyakit Kulit?", "id": "Dermatologi." },
  { "en": "Di Negara Mana Pertempuran Stalingrad Terjadi?", "id": "Uni Soviet (Rusia)." },
  { "en": "Siapakah Dewi Pertanian Dalam Mitologi Romawi?", "id": "Ceres." },
  { "en": "Apa Nama Laut Yang Memisahkan Semenanjung Arab Dan Afrika?", "id": "Laut Merah." },
  { "en": "Siapa Yang Menulis Drama 'Pygmalion'?", "id": "George Bernard Shaw." },
  { "en": "Apa Nama Ibukota Negara Belarus?", "id": "Minsk." },
  { "en": "Siapakah Penemu Termometer Air Raksa?", "id": "Daniel Gabriel Fahrenheit." },
  { "en": "Apa Sebutan Untuk Studi Tentang Ikan?", "id": "Ikhtiologi." },
  { "en": "Siapakah Raja Inggris Yang Menandatangani Magna Carta?", "id": "Raja John." },
  { "en": "Apa Nama Alat Musik Tiup Logam Terbesar?", "id": "Tuba." },
  { "en": "Di Negara Mana Letak Pegunungan Atlas?", "id": "Afrika Barat Laut." },
  { "en": "Siapa Yang Menemukan Elektron?", "id": "J.J. Thomson." },
  { "en": "Apa Nama Ibukota Provinsi Sulawesi Barat?", "id": "Mamuju." },
  { "en": "Siapakah Presiden Amerika Serikat Yang Mengakhiri Perbudakan?", "id": "Abraham Lincoln." },
  { "en": "Apa Nama Seni Bela Diri Asli Indonesia?", "id": "Pencak Silat." },
  { "en": "Apa Nama Konflik Antara Amerika Dan Uni Soviet?", "id": "Perang Dingin." },
  { "en": "Siapa Sutradara Film 'E.T. the Extra-Terrestrial'?", "id": "Steven Spielberg." },
  { "en": "Apa Nama Ibukota Negara Azerbaijan?", "id": "Baku." },
  { "en": "Apa Kepanjangan Dari BIOS (Basic Input/Output System)?", "id": "Basic Input/Output System." },
  { "en": "Siapakah Bapak Eksperimentalisme Modern?", "id": "Francis Bacon." },
  { "en": "Apa Nama Objek Astronomi Padat Yang Gagal Menjadi Bintang?", "id": "Kataí Coklat." },
  { "en": "Di Negara Mana Letak Chichen Itza?", "id": "Meksiko." },
  { "en": "Siapa Yang Menulis Musik Opera 'Aida'?", "id": "Giuseppe Verdi." },
  { "en": "Apa Nama Cairan Kuning Dalam Darah?", "id": "Plasma Darah." },
  { "en": "Apa Nama Ibukota Negara Jamaika?", "id": "Kingston." },
  { "en": "Siapa Yang Dijuluki 'Bapak Reformasi' Gereja?", "id": "Martin Luther." },
  { "en": "Apa Nama Mata Uang Resmi Negara Tiongkok?", "id": "Renminbi (Yuan)." },
  { "en": "Siapakah Penemu Mikroskop?", "id": "Zacharias Janssen (Dianggap)." },
  { "en": "Apa Nama Alat Untuk Mengukur Keasaman (pH)?", "id": "PH Meter." },
  { "en": "Siapa Yang Melukis 'The Night Watch'?", "id": "Rembrandt Van Rijn." },
  { "en": "Apa Nama Ibukota Negara Uzbekistan?", "id": "Tashkent." },
  { "en": "Siapakah Bapak Matematika?", "id": "Archimedes." },
  { "en": "Apa Nama Danau Terbesar Di Amerika Selatan?", "id": "Danau Maracaibo." },
  { "en": "Di Benua Mana Letak Sungai Murray?", "id": "Australia." },
  { "en": "Siapa Yang Menulis 'The Adventures of Huckleberry Finn'?", "id": "Mark Twain." },
  { "en": "Apa Nama Ibukota Provinsi Maluku Utara?", "id": "Sofifi." },
  { "en": "Apa Nama Perang Antara Utara Dan Selatan Vietnam?", "id": "Perang Vietnam." },
  { "en": "Siapakah Bapak Utilitarianisme?", "id": "Jeremy Bentham." },
  { "en": "Apa Nama Satuan Untuk Mengukur Kapasitansi Listrik?", "id": "Farad." },
  { "en": "Siapakah Pahlawan Yang Memimpin Perang Padri?", "id": "Tuanku Imam Bonjol." },
  { "en": "Apa Nama Tarian Tradisional Dari Jepang?", "id": "Kabuki." },
  { "en": "Apa Nama Ibukota Negara Yordania?", "id": "Amman." },
  { "en": "Siapa Yang Menemukan Sel Manusia Pertama Kali?", "id": "Antonie Van Leeuwenhoek." },
  { "en": "Apa Nama Lapisan Atmosfer Tempat Ozon Berada?", "id": "Stratosfer." },
  { "en": "Siapakah Pendiri Dinasti Ming Di Tiongkok?", "id": "Kaisar Hongwu." },
  { "en": "Apa Nama Ibukota Negara Serbia?", "id": "Beograd." },
  { "en": "Siapa Yang Menulis 'The Waste Land'?", "id": "T.S. Eliot." },
  { "en": "Apa Nama Ibukota Negara Siprus?", "id": "Nikosia." },
  { "en": "Siapa Yang Menulis 'The Grapes of Wrath'?", "id": "John Steinbeck." },
  { "en": "Apa Rumus Kimia Untuk Garam Dapur Biasa?", "id": "NaCl (Natrium Klorida)." },
  { "en": "Siapakah Dewa Penghancur Dalam Trimurti Agama Hindu?", "id": "Siwa." },
  { "en": "Apa Kepanjangan Dari Modem (Modulator-Demodulator)?", "id": "Modulator-Demodulator." },
  { "en": "Di Negara Mana Letak Grand Canyon?", "id": "Amerika Serikat." },
  { "en": "Siapa Ahli Matematika Yunani Yang Terkenal Dengan Teoremanya?", "id": "Pythagoras." },
  { "en": "Apa Nama Satelit Terbesar Planet Saturnus?", "id": "Titan." },
  { "en": "Apa Nama Mata Uang Resmi Negara Filipina?", "id": "Peso Filipina." },
  { "en": "Siapa Sutradara Film 'Taxi Driver' Dan 'Goodfellas'?", "id": "Martin Scorsese." },
  { "en": "Apa Nama Ibukota Negara Bagian Florida?", "id": "Tallahassee." },
  { "en": "Siapa Kaisar Romawi Yang Membangun Tembok Di Inggris?", "id": "Hadrian." },
  { "en": "Apa Nama Proses Pembelahan Sel Menjadi Dua?", "id": "Mitosis." },
  { "en": "Di Kota Mana Markas Palang Merah Internasional?", "id": "Jenewa, Swiss." },
  { "en": "Siapa Yang Menulis 'A Vindication of the Rights of Woman'?", "id": "Mary Wollstonecraft." },
  { "en": "Apa Nama Ibukota Negara Kroasia?", "id": "Zagreb." },
  { "en": "Siapa Yang Dianggap Sebagai Bapak Ilmu Komputer?", "id": "Alan Turing." },
  { "en": "Apa Unsur Kimia Dengan Simbol Ne?", "id": "Neon." },
  { "en": "Apa Nama Patung Perunggu Anak Laki-Laki Di Brussels?", "id": "Manneken Pis." },
  { "en": "Siapa Komposer Musik Opera 'The Marriage of Figaro'?", "id": "Wolfgang Amadeus Mozart." },
  { "en": "Apa Nama Ibukota Negara Sri Lanka?", "id": "Sri Jayawardenepura Kotte." },
  { "en": "Siapa Yang Memimpin Gerakan Reformasi Protestan?", "id": "Martin Luther." },
  { "en": "Apa Nama Partikel Subatomik Bermuatan Positif?", "id": "Proton." },
  { "en": "Apa Kepanjangan Dari FTP (File Transfer Protocol)?", "id": "File Transfer Protocol." },
  { "en": "Siapa Yang Menulis Novel Horor 'Dracula'?", "id": "Bram Stoker." },
  { "en": "Apa Nama Pegunungan Di Pantai Barat Amerika Selatan?", "id": "Pegunungan Andes." },
  { "en": "Siapa Yang Mengembangkan Teori Hierarki Kebutuhan?", "id": "Abraham Maslow." },
  { "en": "Apa Nama Ibukota Negara Bahrain?", "id": "Manama." },
  { "en": "Apa Sebutan Untuk Studi Tentang Reptil Dan Amfibi?", "id": "Herpetologi." },
  { "en": "Siapakah Bapak Filsafat Analitik?", "id": "Gottlob Frege." },
  { "en": "Apa Nama Ibukota Provinsi Nusa Tenggara Timur?", "id": "Kupang." },
  { "en": "Siapa Sutradara Film Fantasi 'Pan's Labyrinth'?", "id": "Guillermo Del Toro." },
  { "en": "Apa Nama Proses Air Menguap Dari Tumbuhan?", "id": "Transpirasi." },
  { "en": "Siapa Firaun Yang Menandatangani Perjanjian Damai Tertulis Pertama?", "id": "Ramesses II." },
  { "en": "Apa Nama Prasasti Peninggalan Kerajaan Tarumanegara?", "id": "Prasasti Ciaruteun." },
  { "en": "Siapa Yang Menulis 'The Wind in the Willows'?", "id": "Kenneth Grahame." },
  { "en": "Apa Nama Ibukota Negara Latvia?", "id": "Riga." },
  { "en": "Apa Simbol Kimia Untuk Unsur Fosfor?", "id": "P." },
  { "en": "Siapa Yang Merancang Patung Kristus Penebus Di Brasil?", "id": "Paul Landowski." },
  { "en": "Apa Nama Ibukota Negara Luksemburg?", "id": "Luksemburg." },
  { "en": "Siapa Yang Mencetuskan Paham Deisme?", "id": "Lord Herbert Dari Cherbury." },
  { "en": "Apa Nama Satuan Ukuran Untuk Fluks Magnetik?", "id": "Weber." },
  { "en": "Siapakah Pemimpin Militer Mongol Selain Jenghis Khan?", "id": "Kubilai Khan." },
  { "en": "Apa Nama Saus Tomat Khas Italia?", "id": "Saus Marinara." },
  { "en": "Apa Kepanjangan Dari SQL (Structured Query Language)?", "id": "Structured Query Language." },
  { "en": "Siapa Yang Menulis 'Gulliver's Travels'?", "id": "Jonathan Swift." },
  { "en": "Apa Nama Gurun Yang Meliputi Sebagian Besar Botswana?", "id": "Gurun Kalahari." },
  { "en": "Di Benua Mana Letak Sungai Lena?", "id": "Asia." },
  { "en": "Siapa Yang Mendirikan Perusahaan Amazon?", "id": "Jeff Bezos." },
  { "en": "Apa Nama Ibukota Negara Slovenia?", "id": "Ljubljana." },
  { "en": "Siapakah Penemu Stetoskop?", "id": "René Laennec." },
  { "en": "Apa Nama Cabang Biologi Tentang Interaksi Organisme?", "id": "Ekologi." },
  { "en": "Di Negara Mana Pertempuran Agincourt Terjadi?", "id": "Perancis." },
  { "en": "Siapakah Dewi Bulan Dalam Mitologi Romawi?", "id": "Luna." },
  { "en": "Apa Nama Laut Yang Memisahkan Italia Dari Balkan?", "id": "Laut Adriatik." },
  { "en": "Siapa Yang Menulis Drama 'A Doll's House'?", "id": "Henrik Ibsen." },
  { "en": "Apa Nama Ibukota Negara Lithuania?", "id": "Vilnius." },
  { "en": "Siapakah Penemu Skala Suhu Kelvin?", "id": "William Thomson (Lord Kelvin)." },
  { "en": "Apa Sebutan Untuk Studi Tentang Pohon?", "id": "Dendrologi." },
  { "en": "Siapakah Raja Makedonia Yang Menjadi Ayah Alexander Agung?", "id": "Filipus II." },
  { "en": "Apa Nama Alat Musik Tiup Kayu Dengan Reed Ganda?", "id": "Oboe." },
  { "en": "Di Negara Mana Letak Pegunungan Pyrenees?", "id": "Perancis Dan Spanyol." },
  { "en": "Siapa Yang Menemukan Hukum Induksi Elektromagnetik?", "id": "Michael Faraday." },
  { "en": "Apa Nama Ibukota Negara Bagian Washington?", "id": "Olympia." },
  { "en": "Siapakah Presiden Amerika Serikat Selama Depresi Besar?", "id": "Franklin D. Roosevelt." },
  { "en": "Apa Nama Pakaian Tradisional Pria Vietnam?", "id": "Áo Gấm." },
  { "en": "Apa Nama Krisis Rudal Antara Amerika Dan Uni Soviet?", "id": "Krisis Rudal Kuba." },
  { "en": "Siapa Sutradara Film 'Blade Runner'?", "id": "Ridley Scott." },
  { "en": "Apa Nama Ibukota Negara Estonia?", "id": "Tallinn." },
  { "en": "Apa Kepanjangan Dari CSS (Cascading Style Sheets)?", "id": "Cascading Style Sheets." },
  { "en": "Siapakah Bapak Pragmatisme?", "id": "Charles Sanders Peirce." },
  { "en": "Apa Nama Fenomena Optik Pelangi Di Langit?", "id": "Dispersi Cahaya." },
  { "en": "Di Negara Mana Letak Efesus (Ephesus)?", "id": "Turki." },
  { "en": "Siapa Yang Menulis Musik Untuk 'The Phantom of the Opera'?", "id": "Andrew Lloyd Webber." },
  { "en": "Apa Nama Sel Darah Yang Melawan Infeksi?", "id": "Leukosit (Sel Darah Putih)." },
  { "en": "Apa Nama Ibukota Negara Malta?", "id": "Valletta." },
  { "en": "Siapa Yang Dijuluki 'Bapak Sejarah Ilmiah'?", "id": "Thucydides." },
  { "en": "Apa Nama Mata Uang Resmi Negara Denmark?", "id": "Krone Denmark." },
  { "en": "Siapakah Penemu Telegraf Listrik?", "id": "Samuel Morse." },
  { "en": "Apa Nama Alat Untuk Mengukur Kecepatan Suara Dalam Air?", "id": "Hidrofon." },
  { "en": "Siapa Pelukis Gerakan Impresionisme Prancis Terkenal?", "id": "Claude Monet." },
  { "en": "Apa Nama Ibukota Negara Monako?", "id": "Monako." },
  { "en": "Siapakah Bapak Kimia Modern?", "id": "Antoine Lavoisier." },
  { "en": "Apa Nama Danau Terbesar Di Eropa?", "id": "Danau Ladoga." },
  { "en": "Di Benua Mana Letak Sungai Orinoco?", "id": "Amerika Selatan." },
  { "en": "Siapa Yang Menulis 'Robinson Crusoe'?", "id": "Daniel Defoe." },
  { "en": "Apa Nama Ibukota Provinsi Papua Pegunungan?", "id": "Jayawijaya." },
  { "en": "Apa Nama Perang Saudara Di Inggris Abad Ke-17?", "id": "Perang Saudara Inggris." },
  { "en": "Siapakah Bapak Strukturalisme?", "id": "Ferdinand De Saussure." },
  { "en": "Apa Nama Satuan Untuk Mengukur Induktansi?", "id": "Henry." },
  { "en": "Siapa Pahlawan Yang Terkenal Dengan Sumpah Palapa?", "id": "Gajah Mada." },
  { "en": "Apa Nama Tarian Api Tradisional Dari Bali?", "id": "Tari Kecak." },
  { "en": "Apa Nama Ibukota Negara Andorra?", "id": "Andorra La Vella." },
  { "en": "Siapa Yang Menemukan Hukum Pendinginan?", "id": "Isaac Newton." },
  { "en": "Apa Nama Lapisan Atmosfer Tempat Meteor Terbakar?", "id": "Mesosfer." },
  { "en": "Siapakah Pendiri Dinasti Qin Di Tiongkok?", "id": "Qin Shi Huang." },
  { "en": "Apa Nama Ibukota Negara San Marino?", "id": "San Marino." },
  { "en": "Siapa Yang Menulis 'To the Lighthouse'?", "id": "Virginia Woolf." },
  { "en": "Apa Nama Ibukota Negara Kosta Rika?", "id": "San José." },
  { "en": "Siapa Yang Menulis 'The Scarlet Letter'?", "id": "Nathaniel Hawthorne." },
  { "en": "Apa Nama Satuan Pokok SI Untuk Intensitas Cahaya?", "id": "Candela." },
  { "en": "Siapakah Dewi Matahari Dalam Mitologi Shinto Jepang?", "id": "Amaterasu." },
  { "en": "Apa Kepanjangan Dari OSI (Open Systems Interconnection)?", "id": "Open Systems Interconnection." },
  { "en": "Di Negara Mana Letak Serengeti National Park?", "id": "Tanzania." },
  { "en": "Siapa Yang Mengemukakan Prinsip Archimedes?", "id": "Archimedes." },
  { "en": "Apa Nama Satelit Terbesar Planet Jupiter?", "id": "Ganymede." },
  { "en": "Apa Nama Mata Uang Resmi Negara Polandia?", "id": "Złoty Polandia." },
  { "en": "Siapa Sutradara Film 'Apocalypse Now'?", "id": "Francis Ford Coppola." },
  { "en": "Apa Nama Ibukota Negara Bagian Illinois?", "id": "Springfield." },
  { "en": "Siapakah Ratu Inggris Yang Terkenal Sebagai 'Virgin Queen'?", "id": "Ratu Elizabeth I." },
  { "en": "Apa Nama Proses Pembelahan Sel Gamet?", "id": "Meiosis." },
  { "en": "Di Kota Mana Markas Organisasi Kesehatan Dunia (WHO)?", "id": "Jenewa, Swiss." },
  { "en": "Siapa Yang Menulis 'Leviathan'?", "id": "Thomas Hobbes." },
  { "en": "Apa Nama Ibukota Negara Bulgaria?", "id": "Sofia." },
  { "en": "Siapa Yang Dianggap Sebagai Bapak Komputasi Kuantum?", "id": "David Deutsch." },
  { "en": "Apa Unsur Kimia Dengan Simbol Rn?", "id": "Radon." },
  { "en": "Apa Nama Karya Seni Instalasi Gerbang Oleh Christo?", "id": "The Gates." },
  { "en": "Siapa Komposer Yang Menciptakan Musik 'Boléro'?", "id": "Maurice Ravel." },
  { "en": "Apa Nama Ibukota Negara Nepal?", "id": "Kathmandu." },
  { "en": "Siapa Yang Memimpin Revolusi Kebudayaan Di Tiongkok?", "id": "Mao Zedong." },
  { "en": "Apa Nama Partikel Subatomik Yang Tidak Bermuatan?", "id": "Neutron." },
  { "en": "Apa Kepanjangan Dari DHCP (Dynamic Host Configuration Protocol)?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Siapa Yang Menulis Novel 'The Stranger'?", "id": "Albert Camus." },
  { "en": "Apa Nama Pegunungan Di Semenanjung Skandinavia?", "id": "Pegunungan Skandinavia." },
  { "en": "Siapa Yang Mengembangkan Teori Belajar Pengkondisian Klasik?", "id": "Ivan Pavlov." },
  { "en": "Apa Nama Ibukota Negara Siprus?", "id": "Nikosia." },
  { "en": "Apa Sebutan Untuk Studi Tentang Fungi?", "id": "Mikologi." },
  { "en": "Siapakah Bapak Filsafat Stoikisme?", "id": "Zeno Dari Citium." },
  { "en": "Apa Nama Bunga Nasional Negara Indonesia?", "id": "Melati Putih." },
  { "en": "Siapa Sutradara Film 'The Shining'?", "id": "Stanley Kubrick." },
  { "en": "Apa Nama Proses Energi Dilepaskan Dari Makanan?", "id": "Respirasi Seluler." },
  { "en": "Siapakah Jenderal Romawi Yang Menaklukkan Galia?", "id": "Julius Caesar." },
  { "en": "Apa Nama Kerajaan Hindu-Buddha Terbesar Di Indonesia?", "id": "Majapahit." },
  { "en": "Siapa Yang Menulis 'Treasure Island'?", "id": "Robert Louis Stevenson." },
  { "en": "Apa Nama Ibukota Negara Slovakia?", "id": "Bratislava." },
  { "en": "Apa Simbol Kimia Untuk Unsur Platina?", "id": "Pt." },
  { "en": "Siapa Yang Merancang Gedung Opera Sydney?", "id": "Jørn Utzon." },
  { "en": "Apa Nama Ibukota Negara Liechtenstein?", "id": "Vaduz." },
  { "en": "Siapa Yang Mencetuskan Paham Nihilisme?", "id": "Friedrich Jacobi." },
  { "en": "Apa Nama Satuan Ukuran Untuk Jumlah Zat?", "id": "Mol." },
  { "en": "Siapa Yang Menjadi Presiden Pertama Republik Rakyat Tiongkok?", "id": "Mao Zedong." },
  { "en": "Apa Nama Pasta Berbentuk Pita Panjang Dari Italia?", "id": "Fettuccine." },
  { "en": "Apa Kepanjangan Dari XML (Extensible Markup Language)?", "id": "Extensible Markup Language." },
  { "en": "Siapa Yang Menulis 'The Sound and the Fury'?", "id": "William Faulkner." },
  { "en": "Apa Nama Gurun Yang Melintasi Tiongkok Dan Mongolia?", "id": "Gurun Gobi." },
  { "en": "Di Benua Mana Letak Sungai Niger?", "id": "Afrika." },
  { "en": "Siapa Yang Mendirikan Perusahaan Oracle?", "id": "Larry Ellison, Bob Miner, Ed Oates." },
  { "en": "Apa Nama Ibukota Negara Albania?", "id": "Tirana." },
  { "en": "Siapakah Penemu Mesin Rajut?", "id": "William Lee." },
  { "en": "Apa Nama Cabang Biologi Tentang Klasifikasi?", "id": "Taksonomi." },
  { "en": "Di Negara Mana Pertempuran Trafalgar Terjadi?", "id": "Lepas Pantai Spanyol." },
  { "en": "Siapakah Dewi Pernikahan Dalam Mitologi Yunani?", "id": "Hera." },
  { "en": "Apa Nama Laut Yang Memisahkan Yunani Dan Turki?", "id": "Laut Aegea." },
  { "en": "Siapa Yang Menulis Drama 'Waiting for Godot'?", "id": "Samuel Beckett." },
  { "en": "Apa Nama Ibukota Negara Bosnia Dan Herzegovina?", "id": "Sarajevo." },
  { "en": "Siapakah Penemu Skala Suhu Celsius?", "id": "Anders Celsius." },
  { "en": "Apa Sebutan Untuk Studi Tentang Primata?", "id": "Primatologi." },
  { "en": "Siapakah Raja Persia Yang Melawan Sparta Di Thermopylae?", "id": "Xerxes I." },
  { "en": "Apa Nama Alat Musik Tiup Kayu Melengkung?", "id": "Fagot." },
  { "en": "Di Negara Mana Letak Pegunungan Carpathian?", "id": "Eropa Tengah Dan Timur." },
  { "en": "Siapa Yang Merumuskan Persamaan Gelombang?", "id": "Erwin Schrödinger." },
  { "en": "Apa Nama Ibukota Negara Bagian Oregon?", "id": "Salem." },
  { "en": "Siapakah Presiden Amerika Serikat Yang Membeli Alaska?", "id": "Andrew Johnson." },
  { "en": "Apa Nama Pakaian Tradisional Wanita Korea?", "id": "Hanbok." },
  { "en": "Apa Nama Doktrin Pembendungan Komunisme AS?", "id": "Doktrin Truman." },
  { "en": "Siapa Sutradara Film 'La La Land'?", "id": "Damien Chazelle." },
  { "en": "Apa Nama Ibukota Negara Makedonia Utara?", "id": "Skopje." },
  { "en": "Apa Kepanjangan Dari JSON (JavaScript Object Notation)?", "id": "JavaScript Object Notation." },
  { "en": "Siapakah Bapak Sastra Rusia?", "id": "Alexander Pushkin." },
  { "en": "Apa Nama Fenomena Optik Di Kutub?", "id": "Aurora." },
  { "en": "Di Negara Mana Letak Petra?", "id": "Yordania." },
  { "en": "Siapa Yang Menulis 'Les Misérables'?", "id": "Victor Hugo." },
  { "en": "Apa Nama Organel Sel Tempat Fotosintesis?", "id": "Kloroplas." },
  { "en": "Apa Nama Ibukota Negara Montenegro?", "id": "Podgorica." },
  { "en": "Siapa Yang Dijuluki 'Bapak Liberalisme'?", "id": "John Locke." },
  { "en": "Apa Nama Mata Uang Resmi Negara Hungaria?", "id": "Forint." },
  { "en": "Siapakah Penemu Dinamit?", "id": "Alfred Nobel." },
  { "en": "Apa Nama Alat Untuk Mengukur Intensitas Cahaya?", "id": "Light Meter." },
  { "en": "Siapa Pelukis Aliran Kubisme Selain Picasso?", "id": "Georges Braque." },
  { "en": "Apa Nama Ibukota Negara Kosovo?", "id": "Pristina." },
  { "en": "Siapakah Bapak Fisiologi Modern?", "id": "Claude Bernard." },
  { "en": "Apa Nama Danau Terbesar Di Amerika Tengah?", "id": "Danau Nikaragua." },
  { "en": "Di Benua Mana Letak Gurun Namib?", "id": "Afrika." },
  { "en": "Siapa Yang Menulis 'The Time Machine'?", "id": "H. G. Wells." },
  { "en": "Apa Nama Ibukota Provinsi Papua Selatan?", "id": "Merauke." },
  { "en": "Apa Nama Perang Antara Inggris Dan Prancis Di Amerika?", "id": "Perang Tujuh Tahun." },
  { "en": "Siapakah Bapak Postmodernisme?", "id": "Jean-François Lyotard." },
  { "en": "Apa Nama Satuan Untuk Mengukur Konduktansi Listrik?", "id": "Siemens." },
  { "en": "Siapa Sultan Pertama Kerajaan Demak?", "id": "Raden Patah." },
  { "en": "Apa Nama Tarian Topeng Tradisional Dari Cirebon?", "id": "Tari Topeng Cirebon." },
  { "en": "Apa Nama Ibukota Negara Vatikan?", "id": "Vatikan." },
  { "en": "Siapa Yang Mengembangkan Proses Pembuatan Baja Modern?", "id": "Henry Bessemer." },
  { "en": "Apa Nama Lapisan Bumi Paling Dalam?", "id": "Inti Dalam." },
  { "en": "Siapakah Pendiri Dinasti Han Di Tiongkok?", "id": "Liu Bang (Kaisar Gaozu)." },
  { "en": "Apa Nama Ibukota Negara Moldova?", "id": "Chişinău." },
  { "en": "Siapa Yang Menulis 'Heart of Darkness'?", "id": "Joseph Conrad." },
  { "en": "Apa Nama Ibukota Negara Kamerun?", "id": "Yaoundé." },
  { "en": "Siapa Penulis Novel 'Slaughterhouse-Five'?", "id": "Kurt Vonnegut." },
  { "en": "Apa Nama Konstanta Fisika Untuk Kecepatan Cahaya?", "id": "C." },
  { "en": "Siapakah Dewi Kemenangan Dalam Mitologi Yunani?", "id": "Nike." },
  { "en": "Apa Kepanjangan Dari TCP (Transmission Control Protocol)?", "id": "Transmission Control Protocol." },
  { "en": "Di Negara Mana Letak Danau Titicaca?", "id": "Peru Dan Bolivia." },
  { "en": "Siapa Yang Menemukan Transistor Bersama Bardeen Dan Brattain?", "id": "William Shockley." },
  { "en": "Apa Nama Satelit Terbesar Planet Neptunus?", "id": "Triton." },
  { "en": "Apa Nama Mata Uang Resmi Negara Vietnam?", "id": "Đồng." },
  { "en": "Siapa Sutradara Film 'The Grand Budapest Hotel'?", "id": "Wes Anderson." },
  { "en": "Apa Nama Ibukota Negara Bagian Pennsylvania?", "id": "Harrisburg." },
  { "en": "Siapakah Ratu Terakhir Prancis Sebelum Revolusi?", "id": "Marie Antoinette." },
  { "en": "Apa Nama Organel Yang Menghasilkan Energi Sel?", "id": "Mitokondria." },
  { "en": "Di Kota Mana Markas Dana Moneter Internasional (IMF)?", "id": "Washington, D.C." },
  { "en": "Siapa Yang Menulis 'The Second Sex'?", "id": "Simone De Beauvoir." },
  { "en": "Apa Nama Ibukota Negara Belarus?", "id": "Minsk." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Bahasa Pemrograman C?", "id": "Dennis Ritchie." },
  { "en": "Apa Unsur Kimia Dengan Simbol He?", "id": "Helium." },
  { "en": "Apa Nama Patung Ikonik Berpikir Di Paris?", "id": "The Thinker." },
  { "en": "Siapa Komposer Yang Menciptakan 'Clair de Lune'?", "id": "Claude Debussy." },
  { "en": "Apa Nama Ibukota Negara Myanmar?", "id": "Naypyidaw." },
  { "en": "Siapa Yang Memimpin Partai Nazi Di Jerman?", "id": "Adolf Hitler." },
  { "en": "Apa Nama Proses Pembentukan Gula Pada Tumbuhan?", "id": "Fotosintesis." },
  { "en": "Apa Kepanjangan Dari UDP (User Datagram Protocol)?", "id": "User Datagram Protocol." },
  { "en": "Siapa Penulis Novel 'A Clockwork Orange'?", "id": "Anthony Burgess." },
  { "en": "Apa Nama Pegunungan Di Antara Laut Hitam Dan Kaspia?", "id": "Pegunungan Kaukasus." },
  { "en": "Siapa Yang Mengembangkan Teori Perkembangan Psikososial?", "id": "Erik Erikson." },
  { "en": "Apa Nama Ibukota Negara Tanzania?", "id": "Dodoma." },
  { "en": "Apa Sebutan Untuk Studi Tentang Jamur?", "id": "Mikologi." },
  { "en": "Siapakah Bapak Filsafat Epikureanisme?", "id": "Epicurus." },
  { "en": "Apa Nama Fauna Nasional Negara Indonesia?", "id": "Komodo." },
  { "en": "Siapa Sutradara Film 'Fight Club'?", "id": "David Fincher." },
  { "en": "Apa Nama Proses Penguraian Air Dengan Listrik?", "id": "Elektrolisis." },
  { "en": "Siapakah Kaisar Romawi Pertama Yang Beragama Kristen?", "id": "Konstantinus Agung." },
  { "en": "Apa Nama Kitab Suci Agama Yahudi?", "id": "Taurat (Torah)." },
  { "en": "Siapa Yang Menulis 'The War of the Worlds'?", "id": "H. G. Wells." },
  { "en": "Apa Nama Ibukota Negara Ukraina?", "id": "Kyiv." },
  { "en": "Apa Simbol Kimia Untuk Unsur Kalium?", "id": "K." },
  { "en": "Siapa Yang Merancang Katedral St. Basil Di Moskow?", "id": "Postnik Yakovlev (Dipercaya)." },
  { "en": "Apa Nama Ibukota Negara Vatikan?", "id": "Kota Vatikan." },
  { "en": "Siapa Yang Mencetuskan Paham Rasionalisme?", "id": "René Descartes." },
  { "en": "Apa Nama Satuan Ukuran Untuk Medan Magnet?", "id": "Tesla." },
  { "en": "Siapa Yang Menjadi Diktator Italia Selama Perang Dunia II?", "id": "Benito Mussolini." },
  { "en": "Apa Nama Keju Biru Terkenal Dari Italia?", "id": "Gorgonzola." },
  { "en": "Apa Kepanjangan Dari PNG (Portable Network Graphics)?", "id": "Portable Network Graphics." },
  { "en": "Siapa Yang Menulis 'On the Road'?", "id": "Jack Kerouatch." },
  { "en": "Apa Nama Gurun Yang Meliputi Sebagian Besar Chili?", "id": "Gurun Atacama." },
  { "en": "Di Benua Mana Letak Sungai Mackenzie?", "id": "Amerika Utara." },
  { "en": "Siapa Yang Mendirikan Perusahaan Google?", "id": "Larry Page Dan Sergey Brin." },
  { "en": "Apa Nama Ibukota Negara Georgia?", "id": "Tbilisi." },
  { "en": "Siapakah Penemu Mesin Jahit?", "id": "Elias Howe." },
  { "en": "Apa Nama Cabang Matematika Tentang Perubahan?", "id": "Kalkulus." },
  { "en": "Di Negara Mana Pertempuran Waterloo Terjadi?", "id": "Belgia." },
  { "en": "Siapakah Dewi Perburuan Dalam Mitologi Romawi?", "id": "Diana." },
  { "en": "Apa Nama Laut Yang Berada Di Antara Eropa Dan Afrika?", "id": "Laut Mediterania." },
  { "en": "Siapa Yang Menulis Drama 'The Importance of Being Earnest'?", "id": "Oscar Wilde." },
  { "en": "Apa Nama Ibukota Negara Armenia?", "id": "Yerevan." },
  { "en": "Siapakah Penemu Hukum Gas Ideal?", "id": "Émile Clapeyron." },
  { "en": "Apa Sebutan Untuk Studi Tentang Lautan?", "id": "Oseanografi." },
  { "en": "Siapakah Raja Inggris Yang Memiliki Enam Istri?", "id": "Raja Henry VIII." },
  { "en": "Apa Nama Alat Musik Perkusi Dari Baja?", "id": "Steel Pan." },
  { "en": "Di Negara Mana Letak Pegunungan Drakensberg?", "id": "Afrika Selatan." },
  { "en": "Siapa Yang Menemukan Hubungan Massa Dan Energi?", "id": "Albert Einstein." },
  { "en": "Apa Nama Ibukota Negara Bagian Arizona?", "id": "Phoenix." },
  { "en": "Siapakah Presiden Amerika Yang Terlibat Skandal Watergate?", "id": "Richard Nixon." },
  { "en": "Apa Nama Pakaian Tradisional Wanita India?", "id": "Sari." },
  { "en": "Apa Nama Doktrin Politik Luar Negeri AS Abad 19?", "id": "Doktrin Monroe." },
  { "en": "Siapa Sutradara Film 'Forrest Gump'?", "id": "Robert Zemeckis." },
  { "en": "Apa Nama Ibukota Negara Moldova?", "id": "Chişinău." },
  { "en": "Apa Kepanjangan Dari AJAX (Asynchronous JavaScript and XML)?", "id": "Asynchronous JavaScript And XML." },
  { "en": "Siapakah Bapak Puisi Amerika?", "id": "Walt Whitman." },
  { "en": "Apa Nama Fenomena Gerhana Matahari Total?", "id": "Umbra." },
  { "en": "Di Negara Mana Letak Timbuktu?", "id": "Mali." },
  { "en": "Siapa Yang Menulis 'The Count of Monte Cristo'?", "id": "Alexandre Dumas." },
  { "en": "Apa Nama Organel Sel Yang Berisi Materi Genetik?", "id": "Nukleus." },
  { "en": "Apa Nama Ibukota Negara Islandia?", "id": "Reykjavik." },
  { "en": "Siapa Yang Dijuluki 'Bapak Sejarah'?", "id": "Herodotus." },
  { "en": "Apa Nama Mata Uang Resmi Negara Korea Selatan?", "id": "Won." },
  { "en": "Siapakah Penemu Televisi Elektronik?", "id": "Philo Farnsworth." },
  { "en": "Apa Nama Alat Untuk Mengukur Kelembaban?", "id": "Higrometer." },
  { "en": "Siapa Pelukis Aliran Pop Art Terkenal?", "id": "Andy Warhol." },
  { "en": "Apa Nama Ibukota Negara Siprus?", "id": "Nikosia." },
  { "en": "Siapakah Bapak Anatomi Modern?", "id": "Andreas Vesalius." },
  { "en": "Apa Nama Danau Terdalam Di Amerika Utara?", "id": "Danau Great Slave." },
  { "en": "Di Benua Mana Letak Gurun Patagonia?", "id": "Amerika Selatan." },
  { "en": "Siapa Yang Menulis 'The Raven'?", "id": "Edgar Allan Poe." },
  { "en": "Apa Nama Ibukota Provinsi Papua Tengah?", "id": "Nabire." },
  { "en": "Apa Nama Perang Antara Athena Dan Sparta?", "id": "Perang Peloponnesia." },
  { "en": "Siapakah Bapak Sastra Inggris?", "id": "Geoffrey Chaucer." },
  { "en": "Apa Nama Satuan Untuk Mengukur Tekanan Atmosfer?", "id": "Bar." },
  { "en": "Siapa Sultan Agung Dari Mataram?", "id": "Sultan Agung Hanyakrakusuma." },
  { "en": "Apa Nama Tarian Selamat Datang Dari Maluku?", "id": "Tari Lenso." },
  { "en": "Apa Nama Ibukota Negara Pantai Gading?", "id": "Yamoussoukro." },
  { "en": "Siapa Yang Menulis 'The Jungle Book'?", "id": "Rudyard Kipling." },
  { "en": "Apa Nama Proses Pembekuan Gas Menjadi Padat?", "id": "Deposisi." },
  { "en": "Siapakah Filsuf Yang Mencari Manusia Jujur?", "id": "Diogenes." },
  { "en": "Apa Nama Mata Uang Resmi Negara Israel?", "id": "Shekel Baru Israel." },
  { "en": "Siapa Sutradara Film 'Schindler's List'?", "id": "Steven Spielberg." },
  { "en": "Apa Nama Ibukota Negara Zimbabwe?", "id": "Harare." },
  { "en": "Apa Nama Satelit Alami Terbesar Di Tata Surya?", "id": "Ganymede." },
  { "en": "Siapa Yang Menemukan Hukum Boyle Tentang Gas?", "id": "Robert Boyle." },
  { "en": "Di Negara Mana Letak Air Terjun Iguazu?", "id": "Brasil Dan Argentina." },
  { "en": "Apa Kepanjangan Dari MPEG (Moving Picture Experts Group)?", "id": "Moving Picture Experts Group." },
  { "en": "Apa Nama Ibukota Negara Honduras?", "id": "Tegucigalpa." },
  { "en": "Siapa Penulis Drama 'A Streetcar Named Desire'?", "id": "Tennessee Williams." },
  { "en": "Apa Nama Zaman Dinosaurus Paling Terkenal?", "id": "Zaman Jura (Jurassic)." },
  { "en": "Siapakah Dewa Perang Dalam Mitologi Nordik?", "id": "Tyr." },
  { "en": "Apa Kepanjangan Dari SDK (Software Development Kit)?", "id": "Software Development Kit." },
  { "en": "Di Negara Mana Letak Victoria Falls?", "id": "Zambia Dan Zimbabwe." },
  { "en": "Siapa Yang Merumuskan Prinsip Ketidakpastian Kuantum?", "id": "Werner Heisenberg." },
  { "en": "Apa Nama Satelit Terbesar Planet Uranus?", "id": "Titania." },
  { "en": "Apa Nama Mata Uang Resmi Negara Nigeria?", "id": "Naira." },
  { "en": "Siapa Sutradara Film 'The Silence of the Lambs'?", "id": "Jonathan Demme." },
  { "en": "Apa Nama Ibukota Negara Bagian Massachusetts?", "id": "Boston." },
  { "en": "Siapakah Jenderal Vietnam Yang Mengalahkan Prancis Dan Amerika?", "id": "Võ Nguyên Giáp." },
  { "en": "Apa Nama Proses Sintesis Protein Dalam Sel?", "id": "Translasi." },
  { "en": "Di Kota Mana Markas Bank Dunia Berada?", "id": "Washington, D.C." },
  { "en": "Siapa Yang Menulis 'The Social Contract'?", "id": "Jean-Jacques Rousseau." },
  { "en": "Apa Nama Ibukota Negara Serbia?", "id": "Beograd." },
  { "en": "Siapa Yang Dikenal Sebagai Ibu Komputasi?", "id": "Grace Hopper." },
  { "en": "Apa Unsur Kimia Dengan Simbol Ar?", "id": "Argon." },
  { "en": "Apa Nama Museum Seni Terkenal Di Paris?", "id": "Museum Louvre." },
  { "en": "Siapa Komposer Yang Menciptakan 'Swan Lake'?", "id": "Pyotr Ilyich Tchaikovsky." },
  { "en": "Apa Nama Ibukota Negara Irak?", "id": "Baghdad." },
  { "en": "Siapa Yang Memimpin Kekaisaran Ottoman Pada Puncaknya?", "id": "Suleiman Yang Agung." },
  { "en": "Apa Nama Partikel Pembawa Gaya Elektromagnetik?", "id": "Foton." },
  { "en": "Apa Kepanjangan Dari IMAP (Internet Message Access Protocol)?", "id": "Internet Message Access Protocol." },
  { "en": "Siapa Penulis Novel 'Don Quixote'?", "id": "Miguel De Cervantes." },
  { "en": "Apa Nama Pegunungan Yang Membentuk Tulang Punggung Italia?", "id": "Pegunungan Apennine." },
  { "en": "Siapa Yang Mengembangkan Teori Perkembangan Kognitif?", "id": "Jean Piaget." },
  { "en": "Apa Nama Ibukota Negara Ethiopia?", "id": "Addis Ababa." },
  { "en": "Apa Sebutan Untuk Studi Tentang Fosil?", "id": "Paleontologi." },
  { "en": "Siapakah Bapak Filsafat Eksistensialisme Ateistik?", "id": "Jean-Paul Sartre." },
  { "en": "Apa Nama Rumah Adat Suku Toraja?", "id": "Tongkonan." },
  { "en": "Siapa Sutradara Film 'The Matrix' Bersaudara?", "id": "Wachowski Bersaudara." },
  { "en": "Apa Nama Proses Pemisahan Warna Cahaya?", "id": "Dispersi." },
  { "en": "Siapakah Raja Babilonia Yang Membangun Taman Gantung?", "id": "Nebukadnezar II." },
  { "en": "Apa Nama Kitab Suci Agama Hindu?", "id": "Weda." },
  { "en": "Siapa Yang Menulis 'Frankenstein'?", "id": "Mary Shelley." },
  { "en": "Apa Nama Ibukota Negara Aljazair?", "id": "Aljir." },
  { "en": "Apa Simbol Kimia Untuk Unsur Barium?", "id": "Ba." },
  { "en": "Siapa Yang Merancang Patung Liberty Di New York?", "id": "Frédéric Auguste Bartholdi." },
  { "en": "Apa Nama Ibukota Negara Monako?", "id": "Monako." },
  { "en": "Siapa Yang Mencetuskan Paham Utilitarianisme?", "id": "Jeremy Bentham." },
  { "en": "Apa Nama Satuan Ukuran Untuk Intensitas Arus Listrik?", "id": "Ampere." },
  { "en": "Siapa Yang Menjadi Perdana Menteri Inggris Selama PD II?", "id": "Winston Churchill." },
  { "en": "Apa Nama Hidangan Daging Asap Khas Texas?", "id": "Brisket." },
  { "en": "Apa Kepanjangan Dari POP3 (Post Office Protocol 3)?", "id": "Post Office Protocol 3." },
  { "en": "Siapa Yang Menulis 'The Lord of the Flies'?", "id": "William Golding." },
  { "en": "Apa Nama Gurun Di Asia Tengah Yang Dingin?", "id": "Gurun Karakum." },
  { "en": "Di Benua Mana Letak Sungai Parana?", "id": "Amerika Selatan." },
  { "en": "Siapa Yang Mendirikan Perusahaan Facebook?", "id": "Mark Zuckerberg." },
  { "en": "Apa Nama Ibukota Negara Turkmenistan?", "id": "Ashgabat." },
  { "en": "Siapakah Penemu Ban Pneumatik?", "id": "John Boyd Dunlop." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Jantung?", "id": "Kardiologi." },
  { "en": "Di Negara Mana Pertempuran Somme Terjadi?", "id": "Perancis." },
  { "en": "Siapakah Dewi Kebijaksanaan Dalam Mitologi Romawi?", "id": "Minerva." },
  { "en": "Apa Nama Laut Di Antara Semenanjung Korea Dan Jepang?", "id": "Laut Jepang." },
  { "en": "Siapa Yang Menulis Drama 'Macbeth'?", "id": "William Shakespeare." },
  { "en": "Apa Nama Ibukota Negara Kyrgyzstan?", "id": "Bishkek." },
  { "en": "Siapakah Penemu Baterai Listrik?", "id": "Alessandro Volta." },
  { "en": "Apa Sebutan Untuk Studi Tentang Cuaca?", "id": "Meteorologi." },
  { "en": "Siapakah Kaisar Romawi Yang Terkenal Karena Kegilaannya?", "id": "Caligula." },
  { "en": "Apa Nama Alat Musik Perkusi Dari Afrika?", "id": "Djembe." },
  { "en": "Di Negara Mana Letak Gunung Fuji?", "id": "Jepang." },
  { "en": "Siapa Yang Menemukan Struktur Atom?", "id": "Niels Bohr." },
  { "en": "Apa Nama Ibukota Negara Bagian Colorado?", "id": "Denver." },
  { "en": "Siapakah Presiden Amerika Serikat Yang Menjabat Empat Periode?", "id": "Franklin D. Roosevelt." },
  { "en": "Apa Nama Pakaian Tradisional Pria Skotlandia?", "id": "Kilt." },
  { "en": "Apa Nama Perang Antara Dua Korea?", "id": "Perang Korea." },
  { "en": "Siapa Sutradara Film 'The Shawshank Redemption'?", "id": "Frank Darabont." },
  { "en": "Apa Nama Ibukota Negara Tajikistan?", "id": "Dushanbe." },
  { "en": "Apa Kepanjangan Dari SaaS (Software as a Service)?", "id": "Software As A Service." },
  { "en": "Siapakah Bapak Sastra Amerika?", "id": "Washington Irving." },
  { "en": "Apa Nama Galaksi Spiral Terdekat Kita?", "id": "Andromeda." },
  { "en": "Di Negara Mana Letak Piramida Matahari Teotihuacan?", "id": "Meksiko." },
  { "en": "Siapa Yang Menulis 'The Three Musketeers'?", "id": "Alexandre Dumas." },
  { "en": "Apa Nama Jaringan Di Dalam Sel?", "id": "Retikulum Endoplasma." },
  { "en": "Apa Nama Ibukota Negara Norwegia?", "id": "Oslo." },
  { "en": "Siapa Yang Dijuluki 'Bapak Negara Pakistan'?", "id": "Muhammad Ali Jinnah." },
  { "en": "Apa Nama Mata Uang Resmi Negara Brasil?", "id": "Real." },
  { "en": "Siapakah Penemu Mesin Fotokopi?", "id": "Chester Carlson." },
  { "en": "Apa Nama Alat Untuk Mengukur Tekanan Darah?", "id": "Sfigmomanometer." },
  { "en": "Siapa Pelukis Aliran Surealisme Dari Belgia?", "id": "René Magritte." },
  { "en": "Apa Nama Ibukota Negara Latvia?", "id": "Riga." },
  { "en": "Siapakah Bapak Imunologi?", "id": "Edward Jenner." },
  { "en": "Apa Nama Danau Terbesar Di Dunia Berdasarkan Volume?", "id": "Danau Baikal." },
  { "en": "Di Benua Mana Letak Gurun Thar?", "id": "Asia." },
  { "en": "Siapa Yang Menulis 'The Hobbit'?", "id": "J. R. R. Tolkien." },
  { "en": "Apa Nama Ibukota Provinsi Papua Barat Daya?", "id": "Sorong." },
  { "en": "Apa Nama Perang Saudara Di Spanyol?", "id": "Perang Saudara Spanyol." },
  { "en": "Siapakah Bapak Sastra Modernis?", "id": "James Joyce." },
  { "en": "Apa Nama Satuan Untuk Mengukur Luminositas?", "id": "Lumen." },
  { "en": "Siapa Pendiri Kerajaan Singasari?", "id": "Ken Arok." },
  { "en": "Apa Nama Tarian Penyambutan Dari Betawi?", "id": "Tari Sirih Kuning." },
  { "en": "Apa Nama Ibukota Negara Nikaragua?", "id": "Managua." },
  { "en": "Siapa Yang Mengembangkan Teori Permainan (Game Theory)?", "id": "John Von Neumann." },
  { "en": "Apa Nama Lapisan Terluar Kulit Manusia?", "id": "Epidermis." },
  { "en": "Siapakah Pendiri Kekaisaran Maurya Di India?", "id": "Chandragupta Maurya." },
  { "en": "Apa Nama Ibukota Negara El Salvador?", "id": "San Salvador." },
  { "en": "Siapa Yang Menulis 'Utopia'?", "id": "Thomas More." },
  { "en": "Apa Nama Ibukota Negara Guyana?", "id": "Georgetown." },
  { "en": "Siapa Penulis Novel 'Atlas Shrugged'?", "id": "Ayn Rand." },
  { "en": "Apa Nama Partikel Elementer Dalam Model Standar?", "id": "Quark." },
  { "en": "Siapakah Dewa Api Dan Pandai Besi Mitologi Romawi?", "id": "Vulcan." },
  { "en": "Apa Kepanjangan Dari CAD (Computer-Aided Design)?", "id": "Computer-Aided Design." },
  { "en": "Di Negara Mana Letak Salar de Uyuni?", "id": "Bolivia." },
  { "en": "Siapa Yang Merumuskan Tiga Hukum Robotika?", "id": "Isaac Asimov (Fiksi)." },
  { "en": "Apa Nama Satelit Alami Terbesar Planet Mars?", "id": "Phobos." },
  { "en": "Apa Nama Mata Uang Resmi Negara Hungaria?", "id": "Forint." },
  { "en": "Siapa Sutradara Film 'Amadeus'?", "id": "Miloš Forman." },
  { "en": "Apa Nama Ibukota Negara Bagian Alaska?", "id": "Juneau." },
  { "en": "Siapakah Pemimpin Khmer Merah Di Kamboja?", "id": "Pol Pot." },
  { "en": "Apa Nama Lapisan Terluar Otak Manusia?", "id": "Korteks Serebral." },
  { "en": "Di Kota Mana Markas OPEC Berada?", "id": "Wina, Austria." },
  { "en": "Siapa Yang Menulis 'The Prince and the Pauper'?", "id": "Mark Twain." },
  { "en": "Apa Nama Ibukota Negara Slovakia?", "id": "Bratislava." },
  { "en": "Siapa Yang Dikenal Sebagai Bapak Kecerdasan Buatan?", "id": "John McCarthy." },
  { "en": "Apa Unsur Kimia Dengan Simbol Be?", "id": "Berilium." },
  { "en": "Apa Nama Museum Seni Terkenal Di Madrid?", "id": "Museum Prado." },
  { "en": "Siapa Komposer Yang Menciptakan 'Canon in D'?", "id": "Johann Pachelbel." },
  { "en": "Apa Nama Ibukota Negara Suriah?", "id": "Damaskus." },
  { "en": "Siapa Yang Memimpin Perang Kemerdekaan Vietnam?", "id": "Ho Chi Minh." },
  { "en": "Apa Nama Bentuk Energi Yang Tersimpan?", "id": "Energi Potensial." },
  { "en": "Apa Kepanjangan Dari ARP (Address Resolution Protocol)?", "id": "Address Resolution Protocol." },
  { "en": "Siapa Penulis Novel 'Infinite Jest'?", "id": "David Foster Wallace." },
  { "en": "Apa Nama Jembatan Terpanjang Di Eropa?", "id": "Jembatan Krimea." },
  { "en": "Siapa Yang Mengembangkan Teori Disonansi Kognitif?", "id": "Leon Festinger." },
  { "en": "Apa Nama Ibukota Negara Madagaskar?", "id": "Antananarivo." },
  { "en": "Apa Sebutan Untuk Studi Tentang Gua?", "id": "Speleologi." },
  { "en": "Siapakah Bapak Filsafat Utilitarianisme?", "id": "Jeremy Bentham." },
  { "en": "Apa Nama Makanan Khas Yogyakarta Dari Nangka Muda?", "id": "Gudeg." },
  { "en": "Siapa Sutradara Film 'A Space Odyssey'?", "id": "Stanley Kubrick." },
  { "en": "Apa Nama Proses Penggabungan Gamet Jantan Betina?", "id": "Fertilisasi." },
  { "en": "Siapakah Kaisar Romawi Yang Membakar Roma?", "id": "Nero (Diperdebatkan)." },
  { "en": "Apa Nama Kitab Suci Agama Buddha?", "id": "Tripitaka." },
  { "en": "Siapa Yang Menulis 'The House of the Seven Gables'?", "id": "Nathaniel Hawthorne." },
  { "en": "Apa Nama Ibukota Negara Somalia?", "id": "Mogadishu." },
  { "en": "Apa Simbol Kimia Untuk Unsur Boron?", "id": "B." },
  { "en": "Siapa Yang Merancang Museum Guggenheim Di Bilbao?", "id": "Frank Gehry." },
  { "en": "Apa Nama Ibukota Negara Andorra?", "id": "Andorra La Vella." },
  { "en": "Siapa Yang Mencetuskan Paham Kontraktualisme?", "id": "Thomas Hobbes." },
  { "en": "Apa Nama Satuan Ukuran Untuk Muatan Listrik?", "id": "Coulomb." },
  { "en": "Siapa Yang Menjadi Kanselir Jerman Setelah Adolf Hitler?", "id": "Karl Dönitz (Singkat)." },
  { "en": "Apa Nama Minuman Kopi Khas Turki?", "id": "Kopi Turki." },
  { "en": "Apa Kepanjangan Dari NAT (Network Address Translation)?", "id": "Network Address Translation." },
  { "en": "Siapa Yang Menulis 'The Bell Jar'?", "id": "Sylvia Plath." },
  { "en": "Apa Nama Gurun Di Iran Timur?", "id": "Dasht-e Lut." },
  { "en": "Di Benua Mana Letak Sungai Sao Francisco?", "id": "Amerika Selatan." },
  { "en": "Siapa Yang Mendirikan Perusahaan Tesla?", "id": "Martin Eberhard Dan Marc Tarpenning." },
  { "en": "Apa Nama Ibukota Negara Angola?", "id": "Luanda." },
  { "en": "Siapakah Penemu Kevlar?", "id": "Stephanie Kwolek." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Ginjal?", "id": "Nefrologi." },
  { "en": "Di Negara Mana Pertempuran Gallipoli Terjadi?", "id": "Turki (Kekaisaran Ottoman)." },
  { "en": "Siapakah Dewi Pagi Dalam Mitologi Romawi?", "id": "Aurora." },
  { "en": "Apa Nama Laut Pedalaman Di Asia Tenggara?", "id": "Laut Sulu." },
  { "en": "Siapa Yang Menulis Drama 'Long Day's Journey into Night'?", "id": "Eugene O'Neill." },
  { "en": "Apa Nama Ibukota Negara Mozambik?", "id": "Maputo." },
  { "en": "Siapakah Penemu Teflon?", "id": "Roy Plunkett." },
  { "en": "Apa Sebutan Untuk Studi Tentang Koin Dan Uang?", "id": "Numismatik." },
  { "en": "Siapakah Kaisar Romawi Yang Mengadopsi Augustus?", "id": "Julius Caesar." },
  { "en": "Apa Nama Alat Musik Perkusi Dari Indonesia?", "id": "Gamelan." },
  { "en": "Di Negara Mana Letak Gunung Aconcagua?", "id": "Argentina." },
  { "en": "Siapa Yang Menemukan Lubang Hitam (Konsep Teoretis)?", "id": "John Michell." },
  { "en": "Apa Nama Ibukota Negara Bagian Hawaii?", "id": "Honolulu." },
  { "en": "Siapakah Presiden Amerika Yang Menandatangani Deklarasi Kemerdekaan?", "id": "John Hancock (Presiden Kongres)." },
  { "en": "Apa Nama Tarian Barongsai Berasal Dari Mana?", "id": "Tiongkok." },
  { "en": "Apa Nama Perang Antara Iran Dan Irak?", "id": "Perang Iran-Irak." },
  { "en": "Siapa Sutradara Film 'Pan's Labyrinth'?", "id": "Guillermo Del Toro." },
  { "en": "Apa Nama Ibukota Negara Zambia?", "id": "Lusaka." },
  { "en": "Apa Kepanjangan Dari PaaS (Platform as a Service)?", "id": "Platform As A Service." },
  { "en": "Siapakah Bapak Teater Modern?", "id": "Henrik Ibsen." },
  { "en": "Apa Nama Sabuk Radiasi Yang Mengelilingi Bumi?", "id": "Sabuk Van Allen." },
  { "en": "Di Negara Mana Letak Angkor Thom?", "id": "Kamboja." },
  { "en": "Siapa Yang Menulis 'Twenty Thousand Leagues Under the Sea'?", "id": "Jules Verne." },
  { "en": "Apa Nama Bagian Tengah Atom?", "id": "Inti Atom." },
  { "en": "Apa Nama Ibukota Negara Botswana?", "id": "Gaborone." },
  { "en": "Siapa Yang Dijuluki 'Bapak Negara Singapura'?", "id": "Lee Kuan Yew." },
  { "en": "Apa Nama Mata Uang Resmi Negara Republik Ceko?", "id": "Koruna Ceko." },
  { "en": "Siapakah Penemu Kromatografi?", "id": "Mikhail Tsvet." },
  { "en": "Apa Nama Alat Untuk Mengukur Kecepatan Aliran Fluida?", "id": "Flowmeter." },
  { "en": "Siapa Pelukis Belanda Yang Terkenal Dengan 'Night Watch'?", "id": "Rembrandt." },
  { "en": "Apa Nama Ibukota Negara Namibia?", "id": "Windhoek." },
  { "en": "Siapakah Bapak Bakteriologi?", "id": "Louis Pasteur." },
  { "en": "Apa Nama Danau Terbesar Di Australia?", "id": "Danau Eyre." },
  { "en": "Di Benua Mana Letak Gurun Kalahari?", "id": "Afrika." },
  { "en": "Siapa Yang Menulis 'The Invisible Man'?", "id": "H. G. Wells." },
  { "en": "Apa Nama Kerajaan Islam Pertama Di Jawa?", "id": "Kerajaan Demak." },
  { "en": "Apa Nama Perang Saudara Di Rusia Setelah Revolusi?", "id": "Perang Saudara Rusia." },
  { "en": "Siapakah Bapak Sastra Fantasi Modern?", "id": "J. R. R. Tolkien." },
  { "en": "Apa Nama Satuan Untuk Mengukur Fluks Cahaya?", "id": "Lumen." },
  { "en": "Siapa Pemimpin Pemberontakan Budak Terkenal Di Roma?", "id": "Spartacus." },
  { "en": "Apa Nama Tarian Tongkat Dari Maluku?", "id": "Tari Bambu Gila." },
  { "en": "Apa Nama Ibukota Negara Suriname?", "id": "Paramaribo." },
  { "en": "Siapa Yang Mengembangkan Bahasa Pemrograman LISP?", "id": "John McCarthy." },
  { "en": "Apa Nama Lapisan Tengah Mata Manusia?", "id": "Koroid." },
  { "en": "Siapakah Pendiri Kekaisaran Akkadia?", "id": "Sargon Dari Akkad." },
  { "en": "Apa Nama Ibukota Negara Belize?", "id": "Belmopan." },
  { "en": "Siapa Yang Menulis 'Candide'?", "id": "Voltaire." },
  { "en": "Apa Nama Ibukota Negara Fiji?", "id": "Suva." },
  { "en": "Siapa Penulis Novel 'Catch-22'?", "id": "Joseph Heller." },
  { "en": "Apa Nama Batuan Yang Terbentuk Dari Sedimen?", "id": "Batuan Sedimen." },
  { "en": "Siapakah Dewa Pengobatan Dalam Mitologi Yunani?", "id": "Asclepius." },
  { "en": "Apa Kepanjangan Dari GUI (Graphical User Interface)?", "id": "Graphical User Interface." },
  { "en": "Di Negara Mana Letak Pegunungan Kaukasus?", "id": "Eurasia (Beberapa Negara)." },
  { "en": "Siapa Yang Merumuskan Hukum Tekanan Parsial Gas?", "id": "John Dalton." },
  { "en": "Apa Nama Planet Katai Terbesar Di Sabuk Asteroid?", "id": "Ceres." },
  { "en": "Apa Nama Mata Uang Resmi Negara Mesir?", "id": "Pound Mesir." },
  { "en": "Siapa Sutradara Film 'The Deer Hunter'?", "id": "Michael Cimino." },
  { "en": "Apa Nama Ibukota Negara Bagian Georgia, AS?", "id": "Atlanta." },
  { "en": "Siapakah Pemimpin Kuba Sebelum Fidel Castro?", "id": "Fulgencio Batista." },
  { "en": "Apa Nama Bagian Otak Untuk Memori Jangka Panjang?", "id": "Hipokampus." },
  { "en": "Di Kota Mana Markas Amnesti Internasional?", "id": "London, Inggris." },
  { "en": "Siapa Yang Menulis 'The Canterbury Tales'?", "id": "Geoffrey Chaucer." },
  { "en": "Apa Nama Ibukota Negara Qatar?", "id": "Doha." },
  { "en": "Siapa Yang Dianggap Sebagai Bapak Vaksinologi?", "id": "Edward Jenner." },
  { "en": "Apa Unsur Kimia Dengan Simbol Cs?", "id": "Sesium." },
  { "en": "Apa Nama Museum Seni Terkenal Di Florence?", "id": "Galeri Uffizi." },
  { "en": "Siapa Komposer Yang Menciptakan 'Messiah'?", "id": "George Frideric Handel." },
  { "en": "Apa Nama Ibukota Negara Lebanon?", "id": "Beirut." },
  { "en": "Siapa Yang Memimpin Revolusi Texas?", "id": "Sam Houston." },
  { "en": "Apa Nama Bentuk Energi Karena Gerakan?", "id": "Energi Kinetik." },
  { "en": "Apa Kepanjangan Dari P2P (Peer-to-Peer)?", "id": "Peer-To-Peer." },
  { "en": "Siapa Penulis 'One Flew Over the Cuckoo's Nest'?", "id": "Ken Kesey." },
  { "en": "Apa Nama Semenanjung Yang Dihuni Spanyol Dan Portugal?", "id": "Semenanjung Iberia." },
  { "en": "Siapa Yang Mengembangkan Teori Belajar Observasional?", "id": "Albert Bandura." },
  { "en": "Apa Nama Ibukota Negara Senegal?", "id": "Dakar." },
  { "en": "Apa Sebutan Untuk Studi Tentang Hubungan Manusia-Lingkungan?", "id": "Geografi Manusia." },
  { "en": "Siapakah Filsuf Yang Mengatakan 'Saya Berpikir, Maka Saya Ada'?", "id": "René Descartes." },
  { "en": "Apa Nama Senjata Tradisional Khas Madura?", "id": "Celurit." },
  { "en": "Siapa Sutradara Film 'Jaws'?", "id": "Steven Spielberg." },
  { "en": "Apa Nama Proses Pembusukan Tanpa Oksigen?", "id": "Anaerobik." },
  { "en": "Siapakah Permaisuri Napoleon Bonaparte Yang Pertama?", "id": "Joséphine De Beauharnais." },
  { "en": "Apa Nama Kitab Suci Agama Sikh?", "id": "Guru Granth Sahib." },
  { "en": "Siapa Yang Menulis 'A Farewell to Arms'?", "id": "Ernest Hemingway." },
  { "en": "Apa Nama Ibukota Negara Sudan?", "id": "Khartoum." },
  { "en": "Apa Simbol Kimia Untuk Unsur Kalsium?", "id": "Ca." },
  { "en": "Siapa Yang Merancang Katedral Notre Dame?", "id": "Beberapa Arsitek (Maurice De Sully)." },
  { "en": "Apa Nama Ibukota Negara San Marino?", "id": "Kota San Marino." },
  { "en": "Siapa Yang Mencetuskan Paham Skeptisisme?", "id": "Pyrrho." },
  { "en": "Apa Nama Satuan Ukuran Untuk Resistivitas Listrik?", "id": "Ohm-Meter." },
  { "en": "Siapa Yang Menjadi Diktator Spanyol Setelah Perang Saudara?", "id": "Francisco Franco." },
  { "en": "Apa Nama Kue Kering Khas Prancis?", "id": "Macaron." },
  { "en": "Apa Kepanjangan Dari VLAN (Virtual Local Area Network)?", "id": "Virtual Local Area Network." },
  { "en": "Siapa Yang Menulis 'The Color Purple'?", "id": "Alice Walker." },
  { "en": "Apa Nama Gurun Di Argentina?", "id": "Gurun Patagonia." },
  { "en": "Di Benua Mana Letak Sungai Yukon?", "id": "Amerika Utara." },
  { "en": "Siapa Yang Mendirikan Perusahaan Intel?", "id": "Gordon Moore Dan Robert Noyce." },
  { "en": "Apa Nama Ibukota Negara Pantai Gading?", "id": "Yamoussoukro." },
  { "en": "Siapakah Penemu Bakelit, Plastik Sintetis Pertama?", "id": "Leo Baekeland." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Kanker?", "id": "Onkologi." },
  { "en": "Di Negara Mana Pertempuran Kursk Terjadi?", "id": "Uni Soviet." },
  { "en": "Siapakah Dewa Anggur Dalam Mitologi Romawi?", "id": "Bacchus." },
  { "en": "Apa Nama Laut Di Utara Rusia?", "id": "Laut Barents." },
  { "en": "Siapa Yang Menulis Drama 'The Glass Menagerie'?", "id": "Tennessee Williams." },
  { "en": "Apa Nama Ibukota Negara Mali?", "id": "Bamako." },
  { "en": "Siapakah Penemu Stetoskop Modern?", "id": "Arthur Leared." },
  { "en": "Apa Sebutan Untuk Studi Tentang Serangga?", "id": "Entomologi." },
  { "en": "Siapakah Kaisar Romawi Yang Membagi Kekaisaran Menjadi Dua?", "id": "Diokletianus." },
  { "en": "Apa Nama Alat Musik Tiup Tradisional Skotlandia?", "id": "Bagpipe." },
  { "en": "Di Negara Mana Letak Gunung Sinai?", "id": "Mesir." },
  { "en": "Siapa Yang Menemukan Sinar Kosmik?", "id": "Victor Hess." },
  { "en": "Apa Nama Ibukota Negara Bagian Nevada?", "id": "Carson City." },
  { "en": "Siapakah Presiden Amerika Serikat Selama Perang Dunia I?", "id": "Woodrow Wilson." },
  { "en": "Apa Nama Tarian Tradisional Dari Brasil?", "id": "Samba." },
  { "en": "Apa Nama Perang Antara Inggris Dan Argentina 1982?", "id": "Perang Falklands." },
  { "en": "Siapa Sutradara Film 'Good Will Hunting'?", "id": "Gus Van Sant." },
  { "en": "Apa Nama Ibukota Negara Burkina Faso?", "id": "Ouagadougou." },
  { "en": "Apa Kepanjangan Dari IaaS (Infrastructure as a Service)?", "id": "Infrastructure As A Service." },
  { "en": "Siapakah Bapak Filsafat Ilmu?", "id": "Karl Popper." },
  { "en": "Apa Nama Kumpulan Bintang Yang Membentuk Pola?", "id": "Konstelasi." },
  { "en": "Di Negara Mana Letak Tembok Berlin?", "id": "Jerman." },
  { "en": "Siapa Yang Menulis 'Around the World in Eighty Days'?", "id": "Jules Verne." },
  { "en": "Apa Nama Bagian Dalam Biji Yang Tumbuh?", "id": "Embrio." },
  { "en": "Apa Nama Ibukota Negara Chad?", "id": "N'Djamena." },
  { "en": "Siapa Yang Dijuluki 'Bapak Negara Bangladesh'?", "id": "Sheikh Mujibur Rahman." },
  { "en": "Apa Nama Mata Uang Resmi Negara Uni Emirat Arab?", "id": "Dirham UEA." },
  { "en": "Siapakah Penemu Pemindai CT (Computed Tomography)?", "id": "Godfrey Hounsfield." },
  { "en": "Apa Nama Alat Untuk Mengukur Gelombang Seismik?", "id": "Seismograf." },
  { "en": "Siapa Pelukis Belanda Yang Terkenal Dengan 'The Milkmaid'?", "id": "Johannes Vermeer." },
  { "en": "Apa Nama Ibukota Negara Niger?", "id": "Niamey." },
  { "en": "Siapakah Bapak Genetika?", "id": "Gregor Mendel." },
  { "en": "Apa Nama Danau Garam Terbesar Di Belahan Barat?", "id": "Danau Garam Besar." },
  { "en": "Di Benua Mana Letak Semenanjung Korea?", "id": "Asia." },
  { "en": "Siapa Yang Menulis 'The Island of Doctor Moreau'?", "id": "H. G. Wells." },
  { "en": "Apa Nama Kerajaan Buddha Terbesar Di Sumatra?", "id": "Kerajaan Sriwijaya." },
  { "en": "Apa Nama Perang Antara Qing Dan Inggris?", "id": "Perang Candu." },
  { "en": "Siapakah Bapak Sastra Detektif?", "id": "Edgar Allan Poe." },
  { "en": "Apa Nama Satuan Untuk Mengukur Dosis Radiasi?", "id": "Sievert." },
  { "en": "Siapa Pemimpin Revolusi Kuba Bersama Fidel Castro?", "id": "Che Guevara." },
  { "en": "Apa Nama Tarian Piring Dari Sumatra Barat?", "id": "Tari Piring." },
  { "en": "Apa Nama Ibukota Negara Haiti?", "id": "Port-au-Prince." },
  { "en": "Siapa Yang Mengembangkan Bahasa Pemrograman COBOL?", "id": "Grace Hopper." },
  { "en": "Apa Nama Lapisan Tipis Di Belakang Mata?", "id": "Retina." },
  { "en": "Siapakah Pendiri Kekaisaran Gupta Di India?", "id": "Sri Gupta." },
  { "en": "Apa Nama Ibukota Negara Kuba?", "id": "Havana." },
  { "en": "Siapa Yang Menulis 'A Modest Proposal'?", "id": "Jonathan Swift." },
  { "en": "Apa Nama Ibukota Negara Papua Nugini?", "id": "Port Moresby." },
  { "en": "Siapa Penulis Novel 'The Handmaid's Tale'?", "id": "Margaret Atwood." },
  { "en": "Apa Nama Hukum Gas Yang Menghubungkan Volume Suhu?", "id": "Hukum Charles." },
  { "en": "Siapakah Dewa Kekacauan Dalam Mitologi Mesir?", "id": "Set." },
  { "en": "Apa Kepanjangan Dari IDE (Integrated Development Environment)?", "id": "Integrated Development Environment." },
  { "en": "Di Negara Mana Letak Gurun Namib?", "id": "Namibia." },
  { "en": "Siapa Yang Merumuskan Hukum Perbandingan Volume?", "id": "Joseph Louis Gay-Lussac." },
  { "en": "Apa Nama Planet Katai Terkenal Selain Pluto?", "id": "Eris." },
  { "en": "Apa Nama Mata Uang Resmi Negara Arab Saudi?", "id": "Riyal Saudi." },
  { "en": "Siapa Sutradara Film 'Chinatown'?", "id": "Roman Polanski." },
  { "en": "Apa Nama Ibukota Negara Bagian Utah?", "id": "Salt Lake City." },
  { "en": "Siapakah Kaisar Terakhir Dinasti Qing Tiongkok?", "id": "Puyi." },
  { "en": "Apa Nama Bagian Otak Untuk Pengambilan Keputusan?", "id": "Korteks Prefrontal." },
  { "en": "Di Kota Mana Markas Transparency International?", "id": "Berlin, Jerman." },
  { "en": "Siapa Yang Menulis 'The Pilgrim's Progress'?", "id": "John Bunyan." },
  { "en": "Apa Nama Ibukota Negara Oman?", "id": "Muskat." },
  { "en": "Siapa Yang Dianggap Sebagai Bapak Mikrobiologi?", "id": "Antonie Van Leeuwenhoek." },
  { "en": "Apa Unsur Kimia Dengan Simbol Fr?", "id": "Fransium." },
  { "en": "Apa Nama Museum Seni Terkenal Di St. Petersburg?", "id": "Museum Hermitage." },
  { "en": "Siapa Komposer Yang Menciptakan 'Peer Gynt Suite'?", "id": "Edvard Grieg." },
  { "en": "Apa Nama Ibukota Negara Yordania?", "id": "Amman." },
  { "en": "Siapa Yang Memimpin Gerakan Solidaritas Di Polandia?", "id": "Lech Wałęsa." },
  { "en": "Apa Nama Proses Pergerakan Air Melewati Membran?", "id": "Osmosis." },
  { "en": "Apa Kepanjangan Dari RAID (Redundant Array of Independent Disks)?", "id": "Redundant Array Of Independent Disks." },
  { "en": "Siapa Penulis 'The Hitchhiker's Guide to the Galaxy'?", "id": "Douglas Adams." },
  { "en": "Apa Nama Semenanjung Yang Membentuk Daratan Denmark?", "id": "Semenanjung Jutland." },
  { "en": "Siapa Yang Mengembangkan Teori Belajar Sosial?", "id": "Albert Bandura." },
  { "en": "Apa Nama Ibukota Negara Kamerun?", "id": "Yaoundé." },
  { "en": "Apa Sebutan Untuk Studi Tentang Awan?", "id": "Nefologi." },
  { "en": "Siapakah Filsuf Yang Mengembangkan 'Imperatif Kategoris'?", "id": "Immanuel Kant." },
  { "en": "Apa Nama Tarian Tradisional Dari Jawa Tengah?", "id": "Tari Gambyong." },
  { "en": "Siapa Sutradara Film 'Raging Bull'?", "id": "Martin Scorsese." },
  { "en": "Apa Nama Gula Utama Yang Terdapat Dalam Darah?", "id": "Glukosa." },
  { "en": "Siapakah Istri Kaisar Justinian Yang Berpengaruh?", "id": "Theodora." },
  { "en": "Apa Nama Kitab Suci Agama Zoroastrianisme?", "id": "Avesta." },
  { "en": "Siapa Yang Menulis 'For Whom the Bell Tolls'?", "id": "Ernest Hemingway." },
  { "en": "Apa Nama Ibukota Negara Ethiopia?", "id": "Addis Ababa." },
  { "en": "Apa Simbol Kimia Untuk Unsur Klorin?", "id": "Cl." },
  { "en": "Siapa Yang Merancang Gedung Empire State?", "id": "Shreve, Lamb & Harmon." },
  { "en": "Apa Nama Ibukota Negara Liechtenstein?", "id": "Vaduz." },
  { "en": "Siapa Yang Mencetuskan Paham Deontologi?", "id": "Immanuel Kant." },
  { "en": "Apa Nama Satuan Ukuran Untuk Kerja Atau Energi?", "id": "Joule." },
  { "en": "Siapa Yang Menjadi Diktator Rumania Yang Digulingkan?", "id": "Nicolae Ceaușescu." },
  { "en": "Apa Nama Saus Pedas Khas Thailand?", "id": "Saus Sriracha." },
  { "en": "Apa Kepanjangan Dari NFC (Near Field Communication)?", "id": "Near Field Communication." },
  { "en": "Siapa Yang Menulis 'As I Lay Dying'?", "id": "William Faulkner." },
  { "en": "Apa Nama Gurun Terbesar Di Amerika Utara?", "id": "Gurun Great Basin." },
  { "en": "Di Benua Mana Letak Sungai Volga?", "id": "Eropa." },
  { "en": "Siapa Yang Mendirikan Perusahaan Dell?", "id": "Michael Dell." },
  { "en": "Apa Nama Ibukota Negara Ghana?", "id": "Accra." },
  { "en": "Siapakah Penemu Siklotron?", "id": "Ernest Lawrence." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Penuaan?", "id": "Geriatri." },
  { "en": "Di Negara Mana Pertempuran Austerlitz Terjadi?", "id": "Kekaisaran Austria (Sekarang Ceko)." },
  { "en": "Siapakah Dewa Cinta Dalam Mitologi Romawi?", "id": "Cupid." },
  { "en": "Apa Nama Laut Yang Terletak Antara Inggris Dan Skandinavia?", "id": "Laut Utara." },
  { "en": "Siapa Yang Menulis Drama 'Oedipus Rex'?", "id": "Sophocles." },
  { "en": "Apa Nama Ibukota Negara Uganda?", "id": "Kampala." },
  { "en": "Siapakah Penemu Polio Vaksin (Suntik)?", "id": "Jonas Salk." },
  { "en": "Apa Sebutan Untuk Studi Tentang Gunung Berapi?", "id": "Vulkanologi." },
  { "en": "Siapakah Ratu Mesir Terakhir Dari Dinasti Ptolemaik?", "id": "Cleopatra VII." },
  { "en": "Apa Nama Alat Musik Gesek Yang Lebih Besar Dari Biola?", "id": "Viola." },
  { "en": "Di Negara Mana Letak Matterhorn?", "id": "Swiss Dan Italia." },
  { "en": "Siapa Yang Menemukan Positron?", "id": "Carl D. Anderson." },
  { "en": "Apa Nama Ibukota Negara Bagian Wisconsin?", "id": "Madison." },
  { "en": "Siapakah Presiden Amerika Serikat Ke-40?", "id": "Ronald Reagan." },
  { "en": "Apa Nama Seni Bela Diri Dari Thailand?", "id": "Muay Thai." },
  { "en": "Apa Nama Perang Antara Roma Dan Yahudi?", "id": "Perang Yahudi-Romawi." },
  { "en": "Siapa Sutradara Film 'Eternal Sunshine of the Spotless Mind'?", "id": "Michel Gondry." },
  { "en": "Apa Nama Ibukota Negara Tanzania?", "id": "Dodoma." },
  { "en": "Apa Kepanjangan Dari VPN (Virtual Private Network)?", "id": "Virtual Private Network." },
  { "en": "Siapakah Bapak Sastra Pencerahan Skotlandia?", "id": "Robert Burns." },
  { "en": "Apa Nama Awan Tertinggi Di Atmosfer?", "id": "Awan Sirus." },
  { "en": "Di Negara Mana Letak Istana Versailles?", "id": "Perancis." },
  { "en": "Siapa Yang Menulis 'Journey to the Center of the Earth'?", "id": "Jules Verne." },
  { "en": "Apa Nama Jaringan Pembuluh Di Daun Tumbuhan?", "id": "Xilem Dan Floem." },
  { "en": "Apa Nama Ibukota Negara Jamaika?", "id": "Kingston." },
  { "en": "Siapa Yang Dijuluki 'Bapak Negara Turki'?", "id": "Mustafa Kemal Atatürk." },
  { "en": "Apa Nama Mata Uang Resmi Negara Selandia Baru?", "id": "Dolar Selandia Baru." },
  { "en": "Siapakah Penemu Mikroskop Elektron?", "id": "Ernst Ruska Dan Max Knoll." },
  { "en": "Apa Nama Alat Untuk Mengukur Kecepatan Rotasi?", "id": "Takometer." },
  { "en": "Siapa Pelukis Belanda Yang Terkenal Dengan Potret Dirinya?", "id": "Rembrandt Van Rijn." },
  { "en": "Apa Nama Ibukota Negara Liberia?", "id": "Monrovia." },
  { "en": "Siapakah Bapak Patologi Modern?", "id": "Rudolf Virchow." },
  { "en": "Apa Nama Danau Kawah Terbesar Di Dunia?", "id": "Danau Toba." },
  { "en": "Di Benua Mana Letak Sungai Ural?", "id": "Asia Dan Eropa." },
  { "en": "Siapa Yang Menulis 'The Martian Chronicles'?", "id": "Ray Bradbury." },
  { "en": "Apa Nama Perang Kemerdekaan Yunani Melawan Siapa?", "id": "Kekaisaran Ottoman." },
  { "en": "Siapakah Bapak Teori Kritis?", "id": "Max Horkheimer." },
  { "en": "Apa Nama Satuan Untuk Mengukur Energi Potensial Listrik?", "id": "Volt." },
  { "en": "Siapa Pemimpin Pemberontakan Taiping Di Tiongkok?", "id": "Hong Xiuquan." },
  { "en": "Apa Nama Tarian Perang Suku Maori?", "id": "Haka." },
  { "en": "Apa Nama Ibukota Negara Kaledonia Baru?", "id": "Nouméa." },
  { "en": "Siapa Yang Mengembangkan Bahasa Pemrograman C#?", "id": "Microsoft." },
  { "en": "Apa Nama Bagian Telinga Yang Mengubah Getaran Menjadi Sinyal?", "id": "Koklea." },
  { "en": "Siapakah Pendiri Kekaisaran Romawi Suci?", "id": "Charlemagne." },
  { "en": "Apa Nama Ibukota Negara Dominika?", "id": "Roseau." },
  { "en": "Siapa Yang Menulis 'Democracy in America'?", "id": "Alexis De Tocqueville." },
  { "en": "Apa Nama Ibukota Negara Samoa?", "id": "Apia." },
  { "en": "Siapa Penulis Novel Fiksi Ilmiah 'Dune'?", "id": "Frank Herbert." },
  { "en": "Apa Nama Skala Untuk Mengukur Kekerasan Mineral?", "id": "Skala Mohs." },
  { "en": "Siapakah Dewa Penipu Dalam Mitologi Nordik?", "id": "Loki." },
  { "en": "Apa Kepanjangan Dari IoT (Internet of Things)?", "id": "Internet Of Things." },
  { "en": "Di Negara Mana Letak Dataran Tinggi Golan?", "id": "Diakui Suriah, diduduki Israel." },
  { "en": "Siapa Yang Merumuskan Hukum Termodinamika Kedua?", "id": "Rudolf Clausius." },
  { "en": "Apa Nama Awan Debu Dan Gas Di Luar Angkasa?", "id": "Nebula." },
  { "en": "Apa Nama Mata Uang Resmi Negara Ghana?", "id": "Cedi Ghana." },
  { "en": "Siapa Sutradara Film 'Blade Runner 2049'?", "id": "Denis Villeneuve." },
  { "en": "Apa Nama Ibukota Negara Bagian Minnesota?", "id": "Saint Paul." },
  { "en": "Siapakah Ratu Iceni Yang Memimpin Pemberontakan Melawan Roma?", "id": "Boudica." },
  { "en": "Apa Nama Bagian Neuron Yang Mengirim Sinyal?", "id": "Akson." },
  { "en": "Di Kota Mana Markas Pengadilan Kriminal Internasional (ICC)?", "id": "Den Haag, Belanda." },
  { "en": "Siapa Yang Menulis 'The Prince'?", "id": "Niccolò Machiavelli." },
  { "en": "Apa Nama Ibukota Negara Kazakhstan?", "id": "Astana." },
  { "en": "Siapa Yang Dianggap Sebagai Bapak Virologi?", "id": "Martinus Beijerinck." },
  { "en": "Apa Unsur Kimia Dengan Simbol Ra?", "id": "Radium." },
  { "en": "Apa Nama Museum Sejarah Alam Terkenal Di London?", "id": "Natural History Museum." },
  { "en": "Siapa Komposer Yang Menciptakan 'Also sprach Zarathustra'?", "id": "Richard Strauss." },
  { "en": "Apa Nama Ibukota Negara Turkmenistan?", "id": "Ashgabat." },
  { "en": "Siapa Yang Memimpin Pemberontakan Budak Di Haiti?", "id": "Toussaint Louverture." },
  { "en": "Apa Nama Proses Penguapan Air Dari Permukaan?", "id": "Evaporasi." },
  { "en": "Apa Kepanjangan Dari SAN (Storage Area Network)?", "id": "Storage Area Network." },
  { "en": "Siapa Penulis 'The Foundation Series'?", "id": "Isaac Asimov." },
  { "en": "Apa Nama Semenanjung Yang Dihuni Yunani?", "id": "Semenanjung Balkan." },
  { "en": "Siapa Yang Mengembangkan Teori Pengkondisian Operan?", "id": "B. F. Skinner." },
  { "en": "Apa Nama Ibukota Negara Togo?", "id": "Lomé." },
  { "en": "Apa Sebutan Untuk Studi Tentang Bahasa Kuno?", "id": "Filologi." },
  { "en": "Siapakah Filsuf Yang Mengembangkan 'The Allegory of the Cave'?", "id": "Plato." },
  { "en": "Apa Nama Pertemuan Negara Asia-Afrika 1955 Di Bandung?", "id": "Konferensi Asia-Afrika." },
  { "en": "Siapa Sutradara Film 'No Country for Old Men'?", "id": "Coen Bersaudara." },
  { "en": "Apa Nama Hormon Stres Utama Dalam Tubuh?", "id": "Kortisol." },
  { "en": "Siapakah Jenderal Athena Dalam Perang Peloponnesia?", "id": "Pericles." },
  { "en": "Apa Nama Kitab Suci Agama Jainisme?", "id": "Agama Sutra." },
  { "en": "Siapa Yang Menulis 'The Sun Also Rises'?", "id": "Ernest Hemingway." },
  { "en": "Apa Nama Ibukota Negara Sudan Selatan?", "id": "Juba." },
  { "en": "Apa Simbol Kimia Untuk Unsur Timah?", "id": "Sn (Stannum)." },
  { "en": "Siapa Yang Merancang Burj Khalifa Di Dubai?", "id": "Adrian Smith." },
  { "en": "Apa Nama Ibukota Negara San Marino?", "id": "San Marino." },
  { "en": "Siapa Yang Mencetuskan Paham Absurdisme?", "id": "Albert Camus." },
  { "en": "Apa Nama Satuan Ukuran Untuk Aktivitas Radioaktif?", "id": "Becquerel." },
  { "en": "Siapa Yang Menjadi Diktator Filipina Selama 20 Tahun?", "id": "Ferdinand Marcos." },
  { "en": "Apa Nama Sup Dingin Khas Spanyol?", "id": "Gazpacho." },
  { "en": "Apa Kepanjangan Dari DNSSEC (Domain Name System Security Extensions)?", "id": "Domain Name System Security Extensions." },
  { "en": "Siapa Yang Menulis 'Lolita'?", "id": "Vladimir Nabokov." },
  { "en": "Apa Nama Gurun Garam Terbesar Di Dunia?", "id": "Salar De Uyuni." },
  { "en": "Di Benua Mana Letak Sungai Mekong?", "id": "Asia." },
  { "en": "Siapa Yang Mendirikan Perusahaan Alibaba?", "id": "Jack Ma." },
  { "en": "Apa Nama Ibukota Negara Benin?", "id": "Porto-Novo." },
  { "en": "Siapakah Penemu Penisilin Secara Tidak Sengaja?", "id": "Alexander Fleming." },
  { "en": "Apa Nama Cabang Kedokteran Tentang Darah?", "id": "Hematologi." },
  { "en": "Di Negara Mana Pertempuran Hastings Terjadi?", "id": "Inggris." },
  { "en": "Siapakah Dewi Berburu Dalam Mitologi Yunani?", "id": "Artemis." },
  { "en": "Apa Nama Laut Yang Berbatasan Dengan Skandinavia Dan Eropa?", "id": "Laut Baltik." },
  { "en": "Siapa Yang Menulis Drama 'Antigone'?", "id": "Sophocles." },
  { "en": "Apa Nama Ibukota Negara Gabon?", "id": "Libreville." },
  { "en": "Siapakah Penemu Vaksin Oral Polio?", "id": "Albert Sabin." },
  { "en": "Apa Sebutan Untuk Studi Tentang Cacing?", "id": "Helmintologi." },
  { "en": "Siapakah Kaisar Romawi Yang Memerintah Paling Singkat?", "id": "Gordian I Dan II." },
  { "en": "Apa Nama Alat Musik Tiup Dari Tanduk Hewan?", "id": "Shofar." },
  { "en": "Di Negara Mana Letak Uluru (Ayers Rock)?", "id": "Australia." },
  { "en": "Siapa Yang Menemukan Kuar (Quark)?", "id": "Murray Gell-Mann Dan George Zweig." },
  { "en": "Apa Nama Ibukota Negara Bagian Kentucky?", "id": "Frankfort." },
  { "en": "Siapakah Presiden AS Yang Memimpin Selama Krisis Rudal Kuba?", "id": "John F. Kennedy." },
  { "en": "Apa Nama Gulat Tradisional Jepang?", "id": "Sumo." },
  { "en": "Apa Nama Perang Yang Mengakhiri Kekaisaran Napoleon?", "id": "Perang Koalisi Keenam." },
  { "en": "Siapa Sutradara Film 'Casablanca'?", "id": "Michael Curtiz." },
  { "en": "Apa Nama Ibukota Negara Guinea?", "id": "Conakry." },
  { "en": "Apa Kepanjangan Dari API (Application Programming Interface)?", "id": "Application Programming Interface." },
  { "en": "Siapakah Bapak Filsafat Proses?", "id": "Alfred North Whitehead." },
  { "en": "Apa Nama Titik Di Langit Tepat Di Atas Pengamat?", "id": "Zenit." },
  { "en": "Di Negara Mana Letak Hagia Sophia?", "id": "Turki." },
  { "en": "Siapa Yang Menulis 'The Catcher in the Rye'?", "id": "J. D. Salinger." },
  { "en": "Apa Nama Lapisan Terluar Biji Tumbuhan?", "id": "Testa." },
  { "en": "Apa Nama Ibukota Negara Kongo?", "id": "Brazzaville." },
  { "en": "Siapa Yang Dijuluki 'Bapak Negara Vietnam Modern'?", "id": "Ho Chi Minh." },
  { "en": "Apa Nama Mata Uang Resmi Negara Peru?", "id": "Sol." },
  { "en": "Siapakah Penemu Resonansi Magnetik Nuklir (NMR)?", "id": "Isidor Rabi." },
  { "en": "Apa Nama Alat Untuk Mengukur Ketinggian?", "id": "Altimeter." },
  { "en": "Siapa Pelukis Spanyol Yang Memimpin Gerakan Kubisme?", "id": "Pablo Picasso." },
  { "en": "Apa Nama Ibukota Negara Mauritania?", "id": "Nouakchott." },
  { "en": "Siapakah Bapak Epidemiologi Modern?", "id": "John Snow." },
  { "en": "Apa Nama Palung Terdalam Di Samudra Atlantik?", "id": "Palung Puerto Rico." },
  { "en": "Di Benua Mana Letak Selat Gibraltar?", "id": "Eropa Dan Afrika." },
  { "en": "Siapa Yang Menulis 'The Grapes of Wrath'?", "id": "John Steinbeck." },
  { "en": "Apa Nama Perang Kemerdekaan Aljazair Melawan Siapa?", "id": "Perancis." },
  { "en": "Siapakah Bapak Humanisme Sekuler?", "id": "Paul Kurtz." },
  { "en": "Apa Nama Satuan Untuk Mengukur Iluminasi?", "id": "Lux." },
  { "en": "Siapa Pemimpin Pemberontakan Petani Di Jerman?", "id": "Thomas Müntzer." },
  { "en": "Apa Nama Festival Lentera Di Thailand?", "id": "Loi Krathong." },
  { "en": "Apa Nama Ibukota Negara Tonga?", "id": "Nukuʻalofa." },
  { "en": "Siapa Yang Mengembangkan Bahasa Pemrograman Swift?", "id": "Apple Inc." },
  { "en": "Apa Nama Bagian Mata Yang Mengontrol Cahaya Masuk?", "id": "Iris." },
  { "en": "Siapakah Pendiri Dinasti Achaemenid Persia?", "id": "Koresh Agung." },
  { "en": "Apa Nama Ibukota Negara Vanuatu?", "id": "Port Vila." },
  { "en": "Siapa Yang Menulis 'The Stranger'?", "id": "Albert Camus." }


        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
