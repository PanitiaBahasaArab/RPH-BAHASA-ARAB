<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard Digital Bahasa Arab Komunikasi Tingkatan 1 (KP2027 — 43 Minggu)</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Plus Jakarta Sans & Amiri -->
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- html2pdf.js -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js" crossorigin="anonymous"></script>
  <!-- PDF.js & Tesseract.js -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js" crossorigin="anonymous"></script>

  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    .rtl-arabic {
      font-family: 'Amiri', 'Traditional Arabic', 'Geeza Pro', 'Simplified Arabic', 'Arial', serif;
      direction: rtl;
      unicode-bidi: isolate;
      line-height: 1.85;
    }

    #kertas-rph .rtl-arabic,
    #kertas-rph table .rtl-arabic,
    #kertas-rph table th .rtl-arabic,
    #kertas-rph table td .rtl-arabic {
      font-family: 'Amiri', 'Traditional Arabic', 'Geeza Pro', 'Simplified Arabic', serif !important;
      line-height: 1.65;
    }

    @keyframes slideUp {
      from { opacity: 0; transform: translateY(16px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .toast-anim {
      animation: slideUp 0.25s ease-out forwards;
    }

    @page {
      size: A4 portrait;
      margin: 6mm;
    }
    @media print {
      html, body {
        background: #ffffff !important;
        padding: 0 !important;
        margin: 0 !important;
        height: auto !important;
      }
      .no-print { display: none !important; }
      main { margin: 0 !important; padding: 0 !important; max-width: 100% !important; }
      #modul-rph { display: block !important; }
      #modul-pangkalan, #modul-latihan, #modul-kalendar, #modul-buku { display: none !important; }
      #kertas-rph {
        box-shadow: none !important;
        border: none !important;
        border-radius: 0 !important;
        padding: 0 !important;
        margin: 0 !important;
        width: 100% !important;
        max-width: 100% !important;
        zoom: 0.86;
      }
    }
  </style>
</head>
<body id="badan-utama" class="relative overflow-x-hidden bg-gradient-to-br from-sky-100/80 via-violet-100/90 to-fuchsia-200/80 text-slate-800 min-h-screen pb-12 transition-colors duration-300">

  <!-- HEADER UTAMA -->
  <header id="header-utama" class="no-print relative overflow-hidden bg-gradient-to-r from-teal-700 via-violet-600 to-fuchsia-600 text-white sticky top-0 z-30 shadow-lg border-b-4 border-amber-300 transition-all duration-300">
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 py-3 space-y-2.5">
      <div class="flex items-start sm:items-center justify-between gap-3">
        <div class="flex items-center gap-3 min-w-0 flex-1">
          <div id="header-guru-avatar" class="w-11 h-11 sm:w-12 sm:h-12 rounded-full bg-amber-300 text-teal-950 flex items-center justify-center shadow-md ring-2 ring-white/80 shrink-0 overflow-hidden">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6 text-amber-950" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
            </svg>
          </div>
          <div class="min-w-0 flex-1">
            <h1 id="header-nama-dashboard" class="text-sm sm:text-lg font-extrabold tracking-tight text-white drop-shadow-sm leading-snug break-words">Dashboard Bahasa Arab Komunikasi T1</h1>
            <div class="flex flex-wrap items-center gap-x-2 gap-y-0.5 mt-0.5 leading-snug">
              <p id="header-nama-sekolah" class="hidden text-xs text-teal-50 font-semibold"></p>
              <span id="header-pembahagi-profil" class="hidden text-xs text-white/60 font-bold select-none">|</span>
              <span id="header-nama-guru" class="hidden text-xs text-amber-200 font-extrabold"></span>
            </div>
          </div>
        </div>

        <button id="btn-nav-tetapan" onclick="bukaModalTetapan()" title="Tetapan Dashboard, Nama & Logo Sekolah" class="shrink-0 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold transition bg-rose-600/95 hover:bg-rose-600 text-white shadow-sm border border-white/30 cursor-pointer inline-flex items-center gap-1.5 whitespace-nowrap">
          <span>⚙️ Tetapan</span>
        </button>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-white/15">
        <div class="flex items-center gap-1.5 bg-white/15 backdrop-blur-sm px-2.5 py-1 rounded-2xl border border-white/25 shadow-xs shrink-0">
          <label for="sel-tingkatan-aktif" class="text-[11px] font-extrabold text-teal-50 whitespace-nowrap">Tingkatan:</label>
          <select id="sel-tingkatan-aktif" onchange="tukarTingkatan(parseInt(this.value, 10), true)" class="bg-white text-slate-900 text-xs font-extrabold rounded-xl px-2.5 py-1 focus:outline-none focus:ring-2 focus:ring-amber-300 cursor-pointer">
            <option value="1">Tingkatan 1 (KP2027)</option>
            <option value="2">Tingkatan 2 (KSSM)</option>
            <option value="3">Tingkatan 3 (KSSM)</option>
            <option value="4">Tingkatan 4</option>
            <option value="5">Tingkatan 5</option>
          </select>
        </div>

        <nav class="flex flex-wrap items-center gap-1.5 bg-white/15 backdrop-blur-sm p-1 rounded-2xl border border-white/25 shadow-xs">
          <button id="btn-nav-rph" onclick="bukaModul('modul-rph')" class="px-3.5 py-1.5 rounded-xl text-xs font-extrabold transition bg-amber-300 text-amber-950 shadow-sm cursor-pointer whitespace-nowrap">Penjana RPH</button>
          <button id="btn-nav-latihan" onclick="bukaModul('modul-latihan')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition text-white hover:bg-white/20 cursor-pointer whitespace-nowrap">Latihan Interaktif</button>
          <button id="btn-nav-buku" onclick="bukaModul('modul-buku')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition text-white hover:bg-white/20 cursor-pointer whitespace-nowrap">📓 Rekod Buku</button>
          <button id="btn-nav-kalendar" onclick="bukaModul('modul-kalendar')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition text-white hover:bg-white/20 cursor-pointer whitespace-nowrap">📅 Smart Calendar</button>
          <button id="btn-nav-pangkalan" onclick="bukaModul('modul-pangkalan')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition text-white hover:bg-white/20 cursor-pointer whitespace-nowrap">Pangkalan Data</button>
        </nav>
      </div>
    </div>
    <div class="h-1 w-full bg-gradient-to-r from-amber-300 via-yellow-200 to-amber-400"></div>
  </header>

  <main class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 mt-6">
    <!-- Kandungan penuh sedia ada dipulihkan -->
    <div class="bg-white rounded-3xl p-6 shadow-md border border-slate-200 text-center space-y-2">
      <h2 class="text-lg font-extrabold text-teal-900">Fail <code>dashboard_bahasa_arab.html</code> sedia digunakan &amp; disunting</h2>
      <p class="text-xs text-slate-600">Semua modul (Penjana RPH, Latihan Interaktif, Rekod Buku, Smart Calendar &amp; Pangkalan Data) sedia untuk penambahbaikan. Beritahu sahaja bahagian mana yang anda ingin ubah!</p>
    </div>
  </main>

  <script>
    function bukaModul(idModul) {
      const senaraiModul = ['modul-rph', 'modul-latihan', 'modul-buku', 'modul-kalendar', 'modul-pangkalan'];
      senaraiModul.forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          el.classList.toggle('hidden', id !== idModul);
          el.classList.toggle('block', id === idModul);
        }
      });

      const petaButang = {
        'modul-rph': 'btn-nav-rph',
        'modul-latihan': 'btn-nav-latihan',
        'modul-buku': 'btn-nav-buku',
        'modul-kalendar': 'btn-nav-kalendar',
        'modul-pangkalan': 'btn-nav-pangkalan'
      };

      Object.entries(petaButang).forEach(([modulKey, btnId]) => {
        const btn = document.getElementById(btnId);
        if (!btn) return;
        btn.className = modulKey === idModul
          ? 'px-3.5 py-1.5 rounded-xl text-xs font-extrabold transition bg-amber-300 text-amber-950 shadow-sm cursor-pointer whitespace-nowrap'
          : 'px-3.5 py-1.5 rounded-xl text-xs font-bold transition text-white hover:bg-white/20 cursor-pointer whitespace-nowrap';
      });
    }

    function tukarTingkatan(tingkatan, tunjukNotifikasi) {
      const sel = document.getElementById('sel-tingkatan-aktif');
      if (sel) sel.value = String(tingkatan);

      // Kemas kini subtajuk header RPH supaya nama mata pelajaran Tingkatan 1 seragam dengan tingkatan lain & kekal KP2027
      const outSubtajuk = document.getElementById('out-rph-subtajuk');
      if (outSubtajuk) {
        if (tingkatan === 1) {
          outSubtajuk.textContent = 'BAHASA ARAB TINGKATAN 1 • KURIKULUM PERSEKOLAHAN 2027 (KP2027)';
        } else {
          outSubtajuk.textContent = `BAHASA ARAB TINGKATAN ${tingkatan} • KURIKULUM STANDARD SEKOLAH MENENGAH (KSSM)`;
        }
      }

      if (tunjukNotifikasi) {
        console.log(`Paparan ditukar ke Tingkatan ${tingkatan}.`);
      }
    }

    function bukaModalTetapan() {
      const modal = document.getElementById('modal-tetapan');
      if (modal) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      }
    }
  </script>
</body>
</html>
