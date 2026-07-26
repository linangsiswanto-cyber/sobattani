<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sobat Tani — Mitra Digital Pertanian Presisi</title>
<meta name="description" content="Sobat Tani: platform digital pertanian presisi untuk petani Kaligesing, Purworejo. Kalkulator pupuk, data cuaca, berita pertanian, dan asisten AI 24 jam.">

<!-- Fonts: preconnect + hanya bobot yang benar-benar dipakai (lebih ringan) + font-display swap agar teks tidak "invisible" saat font belum siap -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- Icons: Font Awesome dimuat non-blocking (preload+swap) supaya tidak menghambat render awal & tetap tampil walau koneksi lambat -->
<link rel="preload" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"></noscript>

<!-- Tailwind (Play CDN) -->
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          leaf: { 50:'#f1f8f2',100:'#dcefe0',200:'#b3ddba',300:'#84c791',400:'#57ac6a',500:'#3D8B5F',600:'#2f7049',700:'#1B5E3F',800:'#164c33',900:'#0f3423' },
          padi: { 50:'#fdf8ec',100:'#fbeecb',300:'#f4d581',400:'#F2C744',500:'#E8A93B',600:'#c98b1f',700:'#a1701a' },
          stone: { 50:'#f7f8f6',100:'#eef0ec',200:'#dde1d9',300:'#c2c9bc',400:'#98a390',500:'#748069',600:'#5B6B63',700:'#4a564a',800:'#38402f',900:'#252b21' }
        },
        fontFamily: {
          display: ['"Plus Jakarta Sans"','sans-serif'],
          body: ['Inter','sans-serif']
        },
        boxShadow: {
          soft: '0 10px 40px -12px rgba(27,94,63,0.25)',
          card: '0 4px 24px -4px rgba(37,43,33,0.08)'
        }
      }
    }
  }
</script>

<style>
  :root{
    --leaf-700:#1B5E3F; --leaf-500:#3D8B5F; --padi-500:#E8A93B;
  }
  *{ scroll-behavior: smooth; }
  body{ font-family:'Inter', sans-serif; background:#F7F9F4; color:#252B21; }
  h1,h2,h3,h4,.font-display{ font-family:'Plus Jakarta Sans', sans-serif; }

  /* Scrollbar */
  ::-webkit-scrollbar{ width:10px; }
  ::-webkit-scrollbar-track{ background:#eef0ec; }
  ::-webkit-scrollbar-thumb{ background:#84c791; border-radius:10px; }
  ::-webkit-scrollbar-thumb:hover{ background:#3D8B5F; }

  /* Reveal on scroll */
  .reveal{ opacity:0; transform:translateY(24px); transition:opacity .7s ease, transform .7s ease; }
  .reveal.in{ opacity:1; transform:translateY(0); }

  /* Leaf pattern backdrop */
  .leaf-pattern{
    background-image: radial-gradient(circle at 15% 20%, rgba(255,255,255,0.10) 0, transparent 40%),
                       radial-gradient(circle at 85% 80%, rgba(255,255,255,0.08) 0, transparent 40%);
  }

  /* Buttons micro-interaction */
  .btn-pop{ transition: transform .18s cubic-bezier(.34,1.56,.64,1), box-shadow .18s ease, background-color .18s ease; }
  .btn-pop:hover{ transform: translateY(-3px) scale(1.015); }
  .btn-pop:active{ transform: translateY(-1px) scale(.98); }

  /* Card hover lift */
  .card-lift{ transition: transform .25s ease, box-shadow .25s ease, border-color .25s ease; }
  .card-lift:hover{ transform: translateY(-6px); box-shadow: 0 20px 40px -12px rgba(27,94,63,0.18); }

  /* Terrace wave divider */
  .terrace-divider{ display:block; width:100%; line-height:0; }

  /* Loading skeleton shimmer */
  .skeleton{
    background: linear-gradient(90deg, #eef0ec 25%, #e2e7dd 37%, #eef0ec 63%);
    background-size: 400% 100%;
    animation: shimmer 1.4s ease infinite;
  }
  @keyframes shimmer{ 0%{background-position:100% 50%} 100%{background-position:0 50%} }

  /* Floating chat pulse */
  .pulse-ring{ animation: pulseRing 2.4s cubic-bezier(0.4,0,0.6,1) infinite; }
  @keyframes pulseRing{
    0%{ box-shadow: 0 0 0 0 rgba(61,139,95,0.55); }
    70%{ box-shadow: 0 0 0 16px rgba(61,139,95,0); }
    100%{ box-shadow: 0 0 0 0 rgba(61,139,95,0); }
  }

  /* Chat window animation */
  .chat-enter{ animation: chatEnter .28s cubic-bezier(.34,1.56,.64,1) forwards; transform-origin: bottom right; }
  @keyframes chatEnter{ from{ opacity:0; transform: scale(.85) translateY(16px);} to{ opacity:1; transform:scale(1) translateY(0);} }

  .msg-in{ animation: msgIn .28s ease forwards; }
  @keyframes msgIn{ from{opacity:0; transform:translateY(8px);} to{opacity:1; transform:translateY(0);} }

  .typing-dot{ animation: typingBounce 1.2s infinite ease-in-out; }
  .typing-dot:nth-child(2){ animation-delay:.15s; }
  .typing-dot:nth-child(3){ animation-delay:.3s; }
  @keyframes typingBounce{ 0%,60%,100%{ transform:translateY(0); opacity:.5;} 30%{ transform:translateY(-4px); opacity:1;} }

  /* Count up nums */
  .stat-num{ font-variant-numeric: tabular-nums; }

  /* Mobile menu */
  .mobile-menu{ max-height:0; overflow:hidden; transition:max-height .35s ease; }
  .mobile-menu.open{ max-height:420px; }

  /* Select / input focus ring in brand color */
  .field:focus{ outline:none; box-shadow:0 0 0 3px rgba(61,139,95,0.25); border-color:#3D8B5F; }

  /* Blob decorative */
  .blob{ filter: blur(60px); }

  /* Grain texture overlay for hero */
  .grain::before{
    content:""; position:absolute; inset:0; opacity:.06; pointer-events:none;
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }

  .tag-chip{ transition: background-color .2s ease, color .2s ease, transform .2s ease; }
  .tag-chip:hover{ transform: translateY(-2px); }

  /* Form error state */
  .field-invalid{ border-color:#ef4444 !important; background-color:#fef2f2 !important; }
  .shake{ animation: shakeField .4s ease; }
  @keyframes shakeField{ 0%,100%{transform:translateX(0);} 20%{transform:translateX(-6px);} 40%{transform:translateX(6px);} 60%{transform:translateX(-4px);} 80%{transform:translateX(4px);} }

  /* News link card focus/active */
  .news-card{ display:block; text-decoration:none; color:inherit; }
</style>
</head>
<body class="antialiased">

<!-- ============ NAVBAR ============ -->
<header id="navbar" class="fixed top-0 inset-x-0 z-50 transition-all duration-300 bg-white/80 backdrop-blur-md border-b border-stone-100">
  <div class="max-w-7xl mx-auto px-5 sm:px-8">
    <div class="flex items-center justify-between h-16 md:h-20">
      <a href="#beranda" class="flex items-center gap-2.5 group">
        <span class="flex items-center justify-center w-10 h-10 rounded-xl bg-leaf-700 text-padi-400 text-lg shadow-soft group-hover:rotate-[-8deg] transition-transform duration-300">
          <i class="fa-solid fa-seedling"></i>
        </span>
        <span class="font-display font-extrabold text-lg md:text-xl text-leaf-800 tracking-tight">Sobat Tani</span>
      </a>

      <nav class="hidden lg:flex items-center gap-1">
        <a href="#beranda" class="nav-link px-4 py-2 rounded-full text-sm font-semibold text-stone-700 hover:text-leaf-700 hover:bg-leaf-50 transition-colors">Beranda</a>
        <a href="#kalkulator" class="nav-link px-4 py-2 rounded-full text-sm font-semibold text-stone-700 hover:text-leaf-700 hover:bg-leaf-50 transition-colors">Kalkulator Pupuk</a>
        <a href="#info-desa" class="nav-link px-4 py-2 rounded-full text-sm font-semibold text-stone-700 hover:text-leaf-700 hover:bg-leaf-50 transition-colors">Data Desa</a>
        <a href="#cuaca-berita" class="nav-link px-4 py-2 rounded-full text-sm font-semibold text-stone-700 hover:text-leaf-700 hover:bg-leaf-50 transition-colors">Cuaca &amp; Berita</a>
        <a href="#tentang" class="nav-link px-4 py-2 rounded-full text-sm font-semibold text-stone-700 hover:text-leaf-700 hover:bg-leaf-50 transition-colors">Tentang</a>
      </nav>

      <div class="hidden lg:flex items-center gap-3">
        <button onclick="scrollToId('kalkulator')" class="btn-pop inline-flex items-center gap-2 bg-leaf-700 hover:bg-leaf-600 text-white text-sm font-semibold px-5 py-2.5 rounded-full shadow-soft">
          <i class="fa-solid fa-calculator"></i> Hitung Pupuk
        </button>
      </div>

      <button id="menuBtn" class="lg:hidden w-10 h-10 flex items-center justify-center rounded-lg text-leaf-800 hover:bg-leaf-50" aria-label="Buka menu">
        <i id="menuIcon" class="fa-solid fa-bars text-xl"></i>
      </button>
    </div>

    <div id="mobileMenu" class="mobile-menu lg:hidden">
      <div class="flex flex-col gap-1 pb-5 pt-2 border-t border-stone-100">
        <a href="#beranda" class="mnav px-3 py-3 rounded-lg text-sm font-semibold text-stone-700 hover:bg-leaf-50 hover:text-leaf-700">Beranda</a>
        <a href="#kalkulator" class="mnav px-3 py-3 rounded-lg text-sm font-semibold text-stone-700 hover:bg-leaf-50 hover:text-leaf-700">Kalkulator Pupuk</a>
        <a href="#info-desa" class="mnav px-3 py-3 rounded-lg text-sm font-semibold text-stone-700 hover:bg-leaf-50 hover:text-leaf-700">Data Desa</a>
        <a href="#cuaca-berita" class="mnav px-3 py-3 rounded-lg text-sm font-semibold text-stone-700 hover:bg-leaf-50 hover:text-leaf-700">Cuaca &amp; Berita</a>
        <a href="#tentang" class="mnav px-3 py-3 rounded-lg text-sm font-semibold text-stone-700 hover:bg-leaf-50 hover:text-leaf-700">Tentang</a>
      </div>
    </div>
  </div>
</header>

<!-- ============ HERO ============ -->
<section id="beranda" class="relative overflow-hidden pt-32 pb-24 md:pt-44 md:pb-32 bg-gradient-to-br from-leaf-800 via-leaf-700 to-leaf-600 leaf-pattern grain">
  <div class="absolute -top-24 -right-24 w-96 h-96 bg-padi-400/30 rounded-full blob"></div>
  <div class="absolute bottom-0 -left-24 w-80 h-80 bg-leaf-400/30 rounded-full blob"></div>

  <!-- decorative leaf icons -->
  <i class="fa-solid fa-wheat-awn absolute top-28 left-[8%] text-padi-300/30 text-5xl rotate-12 hidden md:block"></i>
  <i class="fa-solid fa-leaf absolute bottom-24 right-[10%] text-leaf-300/30 text-6xl -rotate-12 hidden md:block"></i>

  <div class="relative max-w-7xl mx-auto px-5 sm:px-8 grid lg:grid-cols-2 gap-14 items-center">
    <div class="text-center lg:text-left">
      <span class="reveal in inline-flex items-center gap-2 bg-white/10 border border-white/20 text-padi-300 text-xs font-bold tracking-wide uppercase px-4 py-2 rounded-full">
        <i class="fa-solid fa-location-dot"></i> Kaligesing · Purworejo
      </span>
      <h1 class="reveal in font-display font-extrabold text-4xl sm:text-5xl lg:text-[3.4rem] leading-[1.1] text-white mt-6">
        Sobat Tani <span class="text-padi-400">.</span><br class="hidden lg:block">
        Mitra Digital <span class="relative inline-block">Pertanian Presisi
          <svg class="absolute left-0 -bottom-1 w-full" height="10" viewBox="0 0 200 10" preserveAspectRatio="none"><path d="M0,7 Q50,0 100,6 T200,4" stroke="#E8A93B" stroke-width="4" fill="none" stroke-linecap="round"/></svg>
        </span>
      </h1>
      <p class="reveal in mt-6 text-leaf-50/90 text-base sm:text-lg max-w-xl mx-auto lg:mx-0">
        Bantu setiap petani di 21 desa Kecamatan Kaligesing menakar pupuk dengan tepat, memantau cuaca, dan mengakses informasi pertanian terkini — semua dalam satu genggaman.
      </p>
      <div class="reveal in mt-9 flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start">
        <button onclick="scrollToId('kalkulator')" class="btn-pop w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-padi-400 hover:bg-padi-500 text-leaf-900 font-bold px-7 py-3.5 rounded-full shadow-soft">
          <i class="fa-solid fa-flask"></i> Coba Kalkulator Pupuk
        </button>
        <button onclick="scrollToId('cuaca-berita')" class="btn-pop w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white/10 hover:bg-white/20 border border-white/30 text-white font-semibold px-7 py-3.5 rounded-full">
          <i class="fa-solid fa-cloud-sun"></i> Lihat Cuaca Hari Ini
        </button>
      </div>

      <div class="reveal in mt-12 grid grid-cols-3 gap-4 max-w-md mx-auto lg:mx-0">
        <div class="text-center lg:text-left">
          <p class="stat-num font-display font-extrabold text-2xl sm:text-3xl text-padi-400" data-count="21">0</p>
          <p class="text-leaf-100/80 text-xs sm:text-sm mt-1">Desa Terjangkau</p>
        </div>
        <div class="text-center lg:text-left">
          <p class="stat-num font-display font-extrabold text-2xl sm:text-3xl text-padi-400"><span data-count="1200">0</span>+</p>
          <p class="text-leaf-100/80 text-xs sm:text-sm mt-1">Petani Terbantu</p>
        </div>
        <div class="text-center lg:text-left">
          <p class="stat-num font-display font-extrabold text-2xl sm:text-3xl text-padi-400"><span data-count="5">0</span></p>
          <p class="text-leaf-100/80 text-xs sm:text-sm mt-1">Jenis Komoditas</p>
        </div>
      </div>
    </div>

    <div class="reveal in relative">
      <div class="relative bg-white/95 backdrop-blur rounded-3xl shadow-2xl p-6 sm:p-8 mx-auto max-w-md rotate-1 hover:rotate-0 transition-transform duration-500">
        <div class="flex items-center justify-between mb-5">
          <div class="flex items-center gap-2">
            <div class="w-9 h-9 rounded-full bg-leaf-100 flex items-center justify-center text-leaf-700"><i class="fa-solid fa-cloud-sun-rain"></i></div>
            <div>
              <p class="text-xs text-stone-500 font-medium">Prakiraan Purworejo</p>
              <p class="text-sm font-bold text-stone-800">Hari ini</p>
            </div>
          </div>
          <i class="fa-solid fa-wheat-awn text-padi-500 text-xl"></i>
        </div>
        <div class="flex items-end gap-2 mb-4">
          <span class="font-display font-extrabold text-5xl text-leaf-800">28°</span>
          <span class="text-stone-500 mb-2 text-sm">Berawan, potensi hujan sore</span>
        </div>
        <div class="grid grid-cols-3 gap-3 mb-5">
          <div class="bg-leaf-50 rounded-xl p-3 text-center">
            <p class="text-[11px] text-stone-500 font-medium">Kelembapan</p>
            <p class="font-bold text-leaf-800 text-sm mt-0.5">78%</p>
          </div>
          <div class="bg-leaf-50 rounded-xl p-3 text-center">
            <p class="text-[11px] text-stone-500 font-medium">Angin</p>
            <p class="font-bold text-leaf-800 text-sm mt-0.5">9 km/j</p>
          </div>
          <div class="bg-leaf-50 rounded-xl p-3 text-center">
            <p class="text-[11px] text-stone-500 font-medium">Curah Hujan</p>
            <p class="font-bold text-leaf-800 text-sm mt-0.5">62%</p>
          </div>
        </div>
        <div class="flex items-center gap-2 bg-padi-50 border border-padi-100 rounded-xl px-3 py-2.5">
          <i class="fa-solid fa-triangle-exclamation text-padi-600"></i>
          <p class="text-xs text-padi-700 font-medium">Waktu ideal pemupukan: pagi hari sebelum pukul 09.00</p>
        </div>
      </div>
      <div class="absolute -bottom-6 -left-6 bg-white rounded-2xl shadow-xl px-4 py-3 hidden sm:flex items-center gap-3 -rotate-3">
        <div class="w-10 h-10 rounded-full bg-padi-100 flex items-center justify-center text-padi-600"><i class="fa-solid fa-robot"></i></div>
        <div>
          <p class="text-xs font-bold text-stone-800">Sobat AI siap membantu</p>
          <p class="text-[11px] text-stone-500">Standby 24 jam</p>
        </div>
      </div>
    </div>
  </div>

  <!-- Terrace divider -->
  <div class="terrace-divider absolute bottom-0 left-0 right-0 translate-y-1">
    <svg viewBox="0 0 1440 90" xmlns="http://www.w3.org/2000/svg" class="w-full h-16 sm:h-24">
      <path d="M0,90 L0,55 C120,20 240,70 360,45 C480,20 600,65 720,40 C840,15 960,60 1080,35 C1200,10 1320,55 1440,30 L1440,90 Z" fill="#F7F9F4"/>
    </svg>
  </div>
</section>

<!-- ============ TRUST STRIP ============ -->
<section class="bg-stone-50 py-5 border-b border-stone-100">
  <div class="max-w-7xl mx-auto px-5 sm:px-8 flex flex-wrap items-center justify-center gap-x-10 gap-y-3 text-stone-500 text-sm font-medium">
    <span class="flex items-center gap-2"><i class="fa-solid fa-shield-heart text-leaf-600"></i> Data Presisi Lokal</span>
    <span class="flex items-center gap-2"><i class="fa-solid fa-bolt text-padi-500"></i> Respons Instan</span>
    <span class="flex items-center gap-2"><i class="fa-solid fa-map-location-dot text-leaf-600"></i> 21 Desa Kaligesing</span>
    <span class="flex items-center gap-2"><i class="fa-solid fa-comments text-padi-500"></i> Asisten AI 24 Jam</span>
  </div>
</section>

<!-- ============ KALKULATOR PUPUK ============ -->
<section id="kalkulator" class="py-20 md:py-28 relative">
  <div class="max-w-7xl mx-auto px-5 sm:px-8">
    <div class="text-center max-w-2xl mx-auto reveal">
      <span class="text-leaf-600 font-bold text-xs tracking-widest uppercase">Fitur Unggulan</span>
      <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-stone-900 mt-3">Kalkulator Pupuk Sobat Tani</h2>
      <p class="text-stone-500 mt-4">Masukkan komoditas, desa, dan luas lahan Anda — dapatkan rekomendasi dosis pupuk secara instan tanpa reload halaman.</p>
    </div>

    <div class="mt-14 grid lg:grid-cols-5 gap-8 items-start">
      <!-- Form -->
      <form id="fertilizerForm" class="reveal lg:col-span-2 bg-white rounded-3xl shadow-card border border-stone-100 p-6 sm:p-8 space-y-5">
        <div>
          <label class="block text-sm font-bold text-stone-700 mb-2"><i class="fa-solid fa-seedling text-leaf-600 mr-1.5"></i>Pilih Komoditas</label>
          <select id="komoditas" class="field w-full border border-stone-200 rounded-xl px-4 py-3 text-sm font-medium text-stone-700 bg-stone-50 focus:bg-white transition-colors">
            <option value="">— Pilih komoditas —</option>
            <option value="padi">🌾 Padi</option>
            <option value="jagung">🌽 Jagung</option>
            <option value="cabai">🌶️ Cabai</option>
            <option value="durian">🥭 Durian</option>
            <option value="manggis">🫐 Manggis</option>
          </select>
          <p id="komoditasError" class="hidden text-xs font-medium text-red-500 mt-1.5"><i class="fa-solid fa-circle-exclamation"></i> Pilih komoditas terlebih dahulu.</p>
        </div>

        <div>
          <label class="block text-sm font-bold text-stone-700 mb-2"><i class="fa-solid fa-map-pin text-leaf-600 mr-1.5"></i>Desa (Kec. Kaligesing)</label>
          <select id="desa" class="field w-full border border-stone-200 rounded-xl px-4 py-3 text-sm font-medium text-stone-700 bg-stone-50 focus:bg-white transition-colors">
            <option value="">— Pilih desa —</option>
          </select>
          <p id="desaError" class="hidden text-xs font-medium text-red-500 mt-1.5"><i class="fa-solid fa-circle-exclamation"></i> Pilih desa terlebih dahulu.</p>
        </div>

        <div>
          <label class="block text-sm font-bold text-stone-700 mb-2"><i class="fa-solid fa-ruler-combined text-leaf-600 mr-1.5"></i>Luas Lahan</label>
          <div class="flex gap-2">
            <input id="luasLahan" type="text" inputmode="decimal" placeholder="Contoh: 2500"
              class="field flex-1 border border-stone-200 rounded-xl px-4 py-3 text-sm font-medium text-stone-700 bg-stone-50 focus:bg-white transition-colors">
            <select id="satuanLuas" class="field w-28 border border-stone-200 rounded-xl px-2 py-3 text-sm font-semibold text-stone-700 bg-stone-50 focus:bg-white transition-colors">
              <option value="m2">m²</option>
              <option value="ha">Hektar</option>
            </select>
          </div>
          <p id="luasError" class="hidden text-xs font-medium text-red-500 mt-1.5"><i class="fa-solid fa-circle-exclamation"></i> Masukkan luas lahan lebih dari 0 (boleh pakai koma, contoh: 0,5).</p>
        </div>

        <button type="submit" id="hitungBtn" class="btn-pop w-full inline-flex items-center justify-center gap-2 bg-leaf-700 hover:bg-leaf-600 text-white font-bold py-3.5 rounded-xl shadow-soft">
          <i class="fa-solid fa-calculator"></i> Hitung Dosis Pupuk
        </button>
        <p class="text-[11px] text-stone-400 text-center leading-relaxed">Hasil merupakan estimasi umum. Untuk kondisi tanah spesifik, konsultasikan dengan PPL (Penyuluh Pertanian Lapangan) setempat.</p>
      </form>

      <!-- Result -->
      <div class="lg:col-span-3">
        <div id="resultEmpty" class="reveal h-full min-h-[380px] flex flex-col items-center justify-center text-center bg-leaf-50/60 border-2 border-dashed border-leaf-200 rounded-3xl p-10">
          <div class="w-16 h-16 rounded-2xl bg-white shadow-card flex items-center justify-center text-leaf-600 text-2xl mb-4">
            <i class="fa-solid fa-flask-vial"></i>
          </div>
          <p class="font-display font-bold text-stone-700 text-lg">Hasil rekomendasi akan tampil di sini</p>
          <p class="text-stone-500 text-sm mt-2 max-w-xs">Lengkapi formulir di samping lalu klik "Hitung Dosis Pupuk" untuk melihat hasilnya secara instan.</p>
        </div>

        <div id="resultBox" class="hidden">
          <div class="reveal in bg-gradient-to-br from-leaf-700 to-leaf-600 rounded-3xl p-6 sm:p-7 text-white shadow-soft mb-5">
            <div class="flex items-start justify-between flex-wrap gap-3">
              <div>
                <p class="text-leaf-100/80 text-xs font-semibold uppercase tracking-wide">Rekomendasi untuk</p>
                <h3 id="resSummaryTitle" class="font-display font-extrabold text-xl sm:text-2xl mt-1"></h3>
                <p id="resSummarySub" class="text-leaf-50/80 text-sm mt-1"></p>
              </div>
              <span class="bg-padi-400 text-leaf-900 text-xs font-bold px-3 py-1.5 rounded-full whitespace-nowrap"><i class="fa-solid fa-bolt mr-1"></i>Instan</span>
            </div>
          </div>

          <div id="resultGrid" class="grid sm:grid-cols-2 gap-4"></div>

          <div id="resultTip" class="mt-5 bg-padi-50 border border-padi-200 rounded-2xl p-5 flex gap-3">
            <i class="fa-solid fa-lightbulb text-padi-600 text-lg mt-0.5"></i>
            <p class="text-sm text-padi-800 leading-relaxed" id="resultTipText"></p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Terrace divider -->
<div class="terrace-divider">
  <svg viewBox="0 0 1440 70" xmlns="http://www.w3.org/2000/svg" class="w-full h-12 sm:h-16">
    <path d="M0,0 C180,45 360,10 540,35 C720,60 900,15 1080,40 C1260,60 1350,30 1440,45 L1440,70 L0,70 Z" fill="#1B5E3F"/>
  </svg>
</div>

<!-- ============ INFO DESA ============ -->
<section id="info-desa" class="bg-leaf-700 py-16 md:py-20 relative overflow-hidden leaf-pattern">
  <i class="fa-solid fa-mountain-sun absolute -top-6 right-10 text-white/5 text-[10rem] hidden md:block"></i>
  <div class="max-w-7xl mx-auto px-5 sm:px-8 relative">
    <div class="grid lg:grid-cols-2 gap-10 items-center">
      <div class="reveal">
        <span class="text-padi-400 font-bold text-xs tracking-widest uppercase">Data Lokal</span>
        <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-white mt-3">21 Desa di Kecamatan Kaligesing</h2>
        <p class="text-leaf-100/85 mt-4 leading-relaxed">Sobat Tani dibangun khusus untuk menjangkau seluruh wilayah administratif Kecamatan Kaligesing, Kabupaten Purworejo — memastikan setiap rekomendasi terasa personal dan relevan dengan kondisi desa Anda.</p>
        <div class="mt-6 flex items-center gap-3 bg-white/10 border border-white/15 rounded-2xl p-4">
          <i class="fa-solid fa-location-crosshairs text-padi-400 text-xl"></i>
          <p class="text-sm text-white font-medium">Pilih desa Anda pada Kalkulator Pupuk untuk mendapat data yang dipersonalisasi.</p>
        </div>
      </div>
      <div id="villageGrid" class="reveal grid grid-cols-3 sm:grid-cols-4 gap-2.5"></div>
    </div>
  </div>
</section>

<!-- Terrace divider -->
<div class="terrace-divider">
  <svg viewBox="0 0 1440 70" xmlns="http://www.w3.org/2000/svg" class="w-full h-12 sm:h-16 rotate-180">
    <path d="M0,0 C180,45 360,10 540,35 C720,60 900,15 1080,40 C1260,60 1350,30 1440,45 L1440,70 L0,70 Z" fill="#1B5E3F"/>
  </svg>
</div>

<!-- ============ CUACA & BERITA ============ -->
<section id="cuaca-berita" class="py-20 md:py-28 bg-white">
  <div class="max-w-7xl mx-auto px-5 sm:px-8">
    <div class="text-center max-w-2xl mx-auto reveal">
      <span class="text-leaf-600 font-bold text-xs tracking-widest uppercase">Real-time</span>
      <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-stone-900 mt-3">Cuaca &amp; Berita Pertanian</h2>
      <p class="text-stone-500 mt-4">Pantau kondisi cuaca Kabupaten Purworejo dan kabar terbaru dunia pertanian Indonesia, selalu diperbarui otomatis.</p>
    </div>

    <div class="mt-14 grid lg:grid-cols-5 gap-8">
      <!-- Weather Widget -->
      <div class="lg:col-span-2 reveal">
        <div class="bg-gradient-to-br from-leaf-700 via-leaf-600 to-leaf-500 rounded-3xl p-6 sm:p-7 text-white shadow-soft h-full">
          <div class="flex items-center justify-between mb-6">
            <div>
              <p class="text-xs font-semibold text-leaf-100/80 uppercase tracking-wide">Prakiraan Cuaca</p>
              <h3 class="font-display font-bold text-lg">Kabupaten Purworejo</h3>
            </div>
            <button onclick="loadWeather()" id="weatherRefresh" class="w-9 h-9 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center transition-colors">
              <i class="fa-solid fa-rotate-right text-sm"></i>
            </button>
          </div>

          <div id="weatherLoading" class="space-y-4">
            <div class="skeleton h-16 w-2/3 rounded-xl"></div>
            <div class="grid grid-cols-3 gap-3">
              <div class="skeleton h-16 rounded-xl"></div>
              <div class="skeleton h-16 rounded-xl"></div>
              <div class="skeleton h-16 rounded-xl"></div>
            </div>
            <div class="skeleton h-20 rounded-xl"></div>
          </div>

          <div id="weatherContent" class="hidden"></div>
        </div>
      </div>

      <!-- News Widget -->
      <div class="lg:col-span-3 reveal">
        <div class="flex items-center justify-between mb-1.5">
          <h3 class="font-display font-bold text-lg text-stone-800"><i class="fa-solid fa-newspaper text-leaf-600 mr-2"></i>Berita Pertanian Terkini</h3>
          <button onclick="loadNews()" class="text-xs font-semibold text-leaf-700 hover:text-leaf-800 flex items-center gap-1.5">
            <i class="fa-solid fa-rotate-right"></i> Muat Ulang
          </button>
        </div>
        <p class="text-[11px] text-stone-400 mb-4">*Contoh tampilan widget berita — klik kartu untuk membuka situs sumber resminya secara langsung.</p>
        <div id="newsContainer" class="grid sm:grid-cols-2 gap-4"></div>
      </div>
    </div>
  </div>
</section>

<!-- ============ TENTANG / FEATURES ============ -->
<section id="tentang" class="py-20 md:py-28 bg-stone-50">
  <div class="max-w-7xl mx-auto px-5 sm:px-8">
    <div class="text-center max-w-2xl mx-auto reveal">
      <span class="text-leaf-600 font-bold text-xs tracking-widest uppercase">Kenapa Sobat Tani</span>
      <h2 class="font-display font-extrabold text-3xl sm:text-4xl text-stone-900 mt-3">Dibangun untuk Kebutuhan Petani Sesungguhnya</h2>
    </div>

    <div class="mt-14 grid sm:grid-cols-2 lg:grid-cols-4 gap-5">
      <div class="reveal card-lift bg-white rounded-2xl border border-stone-100 p-6">
        <div class="w-12 h-12 rounded-xl bg-leaf-100 text-leaf-700 flex items-center justify-center text-xl mb-4"><i class="fa-solid fa-vial-circle-check"></i></div>
        <h4 class="font-display font-bold text-stone-800 mb-2">Dosis Akurat</h4>
        <p class="text-sm text-stone-500 leading-relaxed">Rekomendasi pupuk disesuaikan dengan jenis komoditas dan luas lahan aktual Anda.</p>
      </div>
      <div class="reveal card-lift bg-white rounded-2xl border border-stone-100 p-6">
        <div class="w-12 h-12 rounded-xl bg-padi-100 text-padi-600 flex items-center justify-center text-xl mb-4"><i class="fa-solid fa-cloud-sun"></i></div>
        <h4 class="font-display font-bold text-stone-800 mb-2">Cuaca Real-time</h4>
        <p class="text-sm text-stone-500 leading-relaxed">Data cuaca terkini khusus wilayah Purworejo untuk perencanaan tanam &amp; pemupukan.</p>
      </div>
      <div class="reveal card-lift bg-white rounded-2xl border border-stone-100 p-6">
        <div class="w-12 h-12 rounded-xl bg-leaf-100 text-leaf-700 flex items-center justify-center text-xl mb-4"><i class="fa-solid fa-robot"></i></div>
        <h4 class="font-display font-bold text-stone-800 mb-2">Asisten AI 24 Jam</h4>
        <p class="text-sm text-stone-500 leading-relaxed">Sobat AI siap menjawab pertanyaan seputar pertanian kapan saja Anda butuhkan.</p>
      </div>
      <div class="reveal card-lift bg-white rounded-2xl border border-stone-100 p-6">
        <div class="w-12 h-12 rounded-xl bg-padi-100 text-padi-600 flex items-center justify-center text-xl mb-4"><i class="fa-solid fa-map-location-dot"></i></div>
        <h4 class="font-display font-bold text-stone-800 mb-2">Personalisasi Desa</h4>
        <p class="text-sm text-stone-500 leading-relaxed">Menjangkau seluruh 21 desa di Kecamatan Kaligesing dengan data yang relevan.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer class="bg-leaf-900 text-leaf-100/80 pt-16 pb-8">
  <div class="max-w-7xl mx-auto px-5 sm:px-8">
    <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-10">
      <div>
        <div class="flex items-center gap-2.5 mb-4">
          <span class="flex items-center justify-center w-9 h-9 rounded-xl bg-leaf-700 text-padi-400"><i class="fa-solid fa-seedling"></i></span>
          <span class="font-display font-extrabold text-white text-lg">Sobat Tani</span>
        </div>
        <p class="text-sm leading-relaxed">Mitra digital pertanian presisi untuk petani Kecamatan Kaligesing, Kabupaten Purworejo.</p>
      </div>
      <div>
        <h5 class="font-display font-bold text-white mb-4 text-sm">Navigasi</h5>
        <ul class="space-y-2.5 text-sm">
          <li><a href="#kalkulator" class="hover:text-padi-400 transition-colors">Kalkulator Pupuk</a></li>
          <li><a href="#info-desa" class="hover:text-padi-400 transition-colors">Data Desa</a></li>
          <li><a href="#cuaca-berita" class="hover:text-padi-400 transition-colors">Cuaca &amp; Berita</a></li>
          <li><a href="#tentang" class="hover:text-padi-400 transition-colors">Tentang Kami</a></li>
        </ul>
      </div>
      <div>
        <h5 class="font-display font-bold text-white mb-4 text-sm">Kontak</h5>
        <ul class="space-y-2.5 text-sm">
          <li class="flex items-center gap-2"><i class="fa-solid fa-location-dot w-4"></i>Kaligesing, Purworejo, Jawa Tengah</li>
          <li class="flex items-center gap-2"><i class="fa-solid fa-envelope w-4"></i>halo@sobattani.id</li>
          <li class="flex items-center gap-2"><i class="fa-solid fa-phone w-4"></i><a href="https://wa.me/6285229337590" target="_blank" rel="noopener noreferrer" class="hover:text-padi-400 transition-colors">+62 852-2933-7590</a></li>
        </ul>
      </div>
      <div>
        <h5 class="font-display font-bold text-white mb-4 text-sm">Ikuti Kami</h5>
        <div class="flex gap-2.5">
          <a href="javascript:void(0)" onclick="showToast('Akun Instagram Sobat Tani segera hadir')" class="w-9 h-9 rounded-full bg-white/10 hover:bg-padi-400 hover:text-leaf-900 flex items-center justify-center transition-colors"><i class="fa-brands fa-instagram"></i></a>
          <a href="javascript:void(0)" onclick="showToast('Akun Facebook Sobat Tani segera hadir')" class="w-9 h-9 rounded-full bg-white/10 hover:bg-padi-400 hover:text-leaf-900 flex items-center justify-center transition-colors"><i class="fa-brands fa-facebook-f"></i></a>
          <a href="https://wa.me/6285229337590" target="_blank" rel="noopener noreferrer" class="w-9 h-9 rounded-full bg-white/10 hover:bg-padi-400 hover:text-leaf-900 flex items-center justify-center transition-colors" title="Hubungi Sobat Tani via WhatsApp"><i class="fa-brands fa-whatsapp"></i></a>
          <a href="javascript:void(0)" onclick="showToast('Kanal YouTube Sobat Tani segera hadir')" class="w-9 h-9 rounded-full bg-white/10 hover:bg-padi-400 hover:text-leaf-900 flex items-center justify-center transition-colors"><i class="fa-brands fa-youtube"></i></a>
        </div>
      </div>
    </div>
    <div class="border-t border-white/10 mt-12 pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-leaf-100/60">
      <p>© <span id="year"></span> Sobat Tani. Seluruh hak cipta dilindungi.</p>
      <p>Dibangun dengan <i class="fa-solid fa-heart text-padi-400"></i> untuk petani Kaligesing.</p>
    </div>
  </div>
</footer>

<!-- ============ FLOATING AI CHAT ============ -->
<div class="fixed bottom-5 right-5 sm:bottom-7 sm:right-7 z-[60] flex flex-col items-end">
  <!-- Chat window -->
  <div id="chatWindow" class="hidden chat-enter mb-4 w-[92vw] max-w-sm h-[70vh] max-h-[560px] bg-white rounded-3xl shadow-2xl border border-stone-100 flex flex-col overflow-hidden">
    <div class="bg-gradient-to-r from-leaf-700 to-leaf-600 px-5 py-4 flex items-center justify-between shrink-0">
      <div class="flex items-center gap-3">
        <div class="relative">
          <div class="w-10 h-10 rounded-full bg-white/15 flex items-center justify-center text-padi-400 text-lg"><i class="fa-solid fa-robot"></i></div>
          <span class="absolute -bottom-0.5 -right-0.5 w-3 h-3 bg-green-400 border-2 border-leaf-700 rounded-full"></span>
        </div>
        <div>
          <p class="font-display font-bold text-white text-sm leading-tight">Sobat AI</p>
          <p class="text-[11px] text-leaf-100/80">Standby 24 jam · online</p>
        </div>
      </div>
      <div class="flex items-center gap-1">
        <button onclick="toggleSettings()" title="Pengaturan API" class="w-8 h-8 rounded-full hover:bg-white/15 text-white flex items-center justify-center transition-colors">
          <i class="fa-solid fa-gear"></i>
        </button>
        <button onclick="toggleChat(false)" class="w-8 h-8 rounded-full hover:bg-white/15 text-white flex items-center justify-center transition-colors">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
    </div>

    <!-- Panel pengaturan API (opsional) -->
    <div id="settingsPanel" class="hidden shrink-0 bg-leaf-50 border-b border-leaf-100 px-4 py-3.5 space-y-2.5">
      <p class="text-xs font-bold text-leaf-800"><i class="fa-solid fa-circle-info mr-1"></i>Mode AI Bebas Topik (opsional)</p>
      <p class="text-[11px] text-stone-500 leading-relaxed">Tanpa API key, Sobat AI tetap bisa diajak ngobrol umum lewat mode dasar. Untuk jawaban benar-benar bebas & mendalam di luar topik pertanian, masukkan API key Anda sendiri (tersimpan hanya di perangkat ini).</p>
      <select id="apiProvider" class="field w-full border border-stone-200 rounded-lg px-3 py-2 text-xs font-medium bg-white">
        <option value="">Mode dasar (tanpa API)</option>
        <option value="anthropic">Anthropic Claude</option>
        <option value="openai">OpenAI</option>
      </select>
      <input id="apiKeyInput" type="password" placeholder="Masukkan API key Anda" class="field w-full border border-stone-200 rounded-lg px-3 py-2 text-xs font-medium bg-white">
      <div class="flex gap-2">
        <button onclick="saveApiSettings()" class="btn-pop flex-1 bg-leaf-700 hover:bg-leaf-600 text-white text-xs font-bold py-2 rounded-lg">Simpan</button>
        <button onclick="clearApiSettings()" class="text-xs font-semibold text-stone-500 hover:text-red-500 px-2">Hapus</button>
      </div>
    </div>

    <div id="chatMessages" class="flex-1 overflow-y-auto px-4 py-4 space-y-4 bg-stone-50"></div>

    <div id="chatSuggestions" class="px-4 pb-2 flex gap-2 overflow-x-auto shrink-0"></div>

    <form id="chatForm" class="p-3 border-t border-stone-100 flex items-center gap-2 shrink-0 bg-white">
      <input id="chatInput" type="text" autocomplete="off" placeholder="Tanya seputar pertanian..."
        class="field flex-1 border border-stone-200 rounded-full px-4 py-2.5 text-sm bg-stone-50 focus:bg-white transition-colors">
      <button type="submit" class="btn-pop w-11 h-11 shrink-0 rounded-full bg-leaf-700 hover:bg-leaf-600 text-white flex items-center justify-center">
        <i class="fa-solid fa-paper-plane text-sm"></i>
      </button>
    </form>
  </div>

  <!-- Toggle button -->
  <button id="chatToggleBtn" onclick="toggleChat()" class="btn-pop pulse-ring w-16 h-16 rounded-full bg-leaf-700 hover:bg-leaf-600 text-white shadow-2xl flex items-center justify-center text-2xl relative">
    <i id="chatToggleIcon" class="fa-solid fa-comment-dots"></i>
    <span id="chatBadge" class="absolute -top-1 -right-1 w-5 h-5 bg-padi-400 text-leaf-900 text-[10px] font-bold rounded-full flex items-center justify-center">1</span>
  </button>
</div>

<!-- Toast -->
<div id="toast" class="fixed top-24 left-1/2 -translate-x-1/2 z-[70] hidden">
  <div class="bg-leaf-800 text-white text-sm font-medium px-5 py-3 rounded-full shadow-2xl flex items-center gap-2">
    <i class="fa-solid fa-circle-check text-padi-400"></i>
    <span id="toastText"></span>
  </div>
</div>

<script>
/* =========================================================
   SOBAT TANI — script.js (vanilla JS, tanpa dependency build)
   ========================================================= */

document.getElementById('year').textContent = new Date().getFullYear();

/* ---------- Utility: scroll & nav ---------- */
function scrollToId(id){
  document.getElementById(id).scrollIntoView({ behavior:'smooth', block:'start' });
  closeMobileMenu();
}
document.querySelectorAll('a[href^="#"]').forEach(a=>{
  a.addEventListener('click', e=>{
    e.preventDefault();
    const id = a.getAttribute('href').slice(1);
    const el = document.getElementById(id);
    if(el){ el.scrollIntoView({behavior:'smooth', block:'start'}); }
    closeMobileMenu();
  });
});

const navbar = document.getElementById('navbar');
let scrollTicking = false;
window.addEventListener('scroll', ()=>{
  if(!scrollTicking){
    requestAnimationFrame(()=>{
      navbar.classList.toggle('shadow-card', window.scrollY > 20);
      scrollTicking = false;
    });
    scrollTicking = true;
  }
}, { passive:true });

/* ---------- Mobile menu ---------- */
const menuBtn = document.getElementById('menuBtn');
const mobileMenu = document.getElementById('mobileMenu');
const menuIcon = document.getElementById('menuIcon');
let menuOpen = false;
menuBtn.addEventListener('click', ()=>{
  menuOpen = !menuOpen;
  mobileMenu.classList.toggle('open', menuOpen);
  menuIcon.className = menuOpen ? 'fa-solid fa-xmark text-xl' : 'fa-solid fa-bars text-xl';
});
function closeMobileMenu(){
  menuOpen = false;
  mobileMenu.classList.remove('open');
  menuIcon.className = 'fa-solid fa-bars text-xl';
}

/* ---------- Reveal on scroll ---------- */
const revealEls = document.querySelectorAll('.reveal');
const revealObserver = new IntersectionObserver((entries)=>{
  entries.forEach(entry=>{
    if(entry.isIntersecting){
      entry.target.classList.add('in');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold:0.15 });
revealEls.forEach(el=> revealObserver.observe(el));

/* ---------- Count-up stats ---------- */
const countEls = document.querySelectorAll('[data-count]');
const countObserver = new IntersectionObserver((entries)=>{
  entries.forEach(entry=>{
    if(entry.isIntersecting){
      animateCount(entry.target);
      countObserver.unobserve(entry.target);
    }
  });
}, { threshold:0.5 });
countEls.forEach(el=> countObserver.observe(el));

function animateCount(el){
  const target = parseInt(el.getAttribute('data-count'), 10);
  const duration = 1400;
  const start = performance.now();
  function tick(now){
    const progress = Math.min((now - start) / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3);
    el.textContent = Math.floor(eased * target).toLocaleString('id-ID');
    if(progress < 1){ requestAnimationFrame(tick); }
    else{ el.textContent = target.toLocaleString('id-ID'); }
  }
  requestAnimationFrame(tick);
}

/* =========================================================
   DATA: 21 Desa Kecamatan Kaligesing, Purworejo
   ========================================================= */
const desaKaligesing = [
  "Somongari","Jelok","Hardimulyo","Kaligono","Kaligesing","Donorejo","Tlogoguwo",
  "Tawangsari","Pucungroto","Pandanrejo","Ngadirejo","Kedunggubah","Ngaran","Sudoroto",
  "Hulosobo","Sumowono","Gunungsari","Cengkawakrejo","Mtugel","Polowangan","Katerban"
];

const desaSelect = document.getElementById('desa');
desaKaligesing.forEach(d=>{
  const opt = document.createElement('option');
  opt.value = d; opt.textContent = d;
  desaSelect.appendChild(opt);
});

const villageGrid = document.getElementById('villageGrid');
desaKaligesing.forEach((d, i)=>{
  const chip = document.createElement('div');
  chip.className = 'tag-chip bg-white/10 hover:bg-padi-400 hover:text-leaf-900 border border-white/15 rounded-xl px-2 py-2.5 text-center cursor-pointer';
  chip.innerHTML = `<p class="text-[11px] sm:text-xs font-semibold text-white/95 hover:text-leaf-900 truncate">${d}</p>`;
  chip.addEventListener('click', ()=>{
    desaSelect.value = d;
    scrollToId('kalkulator');
    showToast(`Desa ${d} dipilih untuk kalkulator pupuk`);
  });
  villageGrid.appendChild(chip);
});

/* =========================================================
   FITUR: Kalkulator Pupuk (dosis per hektar, kg/ha)
   ========================================================= */
const fertilizerData = {
  padi:   { label:"Padi",   emoji:"🌾", urea:250, sp36:100, kcl:100, npk:300,
            tips:"Aplikasikan Urea secara bertahap (3 kali: dasar, anakan, primordia) untuk hasil optimal. SP-36 & sebagian KCl diberikan sebagai pupuk dasar sebelum tanam." },
  jagung: { label:"Jagung", emoji:"🌽", urea:300, sp36:150, kcl:100, npk:250,
            tips:"Berikan Urea dalam 2 tahap: 1/3 saat tanam, 2/3 saat tanaman berumur 30 hari. SP-36 & KCl diberikan penuh sebagai pupuk dasar." },
  cabai:  { label:"Cabai",  emoji:"🌶️", urea:200, sp36:200, kcl:200, npk:400,
            tips:"Kombinasikan pemupukan dasar dengan pupuk susulan setiap 2 minggu. Cabai sangat responsif terhadap KCl untuk kualitas buah." },
  durian: { label:"Durian", emoji:"🥭", urea:150, sp36:100, kcl:150, npk:300,
            tips:"Dosis dihitung per hektar area tajuk produktif. Berikan pupuk 2 kali setahun: awal musim hujan & setelah panen, ditabur melingkar di bawah tajuk." },
  manggis:{ label:"Manggis",emoji:"🫐", urea:100, sp36:75,  kcl:125, npk:250,
            tips:"Manggis tumbuh lambat dan sensitif overdosis — sebarkan dosis dalam 2-3 kali aplikasi per tahun, hindari kontak langsung dengan batang." }
};

const fertilizerForm = document.getElementById('fertilizerForm');
const resultEmpty = document.getElementById('resultEmpty');
const resultBox = document.getElementById('resultBox');
const luasError = document.getElementById('luasError');
const komoditasError = document.getElementById('komoditasError');
const desaError = document.getElementById('desaError');
const komoditasEl = document.getElementById('komoditas');
const desaEl = document.getElementById('desa');
const luasEl = document.getElementById('luasLahan');

function clearFieldError(el, errorEl){
  el.classList.remove('field-invalid');
  errorEl.classList.add('hidden');
}
function setFieldError(el, errorEl){
  el.classList.add('field-invalid', 'shake');
  errorEl.classList.remove('hidden');
  setTimeout(()=> el.classList.remove('shake'), 400);
}

// Bersihkan status error saat pengguna mulai mengisi ulang
[komoditasEl, desaEl, luasEl].forEach((el, i)=>{
  const errs = [komoditasError, desaError, luasError];
  el.addEventListener('input', ()=> clearFieldError(el, errs[i]));
  el.addEventListener('change', ()=> clearFieldError(el, errs[i]));
});

fertilizerForm.addEventListener('submit', function(e){
  e.preventDefault();
  try{
    const komoditasVal = komoditasEl.value;
    const desaVal = desaEl.value;
    // Dukung input dengan koma (format Indonesia) maupun titik
    const rawLuas = (luasEl.value || '').trim().replace(/\./g, m => m).replace(',', '.');
    const luasVal = parseFloat(rawLuas);
    const satuanVal = document.getElementById('satuanLuas').value;

    let hasError = false;
    if(!komoditasVal){ setFieldError(komoditasEl, komoditasError); hasError = true; } else { clearFieldError(komoditasEl, komoditasError); }
    if(!desaVal){ setFieldError(desaEl, desaError); hasError = true; } else { clearFieldError(desaEl, desaError); }
    if(!luasVal || isNaN(luasVal) || luasVal <= 0){ setFieldError(luasEl, luasError); hasError = true; } else { clearFieldError(luasEl, luasError); }

    if(hasError){
      showToast('Lengkapi semua kolom yang ditandai merah', true);
      return;
    }

    // Konversi ke hektar
    const luasHa = satuanVal === 'm2' ? luasVal / 10000 : luasVal;
    const data = fertilizerData[komoditasVal];
    if(!data){ showToast('Komoditas tidak dikenali, silakan pilih ulang', true); return; }

    const doses = {
      Urea: data.urea * luasHa,
      'SP-36': data.sp36 * luasHa,
      KCl: data.kcl * luasHa,
      NPK: data.npk * luasHa
    };

    renderResult(data, desaVal, luasVal, satuanVal, luasHa, doses);
  }catch(err){
    console.error('Kalkulator error:', err);
    showToast('Terjadi kesalahan saat menghitung, silakan coba lagi', true);
  }
});

function renderResult(data, desa, luasVal, satuan, luasHa, doses){
  resultEmpty.classList.add('hidden');
  resultBox.classList.remove('hidden');

  document.getElementById('resSummaryTitle').textContent = `${data.emoji} ${data.label} — Desa ${desa}`;
  document.getElementById('resSummarySub').textContent =
    `Luas lahan: ${luasVal.toLocaleString('id-ID')} ${satuan === 'm2' ? 'm²' : 'ha'} (± ${luasHa.toLocaleString('id-ID',{maximumFractionDigits:3})} ha)`;

  const icons = { Urea:'fa-flask', 'SP-36':'fa-mortar-pestle', KCl:'fa-jar', NPK:'fa-seedling' };
  const colors = {
    Urea:'from-leaf-600 to-leaf-500', 'SP-36':'from-padi-500 to-padi-400',
    KCl:'from-stone-600 to-stone-500', NPK:'from-leaf-700 to-leaf-600'
  };

  const grid = document.getElementById('resultGrid');
  grid.innerHTML = '';
  Object.entries(doses).forEach(([name, val])=>{
    const card = document.createElement('div');
    card.className = 'card-lift bg-white border border-stone-100 rounded-2xl p-5 flex items-center gap-4';
    card.innerHTML = `
      <div class="w-12 h-12 rounded-xl bg-gradient-to-br ${colors[name]} text-white flex items-center justify-center text-lg shrink-0">
        <i class="fa-solid ${icons[name]}"></i>
      </div>
      <div>
        <p class="text-xs font-semibold text-stone-500">Pupuk ${name}</p>
        <p class="font-display font-extrabold text-xl text-stone-800 mt-0.5"><span class="dose-count" data-target="${val.toFixed(1)}">0</span> kg</p>
      </div>`;
    grid.appendChild(card);
  });

  document.getElementById('resultTipText').innerHTML = `<strong>Tips aplikasi:</strong> ${data.tips}`;

  // animasi angka dosis
  document.querySelectorAll('.dose-count').forEach(el=>{
    const target = parseFloat(el.getAttribute('data-target'));
    const start = performance.now();
    const duration = 900;
    function tick(now){
      const p = Math.min((now-start)/duration, 1);
      const eased = 1 - Math.pow(1-p, 3);
      el.textContent = (eased*target).toFixed(1);
      if(p<1) requestAnimationFrame(tick);
      else el.textContent = target.toFixed(1);
    }
    requestAnimationFrame(tick);
  });

  resultBox.scrollIntoView({ behavior:'smooth', block:'nearest' });
  showToast('Rekomendasi dosis pupuk berhasil dihitung');
}

/* =========================================================
   WIDGET: Cuaca (Open-Meteo — tanpa API key, real fetch)
   Koordinat Purworejo (pusat kabupaten): -7.7191, 109.9721
   ========================================================= */
const PURWOREJO_LAT = -7.7191;
const PURWOREJO_LON = 109.9721;

const weatherCodeMap = {
  0:{ text:'Cerah', icon:'fa-sun' }, 1:{ text:'Cerah Berawan', icon:'fa-cloud-sun' },
  2:{ text:'Berawan Sebagian', icon:'fa-cloud-sun' }, 3:{ text:'Berawan Penuh', icon:'fa-cloud' },
  45:{ text:'Berkabut', icon:'fa-smog' }, 48:{ text:'Kabut Beku', icon:'fa-smog' },
  51:{ text:'Gerimis Ringan', icon:'fa-cloud-rain' }, 53:{ text:'Gerimis Sedang', icon:'fa-cloud-rain' },
  55:{ text:'Gerimis Lebat', icon:'fa-cloud-rain' }, 61:{ text:'Hujan Ringan', icon:'fa-cloud-showers-heavy' },
  63:{ text:'Hujan Sedang', icon:'fa-cloud-showers-heavy' }, 65:{ text:'Hujan Lebat', icon:'fa-cloud-showers-heavy' },
  80:{ text:'Hujan Lokal', icon:'fa-cloud-showers-heavy' }, 95:{ text:'Badai Petir', icon:'fa-cloud-bolt' }
};

async function loadWeather(){
  const loadingEl = document.getElementById('weatherLoading');
  const contentEl = document.getElementById('weatherContent');
  const refreshBtn = document.getElementById('weatherRefresh');
  loadingEl.classList.remove('hidden');
  contentEl.classList.add('hidden');
  refreshBtn.querySelector('i').classList.add('fa-spin');

  try{
    // Real API call — Open-Meteo (gratis, tanpa API key)
    const url = `https://api.open-meteo.com/v1/forecast?latitude=${PURWOREJO_LAT}&longitude=${PURWOREJO_LON}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&daily=precipitation_probability_max&timezone=Asia%2FJakarta`;
    const res = await fetch(url);
    if(!res.ok) throw new Error('Gagal mengambil data cuaca');
    const json = await res.json();
    renderWeather({
      temp: Math.round(json.current.temperature_2m),
      humidity: Math.round(json.current.relative_humidity_2m),
      wind: Math.round(json.current.wind_speed_10m),
      rainChance: json.daily?.precipitation_probability_max?.[0] ?? '—',
      code: json.current.weather_code
    });
  }catch(err){
    // Fallback: data simulasi jika fetch gagal (mis. tanpa koneksi internet)
    console.warn('Weather API fallback:', err.message);
    renderWeather({ temp:28, humidity:78, wind:9, rainChance:62, code:2, simulated:true });
  }finally{
    refreshBtn.querySelector('i').classList.remove('fa-spin');
  }
}

function renderWeather(data){
  const loadingEl = document.getElementById('weatherLoading');
  const contentEl = document.getElementById('weatherContent');
  const w = weatherCodeMap[data.code] || { text:'Berawan', icon:'fa-cloud' };

  contentEl.innerHTML = `
    <div class="flex items-end gap-2 mb-5">
      <span class="font-display font-extrabold text-5xl">${data.temp}°</span>
      <div class="mb-2">
        <p class="text-sm font-semibold flex items-center gap-1.5"><i class="fa-solid ${w.icon}"></i> ${w.text}</p>
        ${data.simulated ? '<p class="text-[10px] text-leaf-100/70 mt-0.5">*data simulasi (offline)</p>' : '<p class="text-[10px] text-leaf-100/70 mt-0.5">Sumber: Open-Meteo</p>'}
      </div>
    </div>
    <div class="grid grid-cols-3 gap-3 mb-5">
      <div class="bg-white/10 rounded-xl p-3 text-center">
        <p class="text-[11px] text-leaf-100/70 font-medium">Kelembapan</p>
        <p class="font-bold text-sm mt-0.5">${data.humidity}%</p>
      </div>
      <div class="bg-white/10 rounded-xl p-3 text-center">
        <p class="text-[11px] text-leaf-100/70 font-medium">Angin</p>
        <p class="font-bold text-sm mt-0.5">${data.wind} km/j</p>
      </div>
      <div class="bg-white/10 rounded-xl p-3 text-center">
        <p class="text-[11px] text-leaf-100/70 font-medium">Peluang Hujan</p>
        <p class="font-bold text-sm mt-0.5">${data.rainChance}%</p>
      </div>
    </div>
    <div class="flex items-center gap-2 bg-padi-400/15 border border-padi-400/30 rounded-xl px-3 py-2.5">
      <i class="fa-solid fa-triangle-exclamation text-padi-300"></i>
      <p class="text-xs text-padi-100 font-medium">${data.rainChance > 50 ? 'Peluang hujan tinggi — hindari pemupukan sore ini.' : 'Kondisi cukup mendukung untuk aktivitas lapangan.'}</p>
    </div>
  `;
  loadingEl.classList.add('hidden');
  contentEl.classList.remove('hidden');
}

/* =========================================================
   WIDGET: Berita Pertanian (struktur fetch + skeleton loading)
   Catatan integrasi: ganti fetchNewsData() dengan pemanggilan
   nyata ke NewsAPI / RSS2JSON, contoh:
   fetch(`https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(RSS_URL)}`)
   ========================================================= */
const newsContainer = document.getElementById('newsContainer');

const sampleNews = [
  { title:"Kementan Dorong Percepatan Tanam Padi Musim Kemarau di Jawa Tengah", source:"Kementerian Pertanian", time:"2 jam lalu", tag:"Kebijakan", url:"https://www.pertanian.go.id/" },
  { title:"Harga Pupuk Bersubsidi 2026: Ini Rincian Alokasi untuk Petani", source:"Antara News", time:"5 jam lalu", tag:"Ekonomi", url:"https://www.antaranews.com/pertanian" },
  { title:"Tips Mengatasi Hama Penggerek Batang pada Tanaman Jagung", source:"Cybex Pertanian", time:"1 hari lalu", tag:"Teknis", url:"https://cybex.pertanian.go.id/" },
  { title:"Durian Jadi Komoditas Unggulan Wilayah Perbukitan Jawa Tengah", source:"Tribun Jateng", time:"1 hari lalu", tag:"Komoditas", url:"https://jateng.tribunnews.com/" },
  { title:"BMKG: Waspada Pancaroba, Petani Diminta Atur Ulang Jadwal Tanam", source:"BMKG", time:"2 hari lalu", tag:"Cuaca", url:"https://www.bmkg.go.id/" },
  { title:"Inovasi Pupuk Organik Cair Tingkatkan Produktivitas Lahan Kering", source:"Kompas", time:"3 hari lalu", tag:"Inovasi", url:"https://www.kompas.com/tag/pupuk-organik" }
];
// Catatan: judul di atas adalah CONTOH TAMPILAN (bukan artikel sungguhan) selama belum
// disambungkan ke API berita nyata — lihat fetchNewsData() untuk titik integrasi.
// url pada tiap item mengarah ke situs sumber resminya secara langsung.

function newsSkeletonCard(){
  return `<div class="bg-white border border-stone-100 rounded-2xl p-5">
    <div class="skeleton h-3 w-16 rounded-full mb-3"></div>
    <div class="skeleton h-4 w-full rounded mb-2"></div>
    <div class="skeleton h-4 w-3/4 rounded mb-4"></div>
    <div class="skeleton h-3 w-1/2 rounded"></div>
  </div>`;
}

async function fetchNewsData(){
  // Simulasi latency jaringan (ganti dengan fetch API/RSS sungguhan bila tersedia)
  await new Promise(resolve => setTimeout(resolve, 1100));
  return sampleNews;
}

async function loadNews(){
  newsContainer.innerHTML = Array(4).fill(newsSkeletonCard()).join('');
  try{
    const items = await fetchNewsData();
    renderNews(items);
  }catch(err){
    newsContainer.innerHTML = `<div class="sm:col-span-2 text-center py-8 text-stone-400 text-sm">
      <i class="fa-solid fa-triangle-exclamation mb-2 text-lg block"></i> Gagal memuat berita. Coba muat ulang.
    </div>`;
  }
}

function renderNews(items){
  const tagColors = {
    Kebijakan:'bg-leaf-100 text-leaf-700', Ekonomi:'bg-padi-100 text-padi-700',
    Teknis:'bg-blue-100 text-blue-700', Komoditas:'bg-orange-100 text-orange-700',
    Cuaca:'bg-sky-100 text-sky-700', Inovasi:'bg-purple-100 text-purple-700'
  };
  newsContainer.innerHTML = items.map(n => `
    <a href="${n.url}" target="_blank" rel="noopener noreferrer" class="news-card card-lift bg-white border border-stone-100 rounded-2xl p-5">
      <div class="flex items-center justify-between mb-3">
        <span class="inline-block text-[10px] font-bold px-2.5 py-1 rounded-full ${tagColors[n.tag] || 'bg-stone-100 text-stone-600'}">${n.tag}</span>
        <i class="fa-solid fa-arrow-up-right-from-square text-stone-300 text-xs"></i>
      </div>
      <h4 class="font-display font-bold text-sm text-stone-800 leading-snug mb-3">${n.title}</h4>
      <div class="flex items-center justify-between text-xs text-stone-400">
        <span><i class="fa-solid fa-newspaper mr-1"></i>${n.source}</span>
        <span>${n.time}</span>
      </div>
    </a>
  `).join('');
}

// Init widgets — ditunda sedikit agar tidak bersaing dengan first paint (lebih ringan)
function initWidgets(){ loadWeather(); loadNews(); }
if('requestIdleCallback' in window){
  requestIdleCallback(initWidgets, { timeout: 1500 });
}else{
  setTimeout(initWidgets, 200);
}

/* =========================================================
   FITUR: Asisten AI (Sobat AI) — simulasi client-side
   Gaya bahasa: ramah, profesional, solutif, runtut, scannable
   ========================================================= */
const chatWindow = document.getElementById('chatWindow');
const chatToggleIcon = document.getElementById('chatToggleIcon');
const chatBadge = document.getElementById('chatBadge');
const chatMessages = document.getElementById('chatMessages');
const chatForm = document.getElementById('chatForm');
const chatInput = document.getElementById('chatInput');
const chatSuggestions = document.getElementById('chatSuggestions');

let chatIsOpen = false;
let chatStarted = false;
let apiHintShown = false;

const settingsPanel = document.getElementById('settingsPanel');
const apiProviderEl = document.getElementById('apiProvider');
const apiKeyInputEl = document.getElementById('apiKeyInput');

function toggleSettings(){
  settingsPanel.classList.toggle('hidden');
}
function getApiSettings(){
  try{
    const raw = localStorage.getItem('sobatTaniApiSettings');
    return raw ? JSON.parse(raw) : null;
  }catch(e){ return null; }
}
function saveApiSettings(){
  const provider = apiProviderEl.value;
  const key = apiKeyInputEl.value.trim();
  if(provider && !key){
    showToast('Masukkan API key terlebih dahulu', true);
    return;
  }
  if(!provider){
    localStorage.removeItem('sobatTaniApiSettings');
    showToast('Mode dasar diaktifkan');
  }else{
    localStorage.setItem('sobatTaniApiSettings', JSON.stringify({ provider, key }));
    showToast('Pengaturan API tersimpan di perangkat ini');
  }
  settingsPanel.classList.add('hidden');
}
function clearApiSettings(){
  localStorage.removeItem('sobatTaniApiSettings');
  apiProviderEl.value = '';
  apiKeyInputEl.value = '';
  showToast('Pengaturan API dihapus');
  settingsPanel.classList.add('hidden');
}
// Muat pengaturan tersimpan ke form saat chat dibuka
(function initApiSettingsUI(){
  const s = getApiSettings();
  if(s){ apiProviderEl.value = s.provider || ''; apiKeyInputEl.value = s.key || ''; }
})();

function toggleChat(force){
  chatIsOpen = typeof force === 'boolean' ? force : !chatIsOpen;
  chatWindow.classList.toggle('hidden', !chatIsOpen);
  chatToggleIcon.className = chatIsOpen ? 'fa-solid fa-xmark' : 'fa-solid fa-comment-dots';
  if(chatIsOpen){
    chatBadge.classList.add('hidden');
    if(!chatStarted){ startChat(); }
    chatInput.focus();
  }
}

function startChat(){
  chatStarted = true;
  addBotMessage(
    `Halo, Sobat Tani di sini! 👋\n\nSaya siap membantu seputar:\n- Perhitungan dosis pupuk\n- Info cuaca & waktu tanam\n- Penanganan hama/penyakit\n- Info harga hasil panen\n\nAda yang bisa saya bantu hari ini?`
  );
  renderSuggestions(["Cara pakai kalkulator pupuk", "Cuaca hari ini gimana?", "Cabai kena hama, harus apa?"]);
}

function renderSuggestions(list){
  chatSuggestions.innerHTML = list.map(s => `<button class="suggestion-chip tag-chip whitespace-nowrap bg-leaf-50 hover:bg-leaf-100 text-leaf-700 text-xs font-semibold px-3.5 py-2 rounded-full border border-leaf-100">${s}</button>`).join('');
  chatSuggestions.querySelectorAll('.suggestion-chip').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      chatInput.value = btn.textContent;
      chatForm.dispatchEvent(new Event('submit'));
    });
  });
}

function addUserMessage(text){
  const div = document.createElement('div');
  div.className = 'msg-in flex justify-end';
  div.innerHTML = `<div class="bg-leaf-700 text-white text-sm rounded-2xl rounded-br-md px-4 py-2.5 max-w-[80%] leading-relaxed">${escapeHtml(text)}</div>`;
  chatMessages.appendChild(div);
  chatMessages.scrollTop = chatMessages.scrollHeight;
}

function addBotMessage(text){
  const div = document.createElement('div');
  div.className = 'msg-in flex items-start gap-2.5';
  div.innerHTML = `
    <div class="w-8 h-8 rounded-full bg-leaf-700 text-padi-400 flex items-center justify-center text-xs shrink-0 mt-0.5"><i class="fa-solid fa-robot"></i></div>
    <div class="bg-white border border-stone-100 text-stone-700 text-sm rounded-2xl rounded-tl-md px-4 py-3 max-w-[82%] leading-relaxed shadow-sm">${formatBotText(text)}</div>
  `;
  chatMessages.appendChild(div);
  chatMessages.scrollTop = chatMessages.scrollHeight;
}

function showTypingIndicator(){
  const div = document.createElement('div');
  div.id = 'typingIndicator';
  div.className = 'msg-in flex items-start gap-2.5';
  div.innerHTML = `
    <div class="w-8 h-8 rounded-full bg-leaf-700 text-padi-400 flex items-center justify-center text-xs shrink-0"><i class="fa-solid fa-robot"></i></div>
    <div class="bg-white border border-stone-100 rounded-2xl rounded-tl-md px-4 py-3.5 flex gap-1.5 items-center shadow-sm">
      <span class="typing-dot w-1.5 h-1.5 bg-stone-400 rounded-full"></span>
      <span class="typing-dot w-1.5 h-1.5 bg-stone-400 rounded-full"></span>
      <span class="typing-dot w-1.5 h-1.5 bg-stone-400 rounded-full"></span>
    </div>`;
  chatMessages.appendChild(div);
  chatMessages.scrollTop = chatMessages.scrollHeight;
}
function removeTypingIndicator(){
  const el = document.getElementById('typingIndicator');
  if(el) el.remove();
}

// Sederhana: markdown ringan (bold **teks**, list "- ", newline) -> HTML, scannable ala Gemini
function formatBotText(text){
  const escaped = escapeHtml(text);
  const withBold = escaped.replace(/\*\*(.+?)\*\*/g, '<strong class="text-leaf-800">$1</strong>');
  const lines = withBold.split('\n');
  let html = ''; let inList = false;
  lines.forEach(line=>{
    if(line.trim().startsWith('- ')){
      if(!inList){ html += '<ul class="list-disc pl-4 space-y-1 my-1.5">'; inList = true; }
      html += `<li>${line.trim().slice(2)}</li>`;
    }else{
      if(inList){ html += '</ul>'; inList = false; }
      html += line.trim() === '' ? '<br>' : `<p class="${html ? 'mt-1.5' : ''}">${line}</p>`;
    }
  });
  if(inList) html += '</ul>';
  return html;
}

function escapeHtml(str){
  const div = document.createElement('div');
  div.textContent = str;
  return div.innerHTML;
}

// "Otak" respons Sobat AI — rule-based keyword matching (client-side)
function generateBotResponse(userText){
  const t = userText.toLowerCase();

  if(/(halo|hai|hi|pagi|siang|sore|malam)/.test(t)){
    return `Halo juga! 😊 Senang bisa membantu.\n\nSilakan sampaikan kendala atau pertanyaan pertanian Anda — saya akan bantu carikan solusi yang paling sesuai.`;
  }
  if(/(pupuk|dosis|urea|npk|kcl|sp-?36|sp36)/.test(t)){
    return `Untuk kebutuhan pupuk, berikut cara tercepatnya:\n\n- Buka bagian **Kalkulator Pupuk** di halaman ini\n- Pilih komoditas (padi, jagung, cabai, durian, atau manggis)\n- Masukkan desa dan luas lahan Anda\n- Klik **Hitung Dosis Pupuk**\n\nSistem akan menampilkan rekomendasi Urea, SP-36, KCl, dan NPK secara instan sesuai luas lahan Anda. Mau saya arahkan ke sana sekarang?`;
  }
  if(/(cuaca|hujan|panas|angin|iklim)/.test(t)){
    return `Untuk kondisi cuaca terkini Kabupaten Purworejo, saya sudah tampilkan datanya di **Widget Cuaca** pada halaman ini (klik ikon refresh untuk data terbaru).\n\nSebagai patokan umum:\n- Hindari pemupukan saat peluang hujan di atas 50%\n- Waktu terbaik semprot pestisida: pagi sebelum pukul 09.00 atau sore setelah pukul 16.00\n\nAda rencana kegiatan tanam yang ingin didiskusikan?`;
  }
  if(/(hama|penyakit|ulat|wereng|jamur|busuk|layu)/.test(t)){
    return `Saya turut prihatin dengan kendala hama/penyakit ini. Beberapa langkah awal yang bisa dicoba:\n\n- Identifikasi gejala secara spesifik (daun, batang, atau buah)\n- Isolasi tanaman terdampak agar tidak menyebar\n- Gunakan pestisida nabati sebagai langkah awal sebelum kimia\n\nUntuk diagnosis yang lebih akurat, saya sarankan menghubungi PPL (Penyuluh Pertanian Lapangan) di desa Anda. Boleh diceritakan lebih detail gejalanya?`;
  }
  if(/(harga|jual|panen|pasar)/.test(t)){
    return `Untuk harga jual hasil panen terkini, data real-time terbaik ada di:\n\n- Panel Harga Pangan Strategis (Bapanas)\n- Dinas Pertanian Kabupaten Purworejo\n- Kelompok Tani setempat\n\nSaya belum bisa menampilkan harga pasar secara langsung di sini, tapi saya bisa bantu hitung estimasi kebutuhan produksi Anda lewat Kalkulator Pupuk. Mau dicoba?`;
  }
  if(/(desa|kaligesing|wilayah)/.test(t)){
    return `Sobat Tani menjangkau seluruh **21 desa** di Kecamatan Kaligesing, Purworejo — mulai dari Somongari hingga Katerban.\n\nAnda bisa memilih desa langsung di bagian **Data Desa** atau saat mengisi Kalkulator Pupuk agar rekomendasi lebih personal. Desa mana yang ingin Anda gunakan?`;
  }
  if(/(terima kasih|makasih|thanks)/.test(t)){
    return `Sama-sama! 🙏 Senang bisa membantu. Jangan ragu kembali bertanya kapan saja — saya standby 24 jam untuk Sobat Tani.`;
  }
  if(/(siapa (kamu|anda)|kamu siapa|apa itu sobat ai|kamu bisa apa)/.test(t)){
    return `Saya **Sobat AI**, asisten digital di website Sobat Tani. 🤖\n\nSelain bantu urusan pertanian, saya juga senang diajak ngobrol topik lain — tanya saja bebas. Untuk topik umum yang kompleks, jawaban saya di mode dasar ini masih terbatas; sambungkan API key di menu ⚙️ Pengaturan bila ingin jawaban yang lebih mendalam.`;
  }
  if(/(jam berapa|tanggal berapa|hari apa|sekarang)/.test(t)){
    const now = new Date();
    const opts = { weekday:'long', year:'numeric', month:'long', day:'numeric', hour:'2-digit', minute:'2-digit' };
    return `Sekarang: **${now.toLocaleDateString('id-ID', opts)}** (waktu perangkat Anda).`;
  }
  // Coba jawab pertanyaan matematika sederhana (mis. "berapa 12*8+5")
  const mathMatch = t.match(/[-+*/().\d\s]{3,}/);
  if(/(berapa|hitung)/.test(t) && mathMatch && /[0-9]/.test(mathMatch[0]) && /[+\-*/]/.test(mathMatch[0])){
    try{
      const expr = mathMatch[0].replace(/[^-+*/().\d\s]/g, '');
      // eslint-disable-next-line no-new-func
      const result = Function(`"use strict"; return (${expr})`)();
      if(typeof result === 'number' && isFinite(result)){
        return `Hasil perhitungannya: **${result}**\n\nAda hitungan lain, atau mau saya bantu hitung kebutuhan pupuk juga?`;
      }
    }catch(e){ /* abaikan, lanjut ke fallback umum */ }
  }

  // Fallback umum — TIDAK menolak topik di luar pertanian, tetap mencoba membantu
  const genericHint = apiHintShown ? '' :
    `\n\n_Catatan: di mode dasar (tanpa API), jawaban saya untuk topik umum di luar pertanian masih sederhana. Untuk obrolan bebas yang lebih pintar, aktifkan API key Anda sendiri lewat ⚙️ di pojok kanan atas chat ini._`;
  apiHintShown = true;
  return `Pertanyaan Anda sudah saya terima: "${userText}"\n\nSaya bisa diajak diskusi topik apa saja — silakan lanjutkan, saya akan bantu semampu saya. Untuk area yang paling saya kuasai:\n- Perhitungan dosis pupuk\n- Cuaca & waktu tanam Purworejo\n- Hama, penyakit, dan info wilayah Kaligesing\n\nBoleh jelaskan sedikit lebih detail maksud pertanyaan Anda?${genericHint}`;
}

let chatHistory = []; // { role: 'user'|'assistant', content: string }

async function callRealApi(userText, settings){
  chatHistory.push({ role:'user', content:userText });
  const systemPrompt = "Kamu adalah Sobat AI, asisten ramah di website pertanian Sobat Tani (Kaligesing, Purworejo). Kamu boleh menjawab topik apa saja secara bebas, tidak hanya pertanian. Gaya bahasa: ramah, profesional, solutif, empatik, runtut, dan scannable (gunakan bullet point bila perlu). Jawab dalam Bahasa Indonesia.";

  if(settings.provider === 'anthropic'){
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method:'POST',
      headers:{
        'content-type':'application/json',
        'x-api-key': settings.key,
        'anthropic-version':'2023-06-01',
        'anthropic-dangerous-direct-browser-access':'true'
      },
      body: JSON.stringify({
        model:'claude-sonnet-4-6',
        max_tokens:1000,
        system: systemPrompt,
        messages: chatHistory
      })
    });
    if(!res.ok) throw new Error('Anthropic API error: ' + res.status);
    const data = await res.json();
    const text = (data.content || []).filter(b=>b.type==='text').map(b=>b.text).join('\n');
    chatHistory.push({ role:'assistant', content:text });
    return text;
  }

  if(settings.provider === 'openai'){
    const res = await fetch('https://api.openai.com/v1/chat/completions', {
      method:'POST',
      headers:{
        'content-type':'application/json',
        'authorization': 'Bearer ' + settings.key
      },
      body: JSON.stringify({
        model:'gpt-4o-mini',
        messages:[{ role:'system', content:systemPrompt }, ...chatHistory],
        max_tokens:1000
      })
    });
    if(!res.ok) throw new Error('OpenAI API error: ' + res.status);
    const data = await res.json();
    const text = data.choices?.[0]?.message?.content || '';
    chatHistory.push({ role:'assistant', content:text });
    return text;
  }

  throw new Error('Provider tidak dikenali');
}

chatForm.addEventListener('submit', function(e){
  e.preventDefault();
  const text = chatInput.value.trim();
  if(!text) return;
  addUserMessage(text);
  chatInput.value = '';
  chatSuggestions.innerHTML = '';
  showTypingIndicator();

  const settings = getApiSettings();

  if(settings && settings.provider && settings.key){
    callRealApi(text, settings)
      .then(reply=>{
        removeTypingIndicator();
        addBotMessage(reply || 'Maaf, saya tidak menerima jawaban dari API. Coba lagi ya.');
      })
      .catch(err=>{
        console.error('Chat API error:', err);
        removeTypingIndicator();
        addBotMessage(`Maaf, panggilan API gagal (${err.message}). Sementara saya jawab pakai mode dasar dulu ya:\n\n` + generateBotResponse(text));
      });
    return;
  }

  const delay = 500 + Math.random() * 600;
  setTimeout(()=>{
    removeTypingIndicator();
    addBotMessage(generateBotResponse(text));
  }, delay);
});

/* ---------- Toast helper ---------- */
let toastTimeout;
function showToast(text, isError){
  const toast = document.getElementById('toast');
  const toastText = document.getElementById('toastText');
  toastText.textContent = text;
  toast.querySelector('i').className = isError ? 'fa-solid fa-circle-exclamation text-red-400' : 'fa-solid fa-circle-check text-padi-400';
  toast.classList.remove('hidden');
  clearTimeout(toastTimeout);
  toastTimeout = setTimeout(()=> toast.classList.add('hidden'), 3200);
}
</script>
</body>
</html>
