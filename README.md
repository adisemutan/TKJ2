<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Kelas X TJKT 2 - SMK Asta Mitra Purwodadi</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
  :root{
    --bg:#0b0f14;
    --card:#0f1720;
    --muted:#9aa4b2;
    --accent:#00ffd1;
    --accent-2:#2ea8ff;
    --glass: rgba(255,255,255,0.03);
    --radius:12px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    margin:0;
    font-family:"Poppins",system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
    background: linear-gradient(180deg, #05070a 0%, #071025 100%);
    color:#e6eef8;
    line-height:1.45;
  }

  /* --- Splash screen --- */
  #splash{
    position:fixed;
    top:0;left:0;width:100%;height:100%;
    background:#05070a;
    display:flex;align-items:center;justify-content:center;
    z-index:9999;
    animation: fadeOut 1s ease 3.8s forwards;
  }
  #splash h1{
    font-size:64px;
    font-weight:800;
    background: linear-gradient(90deg, var(--accent-2), var(--accent));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    text-shadow: 0 0 12px rgba(46,168,255,0.7), 0 0 20px rgba(0,255,209,0.6);
    opacity:0;
    animation: zoomIn 1.2s ease forwards, glowPulse 1.8s ease-in-out 1.2s infinite alternate;
  }
  @keyframes zoomIn{from{opacity:0;transform:scale(0.5);}to{opacity:1;transform:scale(1);}}
  @keyframes glowPulse{
    from{text-shadow:0 0 8px rgba(46,168,255,0.5), 0 0 12px rgba(0,255,209,0.4);}
    to{text-shadow:0 0 16px rgba(46,168,255,1), 0 0 28px rgba(0,255,209,0.9);}
  }
  @keyframes fadeOut{to{opacity:0;visibility:hidden;}}

  header{
    padding:28px 20px;
    text-align:center;
    background: linear-gradient(90deg, rgba(46,168,255,0.06), rgba(0,255,209,0.03));
    border-bottom:1px solid rgba(255,255,255,0.03);
  }
  .title{display:flex;gap:16px;align-items:center;justify-content:center;flex-wrap:wrap;}
  .logo{
    width:64px;height:64px;border-radius:10px;
    background:linear-gradient(135deg,var(--accent-2),var(--accent));
    display:flex;align-items:center;justify-content:center;
    font-weight:700;color:#021;font-size:22px;
  }
  h1{margin:0;font-size:20px;letter-spacing:0.2px}
  h2{margin:0;font-weight:600;color:var(--accent-2);font-size:13px}
  nav{display:flex;gap:8px;justify-content:center;padding:14px 10px;margin-top:14px;}
  .nav-btn{
    background:transparent;border:1px solid rgba(255,255,255,0.04);
    padding:8px 12px;border-radius:999px;color:var(--muted);
    text-decoration:none;font-weight:500;font-size:13px;
    transition: all .18s ease;
  }
  .nav-btn:hover{transform:translateY(-3px);color:var(--accent)}
  main{max-width:1100px;margin:24px auto;padding:0 18px;}
  .top-row{display:grid;grid-template-columns:1fr;gap:18px;align-items:start}
  .card{
    background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));
    border:1px solid rgba(255,255,255,0.03);
    padding:16px;border-radius:var(--radius);
  }
  .struktur h3{color:var(--accent);margin-bottom:8px}
  .roles{display:grid;grid-template-columns:1fr 1fr;gap:8px}
  .role{background:var(--glass);padding:10px;border-radius:10px;
    display:flex;align-items:center;gap:10px;font-size:14px;}
  .role .badge{
    width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,var(--accent-2),var(--accent));
    display:flex;align-items:center;justify-content:center;color:#021;font-weight:700;
  }
  .muted{color:var(--muted);font-size:13px}
  .list-students{max-height:340px;overflow:auto;padding-right:6px}
  .student{display:flex;align-items:center;gap:12px;padding:8px;border-radius:10px;margin-bottom:8px;
    background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);}
  .avatar{width:44px;height:44px;border-radius:8px;background:linear-gradient(135deg,#0b1220,#071a2a);
    display:flex;align-items:center;justify-content:center;color:var(--accent);font-weight:600}
  .subject{font-weight:600;color:#dff;letter-spacing:0.2px}
  .schedule{display:flex;flex-direction:column;gap:8px}
  .sched-item{padding:10px;border-radius:10px;background:linear-gradient(90deg, rgba(46,168,255,0.04), rgba(0,255,209,0.02))}
  footer{max-width:1100px;margin:24px auto;padding:18px;color:var(--muted);text-align:center;font-size:13px}
</style>
</head>
<body>

<!-- Splash Screen -->
<div id="splash"><h1>X TJKT 2</h1></div>

<header>
  <div class="title">
    <div class="logo">TJ</div>
    <div>
      <h1>Kelas X TJKT 2</h1>
      <h2>SMK Asta Mitra Purwodadi</h2>
    </div>
  </div>
  <nav>
    <a class="nav-btn" href="#struktur">Struktur</a>
    <a class="nav-btn" href="#murid">Murid</a>
    <a class="nav-btn" href="#piket">Piket</a>
    <a class="nav-btn" href="#pelajaran">Pelajaran</a>
  </nav>
</header>

<main>
  <div class="top-row">
    <div class="card struktur" id="struktur">
      <h3>Struktur Kelas</h3>
      <div class="roles">
        <div class="role"><div class="badge">WK</div><div><strong>Wali Kelas</strong><div class="muted">Bu Rining</div></div></div>
        <div class="role"><div class="badge">KT</div><div><strong>Ketua Kelas</strong><div class="muted">Fahri</div></div></div>
        <div class="role"><div class="badge">WK</div><div><strong>Wakil Ketua</strong><div class="muted">Fahri</div></div></div>
        <div class="role"><div class="badge">S1</div><div><strong>Sekretaris 1</strong><div class="muted">Inesa</div></div></div>
        <div class="role"><div class="badge">S2</div><div><strong>Sekretaris 2</strong><div class="muted">Salma</div></div></div>
        <div class="role"><div class="badge">B1</div><div><strong>Bendahara 1</strong><div class="muted">Syifa</div></div></div>
        <div class="role"><div class="badge">B2</div><div><strong>Bendahara 2</strong><div class="muted">Bintang</div></div></div>
      </div>
    </div>
  </div>

  <div class="grid">
    <div class="card">
      <h3 id="murid" style="color:var(--accent)">Daftar Murid</h3>
      <div class="list-students">
        <!-- daftar 31 siswa -->
        <div class="student"><div class="avatar">1</div><div><strong>ADLY PRASETYO</strong><div class="muted">No. 1</div></div></div>
        <div class="student"><div class="avatar">2</div><div><strong>ALFIAN TRI WIDODO</strong><div class="muted">No. 2</div></div></div>
        <div class="student"><div class="avatar">3</div><div><strong>ALYA NUR AMIROH</strong><div class="muted">No. 3</div></div></div>
        <div class="student"><div class="avatar">4</div><div><strong>ANOM FATHASENA</strong><div class="muted">No. 4</div></div></div>
        <div class="student"><div class="avatar">5</div><div><strong>BAGUS PRASETYO</strong><div class="muted">No. 5</div></div></div>
        <div class="student"><div class="avatar">6</div><div><strong>BAYU SAMUDRA</strong><div class="muted">No. 6</div></div></div>
        <div class="student"><div class="avatar">7</div><div><strong>BAYU SETO ANGGORO</strong><div class="muted">No. 7</div></div></div>
        <div class="student"><div class="avatar">8</div><div><strong>DEWI AMBAR</strong><div class="muted">No. 8</div></div></div>
        <div class="student"><div class="avatar">9</div><div><strong>DIMAS EGA PUTRA (S)</strong><div class="muted">No. 9</div></div></div>
        <div class="student"><div class="avatar">10</div><div><strong>FAHRI FAJAR PEPRIYANTO</strong><div class="muted">No. 10</div></div></div>
        <div class="student"><div class="avatar">11</div><div><strong>FARID YUDISTIRA</strong><div class="muted">No. 11</div></div></div>
        <div class="student"><div class="avatar">12</div><div><strong>FIRDAUSA RAMADHAN (WS)</strong><div class="muted">No. 12</div></div></div>
        <div class="student"><div class="avatar">13</div><div><strong>GIBRAN WAFIA DZAKWAN</strong><div class="muted">No. 13</div></div></div>
        <div class="student"><div class="avatar">14</div><div><strong>INESA ATUFUNIZA</strong><div class="muted">No. 14</div></div></div>
        <div class="student"><div class="avatar">15</div><div><strong>JUNION RICHO RIZALDO</strong><div class="muted">No. 15</div></div></div>
        <div class="student"><div class="avatar">16</div><div><strong>M. SAFRIZAL ABDUL GHONI</strong><div class="muted">No. 16</div></div></div>
        <div class="student"><div class="avatar">17</div><div><strong>M. BINTANG FERNANDO</strong><div class="muted">No. 17</div></div></div>
        <div class="student"><div class="avatar">18</div><div><strong>MELINDA AUDRI ANANDA PUTRI</strong><div class="muted">No. 18</div></div></div>
        <div class="student"><div class="avatar">19</div><div><strong>MOHAMAD REZA ARDIANSYAH</strong><div class="muted">No. 19</div></div></div>
        <div class="student"><div class="avatar">20</div><div><strong>MUHAMAD HAFIZ FEBRIAWAN</strong><div class="muted">No. 20</div></div></div>
        <div class="student"><div class="avatar">21</div><div><strong>MUHAMAD SYUKRI AR'ROUF</strong><div class="muted">No. 21</div></div></div>
        <div class="student"><div class="avatar">22</div><div><strong>NATAN DAMARA PUTRA</strong><div class="muted">No. 22</div></div></div>
        <div class="student"><div class="avatar">23</div><div><strong>NUGROHO DWI PRASETYO</strong><div class="muted">No. 23</div></div></div>
        <div class="student"><div class="avatar">24</div><div><strong>OLIVIA ZALIANTI</strong><div class="muted">No. 24</div></div></div>
        <div class="student"><div class="avatar">25</div><div><strong>RAFA YUDA EKA PRATAMA</strong><div class="muted">No. 25</div></div></div>
        <div class="student"><div class="avatar">26</div><div><strong>SALMA AULIA DEWY</strong><div class="muted">No. 26</div></div></div>
        <div class="student"><div class="avatar">27</div><div><strong>SURYA PRATAMA MUZA</strong><div class="muted">No. 27</div></div></div>
        <div class="student"><div class="avatar">28</div><div><strong>UUT MEISA KALISA PUTRI</strong><div class="muted">No. 28</div></div></div>
        <div class="student"><div class="avatar">29</div><div><strong>VINO PRATAMA NUGROHO</strong><div class="muted">No. 29</div></div></div>
        <div class="student"><div class="avatar">30</div><div><strong>YUAN RAMA YUDISTIRA</strong><div class="muted">No. 30</div></div></div>
        <div class="student"><div class="avatar">31</div><div><strong>ZAHRATUS SYIFA AL-MAULIDA</strong><div class="muted">No. 31</div></div></div>
      </div>
    </div>

    <div class="card">
      <h3 id="piket" style="color:var(--accent)">Jadwal Piket</h3>
      <div class="schedule">
        <div class="sched-item"><strong>Senin</strong><div class="muted">Adly, Alfian</div></div>
        <div class="sched-item"><strong>Selasa</strong><div class="muted">Alya, Anom</div></div>
        <div class="sched-item"><strong>Rabu</strong><div class="muted">Bagus, Bayu Samudra</div></div>
        <div class="sched-item"><strong>Kamis</strong><div class="muted">Bayu Seto, Dewi</div></div>
        <div class="sched-item"><strong>Jumat</strong><div class="muted">Dimas, Fahri</div></div>
      </div>

      <h3 id="pelajaran" style="margin-top:14px;color:var(--accent)">Jadwal Pelajaran</h3>
      <div style="margin-top:8px" class="schedule">
        <div class="sched-item"><span class="subject">Senin</span><div class="muted">KKA • Dasar Program Keahlian (Pk. Yen) • Pendidikan Pancasila • Bahasa Indonesia</div></div>
        <div class="sched-item"><span class="subject">Selasa</span><div class="muted">PJOK • Dasar² Program Keahlian (Pk. Adit) • Dasar² Program Keahlian (Bu. Rining)</div></div>
        <div class="sched-item"><span class="subject">Rabu</span><div class="muted">IPAS • Dasar² Program Keahlian (Bu. Rining) • Sejarah • Seni Budaya</div></div>
        <div class="sched-item"><span class="subject">Kamis</span><div class="muted">KKA • Bahasa Jawa • Matematika • Pendidikan Agama • Bahasa Inggris</div></div>
        <div class="sched-item"><span class="subject">Jum'at</span><div class="muted">Perwalian • Matematika • Pendidikan Agama</div></div>
        <div class="sched-item"><span class="subject">Sabtu</span><div class="muted">Bahasa Indonesia • IPAS • Bahasa Inggris • Informatika</div></div>
      </div>
    </div>
  </div>
</main>

<footer>
  <p>© 2025 X TJKT 2 - SMK Asta Mitra Purwodadi</p>
  <div style="margin-top:8px;">
    <a href="#" target="_blank" style="margin-right:12px;color:#ff3cac;text-decoration:none;font-weight:600;">
      Instagram
    </a>
    <a href="https://vm.tiktok.com/ZSHnD4WpaYhmk-6m8ma/" target="_blank" style="color:#25F4EE;text-decoration:none;font-weight:600;">
      TikTok
    </a>
  </div>
</footer>

</body>
</html>
