<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Laporan PBDKK KK TRONG</title>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* TEMA DAN PEMBOLEH UBAH KKM */
        :root {
            --kkm-blue: #0b2b5e;
            --kkm-blue-light: #184b9e;
            --kkm-teal: #008080;
            --kkm-teal-light: #e0f2f1;
            --bg-body: #f4f7f6;
            --card-bg: #ffffff;
            --text-dark: #333333;
            --text-muted: #666666;
            --border-color: #d1d5db;

            --success-color: #10b981;
            --success-bg: #d1fae5;
            --danger-color: #ef4444;
            --danger-bg: #fee2e2;
            --warning-color: #f59e0b;
            --warning-bg: #fef3c7;
            --info-color: #3b82f6;

            --shadow-sm: 0 2px 4px rgba(0,0,0,0.05);
            --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
            --border-radius: 8px;
        }

        /* GAYA ASAS */
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: var(--bg-body); color: var(--text-dark); padding-bottom: 50px; line-height: 1.5; }
        .hidden { display: none !important; }

        /* HEADER */
        .app-header { background: linear-gradient(135deg, var(--kkm-blue), var(--kkm-blue-light)); color: white; padding: 20px; box-shadow: var(--shadow-md); }
        .app-header-content { max-width: 1100px; margin: 0 auto; display: flex; justify-content: space-between; align-items: flex-start; }
        .app-header h1 { font-size: 1.5rem; letter-spacing: 0.5px; margin-bottom: 5px; }
        .app-header p { font-size: 0.85rem; color: #a5c3f3; }
        .badge-kkm { font-size: 0.75rem; background-color: rgba(255,255,255,0.1); padding: 5px 12px; border-radius: 20px; border: 1px solid rgba(255,255,255,0.3); font-weight: bold; display: inline-block; margin-bottom: 8px;}
        .waktu-semasa { font-size: 0.85rem; color: #e0f2f1; font-weight: bold; letter-spacing: 0.5px; }

        /* KANDUNGAN UTAMA */
        .container { max-width: 1100px; margin: 25px auto; padding: 0 20px; }

        /* KOTAK ME / PILIHAN MINGGU */
        .me-selector-box { background-color: var(--card-bg); border-radius: var(--border-radius); padding: 15px 20px; margin-bottom: 25px; box-shadow: var(--shadow-sm); border-left: 5px solid var(--kkm-teal); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px; }
        .me-info { display: flex; align-items: center; gap: 15px; }
        .me-info i { font-size: 1.5rem; color: var(--kkm-teal); }
        .me-info label { font-weight: bold; color: var(--text-dark); display: block; }
        .me-info span { font-size: 0.8rem; color: var(--text-muted); }
        .paparan-tarikh { font-size: 0.9rem; font-weight: bold; color: var(--kkm-blue); background-color: var(--kkm-teal-light); padding: 5px 10px; border-radius: 5px; margin-top: 5px; display: inline-block; }
        .form-select { padding: 10px 15px; border: 1px solid var(--border-color); border-radius: 5px; background-color: #f9f9f9; font-weight: bold; color: var(--kkm-blue); cursor: pointer; outline: none; }
        .form-select:focus { border-color: var(--kkm-teal); box-shadow: 0 0 0 3px rgba(0, 128, 128, 0.2); }

        /* KAD PASUKAN */
        .section-title { font-size: 1.2rem; font-weight: bold; margin-bottom: 15px; border-left: 4px solid var(--kkm-teal); padding-left: 10px; color: var(--text-dark); }
        .grid-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-bottom: 25px; }
        .card-team { background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: var(--border-radius); padding: 20px; box-shadow: var(--shadow-sm); display: flex; flex-direction: column; justify-content: space-between; transition: transform 0.2s, box-shadow 0.2s; }
        .card-team:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }
        .card-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 15px; }
        .card-header h3 { font-size: 1.1rem; color: var(--kkm-blue); margin-bottom: 2px; }
        .card-header p { font-size: 0.8rem; color: var(--text-muted); }
        .badge { font-size: 0.75rem; padding: 4px 10px; border-radius: 20px; font-weight: bold; }
        .badge-pending { background-color: #e5e7eb; color: #4b5563; }
        .badge-success { background-color: var(--success-bg); color: #065f46; border: 1px solid var(--success-color); }

        /* BUTANG */
        .btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 10px 20px; border-radius: 5px; font-weight: bold; font-size: 0.9rem; cursor: pointer; border: none; transition: background 0.2s; text-decoration: none; }
        .btn-full { width: 100%; }
        .btn-primary { background-color: var(--kkm-teal); color: white; }
        .btn-primary:hover { background-color: #006666; }
        .btn-dark { background-color: var(--kkm-blue); color: white; }
        .btn-dark:hover { background-color: #082046; }
        .btn-outline { background-color: transparent; border: 1px solid var(--border-color); color: var(--text-dark); }
        .btn-outline:hover { background-color: #f3f4f6; }
        .btn-success { background-color: var(--success-color); color: white; }
        .btn-floating { position: fixed; bottom: 20px; left: 20px; background-color: var(--text-dark); color: white; padding: 12px 20px; border-radius: 30px; box-shadow: var(--shadow-md); z-index: 50; }

        /* BORANG PBDKK 1 */
        .panel { background-color: var(--card-bg); border-radius: var(--border-radius); padding: 25px; box-shadow: var(--shadow-md); border: 1px solid var(--border-color); }
        .panel-header { display: flex; justify-content: space-between; align-items: center; padding-bottom: 15px; border-bottom: 1px solid var(--border-color); margin-bottom: 20px; }
        .add-location-box { background-color: var(--bg-body); padding: 15px; border-radius: 5px; border: 1px dashed var(--border-color); margin-bottom: 20px; }
        .input-group { display: flex; gap: 10px; margin-top: 10px; }
        .form-control { width: 100%; padding: 10px; border: 1px solid var(--border-color); border-radius: 5px; font-size: 0.9rem; }
        .form-control:focus { outline: none; border-color: var(--kkm-teal); }

        .location-item { background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 5px; padding: 15px; margin-bottom: 15px; box-shadow: var(--shadow-sm); }
        .location-title { font-weight: bold; color: var(--text-dark); display: flex; justify-content: space-between; border-bottom: 1px solid #eee; padding-bottom: 10px; margin-bottom: 15px; }
        .location-title span { color: var(--kkm-blue); }
        .btn-text-danger { color: var(--danger-color); background: none; border: none; cursor: pointer; font-size: 0.8rem; font-weight: bold; }
        .btn-text-danger:hover { text-decoration: underline; }

        .grid-inputs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; text-align: center; }
        .grid-inputs label { font-size: 0.8rem; font-weight: bold; color: var(--text-muted); display: block; margin-bottom: 5px; white-space: nowrap; }
        .input-number { width: 100%; padding: 8px; border: 1px solid var(--border-color); border-radius: 4px; text-align: center; font-size: 1rem; }
        .input-highlight-red { border-color: var(--danger-color); background-color: var(--danger-bg); color: var(--danger-color); font-weight: bold; }
        .input-highlight-amber { border-color: var(--warning-color); background-color: var(--warning-bg); color: #d97706; font-weight: bold; }

        /* RINGKASAN DATA */
        .summary-box { background-color: var(--kkm-teal-light); border: 1px solid rgba(0, 128, 128, 0.2); padding: 15px; border-radius: 5px; display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; text-align: center; margin-bottom: 20px; margin-top: 10px; }
        .summary-box div { border-right: 1px solid rgba(0, 128, 128, 0.2); }
        .summary-box div:last-child { border-right: none; }
        .summary-box label { display: block; font-size: 0.75rem; font-weight: bold; color: var(--kkm-teal); text-transform: uppercase; }
        .summary-box span { display: block; font-size: 1.2rem; font-weight: bold; color: var(--kkm-blue); margin-top: 5px; }

        /* JADUAL PBDKK 2 & KUMULATIF */
        .table-responsive { overflow-x: auto; margin-top: 15px; }
        .kkm-table { width: 100%; border-collapse: collapse; text-align: center; font-size: 0.75rem; }
        .kkm-table th, .kkm-table td { border: 1px solid var(--border-color); padding: 8px 4px; }
        .kkm-table thead th { background-color: var(--kkm-blue); color: white; }
        .kkm-table tbody tr:nth-child(even) { background-color: #f9fafb; }
        .kkm-table tbody tr:hover { background-color: var(--kkm-teal-light); }
        .kkm-table tfoot th, .kkm-table tfoot td { background-color: #e5e7eb; font-weight: bold; color: var(--text-dark); }

        /* PANEL ADMIN */
        .admin-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
        .tab-btn { padding: 20px; border: 2px solid var(--border-color); border-radius: var(--border-radius); background: var(--card-bg); cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 15px; transition: 0.3s; }
        .tab-btn.active { border-color: var(--kkm-teal); background-color: var(--kkm-teal-light); color: var(--kkm-blue); }
        .tab-btn i { font-size: 2rem; color: var(--text-muted); }
        .tab-btn.active i { color: var(--kkm-teal); }
        .tab-btn div { text-align: left; }
        .tab-btn span { display: block; font-size: 0.85rem; }
        .tab-btn strong { display: block; font-size: 1.2rem; }

        .dashboard-stats { background-color: var(--kkm-blue); color: white; padding: 20px; border-radius: var(--border-radius); }
        .dashboard-stats h3 { text-align: center; margin-bottom: 15px; color: #a5c3f3; }
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(120px, 1fr)); gap: 15px; text-align: center; }
        .stat-card { background-color: rgba(255, 255, 255, 0.1); padding: 15px; border-radius: 5px; }
        .stat-card span:first-child { display: block; font-size: 0.75rem; text-transform: uppercase; color: #cbd5e1; margin-bottom: 5px; }
        .stat-card span:last-child { display: block; font-size: 1.8rem; font-weight: bold; }

        .banner-success { background-color: var(--success-bg); border: 1px solid var(--success-color); padding: 15px; border-radius: 5px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
        .banner-info { display: flex; align-items: center; gap: 15px; color: #064e3b; }

        /* CSS RESPONSIF */
        @media (max-width: 768px) {
            .grid-inputs { grid-template-columns: repeat(2, 1fr); }
            .summary-box { grid-template-columns: repeat(2, 1fr); }
            .summary-box div:last-child { grid-column: span 2; }
            .me-selector-box { flex-direction: column; align-items: flex-start; }
            .form-select { width: 100%; }
            .app-header-content { flex-direction: column; gap: 15px; }
            .app-header-content > div:last-child { text-align: left !important; }
            .panel-header { flex-direction: column; align-items: flex-start; gap: 15px; }
            .panel-header > div { width: 100%; }
            .panel-header button { width: 100%; justify-content: center; }
            .admin-tabs { grid-template-columns: 1fr; }
            .tab-btn { padding: 15px; justify-content: flex-start; }
        }

        /* CETAKAN (LATAR BELAKANG PUTIH/BLANK, GARIS & TEKS HITAM PEKAT) */
        @media print {
            body * { visibility: hidden; }
            #halaman-papar-laporan, #halaman-papar-laporan * { visibility: visible; }
            #halaman-papar-laporan { 
                position: absolute; 
                left: 0; 
                top: 0; 
                width: 100%; 
                padding: 0; 
                border: none; 
                box-shadow: none; 
                color: #000000 !important; 
            }
            #halaman-papar-laporan table, 
            #halaman-papar-laporan th, 
            #halaman-papar-laporan td { 
                border: 1px solid #000000 !important; 
                color: #000000 !important;
                background-color: transparent !important;
            }
            #halaman-papar-laporan thead th {
                background-color: #ffffff !important;
                color: #000000 !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }
            #halaman-papar-laporan tfoot th, 
            #halaman-papar-laporan tfoot td {
                background-color: #ffffff !important;
                color: #000000 !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }
            .no-print { display: none !important; }
        }
    </style>
</head>
<body>

    <!-- Header KKM -->
    <header class="app-header">
        <div class="app-header-content">
            <div>
                <h1>BORANG KAJIAN HARIAN JENTIK-JENTIK AEDES</h1>
                <p>Sistem Pelaporan PBDKK(1) & PBDKK(2) - KK TRONG</p>
            </div>
            <div style="text-align: right;">
                <span class="badge-kkm"><i class="fa-solid fa-shield-virus mr-1"></i> KKM</span>
                <div id="paparan-jam-semasa" class="waktu-semasa"></div>
            </div>
        </div>
    </header>

    <div class="container">

        <!-- Pilihan ME Bersama Tarikh -->
        <div class="me-selector-box no-print">
            <div class="me-info">
                <i class="fa-regular fa-calendar-days"></i>
                <div>
                    <label for="pilih-me">Minggu Epidemiologi (ME):</label>
                    <span id="tarikh-me-paparan" class="paparan-tarikh">Memuatkan tarikh...</span>
                </div>
            </div>
            <select id="pilih-me" onchange="kemaskiniStatusPilihan()" class="form-select">
                <!-- Dijana oleh JS -->
            </select>
        </div>

        <!-- Halaman Utama / Kad Pasukan -->
        <div id="halaman-utama">
            <h2 class="section-title">Sila Pilih Pasukan (Pengisian Borang PBDKK 1)</h2>
            <div class="grid-cards">
                <!-- Pasukan 1 -->
                <div class="card-team">
                    <div class="card-header">
                        <div>
                            <h3>Team 1 / Klinik Kesihatan</h3>
                            <p>Team Klinik</p>
                        </div>
                        <span id="badge-pasukan-1" class="badge badge-pending">Belum Hantar</span>
                    </div>
                    <button onclick="pilihPasukan('Team 1 / Klinik Kesihatan')" class="btn btn-primary btn-full">
                        <i class="fa-solid fa-pen-to-square"></i> Isi Borang PBDKK (1)
                    </button>
                </div>

                <!-- Pasukan 2 -->
                <div class="card-team">
                    <div class="card-header">
                        <div>
                            <h3>Team 2 / Kuarters Klinik</h3>
                            <p>Kuarters</p>
                        </div>
                        <span id="badge-pasukan-2" class="badge badge-pending">Belum Hantar</span>
                    </div>
                    <button onclick="pilihPasukan('Team 2 / Kuarters Klinik')" class="btn btn-primary btn-full">
                        <i class="fa-solid fa-pen-to-square"></i> Isi Borang PBDKK (1)
                    </button>
                </div>

                <!-- Pasukan 3 -->
                <div class="card-team">
                    <div class="card-header">
                        <div>
                            <h3>Team 3 / Klinik Pergigian</h3>
                            <p>Team KP</p>
                        </div>
                        <span id="badge-pasukan-3" class="badge badge-pending">Belum Hantar</span>
                    </div>
                    <button onclick="pilihPasukan('Team 3 / Klinik Pergigian')" class="btn btn-primary btn-full">
                        <i class="fa-solid fa-pen-to-square"></i> Isi Borang PBDKK (1)
                    </button>
                </div>

                <!-- Pasukan 4 -->
                <div class="card-team">
                    <div class="card-header">
                        <div>
                            <h3>Team 4 / Unit Inspektorat</h3>
                            <p>Team Bakas</p>
                        </div>
                        <span id="badge-pasukan-4" class="badge badge-pending">Belum Hantar</span>
                    </div>
                    <button onclick="pilihPasukan('Team 4 / Unit Inspektorat')" class="btn btn-primary btn-full">
                        <i class="fa-solid fa-pen-to-square"></i> Isi Borang PBDKK (1)
                    </button>
                </div>
            </div>

            <!-- BUTANG ADMIN -->
            <div style="border-top: 1px solid var(--border-color); padding-top: 20px;">
                <button onclick="bukaPanelAdmin()" class="btn btn-dark btn-full" style="padding: 15px; font-size: 1rem;">
                    <i class="fa-solid fa-user-shield" style="color: var(--kkm-teal-light)"></i> Panel Semakan Admin PBDKK
                </button>
            </div>
        </div>

        <!-- RUANG LAPORAN PBDKK (2) -->
        <div id="halaman-papar-laporan" class="panel hidden">
            <div class="panel-header no-print">
                <div style="display: flex; gap: 15px; align-items: center;">
                    <i class="fa-solid fa-clipboard-list" style="font-size: 2rem; color: var(--kkm-blue);"></i>
                    <div>
                        <h2 style="color: var(--kkm-blue); margin-bottom: 2px;">PBDKK (2)</h2>
                        <p style="font-size: 0.85rem; color: var(--text-muted);">Laporan Aktiviti Bebas Denggi</p>
                    </div>
                </div>
                <div style="display: flex; gap: 10px;">
                    <button onclick="window.print()" class="btn btn-dark" style="padding: 8px 12px; font-size: 0.8rem;">
                        <i class="fa-solid fa-print"></i> Cetak PDF
                    </button>
                    <button onclick="kembaliKeAdmin()" class="btn btn-outline" style="padding: 8px 12px; font-size: 0.8rem;">
                        <i class="fa-solid fa-arrow-left"></i> Kembali ke Admin
                    </button>
                </div>
            </div>

            <div style="margin-bottom: 15px;">
                <table style="width:100%; border-collapse: collapse; font-family: Arial, sans-serif; font-size: 12px; margin-bottom: 15px;">
                    <tr>
                        <td style="font-weight: bold; width: 10%;">DARI</td>
                        <td style="width: 2%;">:</td>
                        <td style="width: 48%;">FASILITATOR BEBAS DENGGI</td>
                        <td style="font-weight: bold; width: 25%;">MINGGUAN / BULANAN</td>
                        <td style="width: 2%;">:</td>
                        <td id="lbl-me-pbdkk2-sub" style="width: 13%;">ME 29</td>
                    </tr>
                    <tr>
                        <td style="font-weight: bold;">KEPADA</td>
                        <td>:</td>
                        <td>KETUA FASILITATOR KESIHATAN (KLINIK KESIHATAN)</td>
                        <td style="font-weight: bold;">TARIKH</td>
                        <td>:</td>
                        <td id="lbl-tarikh-pbdkk2"></td>
                    </tr>
                </table>
            </div>

            <div style="text-align: center; margin-bottom: 15px;">
                <h3 style="font-size: 1.1rem; text-transform: uppercase; color: var(--kkm-blue);">PBDKK (2) - LAPORAN AKTIVITI BEBAS DENGGI</h3>
            </div>

            <div class="no-print" style="margin-bottom: 20px; background: #f9f9f9; padding: 15px; border-radius: 5px; border: 1px solid var(--border-color); display: flex; align-items: center; gap: 15px;">
                <label style="font-weight: bold; font-size: 0.9rem;">Pilih ME Laporan:</label>
                <select id="filter-laporan-me" onchange="janaJadualLaporanPBDKK2()" class="form-select" style="min-width: 250px;">
                    <!-- Dijana JS -->
                </select>
            </div>

            <div class="table-responsive">
                <table class="kkm-table" border="1">
                    <thead>
                        <tr>
                            <th rowspan="3" style="width: 20%;">NAMA DAN LOKASI / ZON / BANGUNAN</th>
                            <th rowspan="3" style="width: 8%;">DIPERIKSA UNTUK JENTIK-JENTIK</th>
                            <th colspan="8">BILANGAN BEKAS PEMBIAKAN</th>
                            <th rowspan="3" style="width: 7%;">BILANGAN BEKAS PEMBIAKAN DIBUBUH ABATE 1% SG</th>
                            <th rowspan="3" style="width: 7%;">BILANGAN BEKAS PEMBIAKAN DIMUSNAHKAN</th>
                            <th colspan="3" style="width: 9%;">** BILANGAN KES DENGGI</th>
                        </tr>
                        <tr>
                            <th colspan="4">BILANGAN POSITIF UNTUK JENTIK-JENTIK</th>
                            <th colspan="4">INDEKS BEKAS PEMBIAKAN</th>
                            <th rowspan="2">DD</th>
                            <th rowspan="2">DDB</th>
                            <th rowspan="2">K</th>
                        </tr>
                        <tr>
                            <th>AE. AEGY</th>
                            <th>AE. ALBO</th>
                            <th>*PRESUMPTIVE AEDES</th>
                            <th>-</th>
                            <th>AE. AEGY</th>
                            <th>AE. ALBO</th>
                            <th>*PRESUMPTIVE AEDES</th>
                            <th>-</th>
                        </tr>
                    </thead>
                    <tbody id="badan-jadual-pbdkk2">
                        <!-- Dimasukkan dinamik -->
                    </tbody>
                    <tfoot id="kaki-jadual-pbdkk2">
                        <!-- Ringkasan -->
                    </tfoot>
                </table>
            </div>

            <!-- Nota Kaki -->
            <div style="font-size: 10px; margin-top: 15px; text-align: left; font-family: Arial, sans-serif;">
                <p>*Pengenalan Jentik-Jentik Tidak Dibuat</p>
                <p>**Bilangan Kes denggi setempat yang berlaku di tempat kajian. Ia perlu diisikan oleh Fasilitator Bebas Denggi</p>
                <p>***Penghantaran reten melalui emel sebelum 5hb setiap bulan: <b>pbdkkvektorlms@gmail.com</b></p>
                <br>
                <p><b>Petunjuk:</b> &nbsp;&nbsp;&nbsp; <b>DD</b> = Demam Denggi &nbsp;&nbsp;&nbsp; <b>DDB</b> = Demam Denggi Berdarah &nbsp;&nbsp;&nbsp; <b>K</b> = Kematian</p>
            </div>
        </div>

        <!-- HALAMAN PANEL ADMIN -->
        <div id="halaman-admin" class="panel hidden">
            <div class="panel-header">
                <div style="display: flex; gap: 15px; align-items: center;">
                    <i class="fa-solid fa-chart-pie" style="font-size: 2rem; color: var(--kkm-blue);"></i>
                    <h2 style="color: var(--kkm-blue); margin-bottom: 2px;">Panel Semakan Admin</h2>
                </div>
                <button onclick="kembaliManual()" class="btn btn-outline" style="padding: 8px 12px; font-size: 0.8rem;">
                    <i class="fa-solid fa-arrow-left"></i> Kembali Ke Utama
                </button>
            </div>

            <div class="admin-tabs">
                <button onclick="tukarModAdmin('mingguan')" id="btn-tab-mingguan" class="tab-btn active">
                    <i class="fa-solid fa-chart-column"></i>
                    <div>
                        <span>Laporan Kumulatif</span>
                        <strong>MINGGUAN (ME)</strong>
                    </div>
                </button>
                <button onclick="tukarModAdmin('bulanan')" id="btn-tab-bulanan" class="tab-btn">
                    <i class="fa-solid fa-calendar-days"></i>
                    <div>
                        <span>Laporan Kumulatif</span>
                        <strong>BULANAN</strong>
                    </div>
                </button>
            </div>

            <!-- KONTEN MINGGUAN -->
            <div id="zon-mingguan">
                <div style="background: #f9f9f9; padding: 15px; border-radius: 5px; border: 1px solid var(--border-color); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
                    <label style="font-weight: bold;">Pilih ME Untuk Semakan:</label>
                    <select id="admin-pilih-me" onchange="kemaskiniAdminMingguan()" class="form-select" style="min-width: 250px;">
                        <!-- Dijana JS -->
                    </select>
                </div>

                <!-- Butang Jana Laporan Mingguan -->
                <div style="margin-bottom: 20px;">
                    <button onclick="bukaLaporanUtama()" class="btn btn-primary btn-full" style="padding: 15px; display: flex; justify-content: flex-start; gap: 20px;">
                        <i class="fa-solid fa-file-invoice" style="font-size: 2rem;"></i>
                        <div style="text-align: left;">
                            <span style="display: block; font-size: 0.85rem; font-weight: normal; opacity: 0.9;">Jana & Cetak Jadual Resmi</span>
                            <span style="font-size: 1.1rem;">Lihat Laporan Mingguan Aktiviti Bebas Denggi - PBDKK (2)</span>
                        </div>
                    </button>
                </div>

                <div class="dashboard-stats">
                    <h3 id="tajuk-papar-me">RINGKASAN KUMULATIF ME</h3>
                    <div class="stats-grid">
                        <div class="stat-card">
                            <span>Diperiksa</span>
                            <span id="adm-me-diperiksa">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #fca5a5;">Presumptive Aedes</span>
                            <span id="adm-me-positif" style="color: #fca5a5;">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #93c5fd;">Abate 1% SG</span>
                            <span id="adm-me-abate" style="color: #93c5fd;">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #fcd34d;">Dimusnahkan</span>
                            <span id="adm-me-musnah" style="color: #fcd34d;">0</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- KONTEN BULANAN -->
            <div id="zon-bulanan" class="hidden">
                <div style="background: #f9f9f9; padding: 15px; border-radius: 5px; border: 1px solid var(--border-color); display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 20px;">
                    <label style="font-weight: bold;">Pilih Bulan Semakan:</label>
                    <select id="admin-pilih-bulan" onchange="kemaskiniAdminBulanan()" class="form-select" style="min-width: 250px;">
                        <option value="1">Januari (ME 1 - ME 4)</option>
                        <option value="2">Februari (ME 5 - ME 8)</option>
                        <option value="3">Mac (ME 9 - ME 13)</option>
                        <option value="4">April (ME 14 - ME 17)</option>
                        <option value="5">Mei (ME 18 - ME 22)</option>
                        <option value="6">Jun (ME 23 - ME 26)</option>
                        <option value="7">Julai (ME 27 - ME 30)</option>
                        <option value="8">Ogos (ME 31 - ME 35)</option>
                        <option value="9">September (ME 36 - ME 39)</option>
                        <option value="10">Oktober (ME 40 - ME 44)</option>
                        <option value="11">November (ME 45 - ME 48)</option>
                        <option value="12">Disember (ME 49 - ME 53)</option>
                    </select>
                </div>

                <!-- Butang Jana Laporan Bulanan -->
                <div style="margin-bottom: 20px;">
                    <button onclick="bukaLaporanUtamaBulanan()" class="btn btn-success btn-full" style="padding: 15px; display: flex; justify-content: flex-start; gap: 20px;">
                        <i class="fa-solid fa-file-invoice" style="font-size: 2rem;"></i>
                        <div style="text-align: left;">
                            <span style="display: block; font-size: 0.85rem; font-weight: normal; opacity: 0.9;">Jana & Cetak Jadual Resmi</span>
                            <span style="font-size: 1.1rem;">Lihat Laporan Bulanan Aktiviti Bebas Denggi - PBDKK (2)</span>
                        </div>
                    </button>
                </div>

                <div class="dashboard-stats" style="background-color: #1f2937;">
                    <h3 id="tajuk-papar-bulan" style="color: #d1d5db;">RINGKASAN KUMULATIF BULANAN</h3>
                    <div class="stats-grid">
                        <div class="stat-card">
                            <span>Diperiksa</span>
                            <span id="adm-bln-diperiksa">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #fca5a5;">Presumptive Aedes</span>
                            <span id="adm-bln-positif" style="color: #fca5a5;">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #93c5fd;">Abate 1% SG</span>
                            <span id="adm-bln-abate" style="color: #93c5fd;">0</span>
                        </div>
                        <div class="stat-card">
                            <span style="color: #fcd34d;">Dimusnahkan</span>
                            <span id="adm-bln-musnah" style="color: #fcd34d;">0</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- HALAMAN BORANG PBDKK (1) -->
        <div id="halaman-borang" class="panel hidden">

            <div id="banner-kejayaan" class="banner-success hidden">
                <div class="banner-info">
                    <i class="fa-solid fa-circle-check" style="font-size: 1.5rem;"></i>
                    <div>
                        <h4 style="margin: 0; font-size: 1rem;">Laporan PBDKK (1) Telah Disimpan!</h4>
                        <p style="margin: 0; font-size: 0.8rem; opacity: 0.9;">Data ini telah direkodkan. Tekan "Edit Laporan" jika mahu mengemas kini.</p>
                    </div>
                </div>
                <button type="button" onclick="aktifkanSemulaBorang()" class="btn btn-primary" style="padding: 5px 10px; font-size: 0.8rem;">
                    <i class="fa-solid fa-pen-to-square"></i> Edit Laporan
                </button>
            </div>

            <div class="panel-header">
                <div>
                    <span style="background-color: var(--kkm-teal-light); color: var(--kkm-teal); padding: 3px 8px; border-radius: 3px; font-size: 0.75rem; font-weight: bold;">BORANG PBDKK (1)</span>
                    <h2 id="tajuk-team-tag" style="color: var(--kkm-blue); margin-top: 5px; margin-bottom: 2px;">Team 1 / Klinik Kesihatan</h2>
                    <p style="font-size: 0.85rem; color: var(--text-muted);">Masukkan maklumat kajian harian jentik-jentik Aedes mengikut lokasi</p>
                </div>
                <button onclick="kembaliManual()" class="btn btn-outline" style="padding: 8px 12px; font-size: 0.8rem;">
                    <i class="fa-solid fa-arrow-left"></i> Kembali
                </button>
            </div>

            <form onsubmit="hantarLaporan(event)">
                <div id="zon-tambah-lokasi" class="add-location-box">
                    <label style="font-weight: bold; font-size: 0.9rem; color: var(--text-dark);">Tambah Lokasi / Premis Tambahan (Jika ada):</label>
                    <div class="input-group">
                        <input type="text" id="inp-nama-lokasi" placeholder="Contoh: Depan Stor Tambahan" class="form-control">
                        <button type="button" onclick="tambahLokasiManual()" class="btn btn-dark" style="white-space: nowrap;">
                            <i class="fa-solid fa-plus"></i> Tambah Lokasi
                        </button>
                    </div>
                </div>

                <div>
                    <h3 style="font-size: 0.9rem; color: var(--text-muted); text-transform: uppercase; margin-bottom: 15px; border-bottom: 2px solid #eee; padding-bottom: 5px;">Senarai Tempat Dikaji & Dapatan Jentik-Jentik</h3>
                    <div id="bekas-lokasi"></div>
                </div>

                <div class="summary-box">
                    <div>
                        <label>Diperiksa</label>
                        <span id="total-diperiksa">0</span>
                    </div>
                    <div>
                        <label>Presumptive Aedes</label>
                        <span id="total-presumptive" style="color: var(--danger-color);">0</span>
                    </div>
                    <div>
                        <label>Abate 1% SG</label>
                        <span id="total-abate" style="color: var(--info-color);">0</span>
                    </div>
                    <div>
                        <label>Dimusnahkan</label>
                        <span id="total-musnah" style="color: var(--warning-color);">0</span>
                    </div>
                </div>

                <button type="submit" id="btn-hantar" class="btn btn-primary btn-full" style="padding: 15px; font-size: 1rem; margin-top: 10px;">
                    <i class="fa-solid fa-floppy-disk"></i> Simpan & Kemaskini Borang PBDKK (1)
                </button>
            </form>
        </div>
    </div>

    <!-- BUTANG KEMBALI TERAPUNG -->
    <button id="btn-floating-back" onclick="kembaliManual()" class="btn-floating hidden no-print">
        <i class="fa-solid fa-arrow-left"></i> Kembali
    </button>

    <script>
        const LOKASI_TETAP = {
            'Team 1 / Klinik Kesihatan': [
                'Tandas OPD', 'Pantri OPD', 'Tandas MCH', 'Pantri MCH', 'Sekeliling Klinik', 'Surau (Tandas & Sekeliling)'
            ],
            'Team 2 / Kuarters Klinik': [
                'Kuarters 153', 'Kuarters 154', 'Kuarters 155', 'Kuarters 156', 'Kuarters 157', 'Kuarters 159', 'Kuarters 205', 'Kuarters 206', 'Kuarters 207', 'Kuarters 208', 'Kuarters 209 (kosong)', 'Kuarters 210 (kosong)', 'Kuarters 159&160 (kosong)', 'Kuarters 203&204'
            ],
            'Team 3 / Klinik Pergigian': [
                'Tandas Dalam', 'Tandas Luar', 'Pantri', 'Sekeliling KP'
            ],
            'Team 4 / Unit Inspektorat': [
                'Kuarters 200', 'Kuarters 201 (kosong)', 'Bakas', 'Sekeliling Pagar'
            ]
        };

        const dateBase2026 = new Date(2026, 0, 4); 

        function getMeDateRange(meNumber) {
            let start = new Date(dateBase2026);
            start.setDate(start.getDate() + (meNumber - 1) * 7);

            let end = new Date(start);
            end.setDate(end.getDate() + 6);

            function formatDate(d) {
                let day = d.getDate().toString().padStart(2, '0');
                let month = (d.getMonth() + 1).toString().padStart(2, '0');
                let year = d.getFullYear();
                return `${day}/${month}/${year}`;
            }
            return `${formatDate(start)} - ${formatDate(end)}`;
        }

        function janaDropdownME() {
            const listDropdown = ['pilih-me', 'filter-laporan-me', 'admin-pilih-me'];
            listDropdown.forEach(id => {
                const elemen = document.getElementById(id);
                if (elemen) {
                    elemen.innerHTML = '';
                    for (let i = 1; i <= 53; i++) {
                        const dateRange = getMeDateRange(i);
                        elemen.innerHTML += `<option value="${i}">ME ${i} (${dateRange})</option>`;
                    }
                }
            });
        }

        function dapatkanMESemasa() {
            const hariIni = new Date();
            const awalTahun = new Date(hariIni.getFullYear(), 0, 1);
            const hariBerlalu = Math.floor((hariIni - awalTahun) / (24 * 60 * 60 * 1000));
            let mingguKe = Math.ceil((hariBerlalu + awalTahun.getDay() + 1) / 7);
            if (mingguKe < 1) mingguKe = 1;
            if (mingguKe > 53) mingguKe = 53;
            return mingguKe;
        }

        function paparTarikhSemasa() {
            const select = document.getElementById('pilih-me');
            if(select && select.value) {
                const rangeStr = getMeDateRange(select.value);
                document.getElementById('tarikh-me-paparan').innerText = rangeStr;
            }
        }

        function mulakanJam() {
            const paparJam = document.getElementById('paparan-jam-semasa');
            
            function kemaskiniMasa() {
                const sekarang = new Date();
                const hariArray = ['Ahad', 'Isnin', 'Selasa', 'Rabu', 'Khamis', 'Jumaat', 'Sabtu'];
                const bulanArray = ['Jan.', 'Feb.', 'Mac', 'Apr.', 'Mei', 'Jun', 'Jul.', 'Ogo.', 'Sep.', 'Okt.', 'Nov.', 'Dis.'];
                
                const hari = hariArray[sekarang.getDay()];
                const tarikh = sekarang.getDate();
                const bulan = bulanArray[sekarang.getMonth()];
                const tahun = sekarang.getFullYear();
                
                let jam = sekarang.getHours();
                let minit = sekarang.getMinutes();
                let saat = sekarang.getSeconds();
                const ampm = jam >= 12 ? 'PM' : 'AM';
                
                jam = jam % 12;
                jam = jam ? jam : 12; 
                minit = minit < 10 ? '0' + minit : minit;
                saat = saat < 10 ? '0' + saat : saat;
                
                if (paparJam) {
                    paparJam.innerHTML = `<i class="fa-regular fa-clock" style="margin-right:5px;"></i> ${hari}, ${tarikh} ${bulan} ${tahun} | ${jam}:${minit}:${saat} ${ampm}`;
                }
            }
            
            kemaskiniMasa();
            setInterval(kemaskiniMasa, 1000); 
        }

        // ---------- SISTEM NAVIGASI ---------- //
        function urusNavigasiHash() {
            const hash = window.location.hash;
            
            document.getElementById('halaman-utama').classList.add('hidden');
            document.getElementById('halaman-borang').classList.add('hidden');
            document.getElementById('halaman-admin').classList.add('hidden');
            document.getElementById('halaman-papar-laporan').classList.add('hidden');
            document.getElementById('btn-floating-back').classList.add('hidden');

            if (hash === '#borang') {
                document.getElementById('halaman-borang').classList.remove('hidden');
                document.getElementById('btn-floating-back').classList.remove('hidden');
            } 
            else if (hash === '#admin') {
                document.getElementById('halaman-admin').classList.remove('hidden');
                document.getElementById('btn-floating-back').classList.remove('hidden');
                
                const meSemasa = document.getElementById('pilih-me').value;
                document.getElementById('admin-pilih-me').value = meSemasa;
                kemaskiniAdminMingguan();
            } 
            else if (hash === '#laporan' || hash === '#laporan-bulanan') {
                document.getElementById('halaman-papar-laporan').classList.remove('hidden');
                document.getElementById('btn-floating-back').classList.remove('hidden');
                
                if (hash === '#laporan-bulanan') {
                    const bulanVal = document.getElementById('admin-pilih-bulan').value;
                    janaJadualLaporanPBDKK2Bulanan(bulanVal);
                } else {
                    const meSemasa = document.getElementById('pilih-me').value;
                    document.getElementById('filter-laporan-me').value = meSemasa;
                    janaJadualLaporanPBDKK2();
                }
            } 
            else {
                document.getElementById('halaman-utama').classList.remove('hidden');
                document.getElementById('bekas-lokasi').innerHTML = '';
                nyahAktifkanSemulaBorang();
                kiraJumlah();
                paparTarikhSemasa();
                kemaskiniStatusPilihan();
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        window.addEventListener('hashchange', urusNavigasiHash);

        function bukaLaporanUtama() {
            window.location.hash = 'laporan';
        }

        function bukaLaporanUtamaBulanan() {
            window.location.hash = 'laporan-bulanan';
        }

        function kembaliKeAdmin() {
            if (window.history.length > 1 && window.location.hash !== '') {
                window.history.back();
            } else {
                window.location.hash = 'admin';
            }
        }

        function kembaliManual() {
            if (window.history.length > 1 && window.location.hash !== '') {
                window.history.back();
            } else {
                window.location.hash = ''; 
            }
        }

        function bukaPanelAdmin() {
            window.location.hash = 'admin';
        }

        function pilihPasukan(namaTeam) {
            document.getElementById('tajuk-team-tag').innerText = namaTeam;
            muatLokasiTetap(namaTeam);

            const meDipilih = document.getElementById('pilih-me').value;
            const dataDisimpan = localStorage.getItem(`pbdkk1_${namaTeam}_ME${meDipilih}`);
            
            if (dataDisimpan) {
                isiSemulaDataBorang(JSON.parse(dataDisimpan));
                paparStatusSelesai();
            } else {
                nyahAktifkanSemulaBorang();
            }

            window.location.hash = 'borang';
        }

        // ---------------------------------------------------------------- //

        function janaJadualLaporanPBDKK2() {
            const meFilter = document.getElementById('filter-laporan-me').value;
            const rangeStr = getMeDateRange(meFilter);
            document.getElementById('lbl-me-pbdkk2-sub').innerText = `ME ${meFilter}`;
            document.getElementById('lbl-tarikh-pbdkk2').innerText = rangeStr;

            isiDataJadualPBDKK2([Number(meFilter)]);
        }

        function janaJadualLaporanPBDKK2Bulanan(bulanVal) {
            const selectBulan = document.getElementById('admin-pilih-bulan');
            const textBulan = selectBulan.options[selectBulan.selectedIndex].text;
            document.getElementById('lbl-me-pbdkk2-sub').innerText = `BULAN: ${textBulan.split(' ')[0]}`;
            document.getElementById('lbl-tarikh-pbdkk2').innerText = `KUMULATIF ${textBulan}`;

            const meJulat = {
                '1': [1, 4], '2': [5, 8], '3': [9, 13], '4': [14, 17], '5': [18, 22], '6': [23, 26],
                '7': [27, 30], '8': [31, 35], '9': [36, 39], '10': [40, 44], '11': [45, 48], '12': [49, 53]
            };
            const [mStart, mEnd] = meJulat[bulanVal] || [1, 4];
            let listMe = [];
            for(let m = mStart; m <= mEnd; m++) listMe.push(m);

            isiDataJadualPBDKK2(listMe);
        }

        function isiDataJadualPBDKK2(arrayMe) {
            const badanJadual = document.getElementById('badan-jadual-pbdkk2');
            const kakiJadual = document.getElementById('kaki-jadual-pbdkk2');
            badanJadual.innerHTML = '';
            
            const senaraiTeam = ['Team 1 / Klinik Kesihatan', 'Team 2 / Kuarters Klinik', 'Team 3 / Klinik Pergigian', 'Team 4 / Unit Inspektorat'];

            let totDiperiksa = 0, totPresumptive = 0, totAbate = 0, totMusnah = 0;

            senaraiTeam.forEach(team => {
                let dip = 0, pres = 0, abt = 0, mus = 0;

                arrayMe.forEach(meFilter => {
                    const key = `pbdkk1_${team}_ME${meFilter}`;
                    const dataRaw = localStorage.getItem(key);
                    if (dataRaw) {
                        const dataPenuh = JSON.parse(dataRaw);
                        dataPenuh.butiran.forEach(item => {
                            dip += Number(item.diperiksa) || 0;
                            pres += Number(item.presumptive) || 0;
                            abt += Number(item.abate) || 0;
                            mus += Number(item.musnah) || 0;
                        });
                    }
                });

                totDiperiksa += dip; 
                totPresumptive += pres;
                totAbate += abt; 
                totMusnah += mus;

                let indPres = dip > 0 ? ((pres / dip) * 100).toFixed(2) + '%' : '0.00%';

                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td style="text-align: left; font-weight: bold;">${team}</td>
                    <td style="font-weight: bold;">${dip}</td>
                    <td>0</td>
                    <td>0</td>
                    <td style="font-weight: bold;">${pres}</td>
                    <td>0</td>
                    <td>0.00%</td>
                    <td>0.00%</td>
                    <td style="font-weight: bold;">${indPres}</td>
                    <td>0.00%</td>
                    <td style="font-weight: bold;">${abt}</td>
                    <td style="font-weight: bold;">${mus}</td>
                    <td>0</td>
                    <td>0</td>
                    <td>0</td>
                `;
                badanJadual.appendChild(tr);
            });

            let totIndPres = totDiperiksa > 0 ? ((totPresumptive / totDiperiksa) * 100).toFixed(2) + '%' : '0.00%';

            kakiJadual.innerHTML = `
                <tr>
                    <td style="text-align: left; text-transform: uppercase;">JUMLAH</td>
                    <td style="font-size: 1rem;">${totDiperiksa}</td>
                    <td>0</td>
                    <td>0</td>
                    <td style="font-size: 1rem;">${totPresumptive}</td>
                    <td>0</td>
                    <td>0.00%</td>
                    <td>0.00%</td>
                    <td style="font-size: 1rem;">${totIndPres}</td>
                    <td>0.00%</td>
                    <td style="font-size: 1rem;">${totAbate}</td>
                    <td style="font-size: 1rem;">${totMusnah}</td>
                    <td>0</td>
                    <td>0</td>
                    <td>0</td>
                </tr>
            `;
        }

        function isiSemulaDataBorang(laporan) {
            if (!laporan || !laporan.butiran) return;

            laporan.butiran.forEach((data) => {
                let foundBlock = null;
                document.querySelectorAll('.location-item').forEach(blok => {
                    const spanText = blok.querySelector('.loc-name-span').innerText.trim();
                    if (spanText === data.lokasi.trim()) {
                        foundBlock = blok;
                    }
                });

                if (!foundBlock) {
                    binaElementLokasi(data.lokasi);
                    const semuaBlok = document.querySelectorAll('.location-item');
                    foundBlock = semuaBlok[semuaBlok.length - 1];
                }

                if (foundBlock) {
                    foundBlock.querySelector('.inp-diperiksa').value = data.diperiksa || 0;
                    foundBlock.querySelector('.inp-presumptive').value = data.presumptive || 0;
                    foundBlock.querySelector('.inp-abate').value = data.abate || 0;
                    foundBlock.querySelector('.inp-musnah').value = data.musnah || 0; 
                }
            });
            kiraJumlah();
        }

        function muatLokasiTetap(teamKey) {
            const bekas = document.getElementById('bekas-lokasi');
            bekas.innerHTML = ''; 

            const senaraiTempat = LOKASI_TETAP[teamKey] || [];
            senaraiTempat.forEach(namaLokasi => {
                binaElementLokasi(namaLokasi);
            });
            kiraJumlah();
        }

        function tambahLokasiManual() {
            const input = document.getElementById('inp-nama-lokasi');
            const namaLokasi = input.value.trim();

            if (!namaLokasi) {
                alert("Sila masukkan nama lokasi/zon terlebih dahulu.");
                return;
            }

            binaElementLokasi(namaLokasi);
            input.value = '';
            kiraJumlah();
        }

        function kiraFormulaDimusnahkan(inputEl) {
            const blok = inputEl.closest('.location-item');
            const diperiksa = Number(blok.querySelector('.inp-diperiksa').value) || 0;
            const abate = Number(blok.querySelector('.inp-abate').value) || 0;
            
            let musnah = diperiksa - abate;
            if (musnah < 0) musnah = 0; 
            
            blok.querySelector('.inp-musnah').value = musnah;
            kiraJumlah();
        }

        function binaElementLokasi(namaLokasi) {
            const bekas = document.getElementById('bekas-lokasi');
            const itemDiv = document.createElement('div');
            itemDiv.className = "location-item";

            itemDiv.innerHTML = `
                <div class="location-title">
                    <span><i class="fa-solid fa-location-dot" style="margin-right: 8px;"></i><span class="loc-name-span">${namaLokasi}</span></span>
                    <button type="button" onclick="padamLokasi(this)" class="btn-text-danger btn-padam-lokasi">
                        <i class="fa-solid fa-trash-can"></i> Padam
                    </button>
                </div>
                
                <div class="grid-inputs">
                    <div>
                        <label>Diperiksa</label>
                        <input type="number" min="0" value="0" oninput="kiraFormulaDimusnahkan(this)" class="input-number inp-diperiksa" style="font-weight: bold;">
                    </div>
                    <div>
                        <label style="color: var(--danger-color);">*Presumptive</label>
                        <input type="number" min="0" value="0" oninput="kiraJumlah()" class="input-number input-highlight-red inp-presumptive">
                    </div>
                    <div>
                        <label style="color: var(--info-color);">Abate 1%</label>
                        <input type="number" min="0" value="0" oninput="kiraFormulaDimusnahkan(this)" class="input-number inp-abate" style="color: var(--info-color); font-weight: bold; border-color: #bfdbfe;">
                    </div>
                    <div>
                        <label style="color: var(--warning-color);">Dimusnahkan (Auto)</label>
                        <input type="number" value="0" readonly class="input-number input-highlight-amber inp-musnah" style="background-color: #f3f4f6; cursor: not-allowed;">
                    </div>
                </div>
            `;
            bekas.appendChild(itemDiv);
        }

        function padamLokasi(btn) {
            btn.closest('.location-item').remove();
            kiraJumlah();
        }

        function kiraJumlah() {
            let totalDiperiksa = 0, totalPresumptive = 0, totalAbate = 0, totalMusnah = 0;

            document.querySelectorAll('.location-item').forEach(blok => {
                totalDiperiksa += Number(blok.querySelector('.inp-diperiksa').value) || 0;
                totalPresumptive += Number(blok.querySelector('.inp-presumptive').value) || 0;
                totalAbate += Number(blok.querySelector('.inp-abate').value) || 0;
                totalMusnah += Number(blok.querySelector('.inp-musnah').value) || 0;
            });

            document.getElementById('total-diperiksa').innerText = totalDiperiksa;
            document.getElementById('total-presumptive').innerText = totalPresumptive;
            document.getElementById('total-abate').innerText = totalAbate;
            document.getElementById('total-musnah').innerText = totalMusnah;
        }

        function hantarLaporan(event) {
            event.preventDefault();
            const team = document.getElementById('tajuk-team-tag').innerText;
            const meDipilih = document.getElementById('pilih-me').value;

            const butiranLokasi = [];
            document.querySelectorAll('.location-item').forEach(blok => {
                butiranLokasi.push({
                    lokasi: blok.querySelector('.loc-name-span').innerText,
                    diperiksa: Number(blok.querySelector('.inp-diperiksa').value) || 0,
                    presumptive: Number(blok.querySelector('.inp-presumptive').value) || 0,
                    abate: Number(blok.querySelector('.inp-abate').value) || 0,
                    musnah: Number(blok.querySelector('.inp-musnah').value) || 0
                });
            });

            if (butiranLokasi.length === 0) {
                alert("Sila masukkan sekurang-kurangnya satu lokasi.");
                return;
            }

            const laporanPBDKK1 = {
                pasukan: team,
                meNum: meDipilih,
                butiran: butiranLokasi,
                tarikhSimpan: new Date().toLocaleString()
            };

            localStorage.setItem(`pbdkk1_${team}_ME${meDipilih}`, JSON.stringify(laporanPBDKK1));
            localStorage.setItem(`denggi_${team}_ME${meDipilih}`, 'true');

            paparStatusSelesai();
            
            setTimeout(() => {
                window.location.hash = 'admin'; 
            }, 600);
        }

        function paparStatusSelesai() {
            document.getElementById('banner-kejayaan').classList.remove('hidden');
            
            const btn = document.getElementById('btn-hantar');
            btn.disabled = true;
            btn.className = "btn btn-success btn-full";
            btn.style.cursor = "not-allowed";
            btn.innerHTML = `<i class="fa-solid fa-circle-check"></i> Borang PBDKK (1) Telah Disimpan`;

            document.querySelectorAll('.location-item input').forEach(input => {
                if(!input.classList.contains('inp-musnah')) {
                    input.disabled = true;
                }
            });
            document.querySelectorAll('.btn-padam-lokasi').forEach(b => b.classList.add('hidden'));
            document.getElementById('zon-tambah-lokasi').classList.add('hidden');

            kemaskiniStatusPilihan();
        }

        function aktifkanSemulaBorang() {
            document.getElementById('banner-kejayaan').classList.add('hidden');
            
            const btn = document.getElementById('btn-hantar');
            btn.disabled = false;
            btn.className = "btn btn-primary btn-full";
            btn.style.cursor = "pointer";
            btn.innerHTML = `<i class="fa-solid fa-floppy-disk"></i> Simpan & Kemaskini Borang PBDKK (1)`;

            document.querySelectorAll('.location-item input').forEach(input => {
                if(!input.classList.contains('inp-musnah')) {
                    input.disabled = false;
                }
            });
            document.querySelectorAll('.btn-padam-lokasi').forEach(b => b.classList.remove('hidden'));
            document.getElementById('zon-tambah-lokasi').classList.remove('hidden');
        }

        function nyahAktifkanSemulaBorang() {
            document.getElementById('banner-kejayaan').classList.add('hidden');
            aktifkanSemulaBorang();
        }

        function kemaskiniStatusPilihan() {
            paparTarikhSemasa();
            const meDipilih = document.getElementById('pilih-me').value;
            const teams = ['Team 1 / Klinik Kesihatan', 'Team 2 / Kuarters Klinik', 'Team 3 / Klinik Pergigian', 'Team 4 / Unit Inspektorat'];

            teams.forEach((team, idx) => {
                const badge = document.getElementById(`badge-pasukan-${idx + 1}`);
                const statusHantar = localStorage.getItem(`denggi_${team}_ME${meDipilih}`);

                if (statusHantar === 'true') {
                    badge.innerText = 'Selesai Hantar';
                    badge.className = 'badge badge-success';
                } else {
                    badge.innerText = 'Belum Hantar';
                    badge.className = 'badge badge-pending';
                }
            });
        }

        function tukarModAdmin(mod) {
            const btnMingguan = document.getElementById('btn-tab-mingguan');
            const btnBulanan = document.getElementById('btn-tab-bulanan');
            const zonMingguan = document.getElementById('zon-mingguan');
            const zonBulanan = document.getElementById('zon-bulanan');

            if (mod === 'mingguan') {
                zonMingguan.classList.remove('hidden');
                zonBulanan.classList.add('hidden');
                btnMingguan.classList.add('active');
                btnBulanan.classList.remove('active');
                kemaskiniAdminMingguan();
            } else {
                zonMingguan.classList.add('hidden');
                zonBulanan.classList.remove('hidden');
                btnBulanan.classList.add('active');
                btnMingguan.classList.remove('active');
                kemaskiniAdminBulanan();
            }
        }

        function kemaskiniAdminMingguan() {
            const me = document.getElementById('admin-pilih-me').value;
            const rangeStr = getMeDateRange(me);
            document.getElementById('tajuk-papar-me').innerText = `RINGKASAN KUMULATIF ME ${me} (${rangeStr})`;

            let totDiperiksa = 0, totPositif = 0, totAbate = 0, totMusnah = 0;
            const teams = ['Team 1 / Klinik Kesihatan', 'Team 2 / Kuarters Klinik', 'Team 3 / Klinik Pergigian', 'Team 4 / Unit Inspektorat'];

            teams.forEach(team => {
                const rawData = localStorage.getItem(`pbdkk1_${team}_ME${me}`);
                if (rawData) {
                    const data = JSON.parse(rawData);
                    data.butiran.forEach(b => {
                        totDiperiksa += Number(b.diperiksa) || 0;
                        totPositif += Number(b.presumptive) || 0;
                        totAbate += Number(b.abate) || 0;
                        totMusnah += Number(b.musnah) || 0;
                    });
                }
            });

            document.getElementById('adm-me-diperiksa').innerText = totDiperiksa;
            document.getElementById('adm-me-positif').innerText = totPositif;
            document.getElementById('adm-me-abate').innerText = totAbate;
            document.getElementById('adm-me-musnah').innerText = totMusnah;
        }

        function kemaskiniAdminBulanan() {
            const selectBulan = document.getElementById('admin-pilih-bulan');
            const bulan = selectBulan.value;
            const textBulan = selectBulan.options[selectBulan.selectedIndex].text;
            
            document.getElementById('tajuk-papar-bulan').innerText = `KUMULATIF: ${textBulan.toUpperCase()}`;

            const meJulat = {
                '1': [1, 4], '2': [5, 8], '3': [9, 13], '4': [14, 17], '5': [18, 22], '6': [23, 26],
                '7': [27, 30], '8': [31, 35], '9': [36, 39], '10': [40, 44], '11': [45, 48], '12': [49, 53]
            };

            const [mStart, mEnd] = meJulat[bulan] || [1, 4];
            let totDiperiksa = 0, totPositif = 0, totAbate = 0, totMusnah = 0;
            const teams = ['Team 1 / Klinik Kesihatan', 'Team 2 / Kuarters Klinik', 'Team 3 / Klinik Pergigian', 'Team 4 / Unit Inspektorat'];

            for (let m = mStart; m <= mEnd; m++) {
                teams.forEach(team => {
                    const rawData = localStorage.getItem(`pbdkk1_${team}_ME${m}`);
                    if (rawData) {
                        const data = JSON.parse(rawData);
                        data.butiran.forEach(b => {
                            totDiperiksa += Number(b.diperiksa) || 0;
                            totPositif += Number(b.presumptive) || 0;
                            totAbate += Number(b.abate) || 0;
                            totMusnah += Number(b.musnah) || 0;
                        });
                    }
                });
            }

            document.getElementById('adm-bln-diperiksa').innerText = totDiperiksa;
            document.getElementById('adm-bln-positif').innerText = totPositif;
            document.getElementById('adm-bln-abate').innerText = totAbate;
            document.getElementById('adm-bln-musnah').innerText = totMusnah;
        }

        window.onload = function() {
            if (window.location.hash) {
                window.location.hash = ''; 
            }
            
            janaDropdownME();
            mulakanJam(); 
            const meSemasa = dapatkanMESemasa();
            
            setTimeout(() => {
                document.getElementById('pilih-me').value = meSemasa;
                kemaskiniStatusPilihan();
                urusNavigasiHash(); 
            }, 10);
        };
    </script>
</body>
</html>
