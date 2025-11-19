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


  { "en": "Apa Itu Gerbang Logika? (Logic Gate)", "id": "Dasar Rangkaian Digital (AND, OR, NOT)." },
  { "en": "Apa Itu Gerbang AND?", "id": "Output 1 Jika Semua Input 1." },
  { "en": "Apa Itu Gerbang OR?", "id": "Output 1 Jika Salah Satu Input 1." },
  { "en": "Apa Itu Gerbang NOT? (Inverter)", "id": "Output Membalik Nilai Input." },
  { "en": "Apa Itu Gerbang NAND?", "id": "Gabungan Gerbang AND Dan NOT." },
  { "en": "Apa Itu Gerbang NOR?", "id": "Gabungan Gerbang OR Dan NOT." },
  { "en": "Apa Itu Gerbang XOR? (Exclusive OR)", "id": "Output 1 Jika Input Berbeda." },
  { "en": "Apa Itu Gerbang XNOR?", "id": "Output 1 Jika Input Sama." },
  { "en": "Apa Itu Aljabar Boolean?", "id": "Matematika Logika Digital (0 Dan 1)." },
  { "en": "Apa Itu Peta Karnaugh? (K-Map)", "id": "Metode Grafis Penyederhanaan Logika." },
  { "en": "Apa Itu Flip-Flop?", "id": "Rangkaian Penyimpan Data Satu Bit." },
  { "en": "Apa Itu Flip-Flop SR?", "id": "Flip-Flop Set, Reset." },
  { "en": "Apa Itu Flip-Flop D?", "id": "Flip-Flop Data (Menyimpan Input D)." },
  { "en": "Apa Itu Flip-Flop JK?", "id": "Flip-Flop Universal (JK, Toggle)." },
  { "en": "Apa Itu Flip-Flop T?", "id": "Flip-Flop Toggle (Membalik Output)." },
  { "en": "Apa Itu Register?", "id": "Kumpulan Flip-Flop Penyimpan Data (Word)." },
  { "en": "Apa Itu Register Geser? (Shift Register)", "id": "Menggeser Data Antar Flip-Flop." },
  { "en": "Apa Itu Pencacah? (Counter)", "id": "Rangkaian Menghitung Urutan Biner." },
  { "en": "Apa Itu Counter Asinkron? (Ripple)", "id": "Flip-Flop Tidak Dipicu Clock Bersamaan." },
  { "en": "Apa Itu Counter Sinkron?", "id": "Flip-Flop Dipicu Clock Bersamaan." },
  { "en": "Apa Itu Multiplexer? (MUX)", "id": "Memilih Satu Dari Banyak Input." },
  { "en": "Apa Itu Demultiplexer? (DEMUX)", "id": "Mengirim Satu Input Ke Banyak Output." },
  { "en": "Apa Itu Encoder?", "id": "Mengubah Input (Desimal) Ke Kode Biner." },
  { "en": "Apa Itu Decoder?", "id": "Mengubah Kode Biner Ke Output (Desimal)." },
  { "en": "Apa Itu Decoder BCD Ke 7-Segmen?", "id": "Mengubah Biner Ke Tampilan Layar 7-Segmen." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Dalam Satu Chip IC." },
  { "en": "Apa Komponen Utama Mikrokontroler?", "id": "CPU, Memori (RAM, ROM), Port I/O." },
  { "en": "Apa Contoh Mikrokontroler Populer?", "id": "Arduino (Atmel AVR), Raspberry Pi (ARM)." },
  { "en": "Apa Itu Port I/O? (Input/Output)", "id": "Pin Komunikasi Mikrokontroler Dunia Luar." },
  { "en": "Apa Itu Memori ROM? (Read Only Memory)", "id": "Memori Penyimpan Program (Non-Volatile)." },
  { "en": "Apa Itu Memori RAM? (Random Access Memory)", "id": "Memori Penyimpan Data Sementara (Volatile)." },
  { "en": "Apa Itu Volatile Memory?", "id": "Data Hilang Saat Listrik Mati (RAM)." },
  { "en": "Apa Itu Non-Volatile Memory?", "id": "Data Tetap Ada Listrik Mati (ROM, Flash)." },
  { "en": "Apa Itu EEPROM? (Electrically Erasable Programmable ROM)", "id": "ROM Bisa Dihapus, Tulis Ulang Listrik." },
  { "en": "Apa Itu Bahasa Assembly?", "id": "Bahasa Pemrograman Tingkat Rendah (Mesin)." },
  { "en": "Apa Itu Bahasa C?", "id": "Bahasa Pemrograman Populer Mikrokontroler." },
  { "en": "Apa Itu Compiler?", "id": "Menerjemahkan Bahasa Tinggi Ke Bahasa Mesin." },
  { "en": "Apa Itu IDE? (Integrated Development Environment)", "id": "Lingkungan Pengembangan Perangkat Lunak." },
  { "en": "Apa Itu Debugger?", "id": "Alat Mencari Kesalahan (Bug) Program." },
  { "en": "Apa Itu Interrupt?", "id": "Sinyal Mendesak Menghentikan Program Utama." },
  { "en": "Apa Itu Interrupt Service Routine? (ISR)", "id": "Fungsi Khusus Menangani Interrupt." },
  { "en": "Apa Itu Timer Mikrokontroler?", "id": "Modul Penghitung Waktu Internal." },
  { "en": "Apa Itu Watchdog Timer? (WDT)", "id": "Timer Mereset Mikrokontroler Jika Hang." },
  { "en": "Apa Itu Brown-Out Reset? (BOR)", "id": "Mereset Mikrokontroler Tegangan Terlalu Rendah." },
  { "en": "Apa Itu Osilator Internal?", "id": "Sumber Clock Internal Mikrokontroler." },
  { "en": "Apa Itu Kristal Eksternal? (Crystal)", "id": "Sumber Clock Eksternal Lebih Akurat." },
  { "en": "Apa Itu Komunikasi Serial?", "id": "Pengiriman Data Satu Bit Bergantian." },
  { "en": "Apa Itu Komunikasi Paralel?", "id": "Pengiriman Data Banyak Bit Bersamaan." },
  { "en": "Apa Itu UART? (Universal Asynchronous Receiver/Transmitter)", "id": "Modul Komunikasi Serial Asinkron." },
  { "en": "Apa Itu Baud Rate?", "id": "Kecepatan Pengiriman Data Serial (Bit/Detik)." },
  { "en": "Apa Itu Komunikasi Sinkron?", "id": "Komunikasi Serial Menggunakan Sinyal Clock." },
  { "en": "Apa Itu SPI? (Serial Peripheral Interface)", "id": "Protokol Komunikasi Serial Sinkron (4 Kawat)." },
  { "en": "Apa Itu I2C? (Inter-Integrated Circuit)", "id": "Protokol Komunikasi Serial Sinkron (2 Kawat)." },
  { "en": "Apa Itu Kawat SCL? (Serial Clock)", "id": "Jalur Clock Protokol I2C." },
  { "en": "Apa Itu Kawat SDA? (Serial Data)", "id": "Jalur Data Protokol I2C." },
  { "en": "Apa Itu Sistem Embedded?", "id": "Sistem Komputer Tertanam Fungsi Spesifik." },
  { "en": "Apa Itu Real-Time Operating System? (RTOS)", "id": "Sistem Operasi Respon Waktu Nyata." },
  { "en": "Apa Itu FPGA? (Field Programmable Gate Array)", "id": "Chip Logika Digital Dapat Diprogram Ulang." },
  { "en": "Apa Beda FPGA, Mikrokontroler?", "id": "FPGA Pemrosesan Paralel, Mikrokontroler Serial." },
  { "en": "Apa Itu Bahasa VHDL?", "id": "Bahasa Pemrograman Deskripsi Perangkat Keras (FPGA)." },
  { "en": "Apa Itu Bahasa Verilog?", "id": "Bahasa Deskripsi Perangkat Keras (FPGA)." },
  { "en": "Apa Itu CPLD? (Complex Programmable Logic Device)", "id": "Perangkat Logika Terprogram (Dibawah FPGA)." },
  { "en": "Apa Itu ASIC? (Application Specific Integrated Circuit)", "id": "Chip IC Didesain Kustom Fungsi Spesifik." },
  { "en": "Apa Itu Dioda LED? (Light Emitting Diode)", "id": "Dioda Memancarkan Cahaya Saat Dialiri Arus." },
  { "en": "Apa Itu Dioda Foto? (Photodiode)", "id": "Dioda Mendeteksi Cahaya (Arus Berubah)." },
  { "en": "Apa Itu Transistor Foto? (Phototransistor)", "id": "Transistor Dikendalikan Intensitas Cahaya." },
  { "en": "Apa Itu Dioda Schottky?", "id": "Dioda Tegangan Maju Rendah, Switching Cepat." },
  { "en": "Apa Itu Dioda Varactor? (Varicap)", "id": "Dioda Kapasitansi Berubah Sesuai Tegangan." },
  { "en": "Apa Itu Dioda Tunnel?", "id": "Dioda Efek Terowongan Kuantum (Frekuensi Tinggi)." },
  { "en": "Apa Itu Dioda Gunn?", "id": "Dioda Osilator Frekuensi Gelombang Mikro." },
  { "en": "Apa Itu Dioda IMPATT?", "id": "Dioda Osilator Daya Tinggi Gelombang Mikro." },
  { "en": "Apa Itu Dioda PIN?", "id": "Dioda Resistor Variabel Frekuensi Tinggi (RF)." },
  { "en": "Apa Itu Sirkuit Terpadu? (IC)", "id": "Komponen Elektronik Terintegrasi Dalam Chip." },
  { "en": "Apa Itu IC Linier?", "id": "IC Mengolah Sinyal Analog (Op-Amp)." },
  { "en": "Apa Itu IC Digital?", "id": "IC Mengolah Sinyal Digital (Gerbang Logika)." },
  { "en": "Apa Itu IC TTL? (Transistor-Transistor Logic)", "id": "Keluarga IC Logika Digital (Tegangan 5V)." },
  { "en": "Apa Itu IC CMOS? (Complementary Metal Oxide Semiconductor)", "id": "Keluarga IC Logika Digital (Daya Rendah)." },
  { "en": "Apa Itu Level Tegangan TTL?", "id": "Logika 1 (Tinggi) 2V-5V, Logika 0 (Rendah) 0V-0.8V." },
  { "en": "Apa Itu Level Tegangan CMOS?", "id": "Tegangan Logika Bervariasi (Tergantung VCC)." },
  { "en": "Apa Itu Fan-Out?", "id": "Jumlah Maksimum Input Digerakkan Satu Output." },
  { "en": "Apa Itu Fan-In?", "id": "Jumlah Input Maksimum Gerbang Logika." },
  { "en": "Apa Itu Waktu Propagasi Tunda? (Propagation Delay)", "id": "Waktu Tunda Sinyal Melewati Gerbang." },
  { "en": "Apa Itu Noise Margin?", "id": "Batas Toleransi Noise Sinyal Digital." },
  { "en": "Apa Itu Power Dissipation?", "id": "Konsumsi Daya Gerbang Logika." },
  { "en": "Apa Itu Rangkaian Open Collector?", "id": "Output Transistor Tanpa Resistor Pull-Up Internal." },
  { "en": "Apa Itu Resistor Pull-Up?", "id": "Resistor Menarik Sinyal Ke Tegangan Tinggi (VCC)." },
  { "en": "Apa Itu Resistor Pull-Down?", "id": "Resistor Menarik Sinyal Ke Tegangan Rendah (GND)." },
  { "en": "Apa Itu Rangkaian Tri-State?", "id": "Output Logika (1, 0, High-Impedance)." },
  { "en": "Apa Itu Mode High-Impedance? (Hi-Z)", "id": "Kondisi Output Terputus (Mengambang)." },
  { "en": "Kapan Tri-State Digunakan?", "id": "Koneksi Jalur Bus Data Bersama." },
  { "en": "Apa Itu Bus Data?", "id": "Jalur Komunikasi Data Bersama." },
  { "en": "Apa Itu Bus Alamat?", "id": "Jalur Penentuan Lokasi Memori, I/O." },
  { "en": "Apa Itu Bus Kontrol?", "id": "Jalur Sinyal Kontrol (Read, Write)." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Memori Data, Program Digabung." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Memori Data, Program Terpisah." },
  { "en": "Apa Itu CISC? (Complex Instruction Set Computer)", "id": "Arsitektur CPU Instruksi Kompleks." },
  { "en": "Apa Itu RISC? (Reduced Instruction Set Computer)", "id": "Arsitektur CPU Instruksi Sederhana, Cepat." },
  { "en": "Apa Itu Papan PCB? (Printed Circuit Board)", "id": "Papan Sirkuit Tercetak (Tempat Komponen)." },
  { "en": "Apa Itu Jalur PCB?", "id": "Jalur Tembaga Konduktif PCB." },
  { "en": "Apa Itu PCB Single Layer?", "id": "PCB Jalur Tembaga Satu Sisi." },
  { "en": "Apa Itu PCB Double Layer?", "id": "PCB Jalur Tembaga Dua Sisi." },
  { "en": "Apa Itu PCB Multi Layer?", "id": "PCB Banyak Lapisan Tembaga Internal." },
  { "en": "Apa Itu Through-Hole Component?", "id": "Komponen Kaki Menembus Lubang PCB." },
  { "en": "Apa Itu SMD? (Surface Mount Device)", "id": "Komponen Dipasang Permukaan PCB." },
  { "en": "Apa Keuntungan SMD?", "id": "Ukuran Sangat Kecil, Perakitan Otomatis." },
  { "en": "Apa Itu Solder?", "id": "Proses Penyambungan Komponen PCB (Timah)." },
  { "en": "Apa Itu Solder Flux?", "id": "Bahan Kimia Membantu Proses Solder." },
  { "en": "Apa Itu Desoldering?", "id": "Proses Melepas Komponen Dari PCB." },
  { "en": "Apa Itu Solder Wick?", "id": "Serabut Tembaga Menyerap Timah Solder." },
  { "en": "Apa Itu Solder Sucker?", "id": "Alat Penyedot Timah Solder Cair." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Prototip Rangkaian Elektronik (Tanpa Solder)." },
  { "en": "Apa Itu Perfboard? (Protoboard)", "id": "Papan PCB Berlubang Polos." },
  { "en": "Apa Itu CAD Elektronik? (ECAD)", "id": "Perangkat Lunak Desain Rangkaian, PCB." },
  { "en": "Apa Contoh Software ECAD?", "id": "Eagle, KiCad, Altium Designer." },
  { "en": "Apa Itu Desain Skematik?", "id": "Gambar Diagram Rangkaian Elektronik." },
  { "en": "Apa Itu Desain Layout PCB?", "id": "Gambar Tata Letak Komponen, Jalur PCB." },
  { "en": "Apa Itu File Gerber?", "id": "File Standar Manufaktur PCB." },
  { "en": "Apa Itu Pick and Place Machine?", "id": "Mesin Otomatis Pemasang Komponen SMD." },
  { "en": "Apa Itu Reflow Soldering?", "id": "Proses Solder SMD (Oven Panas)." },
  { "en": "Apa Itu Wave Soldering?", "id": "Proses Solder Komponen Through-Hole (Gelombang Timah)." },
  { "en": "Apa Itu RoHS? (Restriction of Hazardous Substances)", "id": "Direktif Pembatasan Bahan Berbahaya (Timbal)." },
  { "en": "Apa Itu Solder Bebas Timbal? (Lead-Free)", "id": "Solder Sesuai Standar RoHS." },
  { "en": "Apa Itu ESD? (Electrostatic Discharge)", "id": "Pelepasan Listrik Statis Merusak Komponen." },
  { "en": "Apa Itu Gelang Anti-Statik?", "id": "Alat Keselamatan Mencegah ESD." },
  { "en": "Apa Itu Alas Anti-Statik? (ESD Mat)", "id": "Alas Meja Kerja Elektronik Aman ESD." },
  { "en": "Apa Itu RF? (Radio Frequency)", "id": "Frekuensi Elektromagnetik Spektrum Radio." },
  { "en": "Apa Itu Modulasi?", "id": "Menumpangkan Sinyal Informasi Sinyal Pembawa." },
  { "en": "Apa Itu Demodulasi?", "id": "Memisahkan Sinyal Informasi Sinyal Pembawa." },
  { "en": "Apa Itu Modulasi Amplitudo? (AM)", "id": "Modulasi Merubah Amplitudo Pembawa." },
  { "en": "Apa Itu Modulasi Frekuensi? (FM)", "id": "Modulasi Merubah Frekuensi Pembawa." },
  { "en": "Apa Itu Modulasi Fasa? (PM)", "id": "Modulasi Merubah Fasa Sinyal Pembawa." },
  { "en": "Apa Itu Bandwidth Sinyal?", "id": "Rentang Frekuensi Ditempati Sinyal." },
  { "en": "Apa Itu Antena?", "id": "Mengubah Sinyal Listrik Gelombang Elektromagnetik." },
  { "en": "Apa Itu Antena Dipole?", "id": "Antena Sederhana (Dua Elemen Lurus)." },
  { "en": "Apa Itu Antena Monopole?", "id": "Antena Seperempat Gelombang (Ground Plane)." },
  { "en": "Apa Itu Antena Yagi?", "id": "Antena Pengarah (Driven, Reflector, Director)." },
  { "en": "Apa Itu Antena Parabola?", "id": "Antena Reflektor Bentuk Piringan (Satelit)." },
  { "en": "Apa Itu VSWR? (Voltage Standing Wave Ratio)", "id": "Rasio Tegangan Maksimum Dan Minimum." },
  { "en": "Apa Itu Return Loss?", "id": "Daya Yang Pantul Kembali Ke Sumber." },
  { "en": "Apa Itu Gain Antena?", "id": "Penguatan Sinyal Antena Arah Tertentu." },
  { "en": "Apa Itu Beamwidth?", "id": "Lebar Sudut Pancaran Utama Antena." },
  { "en": "Apa Itu Front-to-Back Ratio?", "id": "Rasio Sinyal Depan Terhadap Belakang." },
  { "en": "Apa Itu Polarisasi Antena?", "id": "Arah Osilasi Gelombang Elektromagnetik." },
  { "en": "Apa Itu Gelombang Mikro? (Microwave)", "id": "Gelombang Radio Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Pemandu Gelombang? (Waveguide)", "id": "Pipa Logam Penyalur Gelombang Mikro." },
  { "en": "Apa Itu Magnetron?", "id": "Tabung Vakum Pembangkit Gelombang Mikro." },
  { "en": "Apa Itu Radar? (Radio Detection And Ranging)", "id": "Sistem Deteksi Objek Gelombang Radio." },
  { "en": "Apa Itu Efek Doppler?", "id": "Perubahan Frekuensi Akibat Gerakan Objek." },
  { "en": "Apa Itu Satelit Geostasioner?", "id": "Satelit Diam Relatif Terhadap Bumi." },
  { "en": "Apa Itu Transponder Satelit?", "id": "Perangkat Penerima, Pengirim Ulang Sinyal." },
  { "en": "Apa Itu Uplink?", "id": "Sinyal Dari Bumi Ke Satelit." },
  { "en": "Apa Itu Downlink?", "id": "Sinyal Dari Satelit Ke Bumi." },
  { "en": "Apa Itu Jejak Kaki Satelit? (Footprint)", "id": "Area Cakupan Sinyal Satelit Bumi." },
  { "en": "Apa Itu GPS? (Global Positioning System)", "id": "Sistem Navigasi Berbasis Satelit." },
  { "en": "Apa Itu Triangulasi?", "id": "Menentukan Lokasi Menggunakan Tiga Titik." },
  { "en": "Apa Itu Faktor Diversitas? (Diversity Factor)", "id": "Rasio Jumlah Beban Puncak, Sistem." },
  { "en": "Apa Itu Faktor Kebersamaan? (Coincidence Factor)", "id": "Kebalikan Dari Faktor Diversitas." },
  { "en": "Apa Itu Faktor Beban? (Load Factor)", "id": "Rasio Beban Rata-Rata, Beban Puncak." },
  { "en": "Apa Itu Faktor Permintaan? (Demand Factor)", "id": "Rasio Permintaan Maksimum, Beban Terpasang." },
  { "en": "Apa Itu Faktor Penggunaan? (Utilization Factor)", "id": "Rasio Permintaan Maksimum, Kapasitas Sistem." },
  { "en": "Apa Itu Kurva Lama Beban? (Load Duration)", "id": "Grafik Durasi Beban Sepanjang Waktu." },
  { "en": "Apa Itu Manajemen Sisi Permintaan? (DSM)", "id": "Mengontrol Pemakaian Energi Konsumen." },
  { "en": "Apa Itu Efisiensi Termal?", "id": "Rasio Output Energi, Input Panas." },
  { "en": "Apa Itu Nilai Kalor? (Calorific Value)", "id": "Energi Panas Per Satuan Bahan Bakar." },
  { "en": "Apa Itu Batubara Lignit?", "id": "Batubara Kualitas Rendah Kadar Air Tinggi." },
  { "en": "Apa Itu Batubara Bituminus?", "id": "Batubara Kualitas Sedang Hingga Tinggi." },
  { "en": "Apa Itu Batubara Antrasit?", "id": "Batubara Kualitas Tertinggi, Paling Keras." },
  { "en": "Apa Itu Energi Nuklir?", "id": "Energi Dari Inti Atom." },
  { "en": "Apa Itu Moderator Grafit?", "id": "Pendingin Dan Moderator Reaktor Nuklir." },
  { "en": "Apa Itu Kecelakaan Chernobyl?", "id": "Ledakan Reaktor Nuklir Terburuk Sejarah." },
  { "en": "Apa Itu Kecelakaan Fukushima?", "id": "Bencana Nuklir Akibat Tsunami Jepang." },
  { "en": "Apa Itu Energi Tidal?", "id": "Energi Dari Pasang Surut Laut." },
  { "en": "Apa Itu Energi Ombak? (Wave Energy)", "id": "Energi Dari Gerakan Gelombang Laut." },
  { "en": "Apa Itu Biomasa?", "id": "Bahan Bakar Organik Tumbuhan, Hewan." },
  { "en": "Apa Itu Bioetanol?", "id": "Alkohol Bahan Bakar Dari Tumbuhan." },
  { "en": "Apa Itu Biodiesel?", "id": "Minyak Nabati Pengganti Solar Diesel." },
  { "en": "Apa Itu Geotermal?", "id": "Panas Dari Dalam Bumi." },
  { "en": "Apa Itu Fumarol?", "id": "Lubang Keluarnya Uap Panas Bumi." },
  { "en": "Apa Itu Sumber Air Panas? (Hot Spring)", "id": "Mata Air Panas Geotermal Alami." },
  { "en": "Apa Itu Dry Steam Plant?", "id": "PLTP Menggunakan Uap Kering Langsung." },
  { "en": "Apa Itu Flash Steam Plant?", "id": "PLTP Menggunakan Air Panas Tekanan Tinggi." },
  { "en": "Apa Itu Binary Cycle Plant?", "id": "PLTP Menggunakan Fluida Kerja Sekunder." },
  { "en": "Apa Itu Fluida Kerja Organik?", "id": "Cairan Titik Didih Rendah (Isopentana)." },
  { "en": "Apa Itu Histeresis Motor?", "id": "Motor Sinkron Torsi Histeresis Rotor." },
  { "en": "Apa Itu Motor Reluktansi?", "id": "Motor Torsi Reluktansi Minimum Rotor." },
  { "en": "Apa Itu Motor Repulsi?", "id": "Motor AC Satu Fasa Sikat Terhubung Singkat." },
  { "en": "Apa Itu Motor Schrage?", "id": "Motor Komutator Tiga Fasa Variabel Kecepatan." },
  { "en": "Apa Itu Single Phasing Motor?", "id": "Motor Tiga Fasa Hilang Satu Fasa." },
  { "en": "Apa Akibat Single Phasing?", "id": "Motor Panas, Dengung, Bisa Terbakar." },
  { "en": "Apa Itu Crawling Motor Induksi?", "id": "Motor Berjalan Pada Kecepatan Rendah." },
  { "en": "Apa Itu Cogging Motor Induksi?", "id": "Motor Gagal Start Akibat Penguncian Magnetik." },
  { "en": "Apa Itu Inching Atau Jogging?", "id": "Menjalankan Motor Sesaat Posisi Tertentu." },
  { "en": "Apa Itu Liquid Resistance Starter?", "id": "Starter Menggunakan Larutan Elektrolit (Rheostat)." },
  { "en": "Apa Itu Slip Power Recovery?", "id": "Mengambil Daya Slip Rotor Belitan." },
  { "en": "Apa Itu Sistem Kramer?", "id": "Metode Kontrol Kecepatan Slip Power." },
  { "en": "Apa Itu Sistem Scherbius?", "id": "Metode Kontrol Kecepatan Slip Power." },
  { "en": "Apa Itu Matrix Converter?", "id": "Konverter AC-AC Langsung Tanpa DC Link." },
  { "en": "Apa Itu Resonant Converter?", "id": "Konverter Switching Saat Tegangan, Arus Nol." },
  { "en": "Apa Itu ZVS? (Zero Voltage Switching)", "id": "Saklar On/Off Saat Tegangan Nol." },
  { "en": "Apa Itu ZCS? (Zero Current Switching)", "id": "Saklar On/Off Saat Arus Nol." },
  { "en": "Apa Keuntungan ZVS Dan ZCS?", "id": "Mengurangi Rugi Switching, Efisiensi Tinggi." },
  { "en": "Apa Itu Hard Switching?", "id": "Switching Saat Ada Tegangan Dan Arus." },
  { "en": "Apa Itu Common Mode Noise?", "id": "Noise Pada Kedua Jalur Terhadap Tanah." },
  { "en": "Apa Itu Differential Mode Noise?", "id": "Noise Antara Jalur Fasa Dan Netral." },
  { "en": "Apa Itu Choke Coil?", "id": "Induktor Penahan Frekuensi Tinggi." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Meredam Noise Common Mode." },
  { "en": "Apa Itu Varistor?", "id": "Resistor Berubah Nilai Sesuai Tegangan." },
  { "en": "Apa Itu Thermistor?", "id": "Resistor Berubah Nilai Sesuai Suhu." },
  { "en": "Apa Itu NTC? (Negative Temperature Coefficient)", "id": "Tahanan Turun Jika Suhu Naik." },
  { "en": "Apa Itu PTC? (Positive Temperature Coefficient)", "id": "Tahanan Naik Jika Suhu Naik." },
  { "en": "Apa Fungsi NTC Pada Power Supply?", "id": "Membatasi Arus Lonjakan (Inrush Current)." },
  { "en": "Apa Fungsi PTC Pada Motor?", "id": "Sensor Proteksi Suhu Lilitan." },
  { "en": "Apa Itu Fuse Resettable? (Polyfuse)", "id": "Sekring Pulih Sendiri Setelah Dingin." },
  { "en": "Apa Itu Circuit Breaker Thermal?", "id": "Pemutus Berbasis Panas Bimetal." },
  { "en": "Apa Itu Circuit Breaker Magnetic?", "id": "Pemutus Berbasis Elektromagnetik (Seketika)." },
  { "en": "Apa Itu Kurva Trip MCB?", "id": "Karakteristik Waktu Putus Terhadap Arus." },
  { "en": "Apa Itu MCB Kurva B?", "id": "Trip Cepat (3-5x In) Beban Resistif." },
  { "en": "Apa Itu MCB Kurva C?", "id": "Trip Sedang (5-10x In) Beban Motor." },
  { "en": "Apa Itu MCB Kurva D?", "id": "Trip Lambat (10-20x In) Start Tinggi." },
  { "en": "Apa Itu Selektivitas MCB?", "id": "MCB Hilir Trip Sebelum MCB Hulu." },
  { "en": "Apa Itu Kaskade MCB?", "id": "MCB Hulu Membantu MCB Hilir." },
  { "en": "Apa Itu MCCB? (Molded Case Circuit Breaker)", "id": "Pemutus Sirkuit Arus Besar Industri." },
  { "en": "Apa Itu Tombol Tes ELCB?", "id": "Tombol Uji Mekanisme Trip ELCB." },
  { "en": "Apa Itu ELCB Tipe AC?", "id": "Mendeteksi Arus Bocor AC Sinusoidal." },
  { "en": "Apa Itu ELCB Tipe A?", "id": "Mendeteksi Arus Bocor AC, DC Pulsating." },
  { "en": "Apa Itu ELCB Tipe B?", "id": "Mendeteksi Arus Bocor AC, DC Halus." },
  { "en": "Apa Itu RCBO?", "id": "Gabungan MCB Dan ELCB Satu Unit." },
  { "en": "Apa Itu AFDD? (Arc Fault Detection Device)", "id": "Alat Deteksi Busur Api Listrik Seri." },
  { "en": "Apa Itu Busur Api Seri?", "id": "Percikan Akibat Kabel Longgar Atau Putus." },
  { "en": "Apa Itu Tes Tahanan Tanah 2 Kutub?", "id": "Tes Tanah Sederhana Referensi Netral/Air." },
  { "en": "Apa Itu Tes Tahanan Tanah 3 Kutub?", "id": "Tes Tanah Standar Menggunakan Dua Pasak." },
  { "en": "Apa Itu Tes Tahanan Tanah 4 Kutub?", "id": "Tes Tanah Resistivitas Metode Wenner." },
  { "en": "Apa Itu Tes Tanah Klem? (Clamp-on)", "id": "Mengukur Tahanan Tanah Tanpa Melepas Kabel." },
  { "en": "Apa Itu Multimeter Kategori III? (CAT III)", "id": "Aman Untuk Instalasi Listrik Gedung." },
  { "en": "Apa Itu Multimeter Kategori IV? (CAT IV)", "id": "Aman Untuk Instalasi Luar, Panel Utama." },
  { "en": "Apa Bahaya Menggunakan Meter Salah Kategori?", "id": "Resiko Ledakan Saat Terjadi Surja." },
  { "en": "Apa Itu Armoring Kabel?", "id": "Pelindung Mekanis Kabel Dari Benturan." },
  { "en": "Apa Bahan Armoring Kabel?", "id": "Pita Baja Atau Kawat Baja." },
  { "en": "Apa Itu Bedding Kabel?", "id": "Lapisan Bantalan Di Bawah Armor." },
  { "en": "Apa Itu Sheath Kabel?", "id": "Lapisan Pelindung Terluar Isolasi Kabel." },
  { "en": "Apa Itu Konduktor Segmental?", "id": "Konduktor Dibagi Segmen Kurangi Skin Effect." },
  { "en": "Apa Itu Konduktor Milliken?", "id": "Jenis Konduktor Segmental Untuk Kabel Besar." },
  { "en": "Apa Itu Kabel Minyak? (Oil Filled Cable)", "id": "Kabel Isolasi Kertas Berisi Minyak." },
  { "en": "Apa Itu Kabel Gas? (Gas Pressure Cable)", "id": "Kabel Berisi Gas Nitrogen Tekanan Tinggi." },
  { "en": "Apa Itu Screen Kabel?", "id": "Lapisan Pelindung Medan Listrik Kabel." },
  { "en": "Apa Fungsi Screen Semikonduktor?", "id": "Meratakan Medan Listrik Permukaan Konduktor." },
  { "en": "Apa Itu Water Treeing?", "id": "Kerusakan Isolasi Kabel Akibat Air." },
  { "en": "Apa Itu Electrical Treeing?", "id": "Jalur Kerusakan Isolasi Bentuk Pohon." },
  { "en": "Apa Itu Stress Cone?", "id": "Komponen Terminasi Pengendali Medan Listrik." },
  { "en": "Apa Itu Koefisien Penggunaan? (Utilization Factor)", "id": "Persentase Cahaya Sampai Ke Bidang Kerja." },
  { "en": "Apa Itu Faktor Depresiasi Cahaya?", "id": "Penurunan Cahaya Akibat Debu, Usia Lampu." },
  { "en": "Apa Itu Maintenance Factor Lampu?", "id": "Faktor Cadangan Desain Pencahayaan." },
  { "en": "Apa Itu Glare? (Silau)", "id": "Cahaya Berlebih Mengganggu Penglihatan Mata." },
  { "en": "Apa Itu Unified Glare Rating? (UGR)", "id": "Indeks Ukuran Kesilauan Ruangan." },
  { "en": "Apa Itu Lampu Halida Logam? (Metal Halide)", "id": "Lampu Intensitas Tinggi Lapangan Olahraga." },
  { "en": "Apa Itu Driver LED?", "id": "Catu Daya Pengatur Arus Lampu LED." },
  { "en": "Apa Itu Efisiensi Luminer? (LOR)", "id": "Rasio Output Cahaya Luminer Dan Lampu." },
  { "en": "Apa Kepanjangan LOR? (Light Output Ratio)", "id": "Rasio Output Cahaya." },
  { "en": "Apa Itu Diagram Polar Lampu?", "id": "Grafik Distribusi Intensitas Cahaya Lampu." },
  { "en": "Apa Itu Sudut Beam? (Beam Angle)", "id": "Sudut Pancaran Cahaya Lampu." },
  { "en": "Apa Itu Valve Hall HVDC?", "id": "Ruangan Berisi Katup Thyristor Konverter." },
  { "en": "Apa Itu Smoothing Reactor HVDC?", "id": "Induktor Perata Arus DC Transmisi." },
  { "en": "Apa Itu Filter DC HVDC?", "id": "Meredam Harmonisa Sisi Arus Searah." },
  { "en": "Apa Itu Elektroda Laut HVDC?", "id": "Grounding Transmisi HVDC Di Laut." },
  { "en": "Apa Itu Kegagalan Komutasi HVDC?", "id": "Gagal Mematikan Thyristor Pada Inverter." },
  { "en": "Apa Itu Transmisi Monopolar?", "id": "HVDC Menggunakan Satu Konduktor Dan Tanah." },
  { "en": "Apa Itu Transmisi Bipolar?", "id": "HVDC Menggunakan Dua Konduktor (+ Dan -)." },
  { "en": "Apa Itu Back-to-Back Link HVDC?", "id": "Penyearah Dan Inverter Dalam Satu Lokasi." },
  { "en": "Apa Itu Waktu Pemutusan Kritis? (CCT)", "id": "Waktu Maksimum Gangguan Agar Tetap Stabil." },
  { "en": "Apa Itu Kriteria Luas Sama? (EAC)", "id": "Metode Grafis Stabilitas Transient Generator." },
  { "en": "Apa Itu Sudut Pemutus? (Clearing Angle)", "id": "Sudut Rotor Saat Gangguan Diputus." },
  { "en": "Apa Itu Inersia Generator?", "id": "Energi Kinetik Tersimpan Di Rotor." },
  { "en": "Apa Itu Konstanta Inersia? (H)", "id": "Ukuran Waktu Putaran Rotor Berhenti." },
  { "en": "Apa Itu Power System Stabilizer? (PSS)", "id": "Alat Bantu Peredam Osilasi Generator." },
  { "en": "Apa Sinyal Input PSS?", "id": "Kecepatan Rotor, Frekuensi, Daya Listrik." },
  { "en": "Apa Itu Koersivitas? (Coercivity)", "id": "Medan Pembalik Untuk Menghilangkan Magnetisme." },
  { "en": "Apa Itu Retentivitas? (Retentivity)", "id": "Kemampuan Bahan Menyimpan Magnetisme Sisa." },
  { "en": "Apa Itu Magnet Permanen Neodymium?", "id": "Magnet Tanah Jarang Sangat Kuat." },
  { "en": "Apa Itu Magnet Alnico?", "id": "Magnet Paduan Aluminium, Nikel, Cobalt." },
  { "en": "Apa Itu Domain Magnetik?", "id": "Area Kecil Arah Magnetisasi Sama." },
  { "en": "Apa Itu Titik Curie?", "id": "Suhu Kehilangan Sifat Kemagnetan." },
  { "en": "Apa Itu Magnetostriksi?", "id": "Perubahan Bentuk Bahan Akibat Medan Magnet." },
  { "en": "Apa Penyebab Dengung Trafo?", "id": "Fenomena Magnetostriksi Pada Inti Besi." },
  { "en": "Apa Itu Celah Udara Magnetik?", "id": "Pemisah Udara Pada Jalur Inti Besi." },
  { "en": "Apa Fungsi Celah Udara Induktor?", "id": "Mencegah Saturasi Inti Magnetik." },
  { "en": "Apa Itu Pengereman Regeneratif Kereta?", "id": "Motor Traksi Jadi Generator Saat Mengerem." },
  { "en": "Kemana Energi Pengereman Kereta Disalurkan?", "id": "Dikembalikan Ke Jaringan Listrik Atas." },
  { "en": "Apa Itu Resistor Pengereman?", "id": "Membuang Energi Rem Jadi Panas." },
  { "en": "Apa Itu Chopper Traksi?", "id": "Pengendali Motor DC Kereta Listrik." },
  { "en": "Apa Itu VVVF Inverter Kereta?", "id": "Pengendali Motor AC Kereta Listrik." },
  { "en": "Apa Kepanjangan VVVF? (Variable Voltage Variable Frequency)", "id": "Tegangan Variabel Frekuensi Variabel." },
  { "en": "Apa Itu Gardu Traksi?", "id": "Gardu Suplai Listrik Kereta Api." },
  { "en": "Apa Itu Stray Current Corrosion?", "id": "Korosi Pipa Akibat Arus Balik Kereta." },
  { "en": "Apa Itu Rail Bonding?", "id": "Penyambungan Rel Untuk Jalur Arus Balik." },
  { "en": "Apa Itu Kesalahan Rasio CT?", "id": "Penyimpangan Nilai Arus Sekunder Aktual." },
  { "en": "Apa Itu Pergeseran Fasa CT?", "id": "Beda Sudut Arus Primer Dan Sekunder." },
  { "en": "Apa Itu Faktor Koreksi Rasio? (RCF)", "id": "Faktor Pengali Mengoreksi Kesalahan CT." },
  { "en": "Apa Itu Burden Rating CT?", "id": "Beban Maksimum CT Agar Tetap Akurat." },
  { "en": "Apa Itu CT Inti Terpisah? (Split Core)", "id": "CT Bisa Dibuka Tanpa Memutus Kabel." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus AC Fleksibel Tanpa Inti Besi." },
  { "en": "Apa Keuntungan Rogowski Coil?", "id": "Tidak Jenuh, Respon Frekuensi Baik." },
  { "en": "Apa Itu Efek Hall? (Hall Effect)", "id": "Tegangan Akibat Medan Magnet Pada Konduktor." },
  { "en": "Apa Fungsi Sensor Hall Effect?", "id": "Mengukur Arus DC Dan AC." },
  { "en": "Apa Itu Shunt Resistor?", "id": "Resistor Presisi Untuk Mengukur Arus." },
  { "en": "Apa Itu Jembatan Kelvin?", "id": "Alat Ukur Tahanan Sangat Rendah." },
  { "en": "Apa Itu Potensiometer Presisi?", "id": "Resistor Variabel Akurasi Tinggi." },
  { "en": "Apa Itu Galvanometer?", "id": "Alat Ukur Arus Sangat Kecil (Analog)." },
  { "en": "Apa Itu LCR Meter?", "id": "Alat Ukur Induktansi, Kapasitansi, Resistansi." },
  { "en": "Apa Itu Faktor Disipasi? (D)", "id": "Ukuran Rugi-Rugi Pada Kapasitor." },
  { "en": "Apa Itu Faktor Kualitas Induktor? (Q)", "id": "Rasio Reaktansi Terhadap Resistansi." },
  { "en": "Apa Itu Frequency Counter?", "id": "Alat Penghitung Frekuensi Sinyal Digital." },
  { "en": "Apa Itu Spectrum Analyzer?", "id": "Alat Analisis Sinyal Domain Frekuensi." },
  { "en": "Apa Itu Logic Analyzer?", "id": "Alat Analisis Sinyal Logika Digital Banyak." },
  { "en": "Apa Itu Function Generator?", "id": "Pembangkit Gelombang Sinus, Kotak, Segitiga." },
  { "en": "Apa Itu Arbitrary Waveform Generator? (AWG)", "id": "Pembangkit Bentuk Gelombang Kustom." },
  { "en": "Apa Itu Beban Elektronik? (Electronic Load)", "id": "Alat Pengetesan Catu Daya (Beban Buatan)." },
  { "en": "Apa Itu Tes Hipot DC?", "id": "Uji Tegangan Tinggi DC Pada Kabel." },
  { "en": "Apa Itu Tes VLF? (Very Low Frequency)", "id": "Uji Kabel Tegangan Menengah Frekuensi 0.1Hz." },
  { "en": "Apa Keuntungan Tes VLF?", "id": "Peralatan Lebih Kecil Daripada Tes AC 50Hz." },
  { "en": "Apa Itu Tan Delta Test Kabel?", "id": "Mengukur Tingkat Penuaan Isolasi Kabel." },
  { "en": "Apa Itu Sheath Test Kabel?", "id": "Menguji Integritas Pelindung Luar Kabel." },
  { "en": "Apa Itu Fault Locator?", "id": "Alat Pencari Titik Kerusakan Kabel Tanah." },
  { "en": "Apa Itu Thumper?", "id": "Alat Pencari Gangguan Kabel (Suara Ledakan)." },
  { "en": "Apa Itu TDR Kabel? (Time Domain Reflectometer)", "id": "Radar Kabel Pencari Jarak Gangguan." },
  { "en": "Apa Itu Murray Loop Test?", "id": "Metode Jembatan Cari Lokasi Gangguan Kabel." },
  { "en": "Apa Itu Varley Loop Test?", "id": "Variasi Metode Jembatan Cari Gangguan Kabel." },
  { "en": "Apa Itu Isolasi Kelas Y?", "id": "Batas Suhu Isolasi 90 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas A?", "id": "Batas Suhu Isolasi 105 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas E?", "id": "Batas Suhu Isolasi 120 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas B?", "id": "Batas Suhu Isolasi 130 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas F?", "id": "Batas Suhu Isolasi 155 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas H?", "id": "Batas Suhu Isolasi 180 Derajat Celcius." },
  { "en": "Apa Itu Isolasi Kelas C?", "id": "Batas Suhu Isolasi Diatas 180 Derajat." },
  { "en": "Apa Bahan Isolasi Kelas C?", "id": "Mika, Porselen, Kaca, Kuarsa." },
  { "en": "Apa Itu Kapasitor Kopling?", "id": "Kapasitor Pemblokir Arus DC." },
  { "en": "Apa Itu Kapasitor Decoupling?", "id": "Kapasitor Peredam Noise Suplai Daya." },
  { "en": "Apa Itu Hukum Paschen?", "id": "Hubungan Tegangan Tembus Dan Tekanan Gas." },
  { "en": "Apa Itu ESDD? (Equivalent Salt Deposit Density)", "id": "Ukuran Tingkat Polusi Garam Isolator." },
  { "en": "Apa Itu NSDD? (Non Soluble Deposit Density)", "id": "Ukuran Endapan Debu Tak Larut Isolator." },
  { "en": "Apa Itu Lapisan RTV? (Room Temperature Vulcanizing)", "id": "Pelapis Karet Silikon Pada Isolator Keramik." },
  { "en": "Apa Itu Hidrofobisitas?", "id": "Sifat Permukaan Bahan Menolak Air." },
  { "en": "Apa Itu Kamera Korona?", "id": "Kamera Pendeteksi Sinar Ultraviolet Korona." },
  { "en": "Apa Itu Detektor Ultrasonik?", "id": "Alat Pendeteksi Suara Kebocoran Listrik." },
  { "en": "Apa Itu Pola Partial Discharge?", "id": "Grafik Fase Pelepasan Muatan Listrik." },
  { "en": "Apa Itu Pengendali Medan Listrik? (Stress Control)", "id": "Meratakan Medan Listrik Pada Terminasi Kabel." },
  { "en": "Apa Itu Stress Cone Geometris?", "id": "Pengendali Medan Listrik Berbentuk Kerucut." },
  { "en": "Apa Itu CTI? (Comparative Tracking Index)", "id": "Nilai Ketahanan Isolasi Terhadap Jejak Karbon." },
  { "en": "Apa Itu Rugi Dielektrik?", "id": "Energi Panas Hilang Dalam Bahan Isolasi." },
  { "en": "Apa Itu Step Voltage Regulator?", "id": "Trafo Pengubah Tegangan Secara Berjenjang." },
  { "en": "Apa Itu Ferroresonansi?", "id": "Resonansi Non-Linier Induktansi Inti Besi." },
  { "en": "Apa Penyebab Utama Ferroresonansi?", "id": "Interaksi Kapasitansi Kabel, Induktansi Trafo." },
  { "en": "Apa Itu Resistor Peredam? (Damping Resistor)", "id": "Resistor Meredam Osilasi Ferroresonansi." },
  { "en": "Apa Itu Subsynchronous Resonance? (SSR)", "id": "Interaksi Turbin Dan Kapasitor Seri Jaringan." },
  { "en": "Apa Itu TCSC? (Thyristor Controlled Series Capacitor)", "id": "Kapasitor Seri Transmisi Terkendali Thyristor." },
  { "en": "Apa Itu Black Start Diesel?", "id": "Genset Awal Menghidupkan Pembangkit Utama." },
  { "en": "Apa Itu Governor Isokron? (Isochronous)", "id": "Governor Menjaga Frekuensi Tetap Konstan." },
  { "en": "Apa Itu Speed Droop Governor?", "id": "Frekuensi Turun Seiring Kenaikan Beban." },
  { "en": "Apa Itu Dead Band Governor?", "id": "Rentang Frekuensi Governor Tidak Merespon." },
  { "en": "Apa Itu Load Rejection?", "id": "Pelepasan Beban Generator Secara Tiba-Tiba." },
  { "en": "Apa Itu Proteksi Overspeed?", "id": "Proteksi Putaran Mesin Terlalu Tinggi." },
  { "en": "Apa Itu Valve Wide Open? (VWO)", "id": "Kondisi Katup Uap Terbuka Penuh." },
  { "en": "Apa Itu MCR? (Maximum Continuous Rating)", "id": "Daya Maksimum Generator Operasi Terus-Menerus." },
  { "en": "Apa Itu Heat Run Test?", "id": "Tes Pemanasan Beban Penuh Trafo." },
  { "en": "Apa Itu Batas Kenaikan Suhu?", "id": "Batas Suhu Aman Operasi Peralatan." },
  { "en": "Apa Itu Suhu Ambien?", "id": "Suhu Udara Sekitar Peralatan Listrik." },
  { "en": "Apa Itu Faktor Derating?", "id": "Faktor Penurunan Daya Akibat Suhu." },
  { "en": "Apa Itu Derating Ketinggian?", "id": "Penurunan Daya Akibat Lokasi Tinggi." },
  { "en": "Apa Itu Pendinginan ONAN?", "id": "Minyak Alami, Udara Alami." },
  { "en": "Apa Itu Pendinginan ONAF?", "id": "Minyak Alami, Udara Paksa (Kipas)." },
  { "en": "Apa Itu Pendinginan OFAF?", "id": "Minyak Paksa (Pompa), Udara Paksa." },
  { "en": "Apa Itu Pendinginan ODAF?", "id": "Minyak Terarah, Udara Paksa." },
  { "en": "Apa Itu Radiator Trafo?", "id": "Sirip Pendingin Sirkulasi Minyak Trafo." },
  { "en": "Apa Itu Pompa Minyak Trafo?", "id": "Pompa Sirkulasi Minyak Pendingin Trafo." },
  { "en": "Apa Itu Kantong Konservator? (Rubber Bag)", "id": "Kantong Karet Pemisah Minyak Dan Udara." },
  { "en": "Apa Itu Trafo Hermetik?", "id": "Trafo Tertutup Rapat Tanpa Konservator." },
  { "en": "Apa Itu Tangki Bergelombang? (Corrugated)", "id": "Dinding Tangki Trafo Berbentuk Sirip." },
  { "en": "Apa Itu Bantalan Nitrogen?", "id": "Lapisan Gas Nitrogen Trafo Hermetik." },
  { "en": "Apa Itu Current Chopping?", "id": "Pemutusan Arus Sebelum Titik Nol." },
  { "en": "Apa Akibat Current Chopping?", "id": "Tegangan Lebih Transien Yang Tinggi." },
  { "en": "Apa Itu TRV? (Transient Recovery Voltage)", "id": "Tegangan Transien Saat Kontak Terbuka." },
  { "en": "Apa Itu RRRV? (Rate of Rise of Recovery Voltage)", "id": "Laju Kenaikan Tegangan Pemulihan." },
  { "en": "Apa Itu Resistor Pre-Insertion?", "id": "Resistor Peredam Transien Saat Menutup PMT." },
  { "en": "Apa Itu Kapasitor Grading?", "id": "Kapasitor Pemerata Tegangan Kontak PMT." },
  { "en": "Apa Itu Tes Titik Embun SF6?", "id": "Mengukur Kelembaban Dalam Gas SF6." },
  { "en": "Apa Itu Monitor Kerapatan Gas?", "id": "Alat Pantau Tekanan Gas SF6." },
  { "en": "Apa Itu Lockout Pressure SF6?", "id": "Tekanan Gas Terendah Memblokir Operasi." },
  { "en": "Apa Itu Alarm Pressure SF6?", "id": "Tekanan Gas Rendah Memicu Alarm." },
  { "en": "Apa Itu Botol Vakum? (Vacuum Bottle)", "id": "Tabung Hampa Udara Kontak VCB." },
  { "en": "Apa Itu Erosi Kontak?", "id": "Pengikisan Kontak Akibat Busur Api." },
  { "en": "Apa Itu Contact Wipe?", "id": "Jarak Gesekan Kontak Saat Menutup." },
  { "en": "Apa Itu Contact Travel?", "id": "Jarak Pergerakan Kontak Bergerak PMT." },
  { "en": "Apa Itu Motor Charging Spring?", "id": "Motor Pengisi Pegas Mekanisme PMT." },
  { "en": "Apa Itu Trip Coil?", "id": "Kumparan Pemicu Pembukaan PMT." },
  { "en": "Apa Itu Closing Coil?", "id": "Kumparan Pemicu Penutupan PMT." },
  { "en": "Apa Itu Relay Anti-Pumping?", "id": "Mencegah PMT Buka-Tutup Berulang Cepat." },
  { "en": "Apa Itu Pole Discrepancy?", "id": "Ketidakserempakan Posisi Kontak Fasa PMT." },
  { "en": "Apa Itu Bus Coupler?", "id": "PMT Penghubung Dua Busbar." },
  { "en": "Apa Itu Bus Section?", "id": "PMT Pemisah Bagian Satu Busbar." },
  { "en": "Apa Itu Transfer Bus?", "id": "Busbar Cadangan Saat Pemeliharaan PMT." },
  { "en": "Apa Itu Sistem Double Busbar?", "id": "Gardu Induk Dengan Dua Busbar Utama." },
  { "en": "Apa Itu Sistem 1.5 Breaker?", "id": "Tiga PMT Untuk Dua Sirkuit." },
  { "en": "Apa Itu Ring Bus System?", "id": "Sistem Busbar Melingkar Tertutup." },
  { "en": "Apa Itu Diameter Gardu Induk?", "id": "Satu Bay Pada Sistem 1.5 Breaker." },
  { "en": "Apa Itu Busbar Kaku? (Rigid)", "id": "Busbar Berbentuk Pipa Aluminium." },
  { "en": "Apa Itu Busbar Fleksibel?", "id": "Busbar Berbentuk Kabel Konduktor Gantung." },
  { "en": "Apa Itu Gantry Gardu Induk?", "id": "Struktur Baja Penyangga Busbar Gantung." },
  { "en": "Apa Itu Parit Kabel? (Cable Trench)", "id": "Parit Beton Jalur Kabel Kontrol." },
  { "en": "Apa Itu Marshalling Kiosk?", "id": "Kotak Terminal Lapangan Gardu Induk." },
  { "en": "Apa Itu Skema Seleksi Tegangan?", "id": "Memilih Sumber Tegangan Metering Sinkron." },
  { "en": "Apa Itu MCB VT?", "id": "Pengaman Rangkaian Sekunder Trafo Tegangan." },
  { "en": "Apa Itu Relay Fuse Failure?", "id": "Mendeteksi Putusnya Sekring Trafo Tegangan." },
  { "en": "Apa Itu Relay Trip Circuit Supervision? (TCS)", "id": "Memantau Kesiapan Rangkaian Trip PMT." },
  { "en": "Apa Itu Relay DC Supervision?", "id": "Memantau Ketersediaan Suplai DC Proteksi." },
  { "en": "Apa Itu Isolator Pin?", "id": "Isolator Pasak Tegangan Menengah." },
  { "en": "Apa Itu Isolator Post?", "id": "Isolator Duduk Tegangan Tinggi." },
  { "en": "Apa Itu Isolator Suspension?", "id": "Isolator Gantung (Piringan Kaca/Keramik)." },
  { "en": "Apa Itu Isolator Strain? (Tarik)", "id": "Isolator Menahan Tarikan Kawat Mekanis." },
  { "en": "Apa Itu Isolator Polimer?", "id": "Isolator Bahan Karet Silikon Ringan." },
  { "en": "Apa Keuntungan Isolator Polimer?", "id": "Ringan, Tahan Polusi, Hidrofobik." },
  { "en": "Apa Kekurangan Isolator Polimer?", "id": "Rentan Terhadap Burung, Penuaan UV." },
  { "en": "Apa Itu Tower Suspension?", "id": "Tower Penyangga Kawat Lurus." },
  { "en": "Apa Itu Tower Tension?", "id": "Tower Penahan Tarikan (Sudut Belok)." },
  { "en": "Apa Itu Tower Dead End?", "id": "Tower Ujung Akhir Saluran Transmisi." },
  { "en": "Apa Itu Tower Transposisi?", "id": "Tower Tempat Pertukaran Posisi Fasa." },
  { "en": "Apa Itu Crossarm Tower?", "id": "Lengan Tower Tempat Menggantung Isolator." },
  { "en": "Apa Itu Stub Tower?", "id": "Kaki Tower Yang Ditanam Beton." },
  { "en": "Apa Itu Leg Extension Tower?", "id": "Perpanjangan Kaki Tower (Tanah Miring)." },
  { "en": "Apa Itu Konduktor ACAR?", "id": "Aluminium Conductor Alloy Reinforced." },
  { "en": "Apa Itu Konduktor ACSS?", "id": "Aluminium Conductor Steel Supported (Suhu Tinggi)." },
  { "en": "Apa Itu Konduktor HTLS?", "id": "Konduktor Tahan Suhu Tinggi, Sag Rendah." },
  { "en": "Apa Itu Invar Core?", "id": "Inti Baja Campuran Pemuaian Rendah." },
  { "en": "Apa Itu Stockbridge Damper?", "id": "Peredam Getaran Kabel Bentuk Tulang." },
  { "en": "Apa Itu Armor Rod?", "id": "Lilitan Pelindung Kabel Di Klem." },
  { "en": "Apa Itu Warning Sphere?", "id": "Bola Penanda Kabel Untuk Pesawat." },
  { "en": "Apa Itu Teori Streamer?", "id": "Teori Mekanisme Tembus Listrik Gas." },
  { "en": "Apa Itu Mekanisme Townsend?", "id": "Teori Kegagalan Isolasi Gas Tekanan Rendah." },
  { "en": "Apa Itu Kurva Paschen?", "id": "Grafik Tegangan Tembus Versus Tekanan Jarak." },
  { "en": "Apa Itu Marx Generator?", "id": "Pembangkit Tegangan Tinggi Impuls." },
  { "en": "Apa Itu Cockcroft-Walton Generator?", "id": "Pembangkit Tegangan Tinggi DC Kaskade." },
  { "en": "Apa Itu Tesla Coil?", "id": "Transformator Resonansi Pembangkit Tegangan Tinggi AC." },
  { "en": "Apa Itu Waktu Muka Gelombang? (Wavefront)", "id": "Waktu Mencapai Puncak Gelombang Impuls." },
  { "en": "Apa Itu Waktu Ekor Gelombang? (Wavetail)", "id": "Waktu Turun Ke Setengah Puncak Impuls." },
  { "en": "Berapa Standar Gelombang Impuls Petir?", "id": "Satu Koma Dua Kali Lima Puluh Mikrosekon." },
  { "en": "Apa Itu Uji Gelombang Potong? (Chopped Wave)", "id": "Simulasi Flashover Pada Isolator Saat Impuls." },
  { "en": "Apa Itu Sphere Gap?", "id": "Sela Bola Standar Pengukur Tegangan Tinggi." },
  { "en": "Apa Itu Voltmeter Elektrostatis?", "id": "Alat Ukur Tegangan Tinggi Tanpa Arus." },
  { "en": "Apa Itu Generating Voltmeter?", "id": "Alat Ukur Tegangan Tinggi DC Non-Kontak." },
  { "en": "Apa Itu Cross-Bonding Kabel?", "id": "Metode Menghilangkan Arus Sirkulasi Sheath." },
  { "en": "Apa Itu Single Point Bonding?", "id": "Pentanahan Sheath Kabel Pada Satu Ujung." },
  { "en": "Apa Itu Sheath Voltage Limiter? (SVL)", "id": "Arrester Melindungi Lapisan Sheath Kabel." },
  { "en": "Apa Itu Link Box Kabel?", "id": "Kotak Terminal Sambungan Grounding Sheath." },
  { "en": "Apa Itu Backfill Material?", "id": "Pasir Termal Penimbun Kabel Tanah." },
  { "en": "Apa Fungsi Pasir Termal?", "id": "Membuang Panas Kabel Ke Tanah Sekitar." },
  { "en": "Apa Itu Lilitan Tersier Trafo?", "id": "Lilitan Ketiga Untuk Beban Bantu/Harmonisa." },
  { "en": "Apa Fungsi Stabilisasi Lilitan Tersier?", "id": "Menstabilkan Titik Netral Bintang-Bintang." },
  { "en": "Apa Itu Autotransformator?", "id": "Trafo Dengan Satu Lilitan Bersama." },
  { "en": "Apa Keuntungan Autotransformator?", "id": "Ukuran Kecil, Efisiensi Tinggi, Murah." },
  { "en": "Apa Kelemahan Autotransformator?", "id": "Tidak Ada Isolasi Galvanis Primer Sekunder." },
  { "en": "Apa Itu Trafo Isolasi?", "id": "Trafo Rasio Satu Banding Satu." },
  { "en": "Apa Fungsi Trafo Isolasi?", "id": "Memisahkan Grounding, Mencegah Sengatan Listrik." },
  { "en": "Apa Itu K-Factor Trafo?", "id": "Rating Trafo Menangani Beban Non-Linier." },
  { "en": "Apa Itu Trafo Cast Resin?", "id": "Trafo Kering Isolasi Resin Epoksi." },
  { "en": "Apa Itu Rotor Sangkar Ganda?", "id": "Rotor Motor Induksi Dua Lilitan Sangkar." },
  { "en": "Apa Fungsi Rotor Sangkar Ganda?", "id": "Meningkatkan Torsi Start, Mengurangi Arus Start." },
  { "en": "Apa Itu Deep Bar Rotor?", "id": "Batang Rotor Tinggi Manfaatkan Efek Kulit." },
  { "en": "Apa Itu Torsi Pull-Out?", "id": "Torsi Maksimum Sebelum Motor Berhenti (Stall)." },
  { "en": "Apa Itu Torsi Locked Rotor?", "id": "Torsi Saat Poros Motor Terkunci Diam." },
  { "en": "Apa Itu Frekuensi Carrier VFD?", "id": "Frekuensi Switching PWM Inverter." },
  { "en": "Apa Efek Frekuensi Carrier Tinggi?", "id": "Suara Motor Halus, Tapi Panas Inverter." },
  { "en": "Apa Itu Filter Sinus VFD?", "id": "Mengubah Output PWM Menjadi Sinus Murni." },
  { "en": "Apa Itu Pengereman Injeksi DC?", "id": "Menyuntik Arus DC Agar Motor Berhenti." },
  { "en": "Apa Itu Pengereman Fluks?", "id": "Meningkatkan Fluks Magnet Untuk Mengerem." },
  { "en": "Apa Itu Proteksi Diferensial Garis? (87L)", "id": "Membandingkan Arus Masuk Dan Keluar Saluran." },
  { "en": "Apa Itu Saluran Pilot?", "id": "Kabel Komunikasi Untuk Proteksi Diferensial." },
  { "en": "Apa Itu Skema POTT?", "id": "Permissive Overreach Transfer Trip." },
  { "en": "Apa Itu Skema PUTT?", "id": "Permissive Underreach Transfer Trip." },
  { "en": "Apa Itu Skema DTT?", "id": "Direct Transfer Trip (Trip Langsung)." },
  { "en": "Apa Itu Blocking Scheme?", "id": "Sinyal Kirim Mencegah Trip (Blokir)." },
  { "en": "Apa Itu Weak Infeed Logic?", "id": "Logika Proteksi Saat Sumber Arus Lemah." },
  { "en": "Apa Itu Current Reversal Logic?", "id": "Mencegah Trip Salah Saat Arus Berbalik." },
  { "en": "Apa Itu Switch-Onto-Fault? (SOTF)", "id": "Proteksi Saat Menutup Breaker Ke Gangguan." },
  { "en": "Apa Itu Power Swing Blocking? (PSB)", "id": "Mencegah Trip Akibat Ayunan Daya." },
  { "en": "Apa Itu Out-of-Step Tripping? (OST)", "id": "Memutus Saat Generator Hilang Sinkronisasi." },
  { "en": "Apa Itu Load Encroachment?", "id": "Impedansi Beban Masuk Zona Proteksi Jarak." },
  { "en": "Apa Itu Proteksi Busbar High Impedance?", "id": "Menggunakan Resistor Seri Relay Diferensial." },
  { "en": "Apa Itu Proteksi Busbar Low Impedance?", "id": "Menggunakan Algoritma Digital Relay Diferensial." },
  { "en": "Apa Itu Breaker Failure Protection? (50BF)", "id": "Mendeteksi Kegagalan PMT Memutus Arus." },
  { "en": "Apa Tindakan Relay 50BF?", "id": "Mentripkan Semua PMT Di Bus Sama." },
  { "en": "Apa Itu Zona Check? (Check Zone)", "id": "Zona Verifikasi Tambahan Proteksi Busbar." },
  { "en": "Apa Itu Stub Protection?", "id": "Proteksi Area Antara CT Dan PMT." },
  { "en": "Apa Itu Dead Line Charging?", "id": "Memasukkan Tegangan Ke Saluran Mati." },
  { "en": "Apa Itu Single Pole Tripping?", "id": "Hanya Memutus Satu Fasa Yang Terganggu." },
  { "en": "Apa Itu Three Pole Tripping?", "id": "Memutus Ketiga Fasa Secara Bersamaan." },
  { "en": "Apa Itu Auto-Reclose Dead Time?", "id": "Waktu Tunggu Sebelum PMT Menutup Kembali." },
  { "en": "Apa Itu Auto-Reclose Reclaim Time?", "id": "Waktu Reset Setelah Reclose Berhasil." },
  { "en": "Apa Itu Multi-Shot Reclosing?", "id": "Mencoba Menutup Kembali Beberapa Kali." },
  { "en": "Apa Itu Synchro-Check Relay? (25)", "id": "Memastikan Tegangan, Fasa, Frekuensi Sama." },
  { "en": "Apa Itu Hot Line Tag?", "id": "Mode Kerja Melarang Reclose Otomatis." },
  { "en": "Apa Itu Biaya Inkremental? (Lambda)", "id": "Biaya Pembangkitan Satu MW Tambahan." },
  { "en": "Apa Itu Economic Dispatch?", "id": "Membagi Beban Pembangkit Biaya Termurah." },
  { "en": "Apa Itu Unit Commitment?", "id": "Menentukan Unit Pembangkit Yang Akan Hidup." },
  { "en": "Apa Itu Start-Up Cost?", "id": "Biaya Menghidupkan Pembangkit Dari Dingin." },
  { "en": "Apa Itu Shut-Down Cost?", "id": "Biaya Mematikan Unit Pembangkit." },
  { "en": "Apa Itu Penalty Factor?", "id": "Faktor Koreksi Rugi-Rugi Transmisi Dispatch." },
  { "en": "Apa Itu Base Point?", "id": "Titik Setpoint Daya Dasar Generator." },
  { "en": "Apa Itu Participation Factor?", "id": "Persentase Kontribusi Generator Terhadap Perubahan." },
  { "en": "Apa Itu Tie-Line Bias Control?", "id": "Kontrol Frekuensi Dan Aliran Daya Antar-Area." },
  { "en": "Apa Itu Flat Frequency Control?", "id": "Mode Kontrol Hanya Menjaga Frekuensi." },
  { "en": "Apa Itu Flat Tie-Line Control?", "id": "Mode Kontrol Hanya Menjaga Aliran Daya." },
  { "en": "Apa Itu Area Control Error? (ACE)", "id": "Selisih Daya Aktual Dan Jadwal." },
  { "en": "Apa Itu Spinning Reserve?", "id": "Cadangan Daya Generator Yang Berputar." },
  { "en": "Apa Itu Cold Reserve?", "id": "Cadangan Pembangkit Kondisi Mati (Dingin)." },
  { "en": "Apa Itu Hot Reserve?", "id": "Cadangan Pembangkit Hidup Tapi Standby." },
  { "en": "Apa Itu Load Frequency Control? (LFC)", "id": "Sistem Otomatis Penjaga Frekuensi Sistem." },
  { "en": "Apa Itu Automatic Voltage Regulator? (AVR)", "id": "Sistem Otomatis Penjaga Tegangan Generator." },
  { "en": "Apa Itu Droop Speed Control?", "id": "Penurunan Kecepatan Proporsional Kenaikan Beban." },
  { "en": "Apa Itu Droop Tegangan?", "id": "Penurunan Tegangan Proporsional Kenaikan Arus Reaktif." },
  { "en": "Apa Itu Cross-Current Compensation?", "id": "Metode Berbagi Daya Reaktif Paralel." },
  { "en": "Apa Itu Kompensator Statis? (SVC)", "id": "Alat Pengatur Tegangan Berbasis Thyristor." },
  { "en": "Apa Itu TCR? (Thyristor Controlled Reactor)", "id": "Reaktor Variabel Dikendalikan Thyristor." },
  { "en": "Apa Itu TSC? (Thyristor Switched Capacitor)", "id": "Kapasitor Bank Disaklar Oleh Thyristor." },
  { "en": "Apa Itu STATCOM?", "id": "Kompensator Reaktif Berbasis Inverter Sumber Tegangan." },
  { "en": "Apa Beda STATCOM Dan SVC?", "id": "STATCOM Lebih Cepat, Stabil Saat Tegangan Rendah." },
  { "en": "Apa Itu UPFC?", "id": "Unified Power Flow Controller." },
  { "en": "Apa Fungsi UPFC?", "id": "Mengontrol Impedansi, Tegangan, Sudut Fasa." },
  { "en": "Apa Itu Substation Grounding Grid?", "id": "Jaring Tembaga Pentanahan Di Bawah Gardu." },
  { "en": "Apa Itu Grounding Mat?", "id": "Hamparan Kawat Grounding Untuk Operator." },
  { "en": "Apa Itu Cadweld?", "id": "Las Eksotermik Sambungan Kabel Grounding." },
  { "en": "Apa Kelebihan Sambungan Cadweld?", "id": "Tahanan Rendah, Tidak Korosi, Permanen." },
  { "en": "Apa Itu Counterpoise?", "id": "Kawat Grounding Ditanam Sepanjang Jalur Transmisi." },
  { "en": "Apa Fungsi Counterpoise?", "id": "Menurunkan Tahanan Kaki Tower Transmisi." },
  { "en": "Apa Itu Transposisi Saluran?", "id": "Memutar Posisi Fasa Tiap Jarak Tertentu." },
  { "en": "Apa Itu Jarak Rambat Spesifik?", "id": "Jarak Rambat Per Kilovolt Tegangan." },
  { "en": "Apa Itu Sirip Isolator? (Shed)", "id": "Piringan Atau Lekukan Pada Isolator." },
  { "en": "Apa Fungsi Sirip Isolator?", "id": "Memperpanjang Jarak Rambat Arus Bocor." },
  { "en": "Apa Itu Dry Band Arcing?", "id": "Busur Api Kecil Di Permukaan Basah." },
  { "en": "Apa Itu Polusi Berat Isolator?", "id": "Endapan Garam Atau Debu Tebal." },
  { "en": "Apa Itu Silicon Grease?", "id": "Pelapis Isolator Untuk Menolak Air." },
  { "en": "Apa Itu Hot Line Washing?", "id": "Mencuci Isolator Saat Bertegangan." },
  { "en": "Apa Syarat Hot Line Washing?", "id": "Pakai Air Demineralisasi Tahanan Tinggi." },
  { "en": "Apa Itu Terminasi Indoor?", "id": "Terminasi Kabel Untuk Dalam Ruangan." },
  { "en": "Apa Itu Terminasi Outdoor?", "id": "Terminasi Kabel Tahan Cuaca Luar." },
  { "en": "Apa Itu Konektor Siku? (Elbow)", "id": "Konektor Kabel Bentuk Siku (GIS)." },
  { "en": "Apa Itu Terminasi Plug-In?", "id": "Terminasi Tusuk Untuk GIS Trafo." },
  { "en": "Apa Itu Cold Shrink?", "id": "Teknologi Isolasi Karet Tanpa Pemanasan." },
  { "en": "Apa Itu Heat Shrink?", "id": "Teknologi Isolasi Plastik Perlu Pemanasan." },
  { "en": "Apa Keuntungan Cold Shrink?", "id": "Pemasangan Cepat, Tekanan Jepit Konstan." },
  { "en": "Apa Itu Armor Tape?", "id": "Pita Baja Pelindung Mekanis Kabel." },
  { "en": "Apa Itu Armor Wire?", "id": "Kawat Baja Pelindung Mekanis Kabel." },
  { "en": "Apa Itu Flicker Severity? (Pst)", "id": "Indeks Kedipan Cahaya Jangka Pendek." },
  { "en": "Apa Itu Long Term Flicker? (Plt)", "id": "Indeks Kedipan Cahaya Jangka Panjang." },
  { "en": "Apa Itu Interharmonics?", "id": "Frekuensi Bukan Kelipatan Bulat Fundamental." },
  { "en": "Apa Sumber Interharmonics?", "id": "Cycloconverter, Tungku Busur Api." },
  { "en": "Apa Itu DC Offset?", "id": "Komponen Arus Searah Sinyal AC." },
  { "en": "Apa Akibat DC Offset?", "id": "Saturasi Inti Trafo Lebih Cepat." },
  { "en": "Apa Itu Ketidakseimbangan Tegangan? (Unbalance)", "id": "Beda Besar Tegangan Antar Fasa." },
  { "en": "Apa Batas Standar Unbalance Tegangan?", "id": "Maksimal Satu Sampai Dua Persen." },
  { "en": "Apa Itu Faktor Kisar? (Pitch Factor)", "id": "Faktor Pemendekan Langkah Lilitan Stator." },
  { "en": "Apa Itu Faktor Distribusi? (Distribution Factor)", "id": "Faktor Distribusi Lilitan Stator." },
  { "en": "Apa Itu Faktor Belitan? (Winding Factor)", "id": "Perkalian Pitch Factor Dan Distribution Factor." },
  { "en": "Apa Itu Slot Harmonics?", "id": "Harmonisa Akibat Celah Alur Stator." },
  { "en": "Apa Itu Skewing Slot?", "id": "Memiringkan Alur Stator Mengurangi Noise." },
  { "en": "Apa Fungsi Skewing?", "id": "Mengurangi Cogging Torque Dan Harmonisa." },
  { "en": "Apa Itu End Winding?", "id": "Bagian Lilitan Di Luar Alur." },
  { "en": "Apa Itu Bracing End Winding?", "id": "Pengikat Lilitan Menahan Gaya Mekanis." },
  { "en": "Apa Itu Partial Discharge Motor?", "id": "Peluahan Listrik Dalam Isolasi Lilitan." },
  { "en": "Apa Itu Corona Protection Shield?", "id": "Lapisan Konduktif Pada Slot Motor." },
  { "en": "Apa Itu Relay Trip Supervision? (74)", "id": "Relay Memantau Kesiapan Rangkaian Trip." },
  { "en": "Apa Itu Lockout Relay? (86)", "id": "Relay Pengunci Pasca Gangguan Berat." },
  { "en": "Apa Itu Annunciator?", "id": "Panel Alarm Visual Dan Suara." },
  { "en": "Apa Itu Horn Gap Switch?", "id": "Saklar Udara Dengan Tanduk Api." },
  { "en": "Apa Itu Earthing Truck?", "id": "Alat Pentanahan Bergerak Pada Switchgear." },
  { "en": "Apa Itu Racking In?", "id": "Memasukkan Breaker Ke Posisi Operasi." },
  { "en": "Apa Itu Racking Out?", "id": "Mengeluarkan Breaker Ke Posisi Test." },
  { "en": "Apa Itu Test Position Breaker?", "id": "Posisi Breaker Terpisah Tapi Kontrol Aktif." },
  { "en": "Apa Itu Service Position Breaker?", "id": "Posisi Breaker Terhubung Penuh." },
  { "en": "Apa Itu Withdrawable Breaker?", "id": "Breaker Yang Bisa Ditarik Keluar." },
  { "en": "Apa Itu Fixed Breaker?", "id": "Breaker Terpasang Mati (Tidak Ditarik)." },
  { "en": "Apa Itu Depth of Discharge? (DoD)", "id": "Persentase Kapasitas Baterai Terpakai." },
  { "en": "Apa Itu State of Charge? (SoC)", "id": "Persentase Sisa Kapasitas Baterai." },
  { "en": "Apa Itu State of Health? (SoH)", "id": "Kondisi Kesehatan Baterai Banding Baru." },
  { "en": "Apa Itu Cycle Life Baterai?", "id": "Umur Baterai Berdasarkan Jumlah Siklus." },
  { "en": "Apa Itu C-Rate Baterai?", "id": "Laju Pengisian Atau Pengosongan Baterai." },
  { "en": "Apa Arti Baterai 1C?", "id": "Baterai Habis Dalam Satu Jam." },
  { "en": "Apa Itu Floating Solar?", "id": "PLTS Terapung Di Atas Air." },
  { "en": "Apa Keuntungan Floating Solar?", "id": "Pendinginan Alami, Tidak Pakai Lahan." },
  { "en": "Apa Itu Agrivoltaic?", "id": "Gabungan Pertanian Dan Panel Surya." },
  { "en": "Apa Itu Panel Surya Bifacial?", "id": "Panel Surya Menyerap Cahaya Dua Sisi." },
  { "en": "Apa Keuntungan Panel Bifacial?", "id": "Menambah Produksi Dari Pantulan Tanah." },
  { "en": "Apa Itu Albedo?", "id": "Kemampuan Permukaan Memantulkan Cahaya." },
  { "en": "Apa Itu Kurva Durasi Beban?", "id": "Kurva Lama Beban Terjadi Setahun." },
  { "en": "Apa Itu Analisis Kontingensi? (N-1)", "id": "Analisis Sistem Jika Satu Alat Hilang." },
  { "en": "Apa Itu Kondisi N-1?", "id": "Sistem Aman Meski Satu Komponen Trip." },
  { "en": "Apa Itu Kondisi N-2?", "id": "Sistem Aman Meski Dua Komponen Trip." },
  { "en": "Apa Itu Voltage Collapse?", "id": "Runtuhnya Tegangan Akibat Kekurangan Reaktif." },
  { "en": "Apa Itu Kurva PV? (Nose Curve)", "id": "Grafik Tegangan Versus Daya Aktif." },
  { "en": "Apa Itu Titik Kritis PV?", "id": "Batas Maksimum Daya Sebelum Runtuh." },
  { "en": "Apa Itu Kurva QV?", "id": "Grafik Tegangan Versus Daya Reaktif." },
  { "en": "Apa Itu Sensitivitas Tegangan?", "id": "Perubahan Tegangan Akibat Perubahan Beban." },
  { "en": "Apa Itu Transduser Daya?", "id": "Mengubah Besaran Daya Jadi Sinyal DC." },
  { "en": "Apa Itu Transduser Frekuensi?", "id": "Mengubah Frekuensi Jadi Sinyal DC." },
  { "en": "Apa Itu Transduser Faktor Daya?", "id": "Mengubah Cos Phi Jadi Sinyal DC." },
  { "en": "Apa Itu Akurasi Kelas 0.2S?", "id": "Akurasi Tinggi Rentang Arus Lebar." },
  { "en": "Apa Itu Akurasi Kelas 0.5?", "id": "Akurasi Standar Pengukuran Energi Industri." },
  { "en": "Apa Itu Smart Meter?", "id": "Meter Listrik Komunikasi Dua Arah." },
  { "en": "Apa Itu Concentrator Data?", "id": "Pengumpul Data Dari Banyak Smart Meter." },
  { "en": "Apa Itu Potensial Langkah? (Step)", "id": "Beda Tegangan Antara Dua Kaki." },
  { "en": "Apa Itu Potensial Sentuh? (Touch)", "id": "Beda Tegangan Antara Tangan, Kaki." },
  { "en": "Apa Itu Mesh Voltage?", "id": "Tegangan Sentuh Maksimum Grid Grounding." },
  { "en": "Apa Itu Ground Potential Rise? (GPR)", "id": "Kenaikan Tegangan Tanah Saat Gangguan." },
  { "en": "Apa Itu Zona Ekuipotensial?", "id": "Area Dengan Tegangan Tanah Seragam." },
  { "en": "Apa Itu Karpet Isolasi?", "id": "Alas Karet Tahan Tegangan Tinggi." },
  { "en": "Apa Itu Stick Grounding?", "id": "Tongkat Pentanahan Sementara (Safety)." },
  { "en": "Apa Itu Voltage Detector?", "id": "Alat Deteksi Ada Tidaknya Tegangan." },
  { "en": "Apa Itu Aeolian Vibration?", "id": "Getaran Kabel Akibat Angin Laminer." },
  { "en": "Apa Itu Galloping Conductor?", "id": "Ayunan Besar Kabel Akibat Es." },
  { "en": "Apa Itu Sub-Conductor Oscillation?", "id": "Osilasi Antar Kabel Dalam Satu Berkas." },
  { "en": "Apa Itu Spacer Damper?", "id": "Pemisah Kabel Sekaligus Peredam Getaran." },
  { "en": "Apa Itu Mid-Span Joint?", "id": "Sambungan Kabel Di Tengah Bentangan." },
  { "en": "Apa Itu Compression Sleeve?", "id": "Selongsong Sambungan Kabel Pres Hidrolik." },
  { "en": "Apa Itu Repair Sleeve?", "id": "Selongsong Perbaikan Kabel Rusak Ringan." },
  { "en": "Apa Itu Guy Wire? (Trekskor)", "id": "Kawat Penahan Tarikan Tiang Sudut." },
  { "en": "Apa Itu Crossarm Kayu?", "id": "Lengan Tiang Bahan Kayu (Jarang)." },
  { "en": "Apa Itu Crossarm Baja?", "id": "Lengan Tiang Bahan Besi Profil." },
  { "en": "Apa Itu Crossarm Komposit?", "id": "Lengan Tiang Bahan Isolator Polimer." },
  { "en": "Apa Itu Permittivity? (Epsilon)", "id": "Kemampuan Bahan Menyimpan Medan Listrik." },
  { "en": "Apa Itu Permeability? (Mu)", "id": "Kemampuan Bahan Mendukung Medan Magnet." },
  { "en": "Apa Itu Resistivity? (Rho)", "id": "Hambatan Jenis Suatu Bahan." },
  { "en": "Apa Itu Conductivity? (Sigma)", "id": "Kemampuan Bahan Menghantar Arus." },
  { "en": "Apa Itu Dielectric Strength?", "id": "Batas Tegangan Tembus Bahan Isolator." },
  { "en": "Apa Itu Corona Loss?", "id": "Rugi Daya Akibat Efek Korona." },
  { "en": "Apa Itu Radio Interference Voltage? (RIV)", "id": "Gangguan Radio Akibat Peralatan Listrik." },
  { "en": "Apa Itu SAIFI?", "id": "Indeks Frekuensi Pemadaman Rata-Rata." },
  { "en": "Apa Itu SAIDI?", "id": "Indeks Durasi Pemadaman Rata-Rata." },
  { "en": "Apa Itu CAIDI?", "id": "Durasi Rata-Rata Setiap Pemadaman." },
  { "en": "Apa Itu MAIFI?", "id": "Frekuensi Pemadaman Sesaat Rata-Rata." },
  { "en": "Apa Itu ENS? (Energy Not Supplied)", "id": "Total Energi Hilang Saat Padam." },
  { "en": "Apa Itu AENS? (Average Energy Not Supplied)", "id": "Rata-Rata Energi Hilang Per Pelanggan." },
  { "en": "Apa Itu ASAI?", "id": "Indeks Ketersediaan Layanan Rata-Rata." },
  { "en": "Apa Itu Wave Trap? (Line Trap)", "id": "Perangkap Gelombang Frekuensi Tinggi Carrier." },
  { "en": "Apa Fungsi Wave Trap?", "id": "Mencegah Sinyal Komunikasi Masuk Gardu." },
  { "en": "Apa Itu CVT? (Capacitor Voltage Transformer)", "id": "Trafo Tegangan Menggunakan Pembagi Kapasitor." },
  { "en": "Apa Keuntungan CVT?", "id": "Lebih Murah Untuk Tegangan Tinggi." },
  { "en": "Apa Itu LMU? (Line Matching Unit)", "id": "Penyesuai Impedansi Transmisi Sinyal PLC." },
  { "en": "Apa Itu Sinyal Carrier?", "id": "Gelombang Pembawa Informasi Komunikasi PLC." },
  { "en": "Apa Itu Coupling Capacitor?", "id": "Kapasitor Menyuntikkan Sinyal Carrier Transmisi." },
  { "en": "Apa Itu Zona 1 Proteksi Jarak?", "id": "Melindungi 80 Persen Panjang Saluran." },
  { "en": "Apa Itu Zona 2 Proteksi Jarak?", "id": "Melindungi 100 Persen Plus Cadangan." },
  { "en": "Apa Itu Zona 3 Proteksi Jarak?", "id": "Cadangan Jauh Untuk Saluran Depan." },
  { "en": "Apa Itu Sinyal Intertrip?", "id": "Sinyal Trip Dikirim Ke Gardu Lawan." },
  { "en": "Apa Itu Teleproteksi?", "id": "Sistem Komunikasi Antar Relay Proteksi." },
  { "en": "Apa Itu Permissive Trip?", "id": "Trip Menunggu Izin Relay Lawan." },
  { "en": "Apa Itu Direct Trip?", "id": "Trip Langsung Tanpa Syarat Lawan." },
  { "en": "Apa Itu Current Differential Relay?", "id": "Membandingkan Arus Masuk Dan Keluar." },
  { "en": "Apa Itu Fiber Optic Differential?", "id": "Proteksi Diferensial Lewat Serat Optik." },
  { "en": "Apa Itu End-to-End Testing?", "id": "Pengujian Relay Melibatkan Dua Gardu." },
  { "en": "Apa Itu GPS Clock Sync?", "id": "Sinkronisasi Waktu Relay Pakai Satelit." },
  { "en": "Apa Itu IRIG-B?", "id": "Standar Sinyal Sinkronisasi Waktu Presisi." },
  { "en": "Apa Itu Event Recorder?", "id": "Perekam Urutan Kejadian Gangguan." },
  { "en": "Apa Itu Fault Recorder?", "id": "Perekam Bentuk Gelombang Saat Gangguan." },
  { "en": "Apa Itu Disturbance Recorder?", "id": "Nama Lain Dari Fault Recorder." },
  { "en": "Apa Itu SOE? (Sequence of Events)", "id": "Log Kronologis Kejadian Resolusi Tinggi." },
  { "en": "Apa Itu Tegangan Pindah? (Transferred Potential)", "id": "Potensial Tanah Terbawa Konduktor Keluar." },
  { "en": "Apa Itu Ground Grid Mesh?", "id": "Jaring Kawat Tembaga Bawah Tanah." },
  { "en": "Apa Itu Pigtail Grounding?", "id": "Kabel Koneksi Alat Ke Grid." },
  { "en": "Apa Itu Exothermic Welding?", "id": "Las Kimia Sambungan Kabel Grounding." },
  { "en": "Apa Itu GEM? (Ground Enhancement Material)", "id": "Semen Konduktif Penurun Tahanan Tanah." },
  { "en": "Apa Itu Fall of Potential Method?", "id": "Metode Tiga Titik Ukur Grounding." },
  { "en": "Apa Itu Clamp-On Ground Tester?", "id": "Ukur Grounding Tanpa Lepas Kabel." },
  { "en": "Apa Itu Lightning Counter?", "id": "Alat Hitung Sambaran Petir Arrester." },
  { "en": "Apa Itu Arus Bocor Arrester?", "id": "Arus Konduksi Saat Tegangan Normal." },
  { "en": "Apa Itu Harmonisa Ke-3?", "id": "Frekuensi 150 Hz (Urutan Nol)." },
  { "en": "Apa Itu Harmonisa Ke-5?", "id": "Frekuensi 250 Hz (Urutan Negatif)." },
  { "en": "Apa Itu Harmonisa Ke-7?", "id": "Frekuensi 350 Hz (Urutan Positif)." },
  { "en": "Apa Itu Triplen Harmonics?", "id": "Kelipatan Tiga (3, 9, 15)." },
  { "en": "Apa Masalah Triplen Harmonics?", "id": "Menjumlahkan Arus Di Kawat Netral." },
  { "en": "Apa Itu K-Rated Transformer?", "id": "Trafo Tahan Panas Akibat Harmonisa." },
  { "en": "Apa Itu Active Harmonic Filter?", "id": "Inverter Pengkompensasi Arus Harmonisa." },
  { "en": "Apa Itu Passive Harmonic Filter?", "id": "Rangkaian LC Penjebak Frekuensi Tertentu." },
  { "en": "Apa Itu Voltage Dip?", "id": "Istilah Lain Untuk Voltage Sag." },
  { "en": "Apa Itu Voltage Unbalance Factor?", "id": "Persentase Ketidakseimbangan Tegangan Fasa." },
  { "en": "Apa Itu IEEE 519?", "id": "Standar Batas Harmonisa Sistem Listrik." },
  { "en": "Apa Itu PCC? (Point of Common Coupling)", "id": "Titik Sambung Pelanggan Dan PLN." },
  { "en": "Apa Itu Stiffness Ratio?", "id": "Rasio Arus Hubung Singkat, Beban." },
  { "en": "Apa Itu Short Circuit Ratio? (SCR)", "id": "Kekuatan Sistem Pada Titik Sambung." },
  { "en": "Apa Itu Weak Grid?", "id": "Jaringan Impedansi Tinggi (SCR Rendah)." },
  { "en": "Apa Itu Strong Grid?", "id": "Jaringan Impedansi Rendah (SCR Tinggi)." },
  { "en": "Apa Itu VSC? (Voltage Source Converter)", "id": "Konverter Menggunakan IGBT Atau IGCT." },
  { "en": "Apa Itu LCC? (Line Commutated Converter)", "id": "Konverter Menggunakan Thyristor (Klasik)." },
  { "en": "Apa Kelebihan VSC HVDC?", "id": "Bisa Black Start, Kontrol Independen." },
  { "en": "Apa Itu Modular Multilevel Converter? (MMC)", "id": "Topologi VSC Modern Tegangan Tinggi." },
  { "en": "Apa Itu Submodule MMC?", "id": "Blok Dasar Penyusun Konverter MMC." },
  { "en": "Apa Itu DC Link Capacitor?", "id": "Kapasitor Penghubung Sisi DC Inverter." },
  { "en": "Apa Itu Pre-Insertion Resistor?", "id": "Resistor Peredam Arus Inrush Trafo." },
  { "en": "Apa Itu Point-on-Wave Switching?", "id": "Menutup Breaker Di Sudut Tepat." },
  { "en": "Apa Itu Controlled Switching?", "id": "Nama Lain Point-on-Wave Switching." },
  { "en": "Apa Tujuan Controlled Switching?", "id": "Kurangi Transien Trafo Atau Kapasitor." },
  { "en": "Apa Itu Reaktor Seri?", "id": "Induktor Pembatas Arus Hubung Singkat." },
  { "en": "Apa Itu Reaktor Shunt?", "id": "Induktor Kompensasi Tegangan Lebih (Ferranti)." },
  { "en": "Apa Itu Kapasitor Seri?", "id": "Kompensasi Impedansi Saluran Transmisi Panjang." },
  { "en": "Apa Itu Spark Gap?", "id": "Celah Udara Pelindung Tegangan Lebih." },
  { "en": "Apa Itu Sphere Gap Test?", "id": "Kalibrasi Tegangan Tinggi Laboratorium." },
  { "en": "Apa Itu PD Inception Voltage? (PDIV)", "id": "Tegangan Mulai Terjadinya Partial Discharge." },
  { "en": "Apa Itu PD Extinction Voltage? (PDEV)", "id": "Tegangan Berhentinya Partial Discharge." },
  { "en": "Apa Itu Piko Coulomb? (pC)", "id": "Satuan Muatan Partial Discharge." },
  { "en": "Apa Itu HFCT? (High Frequency Current Transformer)", "id": "Sensor Deteksi Partial Discharge Kabel." },
  { "en": "Apa Itu TEV? (Transient Earth Voltage)", "id": "Sensor PD Untuk Switchgear Metal-Clad." },
  { "en": "Apa Itu Acoustic Emission PD?", "id": "Deteksi Suara Ultrasonik Partial Discharge." },
  { "en": "Apa Itu UHF PD Sensor?", "id": "Sensor Gelombang Ultra Tinggi PD." },
  { "en": "Apa Itu Bushing Tap?", "id": "Terminal Uji Kapasitansi Bushing Trafo." },
  { "en": "Apa Itu C1 dan C2 Bushing?", "id": "Kapasitansi Utama Dan Tap Bushing." },
  { "en": "Apa Itu Hot Spot Winding?", "id": "Titik Terpanas Dalam Lilitan Trafo." },
  { "en": "Apa Itu Fiber Optic Temp Sensor?", "id": "Sensor Suhu Langsung Lilitan Trafo." },
  { "en": "Apa Itu Thermal Image Relays?", "id": "Simulasi Suhu Lilitan Berbasis Arus." },
  { "en": "Apa Itu Buchholz Gas Sample?", "id": "Mengambil Gas Dari Relay Buchholz." },
  { "en": "Apa Itu Combustible Gas?", "id": "Gas Mudah Terbakar (Metana, Hidrogen)." },
  { "en": "Apa Itu Total Combustible Gas? (TCG)", "id": "Total Gas Mudah Terbakar Terlarut." },
  { "en": "Apa Itu Key Gas Method?", "id": "Analisis DGA Berdasarkan Gas Dominan." },
  { "en": "Apa Itu Rasio Roger?", "id": "Metode Analisis Rasio Gas DGA." },
  { "en": "Apa Itu Segitiga Duval?", "id": "Metode Grafis Analisis DGA Trafo." },
  { "en": "Apa Itu Stray Gassing?", "id": "Pembentukan Gas Minyak Tanpa Gangguan." },
  { "en": "Apa Itu Passivator Minyak?", "id": "Aditif Mencegah Korosi Tembaga Sulfur." },
  { "en": "Apa Itu Corrosive Sulfur?", "id": "Sulfur Reaktif Merusak Isolasi Kertas." },
  { "en": "Apa Itu Copper Sulfide?", "id": "Endapan Konduktif Akibat Sulfur Korosif." },
  { "en": "Apa Itu Sludge Minyak?", "id": "Endapan Lumpur Oksidasi Minyak Trafo." },
  { "en": "Apa Itu Interfacial Tension? (IFT)", "id": "Tegangan Permukaan Minyak Dan Air." },
  { "en": "Apa Itu Neutralization Number?", "id": "Ukuran Keasaman Minyak Trafo." },
  { "en": "Apa Itu Breakdown Voltage Kit?", "id": "Alat Uji Tegangan Tembus Minyak." },
  { "en": "Apa Itu Zona 4 Proteksi Jarak?", "id": "Cadangan Arah Mundur Gardu Belakang." },
  { "en": "Apa Itu Ayunan Daya? (Power Swing)", "id": "Osilasi Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu Lockout Auto-Reclose?", "id": "Blokir Tutup Balik Gangguan Permanen." },
  { "en": "Apa Itu Setting Group Relay?", "id": "Kumpulan Parameter Kondisi Operasi Tertentu." },
  { "en": "Apa Itu Proteksi Adaptif?", "id": "Proteksi Mengubah Setting Secara Otomatis." },
  { "en": "Apa Itu PMU? (Phasor Measurement Unit)", "id": "Alat Pengukur Fasor Sinkron Waktu." },
  { "en": "Apa Itu WAMS? (Wide Area Monitoring System)", "id": "Pemantauan Grid Menggunakan Data PMU." },
  { "en": "Apa Itu System Splitting?", "id": "Memisahkan Grid Mencegah Runtuh Total." },
  { "en": "Apa Itu Black Start?", "id": "Start Pembangkit Tanpa Listrik Luar." },
  { "en": "Apa Itu Waktu Pemutusan Kritis?", "id": "Waktu Maksimum Putus Agar Stabil." },
  { "en": "Apa Itu Supresi Ferroresonansi?", "id": "Rangkaian Peredam Menghentikan Resonansi." },
  { "en": "Apa Itu Trafo Instrumen?", "id": "Trafo Untuk Pengukuran Dan Proteksi." },
  { "en": "Apa Itu ALF Pada CT Proteksi?", "id": "Batas Arus Sebelum CT Jenuh." },
  { "en": "Apa Itu FS Pada CT Metering?", "id": "Melindungi Meter Dari Arus Gangguan." },
  { "en": "Apa Itu Kesalahan Komposit CT?", "id": "Total Kesalahan Arus Dan Fasa." },
  { "en": "Apa Itu Kurva Eksitasi CT?", "id": "Grafik Tegangan Lawan Arus Eksitasi." },
  { "en": "Apa Itu Fluks Remanen?", "id": "Sisa Fluks Magnet Dalam Inti." },
  { "en": "Apa Itu Kinerja Transien CT?", "id": "Kemampuan Menangani Arus DC Offset." },
  { "en": "Apa Itu CT Kelas TPX?", "id": "CT Inti Tertutup Remanensi Tinggi." },
  { "en": "Apa Itu CT Kelas TPY?", "id": "CT Celah Udara Remanensi Terbatas." },
  { "en": "Apa Itu CT Kelas TPZ?", "id": "CT Inti Linier Remanensi Diabaikan." },
  { "en": "Apa Itu Pembagi Tegangan Kapasitif?", "id": "Kapasitor Membagi Tegangan Tinggi." },
  { "en": "Apa Itu Kopling Carrier?", "id": "Menyuntik Sinyal Ke Saluran Listrik." },
  { "en": "Apa Itu Drain Coil Pada CVT?", "id": "Tanahkan 50Hz, Blokir Sinyal HF." },
  { "en": "Apa Itu Proteksi Spark Gap?", "id": "Celah Pelindung Tegangan Lebih." },
  { "en": "Apa Itu Blok ZnO?", "id": "Elemen Aktif Penahan Surja." },
  { "en": "Apa Itu Kapabilitas Energi Arrester?", "id": "Energi Maksimum Diserap Tanpa Rusak." },
  { "en": "Apa Itu Stabilitas Termal Arrester?", "id": "Kemampuan Mendingin Setelah Surja." },
  { "en": "Apa Itu Flashover Polusi?", "id": "Tembus Akibat Lapisan Konduktif." },
  { "en": "Apa Itu Jarak Bocor Isolator?", "id": "Panjang Lintasan Permukaan Isolator." },
  { "en": "Apa Fungsi Cincin Korona?", "id": "Mengurangi Tekanan Medan Listrik." },
  { "en": "Apa Itu Grading Ring?", "id": "Meratakan Distribusi Tegangan Isolator." },
  { "en": "Apa Itu Peredam Getaran Kabel?", "id": "Meredam Getaran Akibat Angin." },
  { "en": "Apa Itu Spacer Damper?", "id": "Pemisah Kabel Berkas, Meredam Getaran." },
  { "en": "Apa Itu Bola Tanda Pesawat?", "id": "Penanda Visual Kabel Udara." },
  { "en": "Apa Itu Tahanan Kaki Tower?", "id": "Tahanan Sistem Pentanahan Tower." },
  { "en": "Apa Itu Back-Flashover?", "id": "Loncatan Api Dari Tower Ke Fasa." },
  { "en": "Apa Itu Sudut Lindung?", "id": "Sudut Antara Kawat Tanah, Fasa." },
  { "en": "Apa Itu Level Isokeraunic?", "id": "Jumlah Hari Guntur Per Tahun." },
  { "en": "Apa Itu Kerapatan Sambaran Petir?", "id": "Jumlah Sambaran Per KM Persegi." },
  { "en": "Apa Itu Metode Bola Bergulir?", "id": "Metode Desain Proteksi Petir." },
  { "en": "Apa Itu Metode Volume Koleksi?", "id": "Analisis Proteksi Petir Lanjut." },
  { "en": "Apa Rumus Rugi Transmisi?", "id": "I Kuadrat R." },
  { "en": "Apa Itu Rugi Korona?", "id": "Rugi Daya Akibat Ionisasi Udara." },
  { "en": "Apa Batas Kebisingan Gardu Induk?", "id": "Biasanya Di Bawah 55 Desibel." },
  { "en": "Apa Itu Interferensi Radio?", "id": "Noise Mengganggu Sinyal Radio." },
  { "en": "Apa Batas Medan Magnet?", "id": "Batas Keselamatan Kesehatan Publik." },
  { "en": "Apa Batas Medan Listrik?", "id": "Batas Mencegah Efek Kejut." },
  { "en": "Apa Itu Tower Transposisi?", "id": "Tower Menukar Posisi Fasa." },
  { "en": "Apa Itu Sagging Pada Kabel?", "id": "Lengkungan Kabel Akibat Gravitasi." },
  { "en": "Apa Itu Tensioning Kabel?", "id": "Menarik Kabel Ke Tegangan Sesuai." },
  { "en": "Apa Itu Stringing Block?", "id": "Katrol Untuk Menarik Konduktor." },
  { "en": "Apa Itu Papan Luncur Kabel?", "id": "Alat Sambung Tali Tarik, Konduktor." },
  { "en": "Apa Itu Tali Pilot?", "id": "Tali Awal Untuk Penarikan Kabel." },
  { "en": "Apa Itu Drum Stand?", "id": "Penyangga Gulungan Kabel." },
  { "en": "Apa Itu Mesin Winch?", "id": "Mesin Penarik Kabel." },
  { "en": "Apa Fungsi Dynamometer Saat Stringing?", "id": "Mengukur Gaya Tarik Kabel." },
  { "en": "Apa Itu Klem Dead-End?", "id": "Klem Penahan Kabel Tower Tarik." },
  { "en": "Apa Itu Klem Suspensi?", "id": "Klem Penahan Berat Kabel." },
  { "en": "Apa Itu Jumper Konduktor?", "id": "Kabel Penghubung Fasa Lewat Tower." },
  { "en": "Apa Itu Rating Termal Saluran?", "id": "Arus Maksimum Sebelum Kabel Overheat." },
  { "en": "Apa Itu Rating Darurat?", "id": "Rating Lebih Tinggi Durasi Singkat." },
  { "en": "Apa Itu Rating Saluran Dinamis?", "id": "Rating Berdasarkan Cuaca Real-Time." },
  { "en": "Apa Itu Perhitungan Sag-Tension?", "id": "Menghitung Tegangan Mekanis Kabel." },
  { "en": "Apa Itu Ruling Span?", "id": "Panjang Bentangan Rata-Rata Asumsi." },
  { "en": "Apa Itu Beban Angin?", "id": "Gaya Angin Pada Tower." },
  { "en": "Apa Itu Beban Es?", "id": "Berat Es Pada Konduktor." },
  { "en": "Apa Itu Kondisi Kawat Putus?", "id": "Stabilitas Tower Satu Kawat Putus." },
  { "en": "Apa Itu Kegagalan Kaskade?", "id": "Kegagalan Beruntun Banyak Tower." },
  { "en": "Apa Itu Tower Anti-Kaskade?", "id": "Tower Kuat Penghenti Runtuh Beruntun." },
  { "en": "Apa Itu Creep Konduktor?", "id": "Pemanjangan Permanen Seiring Waktu." },
  { "en": "Apa Itu Andongan Awal?", "id": "Lengkungan Segera Setelah Pasang." },
  { "en": "Apa Itu Andongan Akhir?", "id": "Lengkungan Setelah 10 Tahun." },
  { "en": "Apa Itu Metode Template?", "id": "Pakai Kurva Tentukan Lokasi Tower." },
  { "en": "Apa Itu Tower Spotting?", "id": "Menentukan Lokasi Tepat Tower." },
  { "en": "Apa Itu Survei Profil?", "id": "Mengukur Elevasi Tanah Sepanjang Rute." },
  { "en": "Apa Itu Kemiringan Samping?", "id": "Kemiringan Tanah Melintang Jalur." },
  { "en": "Apa Itu Ekstensi Kaki Tower?", "id": "Panjang Kaki Beda Untuk Lereng." },
  { "en": "Apa Itu Investigasi Tanah?", "id": "Tes Tanah Untuk Desain Pondasi." },
  { "en": "Apa Itu Tes SPT Tanah?", "id": "Mengukur Kepadatan Dan Kekuatan Tanah." },
  { "en": "Apa Itu Pondasi Tiang Pancang?", "id": "Pondasi Dalam Untuk Tanah Lunak." },
  { "en": "Apa Itu Pondasi Pad Chimney?", "id": "Pondasi Beton Umum Untuk Tower." },
  { "en": "Apa Itu Pondasi Angkur Batu?", "id": "Pondasi Bor Ke Batu Keras." },
  { "en": "Apa Itu Pondasi Grillage?", "id": "Rangka Baja Ditanam Di Tanah." },
  { "en": "Apa Itu Pondasi Undercut?", "id": "Bentuk Pondasi Menahan Gaya Angkat." },
  { "en": "Apa Itu Setting Stub?", "id": "Memposisikan Kaki Tower Di Beton." },
  { "en": "Apa Itu Curing Beton?", "id": "Menjaga Beton Basah Agar Kuat." },
  { "en": "Apa Itu Slump Test?", "id": "Mengukur Kemudahan Kerja Beton." },
  { "en": "Apa Itu Uji Kubus Beton?", "id": "Mengukur Kekuatan Tekan Beton." },
  { "en": "Apa Itu Erection Tower?", "id": "Merakit Dan Mengangkat Struktur Tower." },
  { "en": "Apa Itu Gin Pole?", "id": "Tiang Angkat Untuk Rakit Tower." },
  { "en": "Apa Itu Torsi Kekencangan Baut?", "id": "Gaya Untuk Mengencangkan Mur." },
  { "en": "Apa Itu Penghalang Panjat?", "id": "Kawat Duri Mencegah Panjat Ilegal." },
  { "en": "Apa Itu Plat Nomor Tower?", "id": "Plat Identifikasi Nomor Tower." },
  { "en": "Apa Itu Plat Fasa?", "id": "Plat Identifikasi Fasa R, S, T." },
  { "en": "Apa Itu Plat Bahaya?", "id": "Tanda Peringatan Tegangan Tinggi." },
  { "en": "Apa Itu Pelindung Burung?", "id": "Paku Mencegah Burung Hinggap." },
  { "en": "Apa Itu Tes Faktor Disipasi Tip-Up?", "id": "Tes Deteksi Ionisasi Tegangan Tinggi." },
  { "en": "Apa Itu Jembatan Schering?", "id": "Rangkaian Ukur Kapasitansi Dan Tan Delta." },
  { "en": "Apa Itu Transformator Uji?", "id": "Trafo Khusus Pembangkit Tegangan Uji." },
  { "en": "Apa Itu Resonansi Seri Variable Frequency?", "id": "Metode Tes Kabel Tegangan Tinggi AC." },
  { "en": "Apa Itu Cable Thumping?", "id": "Metode Suara Ledakan Cari Gangguan." },
  { "en": "Apa Bahaya Cable Thumping?", "id": "Dapat Merusak Isolasi Kabel Sehat." },
  { "en": "Apa Itu Burning Fault?", "id": "Membakar Titik Gangguan Agar Konduktif." },
  { "en": "Apa Itu Megohmmeter Digital?", "id": "Alat Ukur Tahanan Isolasi Modern." },
  { "en": "Apa Itu Guard Terminal Megger?", "id": "Terminal Pembuang Arus Bocor Permukaan." },
  { "en": "Apa Fungsi Guard Terminal?", "id": "Meningkatkan Akurasi Pengukuran Isolasi." },
  { "en": "Apa Itu Dielectric Absorption Ratio? (DAR)", "id": "Rasio Tahanan Isolasi 60 Dan 30 Detik." },
  { "en": "Apa Itu Step Voltage Test?", "id": "Tes Tegangan Naik Bertahap Ukur Isolasi." },
  { "en": "Apa Itu Ramp Voltage Test?", "id": "Tes Tegangan Naik Linear Ukur Isolasi." },
  { "en": "Apa Keuntungan Ramp Test?", "id": "Lebih Sensitif Deteksi Cacat Isolasi." },
  { "en": "Apa Itu Discharge Rod?", "id": "Tongkat Pembuang Muatan Sisa Kapasitif." },
  { "en": "Apa Itu Safety Ground?", "id": "Pentanahan Pengaman Bagi Pekerja." },
  { "en": "Apa Itu Working Ground?", "id": "Pentanahan Operasional Sistem Listrik." },
  { "en": "Apa Itu Static Wire?", "id": "Kawat Pelindung Petir Transmisi." },
  { "en": "Apa Itu Overhead Ground Wire? (OHGW)", "id": "Nama Lain Dari Static Wire." },
  { "en": "Apa Itu Counterpoise Grounding?", "id": "Kawat Tanah Ditanam Paralel Saluran." },
  { "en": "Apa Itu Tower Footing Resistance?", "id": "Tahanan Kaki Tower Ke Tanah." },
  { "en": "Apa Itu Sparkover?", "id": "Loncatan Api Listrik Lewat Udara." },
  { "en": "Apa Itu Puncture Isolator?", "id": "Tembus Listrik Menembus Badan Isolator." },
  { "en": "Apa Itu Shattering Isolator?", "id": "Pecahnya Isolator Kaca Atau Keramik." },
  { "en": "Apa Itu Semikonduktor Tipe N?", "id": "Semikonduktor Kelebihan Elektron (Negatif)." },
  { "en": "Apa Itu Semikonduktor Tipe P?", "id": "Semikonduktor Kelebihan Hole (Positif)." },
  { "en": "Apa Itu Doping Semikonduktor?", "id": "Menambah Zat Pengotor Ubah Sifat Listrik." },
  { "en": "Apa Itu Sambungan PN?", "id": "Pertemuan Semikonduktor Tipe P Dan N." },
  { "en": "Apa Itu Daerah Deplesi?", "id": "Area Kosong Muatan Sambungan PN." },
  { "en": "Apa Itu Tegangan Panjar Maju? (Forward Bias)", "id": "Tegangan Mengalirkan Arus Dioda." },
  { "en": "Apa Itu Tegangan Panjar Mundur? (Reverse Bias)", "id": "Tegangan Menahan Arus Dioda." },
  { "en": "Apa Itu Tegangan Lutut Dioda?", "id": "Tegangan Mulai Menghantar (0.7 Volt)." },
  { "en": "Apa Itu Arus Saturasi Mundur?", "id": "Arus Bocor Kecil Saat Reverse Bias." },
  { "en": "Apa Itu Avalanche Breakdown?", "id": "Tembus Arus Besar Tegangan Tinggi." },
  { "en": "Apa Itu Optoelektronika?", "id": "Elektronika Berbasis Cahaya." },
  { "en": "Apa Itu Laser Dioda?", "id": "Dioda Pemancar Sinar Laser Koheren." },
  { "en": "Apa Itu Sel Surya Amorf?", "id": "Sel Surya Silikon Struktur Tidak Teratur." },
  { "en": "Apa Itu Band Gap Energy?", "id": "Energi Minimum Melepas Elektron Valensi." },
  { "en": "Apa Itu Superkapasitor?", "id": "Kapasitor Kapasitas Sangat Besar." },
  { "en": "Apa Itu Ultracapacitor?", "id": "Nama Lain Dari Superkapasitor." },
  { "en": "Apa Keuntungan Superkapasitor?", "id": "Pengisian Sangat Cepat, Umur Panjang." },
  { "en": "Apa Aplikasi Superkapasitor?", "id": "Pengereman Regeneratif, Back-Up Memori." },
  { "en": "Apa Itu Memristor?", "id": "Komponen Resistor Dengan Ingatan." },
  { "en": "Apa Itu Spintronics?", "id": "Elektronika Memanfaatkan Spin Elektron." },
  { "en": "Apa Itu Kabel Twisted Pair Shielded? (STP)", "id": "Kabel Pilin Dengan Pelindung Aluminium." },
  { "en": "Apa Itu Kabel Twisted Pair Unshielded? (UTP)", "id": "Kabel Pilin Tanpa Pelindung (LAN)." },
  { "en": "Apa Itu Kategori Kabel LAN? (Cat)", "id": "Standar Kualitas Kabel Data (Cat5, Cat6)." },
  { "en": "Apa Beda Cat5 Dan Cat6?", "id": "Cat6 Mendukung Kecepatan Lebih Tinggi." },
  { "en": "Apa Itu Kabel Plenum?", "id": "Kabel Tahan Api Untuk Ruang Plafon." },
  { "en": "Apa Itu Konektor RJ45?", "id": "Konektor Standar Kabel Jaringan Ethernet." },
  { "en": "Apa Itu Crimp Tool?", "id": "Tang Penjepit Konektor Kabel." },
  { "en": "Apa Itu Punch Down Tool?", "id": "Alat Pasang Kabel Ke Patch Panel." },
  { "en": "Apa Itu Patch Panel?", "id": "Panel Terminal Kabel Jaringan Rak." },
  { "en": "Apa Itu Rack Server?", "id": "Lemari Penyimpan Perangkat Jaringan." },
  { "en": "Apa Itu Power over Ethernet? (PoE)", "id": "Mengirim Listrik Lewat Kabel Data." },
  { "en": "Apa Itu Standar IEEE 802.3af?", "id": "Standar PoE Daya Rendah." },
  { "en": "Apa Itu Standar IEEE 802.3at? (PoE+)", "id": "Standar PoE Daya Tinggi." },
  { "en": "Apa Itu Injektor PoE?", "id": "Alat Suntik Daya Ke Kabel LAN." },
  { "en": "Apa Itu Splitter PoE?", "id": "Alat Pemisah Daya Dan Data." },
  { "en": "Apa Itu Switch Unmanaged?", "id": "Switch Jaringan Tanpa Konfigurasi (Plug-Play)." },
  { "en": "Apa Itu Switch Managed?", "id": "Switch Jaringan Bisa Dikonfigurasi (VLAN)." },
  { "en": "Apa Itu VLAN? (Virtual Local Area Network)", "id": "Jaringan Virtual Dalam Satu Fisik." },
  { "en": "Apa Itu Trunking Jaringan?", "id": "Gabungan Jalur Membawa Banyak VLAN." },
  { "en": "Apa Itu Spanning Tree Protocol? (STP)", "id": "Mencegah Loop Pada Jaringan Switch." },
  { "en": "Apa Itu Redundansi Jaringan?", "id": "Jalur Cadangan Jika Jalur Utama Putus." },
  { "en": "Apa Itu Load Balancing Jaringan?", "id": "Membagi Beban Data Ke Beberapa Jalur." },
  { "en": "Apa Itu Bandwidth Throttling?", "id": "Membatasi Kecepatan Data Pengguna." },
  { "en": "Apa Itu Firewall Hardware?", "id": "Perangkat Keras Khusus Keamanan Jaringan." },
  { "en": "Apa Itu Access Point? (AP)", "id": "Pemancar Sinyal Wi-Fi." },
  { "en": "Apa Itu SSID? (Service Set Identifier)", "id": "Nama Jaringan Wi-Fi." },
  { "en": "Apa Itu WPA2?", "id": "Standar Keamanan Enkripsi Wi-Fi." },
  { "en": "Apa Itu Wi-Fi 6?", "id": "Standar Wi-Fi Terbaru Lebih Cepat." },
  { "en": "Apa Itu Mesh Wi-Fi?", "id": "Jaringan Wi-Fi Jangkauan Luas Tanpa Putus." },
  { "en": "Apa Itu Antena Omni-Directional?", "id": "Antena Memancar Segala Arah (360)." },
  { "en": "Apa Itu Antena Directional?", "id": "Antena Memancar Satu Arah Fokus." },
  { "en": "Apa Itu dBm?", "id": "Satuan Daya Sinyal Relatif 1 Miliwatt." },
  { "en": "Apa Itu RSSI?", "id": "Indikator Kekuatan Sinyal Diterima." },
  { "en": "Apa Itu Zona Fresnel?", "id": "Area Bebas Hambatan Jalur Nirkabel." },
  { "en": "Apa Itu Line of Sight? (LOS)", "id": "Jalur Pandang Langsung Antar Antena." },
  { "en": "Apa Itu Gangguan Multipath?", "id": "Sinyal Pantul Mengganggu Sinyal Utama." },
  { "en": "Apa Itu Fading Sinyal?", "id": "Pelemahan Sinyal Nirkabel Sementara." },
  { "en": "Apa Itu Diversity Antena?", "id": "Menggunakan Dua Antena Mengatasi Fading." },
  { "en": "Apa Itu MIMO? (Multiple Input Multiple Output)", "id": "Teknologi Banyak Antena Kirim Terima." },
  { "en": "Apa Itu Spektrum Tersebar? (Spread Spectrum)", "id": "Teknik Modulasi Tahan Gangguan." },
  { "en": "Apa Itu Frequency Hopping?", "id": "Pindah Frekuensi Cepat Hindari Sadap." },
  { "en": "Apa Itu Bluetooth Low Energy? (BLE)", "id": "Bluetooth Hemat Daya Untuk IoT." },
  { "en": "Apa Itu Zigbee?", "id": "Protokol Nirkabel Hemat Daya Mesh." },
  { "en": "Apa Itu LoRa? (Long Range)", "id": "Modulasi Radio Jarak Jauh Daya Rendah." },
  { "en": "Apa Itu LoRaWAN?", "id": "Protokol Jaringan Berbasis LoRa." },
  { "en": "Apa Itu NB-IoT? (Narrowband IoT)", "id": "Standar Seluler Untuk Perangkat IoT." },
  { "en": "Apa Itu Kartu SIM M2M?", "id": "Kartu SIM Khusus Mesin Ke Mesin." },
  { "en": "Apa Itu eSIM?", "id": "SIM Elektronik Tertanam Dalam Perangkat." },
  { "en": "Apa Itu Latensi Jaringan?", "id": "Waktu Tunda Pengiriman Data." },
  { "en": "Apa Itu Jitter Jaringan?", "id": "Variasi Waktu Tunda (Latensi) Paket." },
  { "en": "Apa Itu Packet Loss?", "id": "Hilangnya Data Dalam Pengiriman." },
  { "en": "Apa Itu Throughput?", "id": "Kecepatan Transfer Data Aktual." },
  { "en": "Apa Itu QoS? (Quality of Service)", "id": "Prioritas Lalu Lintas Data Jaringan." },
  { "en": "Apa Itu Ping Command?", "id": "Perintah Cek Koneksi Jaringan." },
  { "en": "Apa Itu Perintah Traceroute?", "id": "Melacak Jalur Paket Data Jaringan." },
  { "en": "Apa Itu Serangan DDoS? (Distributed Denial of Service)", "id": "Membanjiri Server Dengan Lalu Lintas Palsu." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya Merusak Sistem." },
  { "en": "Apa Itu Ransomware?", "id": "Malware Meminta Tebusan Mengunci Data." },
  { "en": "Apa Itu Phishing?", "id": "Penipuan Online Mencuri Data Pribadi." },
  { "en": "Apa Itu Autentikasi Dua Faktor? (2FA)", "id": "Keamanan Ganda Password Dan Kode." },
  { "en": "Apa Itu Protokol SSH? (Secure Shell)", "id": "Akses Jarak Jauh Terenkripsi Aman." },
  { "en": "Apa Itu Protokol Telnet?", "id": "Akses Jarak Jauh Tanpa Enkripsi." },
  { "en": "Apa Itu VLAN Tagging?", "id": "Memberi Label Paket Data VLAN." },
  { "en": "Apa Itu Standar IEEE 802.1Q?", "id": "Standar Protokol Tagging VLAN." },
  { "en": "Apa Itu Default Gateway?", "id": "Alamat Router Keluar Jaringan Lokal." },
  { "en": "Apa Itu NAT? (Network Address Translation)", "id": "Menerjemahkan IP Privat Ke Publik." },
  { "en": "Apa Itu Port Forwarding?", "id": "Meneruskan Koneksi Luar Ke Lokal." },
  { "en": "Apa Itu DMZ? (Demilitarized Zone)", "id": "Area Jaringan Terbuka Untuk Publik." },
  { "en": "Apa Itu Kabel Straight-Through?", "id": "Kabel LAN Menghubungkan Perangkat Beda." },
  { "en": "Apa Itu Kabel Cross-Over?", "id": "Kabel LAN Menghubungkan Perangkat Sama." },
  { "en": "Apa Itu Auto-MDIX?", "id": "Deteksi Otomatis Tipe Kabel LAN." },
  { "en": "Apa Itu Alamat MAC? (Media Access Control)", "id": "Alamat Fisik Unik Kartu Jaringan." },
  { "en": "Apa Itu ARP? (Address Resolution Protocol)", "id": "Mencari Alamat MAC Dari IP." },
  { "en": "Apa Itu Tabel Routing?", "id": "Peta Jalur Pengiriman Data Router." },
  { "en": "Apa Itu Routing Statis?", "id": "Jalur Jaringan Diatur Secara Manual." },
  { "en": "Apa Itu Routing Dinamis?", "id": "Jalur Jaringan Berubah Secara Otomatis." },
  { "en": "Apa Itu Protokol OSPF?", "id": "Protokol Routing Dinamis Link-State." },
  { "en": "Apa Itu Protokol BGP? (Border Gateway Protocol)", "id": "Protokol Routing Inti Internet." },
  { "en": "Apa Itu Kabel Fiber Single Mode?", "id": "Serat Optik Inti Kecil Jarak Jauh." },
  { "en": "Apa Itu Kabel Fiber Multi Mode?", "id": "Serat Optik Inti Besar Jarak Pendek." },
  { "en": "Apa Itu Konektor SC Fiber?", "id": "Konektor Serat Optik Bentuk Kotak." },
  { "en": "Apa Itu Konektor LC Fiber?", "id": "Konektor Serat Optik Ukuran Kecil." },
  { "en": "Apa Itu Konektor ST Fiber?", "id": "Konektor Serat Optik Bentuk Bulat." },
  { "en": "Apa Itu SFP Module? (Small Form-factor Pluggable)", "id": "Modul Transceiver Optik Pada Switch." },
  { "en": "Apa Itu Media Converter?", "id": "Mengubah Sinyal Fiber Ke Tembaga." },
  { "en": "Apa Itu Rugi Sambungan Fiber? (Splice Loss)", "id": "Kehilangan Cahaya Pada Sambungan Fiber." },
  { "en": "Apa Itu Bending Loss Fiber?", "id": "Rugi Cahaya Akibat Tekukan Fiber." },
  { "en": "Apa Itu Power Meter Optik?", "id": "Alat Ukur Kekuatan Sinyal Cahaya." },
  { "en": "Apa Itu Visual Fault Locator? (VFL)", "id": "Laser Merah Deteksi Putus Fiber." },
  { "en": "Apa Itu Sumber Cahaya Stabil?", "id": "Laser Referensi Untuk Pengujian Fiber." },
  { "en": "Apa Itu Panel Patch Fiber?", "id": "Panel Terminasi Kabel Serat Optik." },
  { "en": "Apa Itu Kabel Pigtail Fiber?", "id": "Potongan Fiber Dengan Satu Konektor." },
  { "en": "Apa Itu Kabel Patch Cord Fiber?", "id": "Kabel Fiber Dengan Dua Konektor." },
  { "en": "Apa Itu Indeks Bias Fiber?", "id": "Ukuran Kecepatan Cahaya Dalam Fiber." },
  { "en": "Apa Itu Pemantulan Internal Total?", "id": "Prinsip Cahaya Terkurung Dalam Fiber." },
  { "en": "Apa Itu Cladding Fiber Optik?", "id": "Lapisan Pemantul Cahaya Inti Fiber." },
  { "en": "Apa Itu Core Fiber Optik?", "id": "Inti Kaca Tempat Cahaya Merambat." },
  { "en": "Apa Itu Buffer Coating Fiber?", "id": "Lapisan Pelindung Mekanis Serat Kaca." },
  { "en": "Apa Itu Kevlar Pada Kabel?", "id": "Benang Penguat Tarikan Kabel Fiber." },
  { "en": "Apa Itu Kabel Udara ADSS?", "id": "Kabel Fiber Udara Tanpa Logam." },
  { "en": "Apa Kepanjangan ADSS? (All-Dielectric Self-Supporting)", "id": "Kabel Dielektrik Penopang Mandiri." },
  { "en": "Apa Itu Tegangan Langkah Kaki Tower?", "id": "Tegangan Tanah Sekitar Kaki Tower." },
  { "en": "Apa Itu Grading Ring Isolator?", "id": "Cincin Pemerata Tegangan Isolator Gantung." },
  { "en": "Apa Itu Klem Tension?", "id": "Klem Penarik Kabel Pada Tower." },
  { "en": "Apa Itu Klem Suspensi?", "id": "Klem Penggantung Kabel Pada Tower." },
  { "en": "Apa Itu Joint Box Kabel Laut?", "id": "Kotak Sambungan Kabel Bawah Laut." },
  { "en": "Apa Itu Transition Joint?", "id": "Sambungan Kabel Laut Ke Darat." },
  { "en": "Apa Itu Beach Manhole?", "id": "Bak Kontrol Kabel Di Pantai." },
  { "en": "Apa Itu Cable Ship?", "id": "Kapal Khusus Penggelar Kabel Laut." },
  { "en": "Apa Itu ROV? (Remotely Operated Vehicle)", "id": "Robot Bawah Air Inspeksi Kabel." },
  { "en": "Apa Itu Burial Sled?", "id": "Alat Pengubur Kabel Dasar Laut." },
  { "en": "Apa Itu Proteksi Kabel Laut?", "id": "Pipa Besi Pelindung Di Pantai." },
  { "en": "Apa Itu Sistem Monitor Kabel?", "id": "Deteksi Suhu Dan Regangan Kabel." },
  { "en": "Apa Itu DTS? (Distributed Temperature Sensing)", "id": "Sensor Suhu Serat Optik Sepanjang Kabel." },
  { "en": "Apa Itu DAS? (Distributed Acoustic Sensing)", "id": "Sensor Getaran Akustik Serat Optik." },
  { "en": "Apa Itu Real Time Thermal Rating? (RTTR)", "id": "Hitung Kapasitas Kabel Berbasis Suhu." },
  { "en": "Apa Itu Relay Jansen?", "id": "Relay Proteksi Tap Changer Trafo." },
  { "en": "Apa Itu Relay Sudden Pressure?", "id": "Relay Tekanan Mendadak Tangki Trafo." },
  { "en": "Apa Itu Relay Flow Minyak?", "id": "Mendeteksi Aliran Minyak Pipa Konservator." },
  { "en": "Apa Itu Relay Level Minyak?", "id": "Alarm Minyak Trafo Rendah." },
  { "en": "Apa Itu Relay Suhu Minyak? (OTI)", "id": "Indikator Suhu Minyak Trafo." },
  { "en": "Apa Itu Relay Suhu Belitan? (WTI)", "id": "Indikator Suhu Lilitan Trafo." },
  { "en": "Apa Itu Thermometer Pocket?", "id": "Lubang Sensor Suhu Di Trafo." },
  { "en": "Apa Itu Katup Pembuangan Minyak?", "id": "Katup Kuras Minyak Bawah Tangki." },
  { "en": "Apa Itu Katup Pengisian Minyak?", "id": "Katup Isi Minyak Atas Tangki." },
  { "en": "Apa Itu Katup Sampel Minyak?", "id": "Katup Ambil Sampel Uji Minyak." },
  { "en": "Apa Itu Manhole Trafo?", "id": "Lubang Masuk Orang Periksa Tangki." },
  { "en": "Apa Itu Jacking Pad?", "id": "Titik Tumpu Dongkrak Angkat Trafo." },
  { "en": "Apa Itu Roda Trafo?", "id": "Roda Untuk Menggeser Posisi Trafo." },
  { "en": "Apa Itu Skid Base?", "id": "Dudukan Besi Dasar Tangki Trafo." },
  { "en": "Apa Itu Terminal Box Trafo?", "id": "Kotak Sambungan Kabel Kontrol Trafo." },
  { "en": "Apa Itu Wiring Sekunder Trafo?", "id": "Kabel Kontrol Dari Sensor Trafo." },
  { "en": "Apa Itu Fan Cooling Trafo?", "id": "Kipas Pendingin Radiator Trafo." },
  { "en": "Apa Itu Oil Pump Trafo?", "id": "Pompa Sirkulasi Minyak Pendingin." },
  { "en": "Apa Itu Flow Indicator?", "id": "Penunjuk Aliran Minyak Pendingin." },
  { "en": "Apa Itu Klem Kabel Primer?", "id": "Konektor Kabel Tegangan Tinggi Trafo." },
  { "en": "Apa Itu Klem Kabel Sekunder?", "id": "Konektor Kabel Tegangan Rendah Trafo." },
  { "en": "Apa Itu Flexible Connector?", "id": "Konektor Kabel Fleksibel Tahan Getaran." },
  { "en": "Apa Itu Bimetal Connector?", "id": "Konektor Sambung Tembaga Dan Aluminium." },
  { "en": "Apa Itu Oksidasi Kontak?", "id": "Karat Pada Sambungan Listrik." },
  { "en": "Apa Itu Contact Grease?", "id": "Pelumas Konduktif Mencegah Oksidasi." },
  { "en": "Apa Itu Torque Wrench?", "id": "Kunci Torsi Pengencang Baut Standar." },
  { "en": "Apa Itu Penanda Fasa?", "id": "Warna Atau Label Identitas Fasa." },
  { "en": "Apa Standar Warna Fasa Indonesia?", "id": "Merah (R), Kuning (S), Hitam (T)." },
  { "en": "Apa Warna Netral Standar PUIL?", "id": "Warna Biru." },
  { "en": "Apa Warna Grounding Standar PUIL?", "id": "Warna Hijau-Kuning." },
  { "en": "Apa Itu Busbar Tembaga?", "id": "Konduktor Batang Bahan Tembaga." },
  { "en": "Apa Itu Busbar Aluminium?", "id": "Konduktor Batang Bahan Aluminium." },
  { "en": "Apa Itu Pelapis Busbar?", "id": "Cat Atau Selongsong Isolasi Busbar." },
  { "en": "Apa Itu Isolator Penyangga Busbar?", "id": "Isolator Tumpuan Busbar Di Panel." },
  { "en": "Apa Itu Fish Paper?", "id": "Kertas Isolator Slot Motor Listrik." },
  { "en": "Apa Itu Varnishing Motor?", "id": "Melapisi Lilitan Motor Dengan Pernis." },
  { "en": "Apa Tujuan Varnishing?", "id": "Memperkuat Isolasi Dan Mekanis Lilitan." },
  { "en": "Apa Itu Oven Pemanas Motor?", "id": "Alat Mengeringkan Pernis Lilitan Motor." },
  { "en": "Apa Itu Vector Group Dyn5?", "id": "Hubungan Delta-Bintang Geser 150 Derajat." },
  { "en": "Apa Itu Vacuum On Load Tap Changer?", "id": "Tap Changer Menggunakan Botol Vakum." },
  { "en": "Apa Itu Tie Breaker?", "id": "Pemutus Penghubung Antar Busbar." },
  { "en": "Apa Itu Arc Chute?", "id": "Ruang Pemadam Busur Api Breaker." },
  { "en": "Apa Itu Blow Out Coil?", "id": "Kumparan Peniup Busur Api Magnetik." },
  { "en": "Apa Itu Shading Ring Relay?", "id": "Cincin Tembaga Pada Relay Induksi." },
  { "en": "Apa Itu Pickup Value Relay?", "id": "Nilai Ambang Batas Operasi Relay." },
  { "en": "Apa Itu Dropout Value Relay?", "id": "Nilai Relay Kembali Ke Posisi Awal." },
  { "en": "Apa Itu Reset Ratio Relay?", "id": "Perbandingan Nilai Dropout Dan Pickup." },
  { "en": "Apa Itu Burden Relay?", "id": "Beban Daya Pada Rangkaian Input Relay." },
  { "en": "Apa Itu Auxiliary Relay?", "id": "Relay Bantu Untuk Logika Kontrol." },
  { "en": "Apa Itu Latching Relay?", "id": "Relay Yang Mengunci Posisi Kontak." },
  { "en": "Apa Itu Bistable Relay?", "id": "Relay Punya Dua Posisi Stabil." },
  { "en": "Apa Itu Monostable Relay?", "id": "Relay Punya Satu Posisi Stabil." },
  { "en": "Apa Itu Dry Contact?", "id": "Kontak Relay Tanpa Tegangan Sumber." },
  { "en": "Apa Itu Wet Contact?", "id": "Kontak Relay Dialiri Tegangan Sumber." },
  { "en": "Apa Itu Bounce Contact?", "id": "Getaran Kontak Mekanis Saat Menutup." },
  { "en": "Apa Itu Debouncing Circuit?", "id": "Rangkaian Penghilang Getaran Kontak." },
  { "en": "Apa Itu Snubber Capacitor?", "id": "Kapasitor Peredam Lonjakan Tegangan Kontak." },
  { "en": "Apa Itu Freewheeling Diode?", "id": "Dioda Pengaman Tegangan Balik Induktif." },
  { "en": "Apa Itu Relay Zero Cross?", "id": "Relay Switching Saat Gelombang Nol." },
  { "en": "Apa Itu Relay Random Turn-On?", "id": "Relay Switching Kapan Saja (Seketika)." },
  { "en": "Apa Itu Opto-Isolator Relay?", "id": "Isolasi Input Output Menggunakan Cahaya." },
  { "en": "Apa Itu Reed Relay?", "id": "Relay Kontak Logam Dalam Tabung Kaca." },
  { "en": "Apa Itu Mercury Wetted Relay?", "id": "Relay Menggunakan Merkuri Membasahi Kontak." },
  { "en": "Apa Itu Thermal Overload Class 10?", "id": "Trip Dalam 10 Detik Saat 6xIn." },
  { "en": "Apa Itu Thermal Overload Class 20?", "id": "Trip Dalam 20 Detik Saat 6xIn." },
  { "en": "Apa Itu Bimetal Strip?", "id": "Dua Logam Beda Koefisien Muai." },
  { "en": "Apa Itu Heater Element Overload?", "id": "Elemen Pemanas Bimetal Relay Beban Lebih." },
  { "en": "Apa Itu Automatic Reset Overload?", "id": "Relay Reset Sendiri Setelah Dingin." },
  { "en": "Apa Itu Manual Reset Overload?", "id": "Relay Perlu Ditekan Tombol Reset." },
  { "en": "Apa Itu Fuse Link Type K?", "id": "Sekring Lebur Tipe Cepat (Fast)." },
  { "en": "Apa Itu Fuse Link Type T?", "id": "Sekring Lebur Tipe Lambat (Slow)." },
  { "en": "Apa Itu HRC Fuse?", "id": "High Rupturing Capacity Fuse." },
  { "en": "Apa Isi HRC Fuse?", "id": "Pasir Kuarsa Peredam Busur Api." },
  { "en": "Apa Itu Striker Pin Fuse?", "id": "Pin Mekanis Keluar Saat Fuse Putus." },
  { "en": "Apa Fungsi Striker Pin?", "id": "Memicu Trip Mekanisme Saklar Beban." },
  { "en": "Apa Itu Semiconductor Fuse?", "id": "Sekring Sangat Cepat Lindungi Thyristor." },
  { "en": "Apa Itu I2t Rating Fuse?", "id": "Energi Spesifik Melelehkan Elemen Fuse." },
  { "en": "Apa Itu Cut-Off Current Fuse?", "id": "Arus Maksimum Sesaat Sebelum Fuse Putus." },
  { "en": "Apa Itu Time-Current Curve Fuse?", "id": "Kurva Karakteristik Waktu Leleh Fuse." },
  { "en": "Apa Itu Coordination Fuse-Fuse?", "id": "Sekring Hilir Putus Lebih Dulu." },
  { "en": "Apa Itu Expulsion Fuse?", "id": "Sekring Gas Buang Pemadam Api." },
  { "en": "Apa Itu Liquid Fuse?", "id": "Sekring Berisi Cairan Pemadam (Tegangan Tinggi)." },
  { "en": "Apa Itu Boric Acid Fuse?", "id": "Sekring Menggunakan Asam Borat Padat." },
  { "en": "Apa Itu Drop Out Fuse?", "id": "Sekring Jatuh Terbuka Saat Putus." },
  { "en": "Apa Itu Flicker Meter?", "id": "Alat Ukur Kedipan Tegangan." },
  { "en": "Apa Itu Notch Filter?", "id": "Filter Penolak Frekuensi Sangat Sempit." },
  { "en": "Apa Itu Band Pass Filter?", "id": "Filter Meloloskan Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Cut-Off Frequency?", "id": "Frekuensi Batas Sinyal Mulai Diredam." },
  { "en": "Apa Itu Roll-Off Rate Filter?", "id": "Kemiringan Kurva Redaman Filter." },
  { "en": "Apa Itu Orde Filter?", "id": "Tingkat Kompleksitas Rangkaian Filter." },
  { "en": "Apa Itu Filter Butterworth?", "id": "Filter Respon Frekuensi Paling Datar." },
  { "en": "Apa Itu Filter Chebyshev?", "id": "Filter Redaman Curam Tapi Ripple." },
  { "en": "Apa Itu Filter Bessel?", "id": "Filter Respon Fasa Paling Linier." },
  { "en": "Apa Itu Op-Amp Integrator?", "id": "Rangkaian Menghasilkan Integral Input." },
  { "en": "Apa Itu Op-Amp Differentiator?", "id": "Rangkaian Menghasilkan Turunan Input." },
  { "en": "Apa Itu Schmitt Trigger?", "id": "Komparator Dengan Histeresis Ganda." },
  { "en": "Apa Fungsi Schmitt Trigger?", "id": "Membersihkan Sinyal Digital Yang Berisik." },
  { "en": "Apa Itu Multivibrator Astabil?", "id": "Osilator Pembangkit Gelombang Kotak." },
  { "en": "Apa Itu Multivibrator Monostabil?", "id": "Pembangkit Pulsa Satu Tembakan (One-Shot)." },
  { "en": "Apa Itu Multivibrator Bistabil?", "id": "Nama Lain Dari Flip-Flop." },
  { "en": "Apa Itu IC 555 Timer?", "id": "Chip Pewaktu Serbaguna Legendaris." },
  { "en": "Apa Itu Duty Cycle PWM?", "id": "Persentase Waktu Sinyal Kondisi High." },
  { "en": "Apa Itu Modulasi Lebar Pulsa?", "id": "Mengatur Daya Lewat Lebar Pulsa." },
  { "en": "Apa Itu Slew Rate Op-Amp?", "id": "Kecepatan Perubahan Tegangan Output Maksimum." },
  { "en": "Apa Itu CMRR Op-Amp?", "id": "Rasio Penolakan Sinyal Mode Bersama." },
  { "en": "Apa Itu Input Offset Voltage?", "id": "Tegangan Koreksi Input Op-Amp." },
  { "en": "Apa Itu Bias Current Op-Amp?", "id": "Arus Masuk Basis Transistor Input." },
  { "en": "Apa Itu Virtual Ground?", "id": "Titik Referensi Semu Pada Op-Amp." },
  { "en": "Apa Itu Voltage Follower?", "id": "Buffer Penguat Tegangan Satu Kali." },
  { "en": "Apa Impedansi Input Voltage Follower?", "id": "Sangat Tinggi (Mendekati Tak Hingga)." },
  { "en": "Apa Impedansi Output Voltage Follower?", "id": "Sangat Rendah (Mendekati Nol)." },
  { "en": "Apa Itu Instrument Amplifier?", "id": "Penguat Diferensial Presisi Tinggi." },
  { "en": "Apa Itu Load Cell Amplifier?", "id": "Penguat Sinyal Kecil Jembatan Timbang." },
  { "en": "Apa Itu Isolation Amplifier?", "id": "Penguat Terisolasi Secara Galvanis." },
  { "en": "Apa Itu Generator Kompon?", "id": "Generator Kombinasi Seri Dan Shunt." },
  { "en": "Apa Itu Generator Kompon Diferensial?", "id": "Medan Seri Melawan Medan Shunt." },
  { "en": "Apa Itu Generator Kompon Kumulatif?", "id": "Medan Seri Membantu Medan Shunt." },
  { "en": "Apa Itu Under Compounded?", "id": "Tegangan Beban Penuh Lebih Rendah." },
  { "en": "Apa Itu Over Compounded?", "id": "Tegangan Beban Penuh Lebih Tinggi." },
  { "en": "Apa Itu Flat Compounded?", "id": "Tegangan Beban Penuh Sama." },
  { "en": "Apa Itu Interpoles Generator DC?", "id": "Kutub Bantu Perbaiki Komutasi." },
  { "en": "Apa Itu Compensating Winding DC?", "id": "Lilitan Netralkan Reaksi Jangkar." },
  { "en": "Apa Itu Equalizer Bar?", "id": "Busbar Paralel Generator Kompon DC." },
  { "en": "Apa Fungsi Equalizer Bar?", "id": "Menstabilkan Pembagian Beban Generator." },
  { "en": "Apa Itu Frog Leg Winding?", "id": "Jenis Lilitan Jangkar Mesin DC." },
  { "en": "Apa Itu Lap Winding?", "id": "Lilitan Gelung (Arus Tinggi)." },
  { "en": "Apa Itu Wave Winding?", "id": "Lilitan Gelombang (Tegangan Tinggi)." },
  { "en": "Apa Jumlah Jalur Paralel Lap?", "id": "Sama Dengan Jumlah Kutub." },
  { "en": "Apa Jumlah Jalur Paralel Wave?", "id": "Selalu Dua Jalur." },
  { "en": "Apa Itu Dummy Coil?", "id": "Lilitan Penyeimbang Mekanis Rotor." },
  { "en": "Apa Itu Mica Undercut?", "id": "Memotong Mika Komutator Lebih Rendah." },
  { "en": "Apa Itu Commutator Turning?", "id": "Membubut Permukaan Komutator Rata." },
  { "en": "Apa Itu Bedding Brushes?", "id": "Membentuk Sikat Sesuai Lengkung Komutator." },
  { "en": "Apa Warna Patina Komutator Ideal?", "id": "Cokelat Tembaga Mengkilap (Chocolate)." },
  { "en": "Apa Penyebab Patina Hitam?", "id": "Percikan Api Atau Atmosfer Terkontaminasi." },
  { "en": "Apa Itu Threading Komutator?", "id": "Goresan Garis Halus Pada Permukaan." },
  { "en": "Apa Itu Grooving Komutator?", "id": "Alur Dalam Akibat Sikat Keras." },
  { "en": "Apa Itu Batas Betz?", "id": "Efisiensi Maksimum Teoritis Turbin Angin." },
  { "en": "Berapa Nilai Batas Betz?", "id": "Lima Puluh Sembilan Koma Tiga Persen." },
  { "en": "Apa Itu Tip Speed Ratio?", "id": "Rasio Kecepatan Ujung Bilah Angin." },
  { "en": "Apa Itu Turbin Savonius?", "id": "Turbin Angin Vertikal Tipe Drag." },
  { "en": "Apa Itu Turbin Darrieus?", "id": "Turbin Angin Vertikal Tipe Lift." },
  { "en": "Apa Itu Efek Bayangan Parsial?", "id": "Penurunan Daya Akibat Bayangan Sebagian." },
  { "en": "Apa Itu Blocking Diode Panel Surya?", "id": "Mencegah Arus Balik Malam Hari." },
  { "en": "Apa Itu Degradasi LID?", "id": "Penurunan Daya Awal Panel Surya." },
  { "en": "Apa Itu Degradasi PID?", "id": "Kebocoran Arus Tegangan Tinggi Panel." },
  { "en": "Apa Itu Baterai LiFePO4?", "id": "Baterai Lithium Besi Fosfat Aman." },
  { "en": "Apa Itu Baterai NMC?", "id": "Baterai Lithium Nikel Mangan Kobalt." },
  { "en": "Apa Itu Baterai LTO?", "id": "Baterai Lithium Titanate Umur Panjang." },
  { "en": "Apa Itu Thermal Runaway Baterai?", "id": "Peningkatan Suhu Tak Terkendali Baterai." },
  { "en": "Apa Itu Separator Baterai?", "id": "Pemisah Anoda Dan Katoda Baterai." },
  { "en": "Apa Itu Elektrolit Baterai?", "id": "Media Penghantar Ion Dalam Baterai." },
  { "en": "Apa Itu Efisiensi Coulombic?", "id": "Efisiensi Transfer Muatan Baterai." },
  { "en": "Apa Itu Baterai Aliran Redoks?", "id": "Baterai Cairan Elektrolit Tangki Luar." },
  { "en": "Apa Itu Baterai Solid State?", "id": "Baterai Menggunakan Elektrolit Padat." },
  { "en": "Apa Itu Flywheel Energy Storage?", "id": "Penyimpanan Energi Roda Gila Berputar." },
  { "en": "Apa Itu CAES?", "id": "Penyimpanan Energi Udara Tekanan Tinggi." },
  { "en": "Apa Itu Superconducting Magnetic Storage?", "id": "Penyimpanan Energi Medan Magnet Superkonduktor." },
  { "en": "Apa Itu Hidrogen Hijau?", "id": "Hidrogen Dari Elektrolisis Energi Terbarukan." },
  { "en": "Apa Itu Hidrogen Biru?", "id": "Hidrogen Gas Alam Dengan CCS." },
  { "en": "Apa Itu Hidrogen Abu-Abu?", "id": "Hidrogen Gas Alam Tanpa CCS." },
  { "en": "Apa Itu Elektrolizer PEM?", "id": "Pemecah Air Membran Penukar Proton." },
  { "en": "Apa Itu Elektrolizer Alkali?", "id": "Pemecah Air Larutan Kalium Hidroksida." },
  { "en": "Apa Itu Fuel Cell PEM?", "id": "Sel Bahan Bakar Suhu Rendah." },
  { "en": "Apa Itu Fuel Cell SOFC?", "id": "Sel Bahan Bakar Oksida Padat." },
  { "en": "Apa Itu Microgrid Islanding?", "id": "Operasi Mandiri Terpisah Jaringan Utama." },
  { "en": "Apa Itu Virtual Power Plant?", "id": "Pembangkit Terdistribusi Dikontrol Terpusat." },
  { "en": "Apa Itu Peak Clipping?", "id": "Pemotongan Beban Saat Puncak." },
  { "en": "Apa Itu Valley Filling?", "id": "Menambah Beban Saat Luar Puncak." },
  { "en": "Apa Itu Smart Inverter?", "id": "Inverter Dengan Fungsi Grid Support." },
  { "en": "Apa Itu Grid Forming Inverter?", "id": "Inverter Pembentuk Referensi Tegangan Frekuensi." },
  { "en": "Apa Itu Grid Following Inverter?", "id": "Inverter Mengikuti Tegangan Jaringan PLN." },
  { "en": "Apa Itu Low Voltage Ride Through?", "id": "Kemampuan Bertahan Saat Tegangan Rendah." },
  { "en": "Apa Itu High Voltage Ride Through?", "id": "Kemampuan Bertahan Saat Tegangan Tinggi." },
  { "en": "Apa Itu Anti-Islanding Pasif?", "id": "Deteksi Tegangan Frekuensi Luar Batas." },
  { "en": "Apa Itu Anti-Islanding Aktif?", "id": "Inverter Sengaja Mengganggu Kestabilan Jaringan." },
  { "en": "Apa Itu Trafo Tiga Belitan?", "id": "Trafo Primer Sekunder Tersier." },
  { "en": "Apa Itu Trafo Penggeser Fasa?", "id": "Mengatur Aliran Daya Aktif Transmisi." },
  { "en": "Apa Itu Tap Changer De-Energized?", "id": "Tap Changer Dioperasikan Saat Mati." },
  { "en": "Apa Itu AVR Transformator?", "id": "Relay Pengatur Tap Changer Otomatis." },
  { "en": "Apa Itu Line Drop Compensation?", "id": "Kompensasi Tegangan Jatuh Sepanjang Kabel." },
  { "en": "Apa Itu Arus Sirkulasi Trafo?", "id": "Arus Sirkulasi Antar Trafo Paralel." },
  { "en": "Apa Itu Magnetizing Inrush Current?", "id": "Arus Magnetisasi Awal Sangat Besar." },
  { "en": "Apa Itu Sympathetic Inrush Current?", "id": "Arus Inrush Trafo Akibat Trafo Lain." },
  { "en": "Apa Itu Restrained Differential Relay?", "id": "Relay Diferensial Tahan Arus Inrush." },
  { "en": "Apa Itu Harmonic Restraint?", "id": "Mencegah Trip Saat Ada Harmonisa." },
  { "en": "Apa Itu Buchholz Relay Tahap Satu?", "id": "Alarm Akibat Akumulasi Gas Lambat." },
  { "en": "Apa Itu Buchholz Relay Tahap Dua?", "id": "Trip Akibat Semburan Minyak Cepat." },
  { "en": "Apa Itu Sistem Pemadam Deluge?", "id": "Semprotan Air Kecepatan Tinggi Trafo." },
  { "en": "Apa Itu Oil Pit Transformator?", "id": "Bak Penampung Tumpahan Minyak Trafo." },
  { "en": "Apa Itu Oil Water Separator?", "id": "Pemisah Minyak Dan Air Hujan." },
  { "en": "Apa Itu Dinding Tahan Ledakan?", "id": "Dinding Beton Pemisah Antar Trafo." },
  { "en": "Apa Itu Terminasi GIS?", "id": "Sambungan Kabel Masuk Gas SF6." },
  { "en": "Apa Itu Grading Capacitor Breaker?", "id": "Pemerata Tegangan Antar Kontak Breaker." },
  { "en": "Apa Itu Closing Resistor Breaker?", "id": "Resistor Peredam Tegangan Saat Menutup." },
  { "en": "Apa Itu Opening Resistor Breaker?", "id": "Resistor Peredam Tegangan Saat Membuka." },
  { "en": "Apa Itu Gas Insulated Line? (GIL)", "id": "Pipa Transmisi Berisolasi Gas SF6." },
  { "en": "Apa Itu Dead Tank Breaker?", "id": "Tangki Breaker Terhubung Ke Tanah." },
  { "en": "Apa Itu Live Tank Breaker?", "id": "Tangki Breaker Bertegangan Tinggi." },
  { "en": "Apa Itu Circuit Switcher?", "id": "Gabungan Disconnector Dan SF6 Interrupter." },
  { "en": "Apa Itu Fault Passage Indicator? (FPI)", "id": "Indikator Lintasan Arus Gangguan Kabel." },
  { "en": "Apa Itu Voltage Transformer Induktif?", "id": "VT Menggunakan Prinsip Induksi Trafo." },
  { "en": "Apa Itu Electronic Voltage Transformer?", "id": "VT Menggunakan Sensor Optik, Elektronik." },
  { "en": "Apa Itu Optical Current Transformer?", "id": "CT Menggunakan Efek Faraday Cahaya." },
  { "en": "Apa Itu NCIT?", "id": "Trafo Instrumen Non-Konvensional." },
  { "en": "Apa Itu Efek Faraday Optik?", "id": "Rotasi Cahaya Akibat Medan Magnet." },
  { "en": "Apa Itu Efek Pockels Optik?", "id": "Perubahan Bias Cahaya Akibat Tegangan." },
  { "en": "Apa Itu Process Bus IEC 61850?", "id": "Jaringan Komunikasi Data Sampled Values." },
  { "en": "Apa Itu Station Bus IEC 61850?", "id": "Jaringan Komunikasi Kontrol Antar IED." },
  { "en": "Apa Itu Protokol MMS?", "id": "Protokol Komunikasi Ke SCADA, HMI." },
  { "en": "Apa Itu Protokol PTP?", "id": "Sinkronisasi Waktu Presisi Lewat Ethernet." },
  { "en": "Apa Itu Protokol PRP?", "id": "Redundansi Jaringan Paralel Tanpa Jeda." },
  { "en": "Apa Itu Protokol HSR?", "id": "Redundansi Jaringan Cincin Tanpa Jeda." },
  { "en": "Apa Itu RBAC?", "id": "Kontrol Akses Berbasis Peran User." },
  { "en": "Apa Itu Centralized Protection?", "id": "Satu Komputer Pusat Gantikan Relay." },
  { "en": "Apa Itu Watchdog Relay?", "id": "Relay Pengawas Kesehatan Sistem Digital." },
  { "en": "Apa Itu DC Ground Fault?", "id": "Gangguan Tanah Pada Sistem DC." },
  { "en": "Apa Itu Battery Charger Equalize?", "id": "Pengisian Penyeimbang Sel Baterai." },
  { "en": "Apa Itu Dropper Diode?", "id": "Dioda Penurun Tegangan Beban DC." },
  { "en": "Apa Itu Distribution Board DC?", "id": "Panel Pembagi Beban Arus Searah." },
  { "en": "Apa Itu MCB DC?", "id": "MCB Khusus Pemutus Arus Searah." },
  { "en": "Apa Beda MCB AC Dan DC?", "id": "MCB DC Punya Magnet Pemadam." },
  { "en": "Apa Itu Polaritas MCB DC?", "id": "Arah Aliran Arus Wajib Sesuai." },
  { "en": "Apa Itu HRC Fuse DC?", "id": "Sekring Kapasitas Tinggi Arus DC." },
  { "en": "Apa Itu Inverter Sinus Murni?", "id": "Output Gelombang Sinus Sempurna." },
  { "en": "Apa Itu Inverter Modified Sine?", "id": "Output Gelombang Kotak Bertingkat." },
  { "en": "Apa Itu Inverter Square Wave?", "id": "Output Gelombang Kotak Sederhana." },
  { "en": "Apa Itu THD Tegangan Inverter?", "id": "Total Distorsi Harmonisa Output Inverter." },
  { "en": "Apa Itu Efisiensi Puncak Inverter?", "id": "Efisiensi Tertinggi Pada Beban Tertentu." },
  { "en": "Apa Itu Efisiensi Eropa?", "id": "Efisiensi Rata-Rata Kondisi Iklim Eropa." },
  { "en": "Apa Itu Efisiensi CEC?", "id": "Efisiensi Rata-Rata Standar California." },
  { "en": "Apa Itu Standar IP54?", "id": "Tahan Debu, Tahan Cipratan Air." },
  { "en": "Apa Itu Standar IP67?", "id": "Tahan Debu, Tahan Rendam Air." },
  { "en": "Apa Itu Efisiensi Luminous?", "id": "Rasio Cahaya Terhadap Daya Listrik." },
  { "en": "Apa Itu Candela?", "id": "Satuan Intensitas Cahaya Arah Tertentu." },
  { "en": "Apa Itu Steradian?", "id": "Satuan Sudut Ruang Tiga Dimensi." },
  { "en": "Apa Itu Flux Cahaya Total?", "id": "Total Cahaya Yang Dipancarkan Lampu." },
  { "en": "Apa Itu Koefisien Refleksi?", "id": "Persentase Cahaya Pantul Dari Permukaan." },
  { "en": "Apa Itu Koefisien Transmisi?", "id": "Persentase Cahaya Tembus Melalui Bahan." },
  { "en": "Apa Itu Koefisien Absorpsi?", "id": "Persentase Cahaya Serap Oleh Bahan." },
  { "en": "Apa Itu Armatur Lampu?", "id": "Rumah Atau Dudukan Lampu Penerangan." },
  { "en": "Apa Itu Lampu Halogen?", "id": "Lampu Pijar Berisi Gas Halogen." },
  { "en": "Apa Kelebihan Lampu Halogen?", "id": "Lebih Terang, Umur Lebih Panjang." },
  { "en": "Apa Itu Lampu Low Pressure Sodium?", "id": "Lampu Jalan Cahaya Kuning Monokromatik." },
  { "en": "Apa Itu Efisiensi Lampu Sodium?", "id": "Efisiensi Paling Tinggi Lampu Gas." },
  { "en": "Apa Itu Dimmable LED?", "id": "Lampu LED Bisa Diatur Terangnya." },
  { "en": "Apa Itu Triac Dimmer?", "id": "Pengatur Terang Lampu Potong Fasa." },
  { "en": "Apa Itu Leading Edge Dimmer?", "id": "Memotong Awal Gelombang Sinus AC." },
  { "en": "Apa Itu Trailing Edge Dimmer?", "id": "Memotong Akhir Gelombang Sinus AC." },
  { "en": "Apa Itu Protokol DALI? (Digital Addressable Lighting Interface)", "id": "Standar Komunikasi Kontrol Penerangan Digital." },
  { "en": "Apa Itu Sensor Okupansi?", "id": "Sensor Deteksi Kehadiran Orang Ruangan." },
  { "en": "Apa Itu Daylight Harvesting?", "id": "Memanfaatkan Cahaya Alami Hemat Listrik." },
  { "en": "Apa Itu Penerangan Jalan Umum? (PJU)", "id": "Lampu Penerangan Di Jalan Raya." },
  { "en": "Apa Itu PJU Tenaga Surya?", "id": "Lampu Jalan Mandiri Panel Surya." },
  { "en": "Apa Itu Baterai VRLA Gel?", "id": "Baterai Asam Timbal Elektrolit Gel." },
  { "en": "Apa Keuntungan Baterai Gel?", "id": "Tahan Suhu Tinggi, Tahan Getaran." },
  { "en": "Apa Itu Thermal Runaway VRLA?", "id": "Baterai Panas, Mendidih, Dan Rusak." },
  { "en": "Apa Itu Equalizing Charge Baterai?", "id": "Pengisian Tegangan Tinggi Ratakan Sel." },
  { "en": "Apa Itu Floating Charge Baterai?", "id": "Pengisian Menjaga Baterai Tetap Penuh." },
  { "en": "Apa Itu Boost Charge Baterai?", "id": "Pengisian Cepat Arus Besar." },
  { "en": "Apa Itu Sulfatasi Baterai?", "id": "Kristal Timbal Sulfat Menutup Pelat." },
  { "en": "Apa Akibat Sulfatasi Baterai?", "id": "Kapasitas Menurun, Tahanan Dalam Naik." },
  { "en": "Bagaimana Mengatasi Sulfatasi?", "id": "Proses Desulfator Pulsa Frekuensi Tinggi." },
  { "en": "Apa Itu Specific Gravity Elektrolit?", "id": "Berat Jenis Cairan Asam Baterai." },
  { "en": "Apa Alat Ukur Berat Jenis?", "id": "Hidrometer Baterai." },
  { "en": "Berapa Berat Jenis Baterai Penuh?", "id": "Sekitar Satu Koma Dua Tujuh." },
  { "en": "Apa Itu Air Aki Zuur?", "id": "Air Asam Sulfat Pengisian Awal." },
  { "en": "Apa Itu Air Aki Murni?", "id": "Air Suling Untuk Menambah Cairan." },
  { "en": "Apa Itu Terminal Korosi Baterai?", "id": "Kerak Putih Pada Kutub Baterai." },
  { "en": "Bagaimana Membersihkan Korosi Baterai?", "id": "Menggunakan Air Panas Atau Soda." },
  { "en": "Apa Itu CCA? (Cold Cranking Amps)", "id": "Arus Start Dingin Baterai Mobil." },
  { "en": "Apa Itu Peukert Law?", "id": "Kapasitas Baterai Turun Jika Cepat." },
  { "en": "Apa Itu DoD 80 Persen?", "id": "Baterai Dipakai Hingga Sisa 20." },
  { "en": "Apa Itu Baterai Nickel Cadmium? (NiCd)", "id": "Baterai Isi Ulang Tahan Banting." },
  { "en": "Apa Itu Efek Memori Baterai?", "id": "Kapasitas Berkurang Jika Cas Tanggung." },
  { "en": "Apa Itu Baterai Nickel Metal Hydride? (NiMH)", "id": "Pengganti NiCd Kapasitas Lebih Besar." },
  { "en": "Apa Itu Baterai Lithium Polymer? (LiPo)", "id": "Baterai Ringan Bentuk Fleksibel." },
  { "en": "Apa Bahaya Baterai LiPo?", "id": "Mudah Terbakar Jika Tusuk Fisik." },
  { "en": "Apa Itu C-Rate Discharge 10C?", "id": "Baterai Mampu Arus 10 Kali Kapasitas." },
  { "en": "Apa Itu Balancer Baterai Lithium?", "id": "Menyamakan Tegangan Tiap Sel Seri." },
  { "en": "Apa Itu Kabel Serat Optik Loose Tube?", "id": "Serat Longgar Dalam Tabung Gel." },
  { "en": "Apa Itu Kabel Serat Optik Tight Buffer?", "id": "Serat Terbungkus Rapat (Indoor)." },
  { "en": "Apa Itu Konektor MTP/MPO?", "id": "Konektor Fiber Multi-Core Densitas Tinggi." },
  { "en": "Apa Itu Dispersion Fiber Optik?", "id": "Pelebaran Pulsa Cahaya Sepanjang Kabel." },
  { "en": "Apa Itu Chromatic Dispersion?", "id": "Dispersi Akibat Beda Panjang Gelombang." },
  { "en": "Apa Itu Modal Dispersion?", "id": "Dispersi Akibat Beda Jalur Mode." },
  { "en": "Apa Itu Fiber Bragg Grating? (FBG)", "id": "Filter Cahaya Dalam Serat Optik." },
  { "en": "Apa Fungsi Fiber Bragg Grating?", "id": "Sensor Suhu Atau Regangan Optik." },
  { "en": "Apa Itu WDM? (Wavelength Division Multiplexing)", "id": "Mengirim Banyak Warna Cahaya Satu Fiber." },
  { "en": "Apa Itu CWDM? (Coarse WDM)", "id": "WDM Jarak Kanal Frekuensi Lebar." },
  { "en": "Apa Itu DWDM? (Dense WDM)", "id": "WDM Jarak Kanal Sangat Rapat." },
  { "en": "Apa Itu EDFA? (Erbium Doped Fiber Amplifier)", "id": "Penguat Sinyal Optik Tanpa Listrik." },
  { "en": "Apa Itu Dark Fiber?", "id": "Kabel Optik Terpasang Belum Aktif." },
  { "en": "Apa Itu FTTH? (Fiber To The Home)", "id": "Jaringan Fiber Sampai Ke Rumah." },
  { "en": "Apa Itu OLT? (Optical Line Terminal)", "id": "Perangkat Pusat Penyedia Layanan FTTH." },
  { "en": "Apa Itu ONT? (Optical Network Terminal)", "id": "Modem Fiber Optik Di Rumah." },
  { "en": "Apa Itu Splitter Optik Pasif?", "id": "Membagi Sinyal Cahaya Tanpa Listrik." },
  { "en": "Apa Rasio Splitter Umum FTTH?", "id": "Satu Banding Tiga Puluh Dua." },
  { "en": "Apa Itu GPON? (Gigabit Passive Optical Network)", "id": "Standar Jaringan FTTH Paling Umum." },
  { "en": "Apa Kecepatan Downstream GPON?", "id": "Dua Koma Lima Giga Bit." },
  { "en": "Apa Itu XGS-PON?", "id": "Standar PON Sepuluh Giga Simetris." },
  { "en": "Apa Itu Macro-Bend Fiber?", "id": "Tekukan Besar Kabel Serat Optik." },
  { "en": "Apa Itu Micro-Bend Fiber?", "id": "Tekukan Mikro Inti Kaca Fiber." },
  { "en": "Apa Itu Cleaning Pen Fiber?", "id": "Alat Pembersih Konektor Serat Optik." },
  { "en": "Apa Itu Mikroskop Fiber?", "id": "Alat Inspeksi Kebersihan Ujung Konektor." },
  { "en": "Apa Itu End-Face Konektor?", "id": "Permukaan Ujung Kaca Konektor Fiber." },
  { "en": "Apa Itu Polish APC? (Angled Physical Contact)", "id": "Konektor Hijau Ujung Miring 8 Derajat." },
  { "en": "Apa Itu Polish UPC? (Ultra Physical Contact)", "id": "Konektor Biru Ujung Cembung Rata." },
  { "en": "Mengapa APC Lebih Baik Dari UPC?", "id": "Pantulan Balik (Return Loss) Rendah." },
  { "en": "Apa Itu Hybrid Inverter Surya?", "id": "Inverter Bisa On-Grid Dan Off-Grid." },
  { "en": "Apa Itu AC Coupling PLTS?", "id": "Inverter Surya Dan Baterai Terpisah." },
  { "en": "Apa Itu DC Coupling PLTS?", "id": "Baterai Diisi Langsung Dari Panel." },
  { "en": "Apa Itu Rapid Shutdown PLTS?", "id": "Mematikan Tegangan Panel Saat Darurat." },
  { "en": "Apa Itu Ground Fault PLTS?", "id": "Kabel Positif Atau Negatif Sentuh Tanah." },
  { "en": "Apa Itu Isolation Resistance PLTS?", "id": "Tahanan Isolasi Kabel DC Ke Tanah." },
  { "en": "Apa Itu Busbar DC PLTS?", "id": "Titik Kumpul Arus DC Sistem Besar." },
  { "en": "Apa Itu PV Fuse Holder?", "id": "Dudukan Sekring Khusus Tegangan DC." },
  { "en": "Apa Itu DC SPD Type 2?", "id": "Arrester Petir DC Standar Instalasi." },
  { "en": "Apa Itu MCB DC Polarized?", "id": "MCB DC Arah Arus Tertentu." },
  { "en": "Apa Itu MCB DC Non-Polarized?", "id": "MCB DC Arus Bolak Balik Aman." },
  { "en": "Apa Itu Floating Neutral Generator?", "id": "Netral Generator Tidak Ditanahkan." },
  { "en": "Apa Itu Bonded Neutral Generator?", "id": "Netral Generator Terhubung Ke Frame." },
  { "en": "Apa Itu Generator Excitation Loss?", "id": "Hilangnya Arus Penguat Medan Magnet." },
  { "en": "Apa Itu Field Breaker Generator?", "id": "Pemutus Arus Medan Eksitasi Generator." },
  { "en": "Apa Itu Discharge Resistor Field?", "id": "Membuang Energi Medan Saat Trip." },
  { "en": "Apa Itu Shaft Voltage Generator?", "id": "Tegangan Induksi Pada Poros Generator." },
  { "en": "Apa Itu Shaft Grounding Brush?", "id": "Sikat Karbon Menghubungkan Poros Tanah." },
  { "en": "Apa Itu Megger Test 5kV?", "id": "Uji Isolasi Peralatan Tegangan Tinggi." },
  { "en": "Apa Itu Guard Wire Megger?", "id": "Kabel Ketiga Buang Arus Bocor." },
  { "en": "Apa Itu Surface Leakage Current?", "id": "Arus Bocor Lewat Permukaan Kotor." },
  { "en": "Apa Itu Volume Leakage Current?", "id": "Arus Bocor Lewat Dalam Isolasi." },
  { "en": "Apa Itu Safety Lockout Padlock?", "id": "Gembok Keselamatan Prosedur LOTO." },
  { "en": "Apa Itu Tagout Card?", "id": "Kartu Peringatan Bahaya Pada LOTO." },
  { "en": "Apa Itu Skin Depth Konduktor?", "id": "Kedalaman Arus AC Mengalir Permukaan." },
  { "en": "Apa Itu Corona Inception Voltage?", "id": "Tegangan Awal Munculnya Efek Korona." },
  { "en": "Apa Itu Audible Noise Transmisi?", "id": "Suara Mendesis Akibat Efek Korona." },
  { "en": "Apa Itu Visual Corona?", "id": "Cahaya Ungu Sekitar Kabel Transmisi." },
  { "en": "Apa Itu Radio Interference Voltage?", "id": "Gangguan Radio Akibat Efek Korona." },
  { "en": "Apa Fungsi Grading Ring Isolator?", "id": "Meratakan Distribusi Tegangan Pada Isolator." },
  { "en": "Apa Itu Corona Ring?", "id": "Cincin Pelindung Tajamnya Medan Listrik." },
  { "en": "Apa Fungsi Stockbridge Damper?", "id": "Meredam Getaran Aeolian Pada Kabel." },
  { "en": "Apa Fungsi Spacer Damper?", "id": "Menjaga Jarak Dan Meredam Getaran." },
  { "en": "Apa Keuntungan Konduktor Berkas?", "id": "Mengurangi Korona Dan Reaktansi Induktif." },
  { "en": "Apa Faktor Yang Mempengaruhi Andongan?", "id": "Berat Kabel, Suhu, Dan Tegangan Tarik." },
  { "en": "Apa Itu Tension Stringing?", "id": "Metode Penarikan Kabel Tanpa Menyentuh Tanah." },
  { "en": "Apa Fungsi Pilot Wire?", "id": "Tali Awal Menarik Konduktor Utama." },
  { "en": "Apa Itu Running Block?", "id": "Katrol Roda Jalur Penarikan Kabel." },
  { "en": "Apa Fungsi Mesin Tensioner?", "id": "Menjaga Ketegangan Kabel Saat Ditarik." },
  { "en": "Apa Fungsi Mesin Puller?", "id": "Menarik Kabel Pilot Atau Konduktor." },
  { "en": "Apa Fungsi Dead-End Tower?", "id": "Menahan Total Gaya Tarik Kabel." },
  { "en": "Apa Fungsi Suspension Tower?", "id": "Menyangga Berat Kabel Lurus." },
  { "en": "Apa Tujuan Transposisi Saluran?", "id": "Menyeimbangkan Impedansi Tiga Fasa." },
  { "en": "Apa Itu Impedansi Karakteristik Zc?", "id": "Impedansi Saluran Tanpa Rugi-Rugi." },
  { "en": "Apa Itu Surge Impedance Loading? (SIL)", "id": "Daya Beban Saat ZL Sama ZC." },
  { "en": "Apa Penyebab Efek Ferranti?", "id": "Kapasitansi Saluran Saat Beban Ringan." },
  { "en": "Bagaimana Mengurangi Efek Ferranti?", "id": "Memasang Shunt Reactor Di Ujung." },
  { "en": "Apa Fungsi Shunt Capacitor?", "id": "Menyuplai Daya Reaktif, Naikkan Tegangan." },
  { "en": "Apa Fungsi Series Capacitor?", "id": "Mengurangi Reaktansi Induktif Saluran Panjang." },
  { "en": "Apa Bahaya Series Capacitor?", "id": "Dapat Menyebabkan Subsynchronous Resonance (SSR)." },
  { "en": "Apa Tujuan Peralatan FACTS?", "id": "Meningkatkan Kapabilitas Kontrol Sistem Transmisi." },
  { "en": "Apa Komponen Utama SVC?", "id": "TCR Dan TSC." },
  { "en": "Apa Fungsi Utama TCSC?", "id": "Mengatur Impedansi Saluran Secara Dinamis." },
  { "en": "Apa Kelebihan STATCOM Dibanding SVC?", "id": "Respon Lebih Cepat, Footprint Kecil." },
  { "en": "Apa Komponen Utama HVDC LCC?", "id": "Thyristor Daya Besar." },
  { "en": "Apa Komponen Utama HVDC VSC?", "id": "IGBT Daya Besar." },
  { "en": "Apa Fungsi Back-To-Back HVDC?", "id": "Menghubungkan Dua Sistem Asinkron." },
  { "en": "Apa Itu Konfigurasi Monopolar HVDC?", "id": "Menggunakan Satu Konduktor Dan Return Tanah." },
  { "en": "Apa Itu Konfigurasi Bipolar HVDC?", "id": "Menggunakan Kutub Positif Dan Negatif." },
  { "en": "Apa Fungsi Ground Return Electrode?", "id": "Jalur Arus Balik Melalui Bumi." },
  { "en": "Apa Fungsi Filter Sisi DC?", "id": "Meredam Ripple Tegangan Keluaran Konverter." },
  { "en": "Apa Fungsi Filter Sisi AC?", "id": "Meredam Harmonisa Arus Masuk Jaringan." },
  { "en": "Apa Fungsi Smoothing Reactor HVDC?", "id": "Meratakan Arus DC, Membatasi Gangguan." },
  { "en": "Apa Itu Kegagalan Komutasi Inverter?", "id": "Thyristor Gagal Padam Pada Waktunya." },
  { "en": "Apa Prinsip Pemadaman Busur Api?", "id": "Mendinginkan Dan Deionisasi Plasma Busur." },
  { "en": "Apa Sifat Utama Gas SF6?", "id": "Elektronegatif Tinggi, Pemadam Busur Baik." },
  { "en": "Apa Mekanisme Isolasi Vacuum Interrupter?", "id": "Jarak Kontak Dalam Ruang Hampa." },
  { "en": "Apa Satuan Tahanan Kontak Breaker?", "id": "Mikro Ohm." },
  { "en": "Apa Itu Uji Keserempakan Kontak?", "id": "Mengukur Selisih Waktu Tutup Fasa." },
  { "en": "Apa Fungsi Pole Discrepancy Relay?", "id": "Trip Breaker Jika Kutub Tidak Serempak." },
  { "en": "Apa Fungsi Anti-Pumping Relay?", "id": "Mencegah Breaker Hunting Saat Closing." },
  { "en": "Apa Fungsi Trip Coil Supervision?", "id": "Memastikan Rangkaian Trip Selalu Siap." },
  { "en": "Apa Fungsi Lockout Relay (86)?", "id": "Mengunci Operasi Setelah Gangguan Berat." },
  { "en": "Apa Fungsi Gas Density Monitor?", "id": "Memantau Massa Jenis Gas SF6." },
  { "en": "Apa Itu First Pole To Clear Factor?", "id": "Faktor Tegangan Lebih Kontak Pertama." },
  { "en": "Apa Itu Transient Recovery Voltage?", "id": "Tegangan Transien Saat Kontak Membuka." },
  { "en": "Apa Itu Initial TRV?", "id": "TRV Sesaat Setelah Pemutusan Arus." },
  { "en": "Apa Bahaya Switching Arus Kapasitif?", "id": "Restrike Dan Eskalasi Tegangan." },
  { "en": "Apa Bahaya Switching Arus Induktif?", "id": "Current Chopping Dan Overvoltage." },
  { "en": "Apa Fungsi Pre-Insertion Resistor?", "id": "Meredam Arus Inrush Saat Closing." },
  { "en": "Apa Fungsi Opening Resistor?", "id": "Meredam TRV Saat Opening Breaker." },
  { "en": "Apa Keuntungan Utama GIS?", "id": "Dimensi Kompak, Bebas Polusi Lingkungan." },
  { "en": "Apa Keuntungan Utama AIS?", "id": "Biaya Murah, Kemudahan Visual Inspeksi." },
  { "en": "Apa Itu Hybrid Switchgear?", "id": "Kombinasi Komponen GIS Dan AIS." },
  { "en": "Apa Itu Dead Tank Circuit Breaker?", "id": "Tangki Pemutus Terhubung Ke Ground." },
  { "en": "Apa Itu Live Tank Circuit Breaker?", "id": "Tangki Pemutus Bertegangan Tinggi." },
  { "en": "Apa Itu Bushing Current Transformer?", "id": "CT Terpasang Di Dalam Bushing." },
  { "en": "Apa Itu Knee Point Voltage CT?", "id": "Titik Jenuh Inti Magnetik CT." },
  { "en": "Apa Arti Kelas Akurasi 5P20?", "id": "Error 5 Persen Pada 20x In." },
  { "en": "Apa Itu Instrument Security Factor?", "id": "Batas Arus Melindungi Metering." },
  { "en": "Apa Satuan Burden Trafo Instrumen?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Komponen Utama CVT?", "id": "Kapasitor Pembagi Dan Unit Elektromagnetik." },
  { "en": "Apa Bahaya Ferroresonansi Pada VT?", "id": "Pemanasan Berlebih Dan Kerusakan Isolasi." },
  { "en": "Apa Fungsi Rangkaian Peredam VT?", "id": "Mencegah Osilasi Ferroresonansi." },
  { "en": "Apa Satuan Partial Discharge?", "id": "Pico Coulomb (pC)." },
  { "en": "Apa Tujuan Uji Tan Delta?", "id": "Menilai Kondisi Dielektrik Isolasi." },
  { "en": "Apa Rumus Polarization Index (PI)?", "id": "Rasio Megger 10 Menit Per 1 Menit." },
  { "en": "Apa Itu Uji Tegangan Tembus Minyak?", "id": "Mengukur Kekuatan Dielektrik Minyak Trafo." },
  { "en": "Apa Tujuan Analisis Gas Terlarut?", "id": "Mendeteksi Gangguan Internal Trafo Dini." },
  { "en": "Gas Apa Indikator Arcing Minyak?", "id": "Acetylene (C2H2)." },
  { "en": "Gas Apa Indikator Overheating Minyak?", "id": "Ethylene (C2H4)." },
  { "en": "Gas Apa Indikator Kerusakan Kertas?", "id": "Karbon Monoksida Dan Dioksida." },
  { "en": "Apa Tujuan Analisis Furan?", "id": "Memperkirakan Sisa Umur Kertas Isolasi." },
  { "en": "Apa Itu Derajat Polimerisasi (DP)?", "id": "Ukuran Kekuatan Mekanis Kertas Isolasi." },
  { "en": "Apa Fungsi SFRA Pada Trafo?", "id": "Mendeteksi Pergeseran Mekanis Lilitan." },
  { "en": "Apa Fungsi Inspeksi Termografi?", "id": "Mendeteksi Hotspot Sambungan Kendor." },
  { "en": "Apa Itu Emisivitas Dalam Termografi?", "id": "Kemampuan Benda Memancarkan Radiasi Panas." },
  { "en": "Apa Fungsi Kamera Korona (UV)?", "id": "Visualisasi Pelepasan Korona Isolator." },
  { "en": "Apa Fungsi Detektor Ultrasonik?", "id": "Mendeteksi Arcing Atau Kebocoran Gas." },
  { "en": "Apa Parameter Uji Fisik Minyak?", "id": "Warna, Tegangan Tembus, Kadar Air." },
  { "en": "Apa Indikasi Tegangan Antarmuka Rendah?", "id": "Minyak Terkontaminasi Produk Oksidasi." },
  { "en": "Apa Bahaya Keasaman Tinggi Minyak?", "id": "Mempercepat Kerusakan Kertas Dan Logam." },
  { "en": "Apa Bahaya Kadar Air Tinggi?", "id": "Menurunkan Tegangan Tembus Drastis." },
  { "en": "Apa Keuntungan Online Monitoring Trafo?", "id": "Deteksi Real-Time Tanpa Pemadaman." },
  { "en": "Apa Fungsi Silica Gel Breather?", "id": "Menyerap Kelembaban Udara Masuk." },
  { "en": "Apa Tanda Silica Gel Jenuh?", "id": "Berubah Warna Menjadi Pink/Hitam." },
  { "en": "Apa Fungsi Tangki Konservator?", "id": "Menampung Pemuaian Minyak Trafo." },
  { "en": "Apa Fungsi Kantong Karet Konservator?", "id": "Mencegah Kontak Langsung Minyak Udara." },
  { "en": "Apa Fungsi Pressure Relief Device?", "id": "Melepas Tekanan Berlebih Tangki Trafo." },
  { "en": "Apa Fungsi Sudden Pressure Relay?", "id": "Mendeteksi Kenaikan Tekanan Sangat Cepat." },
  { "en": "Apa Arti Pendinginan ONAN?", "id": "Oil Natural Air Natural." },
  { "en": "Apa Arti Pendinginan ONAF?", "id": "Minyak Alami Udara Paksa (Kipas)." },
  { "en": "Apa Arti Pendinginan OFAF?", "id": "Minyak Paksa Udara Paksa." },
  { "en": "Apa Arti Pendinginan ODAF?", "id": "Minyak Terarah Udara Paksa." },
  { "en": "Apa Beda OFAF Dan ODAF?", "id": "ODAF Minyak Diarahkan Ke Belitan." },
  { "en": "Apa Fungsi Radiator Valve?", "id": "Mengisolasi Radiator Saat Perbaikan." },
  { "en": "Apa Itu Marshalling Box Trafo?", "id": "Kotak Terminal Kabel Kontrol Utama." },
  { "en": "Apa Fungsi Relay Lockout 86?", "id": "Mengunci Dan Mencegah Reset Otomatis." },
  { "en": "Apa Itu Relay Trip Circuit Supervision?", "id": "Memantau Kesiapan Rangkaian Trip Coil." },
  { "en": "Apa Itu Relay Breaker Failure?", "id": "Proteksi Jika Breaker Gagal Buka." },
  { "en": "Apa Itu Zona Proteksi Tumpang Tindih?", "id": "Mencegah Adanya Blind Spot Proteksi." },
  { "en": "Apa Itu Skema Proteksi Unit?", "id": "Proteksi Terbatas Pada Satu Peralatan." },
  { "en": "Apa Itu Skema Proteksi Non-Unit?", "id": "Proteksi Tumpang Tindih Antar Zona." },
  { "en": "Apa Itu High Impedance Busbar Protection?", "id": "Proteksi Busbar Stabil Saat Jenuh." },
  { "en": "Apa Syarat CT High Impedance?", "id": "Rasio Dan Karakteristik Harus Identik." },
  { "en": "Apa Itu Knee Point Voltage?", "id": "Titik Jenuh Inti Trafo Arus." },
  { "en": "Apa Itu Metrosil Pada Relay?", "id": "Pembatas Tegangan Puncak Rangkaian Relay." },
  { "en": "Apa Itu Rotating Diode Assembly?", "id": "Penyearah Berputar Pada Generator Brushless." },
  { "en": "Apa Fungsi Pilot Exciter?", "id": "Pembangkit Awal Menyuplai Main Exciter." },
  { "en": "Apa Fungsi Main Exciter?", "id": "Menyuplai Arus Medan Rotor Utama." },
  { "en": "Apa Itu Permanent Magnet Generator?", "id": "Generator Magnet Permanen Tanpa Sikat." },
  { "en": "Apa Itu Slip Ring Generator?", "id": "Cincin Gesek Penyalur Arus Rotor." },
  { "en": "Apa Fungsi Sikat Karbon Generator?", "id": "Menghantar Arus Ke Slip Ring." },
  { "en": "Apa Masalah Utama Sikat Karbon?", "id": "Aus, Debu Karbon, Dan Percikan." },
  { "en": "Apa Itu Puncak Beban Harian?", "id": "Beban Listrik Tertinggi Dalam Sehari." },
  { "en": "Apa Itu Lembah Beban Harian?", "id": "Beban Listrik Terendah Dalam Sehari." },
  { "en": "Apa Itu Base Load Power Plant?", "id": "Pembangkit Beroperasi Konstan 24 Jam." },
  { "en": "Apa Itu Peaking Power Plant?", "id": "Pembangkit Hanya Operasi Beban Puncak." },
  { "en": "Apa Contoh Pembangkit Base Load?", "id": "PLTU Batubara Dan PLTP Geotermal." },
  { "en": "Apa Contoh Pembangkit Peaker?", "id": "PLTG Gas Dan PLTA Waduk." },
  { "en": "Apa Itu Load Duration Curve?", "id": "Kurva Lama Beban Selama Setahun." },
  { "en": "Apa Itu Reserve Margin?", "id": "Cadangan Daya Lebih Dari Puncak." },
  { "en": "Apa Itu Loss Of Load Probability?", "id": "Probabilitas Sistem Gagal Suplai Beban." },
  { "en": "Apa Itu Castell Key Interlock?", "id": "Sistem Kunci Mekanis Mencegah Kesalahan." },
  { "en": "Apa Syarat Buka Disconnecting Switch?", "id": "Circuit Breaker Harus Terbuka Dulu." },
  { "en": "Apa Syarat Tutup Earthing Switch?", "id": "Disconnecting Switch Harus Terbuka Dulu." },
  { "en": "Apa Itu Line Trap?", "id": "Perangkap Sinyal Komunikasi Frekuensi Tinggi." },
  { "en": "Apa Itu Coupling Capacitor Voltage Transformer?", "id": "Trafo Tegangan Kapasitif Untuk PLC." },
  { "en": "Apa Fungsi Drain Coil CCVT?", "id": "Mengalirkan Arus Bocor Frekuensi Rendah." },
  { "en": "Apa Itu Power Line Carrier?", "id": "Komunikasi Menumpang Kabel Tegangan Tinggi." },
  { "en": "Apa Itu Wave Trap Tuning?", "id": "Menyesuaikan Frekuensi Blokir Wave Trap." },
  { "en": "Apa Itu Corona Discharge?", "id": "Pelepasan Muatan Listrik Ke Udara." },
  { "en": "Apa Faktor Penyebab Korona?", "id": "Tegangan Tinggi, Cuaca, Permukaan Kasar." },
  { "en": "Apa Dampak Buruk Korona?", "id": "Rugi Daya Dan Gangguan Radio." },
  { "en": "Apa Itu Bundled Conductor?", "id": "Konduktor Berkas Mengurangi Efek Korona." },
  { "en": "Apa Itu Spacer Damper Konduktor?", "id": "Penjaga Jarak Dan Peredam Getaran." },
  { "en": "Apa Itu Stockbridge Damper?", "id": "Peredam Getaran Angin Pada Kabel." },
  { "en": "Apa Itu Galloping Conductor?", "id": "Ayunan Kabel Besar Akibat Angin." },
  { "en": "Apa Itu Aeolian Vibration?", "id": "Getaran Frekuensi Tinggi Akibat Angin." },
  { "en": "Apa Itu Sagging Konduktor?", "id": "Lengkungan Kabel Di Antara Tower." },
  { "en": "Apa Pengaruh Suhu Terhadap Sag?", "id": "Suhu Naik, Kabel Memanjang, Sag Bertambah." },
  { "en": "Apa Itu Creep Konduktor?", "id": "Pemanjangan Permanen Kabel Seiring Waktu." },
  { "en": "Apa Itu Ruling Span?", "id": "Jarak Bentang Rata-Rata Desain Tower." },
  { "en": "Apa Itu Dead End Tower?", "id": "Tower Penahan Tarikan Penuh Kabel." },
  { "en": "Apa Itu Suspension Tower?", "id": "Tower Penyangga Beban Vertikal Kabel." },
  { "en": "Apa Itu Transposition Tower?", "id": "Tower Tempat Menukar Posisi Fasa." },
  { "en": "Apa Tujuan Transposisi Fasa?", "id": "Menyeimbangkan Impedansi Dan Tegangan Induksi." },
  { "en": "Apa Itu Arcing Horn Isolator?", "id": "Tanduk Logam Pelindung Kilatan Api." },
  { "en": "Apa Fungsi Grading Ring?", "id": "Meratakan Distribusi Medan Listrik Isolator." },
  { "en": "Apa Itu Creepage Distance?", "id": "Jarak Rambat Arus Permukaan Isolator." },
  { "en": "Apa Pengaruh Polusi Isolator?", "id": "Menurunkan Kemampuan Tahan Tegangan Permukaan." },
  { "en": "Apa Itu Isolator Komposit?", "id": "Isolator Bahan Polimer Karet Silikon." },
  { "en": "Apa Kelebihan Isolator Polimer?", "id": "Ringan Dan Tahan Terhadap Polusi." },
  { "en": "Apa Kekurangan Isolator Polimer?", "id": "Rentan Rusak Oleh Burung." },
  { "en": "Apa Itu Isolator Piring Kaca?", "id": "Isolator Gantung Bahan Kaca Tempered." },
  { "en": "Apa Itu Pin Post Insulator?", "id": "Isolator Tumpu Kaku Di Crossarm." },
  { "en": "Apa Itu Strain Insulator?", "id": "Isolator Penahan Tarikan Mekanis Kabel." },
  { "en": "Apa Itu Breakdown Voltage Isolator?", "id": "Tegangan Tembus Melalui Bahan Isolator." },
  { "en": "Apa Itu Flashover Voltage Isolator?", "id": "Tegangan Loncatan Api Lewat Udara." },
  { "en": "Apa Itu Wet Flashover Voltage?", "id": "Tegangan Flashover Saat Kondisi Hujan." },
  { "en": "Apa Itu Dry Flashover Voltage?", "id": "Tegangan Flashover Saat Kondisi Kering." },
  { "en": "Apa Itu Impulse Flashover Voltage?", "id": "Tegangan Flashover Saat Sambaran Petir." },
  { "en": "Apa Itu Basic Insulation Level?", "id": "Tingkat Ketahanan Isolasi Terhadap Impuls." },
  { "en": "Apa Itu Switching Impulse Level?", "id": "Ketahanan Terhadap Surja Hubung Breaker." },
  { "en": "Apa Itu Insulation Coordination?", "id": "Pemilihan Tingkat Isolasi Yang Sesuai." },
  { "en": "Apa Fungsi Surge Arrester?", "id": "Memotong Tegangan Lebih Ke Tanah." },
  { "en": "Apa Bahan Utama Arrester Modern?", "id": "Seng Oksida Atau Metal Oxide." },
  { "en": "Apa Itu Arus Bocor Arrester?", "id": "Arus Resistif Kecil Saat Normal." },
  { "en": "Apa Itu Surge Counter?", "id": "Alat Penghitung Jumlah Kerja Arrester." },
  { "en": "Apa Itu Disconnector Arrester?", "id": "Pemutus Arrester Jika Rusak Internal." },
  { "en": "Apa Itu Residu Tegangan Arrester?", "id": "Tegangan Sisa Saat Arrester Bekerja." },
  { "en": "Apa Itu Temporary Overvoltage?", "id": "Tegangan Lebih Sesaat Frekuensi Daya." },
  { "en": "Apa Itu Very Fast Transient?", "id": "Transien Sangat Cepat Di GIS." },
  { "en": "Apa Itu Gas Insulated Switchgear?", "id": "Gardu Induk Berisolasi Gas SF6." },
  { "en": "Apa Kelebihan Utama GIS?", "id": "Hemat Lahan Dan Bebas Perawatan." },
  { "en": "Apa Itu Compartment GIS?", "id": "Ruang Gas Terpisah Sekat Isolator." },
  { "en": "Apa Itu Bursting Disc GIS?", "id": "Pengaman Tekanan Lebih Tangki GIS." },
  { "en": "Apa Itu Partial Discharge GIS?", "id": "Cacat Isolasi Internal Dalam Gas." },
  { "en": "Apa Alat Deteksi PD GIS?", "id": "Sensor UHF Atau Sensor Akustik." },
  { "en": "Apa Itu Dew Point SF6?", "id": "Titik Embun Uap Air Gas." },
  { "en": "Apa Bahaya Air Di SF6?", "id": "Membentuk Asam Korosif Saat Busur." },
  { "en": "Apa Itu SF6 Decomposition Product?", "id": "Bubuk Putih Beracun Sisa Busur." },
  { "en": "Apa Itu Air Insulated Switchgear?", "id": "Gardu Induk Konvensional Isolasi Udara." },
  { "en": "Apa Itu Hybrid Switchgear?", "id": "Kombinasi Teknologi GIS Dan AIS." },
  { "en": "Apa Kelebihan Dead Tank Breaker?", "id": "Bisa Pasang CT Di Bushing." },
  { "en": "Apa Kelebihan Live Tank Breaker?", "id": "Lebih Murah Dan Sedikit Gas." },
  { "en": "Apa Itu Pantograph Disconnector?", "id": "Pemisah Model Gunting Hemat Tempat." },
  { "en": "Apa Itu Horizontal Break Disconnector?", "id": "Pemisah Membuka Secara Horizontal." },
  { "en": "Apa Itu Vertical Break Disconnector?", "id": "Pemisah Membuka Secara Vertikal." },
  { "en": "Apa Itu Knee Joint Disconnector?", "id": "Pemisah Model Lutut Tanpa Gunting." },
  { "en": "Apa Itu Interlock Mekanis?", "id": "Pengunci Fisik Mencegah Operasi Salah." },
  { "en": "Apa Itu Interlock Elektrik?", "id": "Pengunci Rangkaian Listrik Mencegah Salah." },
  { "en": "Apa Fungsi Motor Drive Mechanism?", "id": "Menggerakkan Kontak Utama Peralatan Listrik." },
  { "en": "Apa Itu Spring Charge Motor?", "id": "Motor Pengisi Pegas Penutup PMT." },
  { "en": "Apa Fungsi Handle Manual PMT?", "id": "Mengoperasikan PMT Saat Listrik Mati." },
  { "en": "Apa Itu Konfigurasi Single Busbar?", "id": "Satu Rel Untuk Semua Sirkuit." },
  { "en": "Apa Kelemahan Single Busbar?", "id": "Pemadaman Total Saat Gangguan Busbar." },
  { "en": "Apa Itu Konfigurasi Double Busbar?", "id": "Dua Rel Utama Fleksibilitas Tinggi." },
  { "en": "Apa Fungsi Bus Coupler?", "id": "Menghubungkan Dua Busbar Berbeda." },
  { "en": "Apa Itu Transfer Busbar?", "id": "Rel Cadangan Saat Pemeliharaan PMT." },
  { "en": "Apa Itu Mesh Substation?", "id": "Gardu Induk Konfigurasi Jaring Cincin." },
  { "en": "Apa Itu Bay Coupler?", "id": "Bay Penghubung Antar Busbar." },
  { "en": "Apa Itu Diameter Satu Setengah Breaker?", "id": "Tiga Breaker Melayani Dua Sirkuit." },
  { "en": "Apa Keuntungan Satu Setengah Breaker?", "id": "Keandalan Tinggi Tanpa Busbar Kritis." },
  { "en": "Apa Itu Gas Insulated Busbar? (GIB)", "id": "Rel Daya Berisolasi Gas SF6." },
  { "en": "Apa Itu Intelligent Electronic Device? (IED)", "id": "Perangkat Proteksi Dan Kontrol Digital." },
  { "en": "Apa Fungsi Merging Unit?", "id": "Mengubah Sinyal Analog Menjadi Digital." },
  { "en": "Apa Itu Protokol IEC 61850?", "id": "Standar Komunikasi Gardu Induk Digital." },
  { "en": "Apa Itu Pesan GOOSE?", "id": "Sinyal Cepat Antar IED Horizontal." },
  { "en": "Apa Kepanjangan GOOSE? (Generic Object Oriented Substation Event)", "id": "Event Gardu Berorientasi Objek Generik." },
  { "en": "Apa Itu Pesan MMS?", "id": "Komunikasi Data IED Ke SCADA." },
  { "en": "Apa Kepanjangan MMS? (Manufacturing Message Specification)", "id": "Spesifikasi Pesan Manufaktur Protokol SCADA." },
  { "en": "Apa Itu Sampled Values? (SV)", "id": "Data Digital Arus Dan Tegangan." },
  { "en": "Apa Itu Time Synchronization PTP?", "id": "Sinkronisasi Waktu Presisi Lewat Ethernet." },
  { "en": "Apa Itu Fiber Optic Patch Cord?", "id": "Kabel Fiber Pendek Penghubung Perangkat." },
  { "en": "Apa Itu Relay Numerik?", "id": "Relay Proteksi Berbasis Mikroprosesor." },
  { "en": "Apa Itu Relay Elektromekanik?", "id": "Relay Proteksi Berbasis Piringan Induksi." },
  { "en": "Apa Itu Relay Statis?", "id": "Relay Proteksi Berbasis Komponen Elektronik." },
  { "en": "Apa Itu Self-Supervision Relay?", "id": "Relay Memantau Kondisi Dirinya Sendiri." },
  { "en": "Apa Itu Fault Record?", "id": "Rekaman Data Gelombang Saat Gangguan." },
  { "en": "Apa Itu Event Log?", "id": "Catatan Urutan Kejadian Operasi Relay." },
  { "en": "Apa Itu Relay Directional Overcurrent? (67)", "id": "Proteksi Arus Lebih Dengan Arah." },
  { "en": "Apa Syarat Relay Directional?", "id": "Membutuhkan Referensi Tegangan Polaritas." },
  { "en": "Apa Itu Relay Distance? (21)", "id": "Proteksi Berdasarkan Impedansi Saluran." },
  { "en": "Apa Itu Karakteristik Mho?", "id": "Karakteristik Relay Jarak Berbentuk Lingkaran." },
  { "en": "Apa Itu Karakteristik Quadrilateral?", "id": "Karakteristik Relay Jarak Berbentuk Segi-4." },
  { "en": "Apa Kelebihan Karakteristik Quadrilateral?", "id": "Tahanan Busur Api Lebih Besar." },
  { "en": "Apa Itu Load Blinder?", "id": "Mencegah Relay Jarak Trip Beban." },
  { "en": "Apa Itu Switch Onto Fault? (SOTF)", "id": "Trip Instan Saat Menutup Ke Gangguan." },
  { "en": "Apa Itu Stub Bus Protection?", "id": "Proteksi Bagian Busbar Saat Line Mati." },
  { "en": "Apa Itu Broken Conductor Protection? (46BC)", "id": "Mendeteksi Putusnya Satu Fasa Kabel." },
  { "en": "Apa Itu Negative Sequence Current?", "id": "Arus Urutan Negatif Ketidakseimbangan Beban." },
  { "en": "Apa Itu Zero Sequence Voltage?", "id": "Tegangan Urutan Nol Gangguan Tanah." },
  { "en": "Apa Itu Restricted Earth Fault? (REF)", "id": "Proteksi Gangguan Tanah Zona Terbatas." },
  { "en": "Apa Itu High Impedance REF?", "id": "REF Menggunakan Resistor Penstabil." },
  { "en": "Apa Itu Low Impedance REF?", "id": "REF Menggunakan Algoritma Relay Numerik." },
  { "en": "Apa Itu Harmonic Restraint?", "id": "Menahan Trip Saat Ada Harmonisa." },
  { "en": "Harmonisa Keberapa Dominan Inrush?", "id": "Harmonisa Kedua." },
  { "en": "Apa Itu Overfluxing Protection? (24)", "id": "Proteksi Fluks Berlebih Trafo Generator." },
  { "en": "Apa Penyebab Overfluxing?", "id": "Tegangan Tinggi Frekuensi Rendah." },
  { "en": "Apa Itu Ratio V/Hz?", "id": "Perbandingan Tegangan Terhadap Frekuensi." },
  { "en": "Apa Itu Reverse Power Relay? (32)", "id": "Mencegah Generator Menjadi Motor." },
  { "en": "Apa Itu Loss Of Field Relay? (40)", "id": "Proteksi Hilangnya Eksitasi Generator." },
  { "en": "Apa Itu Pole Slip Protection? (78)", "id": "Proteksi Lepas Sinkron Generator." },
  { "en": "Apa Itu Auto Reclose Relay? (79)", "id": "Menutup Kembali PMT Secara Otomatis." },
  { "en": "Apa Itu Dead Time Reclose?", "id": "Waktu Tunggu Sebelum Menutup Kembali." },
  { "en": "Apa Itu Reclaim Time Reclose?", "id": "Waktu Reset Setelah Sukses Reclose." },
  { "en": "Apa Itu Single Shot Reclose?", "id": "Satu Kali Percobaan Tutup Balik." },
  { "en": "Apa Itu Multi Shot Reclose?", "id": "Beberapa Kali Percobaan Tutup Balik." },
  { "en": "Apa Itu Synchrocheck Relay? (25)", "id": "Memastikan Sinkronisasi Sebelum Menutup PMT." },
  { "en": "Apa Parameter Synchrocheck?", "id": "Beda Tegangan, Frekuensi, Dan Fasa." },
  { "en": "Apa Itu Dead Bus Charging?", "id": "Menutup PMT Ke Busbar Mati." },
  { "en": "Apa Itu Dead Line Charging?", "id": "Menutup PMT Ke Saluran Mati." },
  { "en": "Apa Itu Under Frequency Relay? (81)", "id": "Proteksi Frekuensi Turun Beban Lebih." },
  { "en": "Apa Itu Rate Of Change Frequency? (ROCOF)", "id": "Laju Perubahan Frekuensi Terhadap Waktu." },
  { "en": "Apa Itu Load Shedding Scheme?", "id": "Skema Pelepasan Beban Otomatis." },
  { "en": "Apa Itu Islanding Operation?", "id": "Operasi Terpisah Dari Grid Utama." },
  { "en": "Apa Itu Vector Shift Relay?", "id": "Deteksi Islanding Berdasarkan Geseran Fasa." },
  { "en": "Apa Itu Intertrip Scheme?", "id": "Mengirim Sinyal Trip Ke Gardu Lawan." },
  { "en": "Apa Itu Direct Transfer Trip? (DTT)", "id": "Trip Langsung Tanpa Syarat." },
  { "en": "Apa Itu Permissive Underreach Transfer Trip? (PUTT)", "id": "Trip Diizinkan Oleh Zona 1 Lawan." },
  { "en": "Apa Itu Permissive Overreach Transfer Trip? (POTT)", "id": "Trip Diizinkan Oleh Zona 2 Lawan." },
  { "en": "Apa Itu Blocking Scheme?", "id": "Trip Diblokir Sinyal Dari Lawan." },
  { "en": "Apa Itu Current Differential Line? (87L)", "id": "Membandingkan Arus Ujung Ke Ujung." },
  { "en": "Apa Media Komunikasi 87L?", "id": "Serat Optik Paling Umum." },
  { "en": "Apa Itu Pilot Wire Differential?", "id": "Diferensial Menggunakan Kabel Tembaga Pilot." },
  { "en": "Apa Itu Backup Protection?", "id": "Proteksi Cadangan Jika Utama Gagal." },
  { "en": "Apa Itu Local Backup?", "id": "Proteksi Cadangan Di Gardu Sama." },
  { "en": "Apa Itu Remote Backup?", "id": "Proteksi Cadangan Di Gardu Sebelah." },
  { "en": "Apa Itu Duplicate Protection?", "id": "Dua Sistem Proteksi Utama Identik." },
  { "en": "Apa Itu Main 1 Dan Main 2?", "id": "Sistem Proteksi Ganda Saluran Transmisi." },
  { "en": "Apa Itu Circuit Breaker Fail? (50BF)", "id": "Proteksi Kegagalan PMT Memutus Arus." },
  { "en": "Apa Tindakan 50BF?", "id": "Trip Semua PMT Di Busbar Sama." },
  { "en": "Apa Itu Trip Circuit Supervision? (74)", "id": "Memantau Kontinuitas Rangkaian Trip." },
  { "en": "Apa Itu DC Supply Supervision? (80)", "id": "Memantau Tegangan Suplai DC Relay." },
  { "en": "Apa Itu Lockout Relay Reset?", "id": "Mengembalikan Relay Ke Posisi Normal." },
  { "en": "Apa Itu Bistable Lockout Relay?", "id": "Relay Kunci Dua Posisi Stabil." },
  { "en": "Apa Itu Annunciator Window?", "id": "Lampu Indikator Alarm Di Panel." },
  { "en": "Apa Itu Horn Alarm?", "id": "Alarm Suara Peringatan Gangguan." },
  { "en": "Apa Itu Acknowledge Alarm?", "id": "Mengkonfirmasi Alarm Telah Dilihat." },
  { "en": "Apa Itu Reset Alarm?", "id": "Mematikan Indikator Setelah Gangguan Hilang." },
  { "en": "Apa Itu Mimic Diagram?", "id": "Gambar Diagram Garis Di Panel." },
  { "en": "Apa Itu Semaphore Indicator?", "id": "Penunjuk Posisi Mekanis Saklar/PMT." },
  { "en": "Apa Itu Discrepancy Switch?", "id": "Saklar Kontrol Dengan Lampu Ketidaksesuaian." },
  { "en": "Apa Itu Test Block Relay?", "id": "Terminal Uji Injeksi Arus Relay." },
  { "en": "Apa Itu Test Plug Handle?", "id": "Alat Tusuk Ke Test Block." },
  { "en": "Apa Fungsi Shorting Link CT?", "id": "Menghubung Singkat CT Saat Dilepas." },
  { "en": "Bahaya Rangkaian Terbuka CT?", "id": "Tegangan Tinggi Berbahaya Di Sekunder." },
  { "en": "Apa Itu Total Demand Distortion? (TDD)", "id": "Distorsi Harmonisa Terhadap Beban Puncak." },
  { "en": "Apa Beda THD Dan TDD?", "id": "THD Referensi Fundamental, TDD Referensi Beban." },
  { "en": "Apa Itu Displacement Power Factor?", "id": "Faktor Daya Tanpa Komponen Harmonisa." },
  { "en": "Apa Itu True Power Factor?", "id": "Faktor Daya Termasuk Komponen Harmonisa." },
  { "en": "Apa Itu Crest Factor Arus?", "id": "Rasio Arus Puncak Terhadap RMS." },
  { "en": "Apa Itu K-Factor 13 Trafo?", "id": "Trafo Tahan Harmonisa Beban Komputer." },
  { "en": "Apa Itu K-Factor 4 Trafo?", "id": "Trafo Tahan Harmonisa Beban Las." },
  { "en": "Apa Itu Zero Sequence Blocking?", "id": "Memblokir Arus Urutan Nol Harmonisa." },
  { "en": "Apa Itu Triplen Harmonics Filter?", "id": "Filter Khusus Harmonisa Kelipatan Tiga." },
  { "en": "Apa Itu Sequence Of Events? (SOE)", "id": "Log Kronologis Kejadian Resolusi Tinggi." },
  { "en": "Apa Resolusi Waktu SOE?", "id": "Biasanya Satu Milidetik." },
  { "en": "Apa Itu GPS Time Synchronization?", "id": "Sinkronisasi Waktu Menggunakan Satelit GPS." },
  { "en": "Apa Itu Protokol IRIG-B?", "id": "Standar Sinyal Waktu Presisi Relay." },
  { "en": "Apa Itu Protokol SNTP?", "id": "Protokol Waktu Jaringan Sederhana." },
  { "en": "Apa Itu Protokol NTP?", "id": "Protokol Waktu Jaringan Standar Akurat." },
  { "en": "Apa Itu Stratum 1 Server?", "id": "Server Waktu Terhubung Langsung GPS." },
  { "en": "Apa Itu Disturbance Fault Recorder? (DFR)", "id": "Alat Perekam Gelombang Saat Gangguan." },
  { "en": "Apa Itu Pre-Fault Time?", "id": "Durasi Rekaman Sebelum Gangguan Terjadi." },
  { "en": "Apa Itu Post-Fault Time?", "id": "Durasi Rekaman Setelah Gangguan Hilang." },
  { "en": "Apa Itu Trigger DFR?", "id": "Pemicu Mulainya Perekaman Gangguan." },
  { "en": "Apa Itu Digital Input DFR?", "id": "Merekam Status Kontak Breaker Relay." },
  { "en": "Apa Itu Analog Input DFR?", "id": "Merekam Nilai Arus Dan Tegangan." },
  { "en": "Apa Itu Impedansi Urutan Nol Trafo?", "id": "Impedansi Saat Gangguan Ke Tanah." },
  { "en": "Apa Itu Impedansi Hubung Singkat?", "id": "Persentase Tegangan Untuk Arus Nominal." },
  { "en": "Apa Itu Flux Density Trafo?", "id": "Kerapatan Medan Magnet Inti Besi." },
  { "en": "Apa Satuan Flux Density?", "id": "Tesla Atau Gauss." },
  { "en": "Apa Itu Knee Point Kurva?", "id": "Titik Jenuh Kurva Magnetisasi Besi." },
  { "en": "Apa Itu Inrush Current Decay?", "id": "Penurunan Arus Inrush Seiring Waktu." },
  { "en": "Apa Itu Remanent Flux?", "id": "Sisa Magnetisme Saat Trafo Mati." },
  { "en": "Apa Bahaya Remanent Flux?", "id": "Menyebabkan Inrush Current Lebih Besar." },
  { "en": "Apa Itu Point-on-Wave Switching?", "id": "Menutup Breaker Pada Sudut Tepat." },
  { "en": "Apa Tujuan Point-on-Wave Switching?", "id": "Meminimalkan Arus Inrush Trafo." },
  { "en": "Apa Itu Lead Sheath Kabel?", "id": "Pelindung Timbal Kabel Bawah Tanah." },
  { "en": "Apa Fungsi Lead Sheath?", "id": "Kedap Air Total Dan Grounding." },
  { "en": "Apa Itu Corrugated Steel Tape?", "id": "Pita Baja Bergelombang Pelindung Kabel." },
  { "en": "Apa Itu Water Swellable Tape?", "id": "Pita Mengembang Saat Terkena Air." },
  { "en": "Apa Fungsi Water Swellable Tape?", "id": "Mencegah Air Merambat Dalam Kabel." },
  { "en": "Apa Itu Semiconductive Screen?", "id": "Lapisan Perata Medan Listrik Kabel." },
  { "en": "Apa Itu Insulation Screen?", "id": "Lapisan Semikonduktor Di Atas Isolasi." },
  { "en": "Apa Itu Conductor Screen?", "id": "Lapisan Semikonduktor Di Atas Konduktor." },
  { "en": "Apa Itu Strippable Screen?", "id": "Lapisan Semikonduktor Mudah Dikelupas." },
  { "en": "Apa Itu Bonded Screen?", "id": "Lapisan Semikonduktor Menyatu Dengan Isolasi." },
  { "en": "Apa Itu Alat Kupas Kabel? (Stripper)", "id": "Alat Khusus Mengupas Semikonduktor Kabel." },
  { "en": "Apa Itu Heat Shrink Termination?", "id": "Terminasi Kabel Metode Panas Susut." },
  { "en": "Apa Itu Cold Shrink Termination?", "id": "Terminasi Kabel Metode Dingin Susut." },
  { "en": "Apa Keuntungan Cold Shrink?", "id": "Tekanan Jepit Konstan, Pasang Cepat." },
  { "en": "Apa Itu Stress Control Tube?", "id": "Selongsong Pengendali Medan Listrik Terminasi." },
  { "en": "Apa Itu Anti-Tracking Tube?", "id": "Selongsong Merah Tahan Jejak Karbon." },
  { "en": "Apa Itu Rain Shed Termination?", "id": "Sirip Karet Penambah Jarak Rambat." },
  { "en": "Apa Itu Kabel Laut Double Armor?", "id": "Kabel Laut Dua Lapis Baja." },
  { "en": "Apa Itu Kabel Fiber Optik OPGW?", "id": "Kabel Tanah Transmisi Berisi Fiber." },
  { "en": "Apa Itu Kabel Fiber Optik OPPC?", "id": "Kabel Fasa Transmisi Berisi Fiber." },
  { "en": "Apa Itu Vibrating Wire Sensor?", "id": "Sensor Regangan Kabel Sipil." },
  { "en": "Apa Itu Distributed Temperature Sensing? (DTS)", "id": "Sensor Suhu Kabel Fiber Optik." },
  { "en": "Apa Prinsip Kerja DTS?", "id": "Hamburan Cahaya Raman Dalam Fiber." },
  { "en": "Apa Itu Distributed Acoustic Sensing? (DAS)", "id": "Sensor Getaran Kabel Fiber Optik." },
  { "en": "Apa Prinsip Kerja DAS?", "id": "Hamburan Cahaya Rayleigh Dalam Fiber." },
  { "en": "Apa Itu Partial Discharge Mapping?", "id": "Menentukan Lokasi PD Sepanjang Kabel." },
  { "en": "Apa Itu Time Domain Reflectometry? (TDR)", "id": "Radar Kabel Pencari Lokasi Putus." },
  { "en": "Apa Itu Velocity of Propagation?", "id": "Kecepatan Sinyal Dalam Kabel TDR." },
  { "en": "Apa Itu Kabel Superkonduktor? (HTS)", "id": "Kabel Suhu Tinggi Tahanan Nol." },
  { "en": "Apa Pendingin Kabel HTS?", "id": "Nitrogen Cair (Suhu Cryogenic)." },
  { "en": "Apa Keuntungan Kabel HTS?", "id": "Kapasitas Arus Sangat Besar, Kompak." },
  { "en": "Apa Itu V/f Control Motor?", "id": "Kontrol Tegangan Frekuensi Konstan VFD." },
  { "en": "Apa Itu Vector Control Motor?", "id": "Kontrol Torsi Dan Fluks Terpisah." },
  { "en": "Apa Itu Direct Torque Control? (DTC)", "id": "Kontrol Torsi Langsung Tanpa PWM." },
  { "en": "Apa Kelebihan DTC Dibanding PWM?", "id": "Respon Torsi Sangat Cepat." },
  { "en": "Apa Itu Slip Compensation VFD?", "id": "Menambah Frekuensi Agar Speed Stabil." },
  { "en": "Apa Itu DC Injection Braking?", "id": "Pengereman Motor Suntik Arus DC." },
  { "en": "Apa Itu Dynamic Braking Unit?", "id": "Modul Pengereman VFD Dengan Resistor." },
  { "en": "Apa Itu Braking Resistor?", "id": "Resistor Pembuang Energi Regeneratif Motor." },
  { "en": "Apa Itu Line Reactor VFD?", "id": "Induktor Sisi Input VFD." },
  { "en": "Apa Fungsi Line Reactor?", "id": "Meredam Harmonisa Dan Lonjakan Tegangan." },
  { "en": "Apa Itu Load Reactor VFD?", "id": "Induktor Sisi Output Ke Motor." },
  { "en": "Apa Fungsi Load Reactor?", "id": "Melindungi Isolasi Motor Dari DV/DT." },
  { "en": "Apa Itu Filter Sinus VFD?", "id": "Mengubah PWM Menjadi Sinus Murni." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Meredam Arus Bearing Pada Motor." },
  { "en": "Apa Itu Kabel VFD Shielded?", "id": "Kabel Motor Khusus Tahan Noise." },
  { "en": "Apa Itu Four-Quadrant Drive?", "id": "Drive Bisa Motor Dan Regeneratif." },
  { "en": "Apa Itu Active Front End? (AFE)", "id": "Rectifier VFD Rendah Harmonisa Regeneratif." },
  { "en": "Apa Itu Encoder Feedback VFD?", "id": "Umpan Balik Posisi Closed Loop." },
  { "en": "Apa Itu Sensorless Vector Control?", "id": "Kontrol Vektor Tanpa Sensor Encoder." },
  { "en": "Apa Itu Auto-Tuning VFD?", "id": "VFD Mengukur Parameter Motor Otomatis." },
  { "en": "Apa Itu Parameter Stator Resistance?", "id": "Nilai Tahanan Lilitan Stator Motor." },
  { "en": "Apa Itu Parameter Leakage Inductance?", "id": "Nilai Induktansi Bocor Motor." },
  { "en": "Apa Itu Magnetizing Current Parameter?", "id": "Arus Pembuat Magnet Motor Nol-Beban." },
  { "en": "Apa Itu Torque Boost VFD?", "id": "Menambah Tegangan Start Torsi Tinggi." },
  { "en": "Apa Itu Flying Start VFD?", "id": "Menangkap Motor Yang Sedang Berputar." },
  { "en": "Apa Itu Switching Frequency VFD?", "id": "Frekuensi On-Off IGBT Inverter." },
  { "en": "Apa Efek Switching Frequency Tinggi?", "id": "Motor Halus Tapi VFD Panas." },
  { "en": "Apa Itu Derating VFD?", "id": "Penurunan Kapasitas Akibat Suhu/Tinggi." },
  { "en": "Apa Itu Multi-Motor Application?", "id": "Satu VFD Menggerakkan Banyak Motor." },
  { "en": "Apa Syarat Multi-Motor VFD?", "id": "Tiap Motor Wajib Punya Overload." },
  { "en": "Apa Itu Bypass Contactor VFD?", "id": "Menjalankan Motor Langsung PLN (Darurat)." },
  { "en": "Apa Itu Soft Stop VFD?", "id": "Menurunkan Kecepatan Perlahan Hingga Berhenti." },
  { "en": "Apa Itu Coast To Stop?", "id": "Membiarkan Motor Berhenti Sendiri (Inersia)." },
  { "en": "Apa Itu PID Control VFD?", "id": "Kontrol Proses (Tekanan/Flow) Internal." },
  { "en": "Apa Itu Sleep Mode VFD?", "id": "VFD Mati Saat Beban Rendah." },
  { "en": "Apa Itu Wake Up Mode VFD?", "id": "VFD Hidup Saat Beban Naik." },
  { "en": "Apa Itu Metode Schlumberger?", "id": "Metode Ukur Tahanan Tanah Empat Elektroda." },
  { "en": "Apa Itu Driven Rod?", "id": "Batang Grounding Dipalu Ke Tanah." },
  { "en": "Apa Itu Chemical Ground Rod?", "id": "Elektroda Berisi Garam Penurun Tahanan." },
  { "en": "Apa Itu Concrete Encased Electrode?", "id": "Elektroda Ditanam Dalam Pondasi Beton." },
  { "en": "Apa Itu Ufer Ground?", "id": "Nama Lain Concrete Encased Electrode." },
  { "en": "Apa Itu Grounding Pigtail?", "id": "Kabel Koneksi Alat Ke Ground." },
  { "en": "Apa Itu Isolated Ground Receptacle?", "id": "Stop Kontak Grounding Terpisah Panel." },
  { "en": "Apa Itu Ground Loop Noise?", "id": "Gangguan Sinyal Akibat Beda Potensial." },
  { "en": "Apa Itu Signal Reference Grid?", "id": "Grid Grounding Khusus Ruang Komputer." },
  { "en": "Apa Itu Transient Earth Clamp?", "id": "Klem Ukur Arus Bocor Tanah." },
  { "en": "Apa Itu Lightning Protection Zone?", "id": "Zona Aman Sambaran Petir Langsung." },
  { "en": "Apa Itu Air Terminal Petir?", "id": "Batang Logam Penerima Sambaran Petir." },
  { "en": "Apa Itu Down Conductor Petir?", "id": "Kabel Penyalur Petir Ke Tanah." },
  { "en": "Apa Itu Spark Gap Protector?", "id": "Celah Udara Pembuang Tegangan Lebih." },
  { "en": "Apa Itu Equipotential Bonding Bar?", "id": "Busbar Penyama Potensial Semua Grounding." },
  { "en": "Apa Itu Surge Protection Class 1?", "id": "Proteksi Sambaran Petir Langsung." },
  { "en": "Apa Itu Surge Protection Class 2?", "id": "Proteksi Sambaran Petir Induksi Jauh." },
  { "en": "Apa Itu Surge Protection Class 3?", "id": "Proteksi Peralatan Elektronik Sensitif." },
  { "en": "Apa Itu Combination Wave Generator?", "id": "Alat Uji SPD Gelombang Gabungan." },
  { "en": "Apa Itu Let-Through Voltage?", "id": "Tegangan Sisa Setelah SPD Bekerja." },
  { "en": "Apa Itu Follow Current SPD?", "id": "Arus Jaringan Mengikut Saat SPD Aktif." },
  { "en": "Apa Itu Thermal Disconnector SPD?", "id": "Pemutus SPD Jika Overheat Internal." },
  { "en": "Apa Itu Status Indicator SPD?", "id": "Jendela Warna Status Kesehatan SPD." },
  { "en": "Apa Itu Lightning Strike Counter?", "id": "Alat Hitung Jumlah Sambaran Petir." },
  { "en": "Apa Itu Faraday Cage?", "id": "Sangkar Logam Pelindung Medan Listrik." },
  { "en": "Apa Itu Shielding Effectiveness?", "id": "Kemampuan Perisai Meredam Gelombang Elektromagnetik." },
  { "en": "Apa Itu Electromagnetic Pulse? (EMP)", "id": "Gelombang Elektromagnetik Energi Tinggi Sesaat." },
  { "en": "Apa Itu Geomagnetic Induced Current?", "id": "Arus Induksi Akibat Badai Matahari." },
  { "en": "Apa Dampak GIC Pada Trafo?", "id": "Saturasi Inti Dan Pemanasan Lebih." },
  { "en": "Apa Itu K-Index Geomagnetik?", "id": "Indeks Aktivitas Badai Magnetik Bumi." },
  { "en": "Apa Itu Ferroresonance Damping Circuit?", "id": "Rangkaian Peredam Osilasi Trafo Tegangan." },
  { "en": "Apa Itu Zero Crossing Detector?", "id": "Deteksi Saat Gelombang Lewat Nol." },
  { "en": "Apa Itu Synchronous Switching?", "id": "Switching Tepat Saat Zero Crossing." },
  { "en": "Apa Itu Pre-Magnetization Trafo?", "id": "Mengurangi Inrush Dengan Magnetisasi Awal." },
  { "en": "Apa Itu Sequential Switching?", "id": "Menutup Fasa Breaker Satu Per Satu." },
  { "en": "Apa Itu Arc Flash Suit?", "id": "Baju Tahan Panas Ledakan Listrik." },
  { "en": "Apa Itu Arc Rating ATPV?", "id": "Nilai Energi Panas Baju Tahan." },
  { "en": "Apa Itu Incident Energy Analysis?", "id": "Hitung Energi Panas Potensi Busur." },
  { "en": "Apa Itu Working Distance Arc Flash?", "id": "Jarak Kerja Aman Dari Sumber." },
  { "en": "Apa Itu Flash Protection Boundary?", "id": "Batas Area Wajib Pakai APD." },
  { "en": "Apa Itu Remote Racking Device?", "id": "Alat Masuk Keluar Breaker Jarak Jauh." },
  { "en": "Apa Itu Chicken Switch?", "id": "Saklar Pengontrol Breaker Jarak Jauh." },
  { "en": "Apa Itu Infrared Window?", "id": "Jendela Kaca Khusus Inspeksi Termografi." },
  { "en": "Apa Itu Ultrasound Inspection Port?", "id": "Lubang Deteksi Suara Partial Discharge." },
  { "en": "Apa Itu Online Partial Discharge?", "id": "Monitoring PD Saat Alat Beroperasi." },
  { "en": "Apa Itu Transient Earth Voltage?", "id": "Sinyal PD Merambat Di Body Panel." },
  { "en": "Apa Itu High Frequency CT?", "id": "Sensor PD Kabel Tanah Shielded." },
  { "en": "Apa Itu Acoustic PD Sensor?", "id": "Sensor Suara Ultrasonic Deteksi PD." },
  { "en": "Apa Itu Time Of Arrival PD?", "id": "Metode Lokasi PD Berdasar Waktu." },
  { "en": "Apa Itu Phase Resolved PD?", "id": "Pola PD Terhadap Fasa Tegangan." },
  { "en": "Apa Itu Tan Delta Tip-Up?", "id": "Kenaikan Tan Delta Pada Tegangan Tinggi." },
  { "en": "Apa Itu VLF Withstand Test?", "id": "Tes Tahan Tegangan Kabel Frekuensi Rendah." },
  { "en": "Apa Itu Damped AC Voltage?", "id": "Tegangan AC Osilasi Teredam Untuk Tes." },
  { "en": "Apa Itu Resonant Test System?", "id": "Alat Tes Tegangan Tinggi Hemat Daya." },
  { "en": "Apa Itu Divider Tegangan Tinggi?", "id": "Pembagi Tegangan Untuk Pengukuran HV." },
  { "en": "Apa Itu Coupling Capacitor PD?", "id": "Kapasitor Pemisahkan Sinyal PD Dari Tegangan." },
  { "en": "Apa Itu Background Noise PD?", "id": "Sinyal Gangguan Lingkungan Saat Tes PD." },
  { "en": "Apa Itu Kalibrator Partial Discharge?", "id": "Alat Suntik Muatan Standar Kalibrasi." },
  { "en": "Apa Itu Corona Camera Daycor?", "id": "Kamera Korona Bisa Siang Hari." },
  { "en": "Apa Itu UV Photon Count?", "id": "Jumlah Foton UV Terdeteksi Kamera." },
  { "en": "Apa Itu Thermography Emissivity Table?", "id": "Tabel Nilai Emisivitas Material Berbeda." },
  { "en": "Apa Itu Delta-T Termografi?", "id": "Selisih Suhu Titik Panas Dan Referensi." },
  { "en": "Apa Itu Reflected Temperature?", "id": "Suhu Pantulan Lingkungan Pada Objek." },
  { "en": "Apa Itu Thermal Palette?", "id": "Skema Warna Citra Kamera Termal." },
  { "en": "Apa Itu Isotherm Color Alarm?", "id": "Warna Khusus Suhu Di Atas Batas." },
  { "en": "Apa Itu Motor Circuit Analysis?", "id": "Analisis Kondisi Rangkaian Motor Listrik." },
  { "en": "Apa Itu Inductive Imbalance?", "id": "Ketidakseimbangan Induktansi Fasa Motor." },
  { "en": "Apa Itu Rotor Influence Check?", "id": "Cek Pengaruh Posisi Rotor Terhadap Induktansi." },
  { "en": "Apa Itu Current Signature Analysis?", "id": "Analisis Spektrum Arus Motor Induksi." },
  { "en": "Apa Itu Sideband Frequency?", "id": "Frekuensi Samping Indikasi Kerusakan Rotor." },
  { "en": "Apa Itu Eccentricity Rotor?", "id": "Ketidakrataan Celah Udara Stator Rotor." },
  { "en": "Apa Itu Soft Foot Motor?", "id": "Kaki Motor Tidak Menapak Rata." },
  { "en": "Apa Itu Laser Alignment Tool?", "id": "Alat Presisi Luruskan Poros Motor." },
  { "en": "Apa Itu Shim Motor?", "id": "Plat Tipis Pengganjal Kaki Motor." },
  { "en": "Apa Itu Dial Indicator Alignment?", "id": "Metode Luruskan Poros Pakai Dial Gauge." },
  { "en": "Apa Itu Belt Tension Meter?", "id": "Alat Ukur Kekencangan Sabuk Motor." },
  { "en": "Apa Itu Stroboscope?", "id": "Lampu Kilat Ukur Kecepatan Putar." },
  { "en": "Apa Itu Vibration Pen?", "id": "Alat Ukur Getaran Sederhana Portable." },
  { "en": "Apa Itu FFT Analyzer Vibration?", "id": "Alat Analisis Spektrum Getaran Mesin." },
  { "en": "Apa Itu Displacement Getaran?", "id": "Jarak Simpangan Gerakan Getaran (Mikron)." },
  { "en": "Apa Itu Velocity Getaran?", "id": "Kecepatan Gerakan Getaran (Mm/s)." },
  { "en": "Apa Itu Acceleration Getaran?", "id": "Percepatan Gerakan Getaran (G)." },
  { "en": "Kapan Pakai Satuan Displacement?", "id": "Untuk Putaran Rendah (Di Bawah 600RPM)." },
  { "en": "Kapan Pakai Satuan Velocity?", "id": "Untuk Putaran Menengah (Umum)." },
  { "en": "Kapan Pakai Satuan Acceleration?", "id": "Untuk Putaran Tinggi Dan Bearing." },
  { "en": "Apa Itu Bearing Fault Frequency?", "id": "Frekuensi Khas Kerusakan Elemen Bearing." },
  { "en": "Apa Itu Oil Analysis Lab?", "id": "Lab Uji Kandungan Logam Oli." },
  { "en": "Apa Itu Dielectric Breakdown Voltage?", "id": "Tegangan Tembus Minyak Isolasi." },
  { "en": "Apa Itu Water Content Karl Fischer?", "id": "Metode Kimia Ukur Kadar Air." },
  { "en": "Apa Itu Acidity Number?", "id": "Nilai Keasaman Minyak Trafo." },
  { "en": "Apa Itu Interfacial Tension Test?", "id": "Uji Tegangan Permukaan Minyak Air." },
  { "en": "Apa Itu Dissolved Gas Analysis?", "id": "Analisis Gas Terlarut Minyak Trafo." },
  { "en": "Apa Itu Furan Analysis?", "id": "Analisis Degradasi Kertas Isolasi Selulosa." },
  { "en": "Apa Itu PCB Test Minyak?", "id": "Uji Kandungan Senyawa Beracun PCB." },
  { "en": "Apa Itu Corrosive Sulfur Test?", "id": "Uji Sulfur Korosif Pada Tembaga." },
  { "en": "Apa Itu Degree Of Polymerization?", "id": "Ukuran Panjang Rantai Molekul Kertas." },
  { "en": "Apa Itu Kode ANSI 59N?", "id": "Proteksi Tegangan Lebih Netral." },
  { "en": "Apa Itu Kode ANSI 47?", "id": "Proteksi Urutan Fasa Tegangan Terbalik." },
  { "en": "Apa Itu Kode ANSI 37?", "id": "Proteksi Arus Kurang Atau Daya Kurang." },
  { "en": "Apa Itu Kode ANSI 55?", "id": "Proteksi Faktor Daya Luar Batas." },
  { "en": "Apa Itu Titik Saturasi CT?", "id": "Titik Lutut Kurva Eksitasi CT." },
  { "en": "Berapa Geseran Fasa Trafo Delta-Bintang?", "id": "Pergeseran Fasa Tiga Puluh Derajat." },
  { "en": "Apa Itu Vector Group YNd1?", "id": "Bintang Netral Delta Jam Satu." },
  { "en": "Apa Itu Vector Group Dyn11?", "id": "Delta Bintang Netral Jam Sebelas." },
  { "en": "Apa Tujuan Pentanahan Netral?", "id": "Membatasi Tegangan Lebih Saat Gangguan." },
  { "en": "Apa Efek Pentanahan Solid?", "id": "Arus Gangguan Tanah Sangat Besar." },
  { "en": "Apa Efek Pentanahan Tahanan? (NGR)", "id": "Arus Gangguan Dibatasi Resistor NGR." },
  { "en": "Apa Efek Sistem Tidak Ditanahkan?", "id": "Arus Gangguan Tanah Sangat Kecil." },
  { "en": "Apa Itu Fenomena Arcing Ground?", "id": "Busur Api Intermiten Sistem Ungrounded." },
  { "en": "Apa Fungsi Trafo Zig-Zag?", "id": "Menciptakan Titik Netral Buatan." },
  { "en": "Berapa Rating Waktu Trafo Pentanahan?", "id": "Rating Waktu Pendek Sepuluh Detik." },
  { "en": "Apa Indikasi Alarm Buchholz Relay?", "id": "Alarm Gangguan Isolasi Lambat (Gas)." },
  { "en": "Apa Indikasi Trip Buchholz Relay?", "id": "Trip Akibat Hubung Singkat Berat." },
  { "en": "Bagaimana Prinsip Kerja PRD Trafo?", "id": "Membuka Saat Tekanan Tangki Berlebih." },
  { "en": "Apa Arti Silica Gel Merah Muda?", "id": "Menandakan Silika Gel Sudah Jenuh." },
  { "en": "Apa Itu Silica Gel Envirogel?", "id": "Tipe Silika Gel Ramah Lingkungan." },
  { "en": "Dimana Lokasi Sensor OTI Trafo?", "id": "Kantong Termometer Atas Tangki Trafo." },
  { "en": "Bagaimana WTI Mensimulasikan Suhu Lilitan?", "id": "Menggunakan CT Memanaskan Bellow Termometer." },
  { "en": "Apa Fungsi Sirip Radiator Trafo?", "id": "Memperluas Permukaan Buang Panas Radiator." },
  { "en": "Apa Itu Sirkulasi Minyak Alamiah?", "id": "Sirkulasi Minyak Akibat Konveksi Panas." },
  { "en": "Apa Itu Sirkulasi Minyak Paksa?", "id": "Sirkulasi Minyak Didorong Pompa." },
  { "en": "Apa Itu Pendinginan Udara Alamiah?", "id": "Pendinginan Udara Tanpa Kipas." },
  { "en": "Apa Itu Pendinginan Udara Paksa?", "id": "Pendinginan Udara Dibantu Kipas Angin." },
  { "en": "Apa Sumber Utama Bising Trafo?", "id": "Magnetostriksi Inti Besi Laminasi." },
  { "en": "Apa Fungsi Bantalan Karet Trafo?", "id": "Karet Peredam Getaran Bawah Roda." },
  { "en": "Apa Fungsi Koneksi Fleksibel Sekunder?", "id": "Mencegah Getaran Trafo Merusak Busbar." },
  { "en": "Apa Fungsi Selector Switch OLTC?", "id": "Memilih Sadapan Lilitan Tanpa Arus." },
  { "en": "Apa Fungsi Diverter Switch OLTC?", "id": "Memindah Aliran Arus Saat Berbeban." },
  { "en": "Apa Fungsi Resistor Transisi OLTC?", "id": "Mencegah Hubung Singkat Saat Pindah." },
  { "en": "Apa Keuntungan OLTC Vakum?", "id": "Pemadaman Busur Api Ruang Hampa." },
  { "en": "Apa Itu Motor Drive OLTC?", "id": "Motor Penggerak Mekanisme Tap Changer." },
  { "en": "Apa Itu RTCC Panel?", "id": "Mengatur Tegangan Trafo Jarak Jauh." },
  { "en": "Apa Penyebab Arus Sirkulasi Paralel?", "id": "Arus Sirkulasi Akibat Beda Tegangan." },
  { "en": "Apa Itu Metode Master Follower?", "id": "Satu Trafo Mengatur Tap Lainnya." },
  { "en": "Apa Itu Metode Reaktansi Negatif?", "id": "Metode Paralel Trafo Jarak Jauh." },
  { "en": "Apa Itu Switching Kapasitor Bank?", "id": "Menghubungkan Kapasitor Ke Jaringan." },
  { "en": "Apa Fungsi Inrush Reactor Kapasitor?", "id": "Membatasi Arus Lonjakan Saat Switching." },
  { "en": "Apa Fungsi Discharge Coil Kapasitor?", "id": "Membuang Muatan Sisa Saat Mati." },
  { "en": "Apa Fungsi Detuned Reactor?", "id": "Mencegah Resonansi Dengan Harmonisa Jaringan." },
  { "en": "Apa Itu Power Factor Regulator?", "id": "Alat Kontrol Otomatis Kapasitor Bank." },
  { "en": "Apa Itu Target Cos Phi?", "id": "Nilai Faktor Daya Yang Diinginkan." },
  { "en": "Apa Itu Rasio C/k Regulator?", "id": "Rasio Sensitivitas Arus Regulator." },
  { "en": "Apa Itu Step Switching Delay?", "id": "Waktu Tunda Antar Langkah Switching." },
  { "en": "Apa Bahaya Resonansi Kapasitor Bank?", "id": "Bahaya Impedansi Kapasitif Bertemu Induktif." },
  { "en": "Apa Itu Amplifikasi Harmonisa?", "id": "Penguatan Arus Harmonisa Akibat Resonansi." },
  { "en": "Berapa Batas THD Tegangan Standar?", "id": "Batas Distorsi Tegangan Lima Persen." },
  { "en": "Apa Itu Filter Harmonisa Pasif?", "id": "Rangkaian LC Menyerap Frekuensi Tertentu." },
  { "en": "Apa Itu Filter Harmonisa Aktif?", "id": "Inverter Menginjeksikan Arus Anti Harmonisa." },
  { "en": "Apa Itu Filter Harmonisa Hibrida?", "id": "Kombinasi Filter Pasif Dan Aktif." },
  { "en": "Apa Itu Trafo K-Rated?", "id": "Trafo Desain Khusus Beban Harmonisa." },
  { "en": "Apa Itu Filter Urutan Nol?", "id": "Trafo Zigzag Memblokir Harmonisa Ketiga." },
  { "en": "Apa Itu UPS Double Conversion?", "id": "UPS Konversi Terus Menerus (Online)." },
  { "en": "Apa Itu UPS Line Interactive?", "id": "UPS Menggunakan Trafo AVR Stabilizer." },
  { "en": "Apa Itu UPS Offline?", "id": "UPS Hanya Aktif Saat Mati." },
  { "en": "Apa Itu Static Bypass Switch?", "id": "Saklar Elektronik Bypass UPS Otomatis." },
  { "en": "Apa Itu Maintenance Bypass Switch?", "id": "Saklar Manual Bypass Untuk Perbaikan." },
  { "en": "Apa Itu Waktu Otonomi Baterai?", "id": "Durasi Baterai Membackup Beban Penuh." },
  { "en": "Apa Itu Tegangan Akhir Baterai?", "id": "Tegangan Batas Bawah Pengosongan Baterai." },
  { "en": "Apa Itu Arus Ripple Baterai?", "id": "Arus AC Merusak Baterai DC." },
  { "en": "Apa Itu Sulfatasi Baterai Timbal?", "id": "Kristal Timbal Menutupi Plat Baterai." },
  { "en": "Apa Itu Stratifikasi Elektrolit?", "id": "Asam Baterai Mengendap Di Bawah." },
  { "en": "Apa Itu Equalize Charging?", "id": "Pengisian Tegangan Tinggi Mengaduk Elektrolit." },
  { "en": "Apa Itu Float Charging?", "id": "Pengisian Menjaga Baterai Tetap Penuh." },
  { "en": "Apa Itu Genset Hunting?", "id": "Putaran Mesin Naik Turun Labil." },
  { "en": "Apa Itu Genset Wet Stacking?", "id": "Minyak Tak Terbakar Di Knalpot." },
  { "en": "Apa Fungsi Dummy Load Genset?", "id": "Beban Buatan Mencegah Wet Stacking." },
  { "en": "Apa Itu Droop Governor?", "id": "Penurunan Speed Saat Beban Naik." },
  { "en": "Apa Itu Isochronous Governor?", "id": "Speed Tetap Konstan Berapapun Beban." },
  { "en": "Apa Itu Droop Kit AVR?", "id": "Penurunan Tegangan Untuk Paralel Generator." },
  { "en": "Apa Itu Reverse Power Protection?", "id": "Mencegah Generator Menjadi Motor Listrik." },
  { "en": "Apa Itu Loss Of Excitation?", "id": "Hilangnya Arus Medan Magnet Rotor." },
  { "en": "Apa Itu Thermal Overload Generator?", "id": "Panas Berlebih Pada Lilitan Stator." },
  { "en": "Apa Itu Negative Sequence Generator?", "id": "Pemanasan Rotor Akibat Beban Unbalance." },
  { "en": "Apa Itu Differential Protection Generator?", "id": "Proteksi Hubung Singkat Internal Stator." },
  { "en": "Apa Itu Stator Earth Fault?", "id": "Gangguan Isolasi Lilitan Ke Core." },
  { "en": "Apa Itu Rotor Earth Fault?", "id": "Gangguan Isolasi Lilitan Medan Rotor." },
  { "en": "Apa Itu Over Voltage Protection?", "id": "Mencegah Kerusakan Isolasi Tegangan Tinggi." },
  { "en": "Apa Itu Under Voltage Protection?", "id": "Mencegah Instabilitas Sistem Bantu Generator." },
  { "en": "Apa Itu Under Frequency Protection?", "id": "Mencegah Kerusakan Turbin Putaran Rendah." },
  { "en": "Apa Itu Over Frequency Protection?", "id": "Mencegah Overspeed Saat Lepas Beban." },
  { "en": "Apa Itu Out Of Step Protection?", "id": "Mencegah Kerusakan Mekanis Lepas Sinkron." },
  { "en": "Apa Itu Inadvertent Energization?", "id": "Trafo Menyuplai Generator Yang Mati." },
  { "en": "Apa Itu Breaker Flashover Protection?", "id": "Proteksi Loncatan Api Kontak Breaker." },
  { "en": "Apa Itu Dead Machine Protection?", "id": "Mencegah Breaker Tutup Saat Mati." },
  { "en": "Apa Itu Sequential Tripping?", "id": "Urutan Stop Turbin Lalu Breaker." },
  { "en": "Apa Itu Simultaneous Tripping?", "id": "Stop Turbin Dan Breaker Bersamaan." },
  { "en": "Apa Itu Generator Motoring?", "id": "Generator Mengambil Daya Dari Jaringan." },
  { "en": "Apa Itu Pole Slipping?", "id": "Rotor Berputar Beda Kecepatan Medan." },
  { "en": "Apa Itu Critical Clearing Time?", "id": "Waktu Maksimum Gangguan Agar Stabil." },
  { "en": "Apa Itu Transient Stability Limit?", "id": "Batas Daya Agar Tetap Sinkron." },
  { "en": "Apa Itu Steady State Stability?", "id": "Kestabilan Perubahan Beban Lambat." }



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
