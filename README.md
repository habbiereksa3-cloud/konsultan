<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stratagem — Konsultan Strategi & Bisnis</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://code.iconify.design/3/3.1.0/iconify.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=Inter:wght@200;300;400;500&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            emerald: { 850: '#064E3B', 900: '#022c22', 950: '#011e17' },
            stone: { 50: '#FDFCF8', 900: '#1c1917' },
            gold: { 400: '#D4AF37', 500: '#C5A028' }
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Cormorant Garamond', 'serif']
          }
        }
      }
    }
  </script>
  <style>
    html { scroll-behavior: smooth; }
    .dot-pattern {
      background-image: radial-gradient(circle at 2px 2px, rgba(255,255,255,0.15) 1px, transparent 0);
      background-size: 32px 32px;
    }
    .hero-gradient {
      background: linear-gradient(to left, rgba(2,44,34,0.5), transparent);
    }
    .card-shadow { box-shadow: 0 2px 20px rgba(0,0,0,0.02); }
    .card-shadow-hover { box-shadow: 0 10px 40px rgba(0,0,0,0.06); }
    .stat-glow { box-shadow: 0 0 30px rgba(212,175,55,0.15); }
    .fade-mask {
      mask-image: linear-gradient(to bottom, transparent, black 10%, black 90%, transparent);
      -webkit-mask-image: linear-gradient(to bottom, transparent, black 10%, black 90%, transparent);
    }
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    .float-anim { animation: float 6s ease-in-out infinite; }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .fade-in-up { animation: fadeInUp 0.8s ease-out forwards; }
    .fade-in-up-delay-1 { animation-delay: 0.15s; opacity: 0; }
    .fade-in-up-delay-2 { animation-delay: 0.3s; opacity: 0; }
    .fade-in-up-delay-3 { animation-delay: 0.45s; opacity: 0; }
    .toast {
      position: fixed; bottom: 2rem; right: 2rem; z-index: 9999;
      padding: 1rem 1.5rem; border-radius: 0.75rem;
      background: #011e17; color: #FDFCF8;
      font-size: 14px; font-weight: 500;
      transform: translateY(120%); opacity: 0;
      transition: all 0.4s cubic-bezier(0.4,0,0.2,1);
    }
    .toast.show { transform: translateY(0); opacity: 1; }
  </style>
</head>
<body class="bg-stone-50 font-sans text-stone-900 antialiased">

  <!-- Toast Notification -->
  <div id="toast" class="toast"></div>

  <!-- ===== NAVBAR ===== -->
  <nav id="navbar" class="fixed top-0 left-0 right-0 z-50 h-20 flex items-center px-6 transition-all duration-300" style="background: rgba(253,252,248,0.9); backdrop-filter: blur(12px);">
    <div class="max-w-7xl mx-auto w-full flex items-center justify-between">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-2">
        <div class="w-8 h-8 bg-emerald-950 rounded flex items-center justify-center">
          <span class="text-gold-400 font-serif text-lg font-semibold">S</span>
        </div>
        <span class="font-serif text-xl font-medium text-emerald-950 tracking-tight">Stratagem</span>
      </a>
      <!-- Desktop Menu -->
      <div class="hidden md:flex items-center gap-8">
        <a href="#layanan" class="text-sm font-medium text-stone-900 hover:text-emerald-900 transition-colors duration-300">Layanan</a>
        <a href="#tentang" class="text-sm font-medium text-stone-900 hover:text-emerald-900 transition-colors duration-300">Tentang</a>
        <a href="#proses" class="text-sm font-medium text-stone-900 hover:text-emerald-900 transition-colors duration-300">Proses</a>
        <a href="#testimoni" class="text-sm font-medium text-stone-900 hover:text-emerald-900 transition-colors duration-300">Testimoni</a>
        <a href="#faq" class="text-sm font-medium text-stone-900 hover:text-emerald-900 transition-colors duration-300">FAQ</a>
      </div>
      <!-- CTA & Mobile Toggle -->
      <div class="flex items-center gap-4">
        <a href="#kontak" class="hidden md:inline-flex items-center gap-2 px-6 py-2.5 bg-emerald-950 text-stone-50 text-sm font-medium rounded-full hover:bg-emerald-900 transition-colors duration-300" style="box-shadow: 0 0 20px rgba(1,30,23,0.15);">
          Konsultasi Gratis
          <span class="iconify" data-icon="lucide:arrow-right" data-width="16"></span>
        </a>
        <button id="mobileMenuBtn" class="md:hidden p-2 text-emerald-950">
          <span class="iconify" data-icon="lucide:menu" data-width="24"></span>
        </button>
      </div>
    </div>
  </nav>

  <!-- Mobile Menu -->
  <div id="mobileMenu" class="fixed inset-0 z-40 bg-stone-50 flex flex-col items-center justify-center gap-6 transition-all duration-500 opacity-0 pointer-events-none">
    <button id="mobileMenuClose" class="absolute top-6 right-6 p-2 text-emerald-950">
      <span class="iconify" data-icon="lucide:x" data-width="24"></span>
    </button>
    <a href="#layanan" class="mobile-link font-serif text-3xl font-light text-emerald-950 hover:text-gold-400 transition-colors">Layanan</a>
    <a href="#tentang" class="mobile-link font-serif text-3xl font-light text-emerald-950 hover:text-gold-400 transition-colors">Tentang</a>
    <a href="#proses" class="mobile-link font-serif text-3xl font-light text-emerald-950 hover:text-gold-400 transition-colors">Proses</a>
    <a href="#testimoni" class="mobile-link font-serif text-3xl font-light text-emerald-950 hover:text-gold-400 transition-colors">Testimoni</a>
    <a href="#faq" class="mobile-link font-serif text-3xl font-light text-emerald-950 hover:text-gold-400 transition-colors">FAQ</a>
    <a href="#kontak" class="mt-4 px-8 py-4 bg-emerald-950 text-stone-50 text-sm font-medium rounded-full">Konsultasi Gratis</a>
  </div>

  <!-- ===== HERO ===== -->
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden bg-emerald-950">
    <!-- Background Image -->
    <div class="absolute inset-0">
      <img src="https://picsum.photos/seed/consultant-office/1920/1080.jpg" alt="Background" class="w-full h-full object-cover opacity-40">
      <div class="absolute inset-0 hero-gradient"></div>
      <div class="absolute inset-0 dot-pattern"></div>
    </div>
    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 pt-32 pb-20 md:pt-40 md:pb-32 text-center">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold-400/30 bg-gold-400/5 mb-8 fade-in-up">
        <span class="w-2 h-2 bg-gold-400 rounded-full animate-pulse"></span>
        <span class="text-xs font-medium text-gold-400 uppercase tracking-widest">Konsultan Strategi Terpercaya</span>
      </div>
      <h1 class="font-serif text-5xl md:text-7xl lg:text-8xl font-light leading-[1.1] tracking-tight text-stone-50 mb-6 fade-in-up fade-in-up-delay-1">
        Transformasi Bisnis<br>
        <span class="text-gold-400">Dimulai di Sini</span>
      </h1>
      <p class="max-w-2xl mx-auto text-lg md:text-xl font-light text-stone-400 leading-relaxed mb-10 fade-in-up fade-in-up-delay-2">
        Kami membantu pemimpin bisnis merancang strategi yang berdampak, mengoptimalkan operasi, dan mencapai pertumbuhan yang berkelanjutan.
      </p>
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 fade-in-up fade-in-up-delay-3">
        <a href="#kontak" class="px-8 py-4 bg-stone-50 text-emerald-950 text-sm font-medium uppercase tracking-wide rounded-full hover:bg-stone-200 transition-colors duration-300" style="box-shadow: 0 0 20px rgba(255,255,255,0.1);">
          Mulai Konsultasi
        </a>
        <a href="#layanan" class="px-8 py-4 border border-stone-50/20 text-stone-50 text-sm font-medium uppercase tracking-wide rounded-full hover:bg-stone-50/5 transition-colors duration-300">
          Pelajari Layanan
        </a>
      </div>
      <!-- Stats -->
      <div class="grid grid-cols-3 gap-6 max-w-2xl mx-auto mt-20 pt-10 border-t border-white/10">
        <div>
          <p class="font-serif text-3xl md:text-4xl text-gold-400">150+</p>
          <p class="text-xs text-stone-400 mt-1 uppercase tracking-widest">Klien</p>
        </div>
        <div>
          <p class="font-serif text-3xl md:text-4xl text-gold-400">12+</p>
          <p class="text-xs text-stone-400 mt-1 uppercase tracking-widest">Tahun</p>
        </div>
        <div>
          <p class="font-serif text-3xl md:text-4xl text-gold-400">98%</p>
          <p class="text-xs text-stone-400 mt-1 uppercase tracking-widest">Kepuasan</p>
        </div>
      </div>
    </div>
    <!-- Scroll Indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 text-stone-400">
      <span class="text-[10px] uppercase tracking-widest">Scroll</span>
      <div class="w-px h-8 bg-gradient-to-b from-stone-400 to-transparent"></div>
    </div>
  </section>

  <!-- ===== TRUST BAR ===== -->
  <section class="py-16 border-b border-stone-200">
    <div class="max-w-7xl mx-auto px-6">
      <p class="text-center text-xs uppercase tracking-widest text-stone-400 mb-8">Dipercaya oleh perusahaan terkemuka</p>
      <div class="flex flex-wrap items-center justify-center gap-12 md:gap-16">
        <div class="flex items-center gap-2 text-stone-300 hover:text-stone-500 transition-colors duration-500">
          <span class="iconify" data-icon="lucide:building-2" data-width="24"></span>
          <span class="font-serif text-xl font-light">TelkomGroup</span>
        </div>
        <div class="flex items-center gap-2 text-stone-300 hover:text-stone-500 transition-colors duration-500">
          <span class="iconify" data-icon="lucide:landmark" data-width="24"></span>
          <span class="font-serif text-xl font-light">BankMandiri</span>
        </div>
        <div class="flex items-center gap-2 text-stone-300 hover:text-stone-500 transition-colors duration-500">
          <span class="iconify" data-icon="lucide:factory" data-width="24"></span>
          <span class="font-serif text-xl font-light">AstraIntl</span>
        </div>
        <div class="flex items-center gap-2 text-stone-300 hover:text-stone-500 transition-colors duration-500">
          <span class="iconify" data-icon="lucide:rocket" data-width="24"></span>
          <span class="font-serif text-xl font-light">GoTo</span>
        </div>
        <div class="flex items-center gap-2 text-stone-300 hover:text-stone-500 transition-colors duration-500">
          <span class="iconify" data-icon="lucide:gem" data-width="24"></span>
          <span class="font-serif text-xl font-light">CTCorp</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== LAYANAN ===== -->
  <section id="layanan" class="py-24 md:py-32">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-4">
          <span class="text-[10px] font-medium text-gold-500 uppercase tracking-widest">Layanan Kami</span>
        </div>
        <h2 class="font-serif text-3xl md:text-4xl font-normal tracking-tight text-emerald-950 mb-4">Solusi Strategi Menyeluruh</h2>
        <p class="max-w-2xl mx-auto text-stone-500 font-light leading-relaxed">Dari perencanaan strategis hingga eksekusi operasional, kami hadir untuk setiap tahap perjalanan bisnis Anda.</p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- Card 1 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:compass" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Strategi & Perencanaan</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Merancang peta jalan strategis yang jelas, terukur, dan selaras dengan visi jangka panjang perusahaan Anda.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
        <!-- Card 2 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:settings" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Optimasi Operasi</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Mengidentifikasi inefisiensi dan menerapkan perbaikan proses yang menghemat waktu serta biaya operasional.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
        <!-- Card 3 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:trending-up" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Transformasi Digital</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Membantu bisnis beradaptasi dengan teknologi terkini melalui pendekatan digital yang terukur dan berkelanjutan.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
        <!-- Card 4 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:users" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Manajemen SDM</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Membangun struktur organisasi yang efektif dan mengembangkan talenta untuk mendukung pertumbuhan bisnis.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
        <!-- Card 5 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:shield-check" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Manajemen Risiko</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Mengidentifikasi, menilai, dan memitigasi risiko bisnis untuk melindungi dan memperkuat posisi kompetitif Anda.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
        <!-- Card 6 -->
        <div class="group p-8 rounded-2xl border border-stone-200 bg-white card-shadow hover:card-shadow-hover hover:border-gold-400/30 transition-all duration-500">
          <div class="w-12 h-12 rounded-xl bg-stone-100 group-hover:bg-gold-400/10 flex items-center justify-center mb-6 transition-colors duration-500">
            <span class="iconify text-emerald-950 group-hover:text-gold-500 transition-colors duration-500" data-icon="lucide:globe" data-width="24"></span>
          </div>
          <h3 class="font-serif text-xl font-normal text-emerald-950 mb-3">Ekspansi Pasar</h3>
          <p class="text-stone-500 font-light leading-relaxed mb-6">Riset pasar mendalam dan strategi penetrasi untuk membuka peluang di pasar baru, lokal maupun internasional.</p>
          <a href="#kontak" class="inline-flex items-center gap-2 text-sm font-medium text-emerald-950 hover:text-gold-500 transition-colors duration-300">
            Pelajari <span class="iconify" data-icon="lucide:arrow-right" data-width="14"></span>
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== TENTANG ===== -->
  <section id="tentang" class="py-24 md:py-32 bg-emerald-950 relative overflow-hidden">
    <div class="absolute inset-0 dot-pattern opacity-50"></div>
    <div class="relative z-10 max-w-7xl mx-auto px-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
        <!-- Image -->
        <div class="relative">
          <img src="https://picsum.photos/seed/consulting-team/800/600.jpg" alt="Tim Konsultan" class="w-full rounded-2xl object-cover aspect-[4/3]" style="box-shadow: 0 25px 50px rgba(0,0,0,0.25);">
          <!-- Floating Stat -->
          <div class="absolute -bottom-6 -right-6 md:bottom-8 md:-right-8 bg-stone-50 rounded-2xl p-6 stat-glow">
            <p class="font-serif text-3xl text-emerald-950">12+</p>
            <p class="text-xs text-stone-500 uppercase tracking-widest mt-1">Tahun Pengalaman</p>
          </div>
        </div>
        <!-- Text -->
        <div>
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-6">
            <span class="text-[10px] font-medium text-gold-400 uppercase tracking-widest">Tentang Kami</span>
          </div>
          <h2 class="font-serif text-3xl md:text-4xl font-normal tracking-tight text-stone-50 mb-6">Mitra Terpercaya untuk Pertumbuhan Bisnis Anda</h2>
          <p class="text-stone-400 font-light leading-relaxed mb-6">
            Sejak 2012, Stratagem telah mendampingi lebih dari 150 perusahaan di berbagai industri — dari startup hingga korporasi multinasional. Kami percaya bahwa setiap bisnis memiliki potensi unik yang bisa dioptimalkan dengan strategi yang tepat.
          </p>
          <p class="text-stone-400 font-light leading-relaxed mb-8">
            Tim kami terdiri dari mantan eksekutif, analis data, dan ahli strategi dengan pengalaman lintas sektor. Pendekatan kami berbasis data, kolaboratif, dan selalu disesuaikan dengan konteks unik klien.
          </p>
          <div class="grid grid-cols-2 gap-6 mb-8">
            <div class="flex items-start gap-3">
              <span class="iconify text-gold-400 mt-1 flex-shrink-0" data-icon="lucide:check-circle" data-width="18"></span>
              <span class="text-stone-300 text-sm font-light">Pendekatan berbasis data</span>
            </div>
            <div class="flex items-start gap-3">
              <span class="iconify text-gold-400 mt-1 flex-shrink-0" data-icon="lucide:check-circle" data-width="18"></span>
              <span class="text-stone-300 text-sm font-light">Tim ahli lintas industri</span>
            </div>
            <div class="flex items-start gap-3">
              <span class="iconify text-gold-400 mt-1 flex-shrink-0" data-icon="lucide:check-circle" data-width="18"></span>
              <span class="text-stone-300 text-sm font-light">Solusi yang dipersonalisasi</span>
            </div>
            <div class="flex items-start gap-3">
              <span class="iconify text-gold-400 mt-1 flex-shrink-0" data-icon="lucide:check-circle" data-width="18"></span>
              <span class="text-stone-300 text-sm font-light">Dukungan jangka panjang</span>
            </div>
          </div>
          <a href="#kontak" class="inline-flex items-center gap-2 px-8 py-4 bg-gold-400 text-emerald-950 text-sm font-medium uppercase tracking-wide rounded-full hover:bg-gold-500 transition-colors duration-300">
            Hubungi Kami <span class="iconify" data-icon="lucide:arrow-right" data-width="16"></span>
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== PROSES ===== -->
  <section id="proses" class="py-24 md:py-32">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-4">
          <span class="text-[10px] font-medium text-gold-500 uppercase tracking-widest">Cara Kami Bekerja</span>
        </div>
        <h2 class="font-serif text-3xl md:text-4xl font-normal tracking-tight text-emerald-950 mb-4">Proses Konsultasi yang Terstruktur</h2>
        <p class="max-w-2xl mx-auto text-stone-500 font-light leading-relaxed">Empat langkah sederhana menuju transformasi bisnis yang terukur dan berkelanjutan.</p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 md:gap-6">
        <!-- Step 1 -->
        <div class="relative text-center group">
          <div class="w-16 h-16 rounded-full bg-emerald-950 text-gold-400 flex items-center justify-center mx-auto mb-5 font-serif text-xl group-hover:scale-110 transition-transform duration-500">1</div>
          <h3 class="font-serif text-xl text-emerald-950 mb-2">Penemuan</h3>
          <p class="text-stone-500 text-sm font-light leading-relaxed">Memahami kondisi bisnis saat ini, tantangan, dan peluang melalui diskusi mendalam.</p>
          <!-- Connector -->
          <div class="hidden md:block absolute top-8 left-[calc(50%+32px)] w-[calc(100%-64px)] border-t border-dashed border-stone-300"></div>
        </div>
        <!-- Step 2 -->
        <div class="relative text-center group">
          <div class="w-16 h-16 rounded-full bg-emerald-950 text-gold-400 flex items-center justify-center mx-auto mb-5 font-serif text-xl group-hover:scale-110 transition-transform duration-500">2</div>
          <h3 class="font-serif text-xl text-emerald-950 mb-2">Analisis</h3>
          <p class="text-stone-500 text-sm font-light leading-relaxed">Riset dan analisis data menyeluruh untuk mengidentifikasi akar masalah dan peluang.</p>
          <div class="hidden md:block absolute top-8 left-[calc(50%+32px)] w-[calc(100%-64px)] border-t border-dashed border-stone-300"></div>
        </div>
        <!-- Step 3 -->
        <div class="relative text-center group">
          <div class="w-16 h-16 rounded-full bg-emerald-950 text-gold-400 flex items-center justify-center mx-auto mb-5 font-serif text-xl group-hover:scale-110 transition-transform duration-500">3</div>
          <h3 class="font-serif text-xl text-emerald-950 mb-2">Perencanaan</h3>
          <p class="text-stone-500 text-sm font-light leading-relaxed">Merancang strategi dan rencana aksi yang terukur, realistis, dan selaras visi.</p>
          <div class="hidden md:block absolute top-8 left-[calc(50%+32px)] w-[calc(100%-64px)] border-t border-dashed border-stone-300"></div>
        </div>
        <!-- Step 4 -->
        <div class="text-center group">
          <div class="w-16 h-16 rounded-full bg-gold-400 text-emerald-950 flex items-center justify-center mx-auto mb-5 font-serif text-xl group-hover:scale-110 transition-transform duration-500">4</div>
          <h3 class="font-serif text-xl text-emerald-950 mb-2">Eksekusi</h3>
          <p class="text-stone-500 text-sm font-light leading-relaxed">Mendampingi implementasi dan memastikan hasil yang terukur sesuai target.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== TESTIMONI ===== -->
  <section id="testimoni" class="py-24 md:py-32 bg-white">
    <div class="max-w-7xl mx-auto px-6">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-4">
          <span class="text-[10px] font-medium text-gold-500 uppercase tracking-widest">Testimoni</span>
        </div>
        <h2 class="font-serif text-3xl md:text-4xl font-normal tracking-tight text-emerald-950 mb-4">Apa Kata Klien Kami</h2>
        <p class="max-w-2xl mx-auto text-stone-500 font-light leading-relaxed">Cerita nyata dari para pemimpin bisnis yang telah bertransformasi bersama kami.</p>
      </div>
      <!-- Testimonial Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        <!-- T1 -->
        <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200">
          <div class="flex gap-1 mb-4">
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
          </div>
          <p class="text-stone-600 font-light leading-relaxed mb-6">"Stratagem membantu kami merestrukturisasi operasi dan meningkatkan efisiensi 40% dalam 6 bulan. Pendekatan mereka sangat sistematis dan hasilnya nyata."</p>
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-emerald-950 flex items-center justify-center text-gold-400 font-serif text-sm">RA</div>
            <div>
              <p class="text-sm font-medium text-emerald-950">Rina Anggraini</p>
              <p class="text-xs text-stone-400">COO, PT Nusantara Teknologi</p>
            </div>
          </div>
        </div>
        <!-- T2 -->
        <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200">
          <div class="flex gap-1 mb-4">
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
          </div>
          <p class="text-stone-600 font-light leading-relaxed mb-6">"Dari strategi ekspansi hingga eksekusi, Stratagem selalu memberikan rekomendasi yang actionable. Revenue kami tumbuh 3x setelah 1 tahun kerja sama."</p>
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-emerald-950 flex items-center justify-center text-gold-400 font-serif text-sm">BW</div>
            <div>
              <p class="text-sm font-medium text-emerald-950">Budi Wicaksono</p>
              <p class="text-xs text-stone-400">CEO, Wicaksono Group</p>
            </div>
          </div>
        </div>
        <!-- T3 -->
        <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200">
          <div class="flex gap-1 mb-4">
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
          </div>
          <p class="text-stone-600 font-light leading-relaxed mb-6">"Kami kesulitan menemukan arah yang jelas untuk transformasi digital. Stratagem membantu memetakan jalan dan mendampingi setiap langkah implementasi."</p>
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-emerald-950 flex items-center justify-center text-gold-400 font-serif text-sm">DS</div>
            <div>
              <p class="text-sm font-medium text-emerald-950">Dewi Suryanegara</p>
              <p class="text-xs text-stone-400">CTO, Logistik Nusantara</p>
            </div>
          </div>
        </div>
        <!-- T4 -->
        <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200">
          <div class="flex gap-1 mb-4">
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
            <span class="iconify text-gold-400" data-icon="lucide:star" data-width="16"></span>
          </div>
          <p class="text-stone-600 font-light leading-relaxed mb-6">"Profesional, responsif, dan benar-benar memahami kebutuhan bisnis kami. Mereka bukan sekadar konsultan — mereka mitra sejati."</p>
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-emerald-950 flex items-center justify-center text-gold-400 font-serif text-sm">AH</div>
            <div>
              <p class="text-sm font-medium text-emerald-950">Arief Hidayat</p>
              <p class="text-xs text-stone-400">Founder, GreenFarm Indonesia</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== STATS ===== -->
  <section class="py-20 bg-emerald-950 relative overflow-hidden">
    <div class="absolute inset-0 dot-pattern opacity-40"></div>
    <div class="relative z-10 max-w-7xl mx-auto px-6">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
        <div>
          <p class="font-serif text-4xl md:text-5xl text-gold-400">150+</p>
          <p class="text-xs text-stone-400 uppercase tracking-widest mt-2">Proyek Selesai</p>
        </div>
        <div>
          <p class="font-serif text-4xl md:text-5xl text-gold-400">35+</p>
          <p class="text-xs text-stone-400 uppercase tracking-widest mt-2">Konsultan Ahli</p>
        </div>
        <div>
          <p class="font-serif text-4xl md:text-5xl text-gold-400">8</p>
          <p class="text-xs text-stone-400 uppercase tracking-widest mt-2">Negara Jangkauan</p>
        </div>
        <div>
          <p class="font-serif text-4xl md:text-5xl text-gold-400">98%</p>
          <p class="text-xs text-stone-400 uppercase tracking-widest mt-2">Tingkat Kepuasan</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== FAQ ===== -->
  <section id="faq" class="py-24 md:py-32">
    <div class="max-w-3xl mx-auto px-6">
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-4">
          <span class="text-[10px] font-medium text-gold-500 uppercase tracking-widest">FAQ</span>
        </div>
        <h2 class="font-serif text-3xl md:text-4xl font-normal tracking-tight text-emerald-950 mb-4">Pertanyaan Umum</h2>
        <p class="text-stone-500 font-light leading-relaxed">Jawaban atas pertanyaan yang sering diajukan tentang layanan konsultasi kami.</p>
      </div>
      <div class="space-y-4" id="faqContainer">
        <!-- FAQ 1 -->
        <div class="faq-item border border-stone-200 rounded-2xl overflow-hidden">
          <button class="faq-btn w-full flex items-center justify-between p-6 text-left" onclick="toggleFaq(this)">
            <span class="font-serif text-lg text-emerald-950 pr-4">Berapa lama durasi proyek konsultasi?</span>
            <span class="iconify flex-shrink-0 text-stone-400 transition-transform duration-300" data-icon="lucide:chevron-down" data-width="20"></span>
          </button>
          <div class="faq-content max-h-0 overflow-hidden transition-all duration-500">
            <div class="px-6 pb-6 text-stone-500 font-light leading-relaxed">
              Durasi proyek bervariasi tergantung kompleksitas dan skope pekerjaan. Proyek strategi sederhana bisa memakan waktu 4-6 minggu, sementara transformasi menyeluruh bisa mencapai 6-12 bulan. Kami selalu memberikan timeline yang realistis di awal engagement.
            </div>
          </div>
        </div>
        <!-- FAQ 2 -->
        <div class="faq-item border border-stone-200 rounded-2xl overflow-hidden">
          <button class="faq-btn w-full flex items-center justify-between p-6 text-left" onclick="toggleFaq(this)">
            <span class="font-serif text-lg text-emerald-950 pr-4">Industri apa saja yang sudah Anda tangani?</span>
            <span class="iconify flex-shrink-0 text-stone-400 transition-transform duration-300" data-icon="lucide:chevron-down" data-width="20"></span>
          </button>
          <div class="faq-content max-h-0 overflow-hidden transition-all duration-500">
            <div class="px-6 pb-6 text-stone-500 font-light leading-relaxed">
              Kami telah bekerja dengan klien di berbagai industri termasuk teknologi, keuangan, manufaktur, retail, kesehatan, energi, dan logistik. Keberagaman pengalaman ini memungkinkan kami menerapkan best practice lintas industri untuk solusi yang lebih inovatif.
            </div>
          </div>
        </div>
        <!-- FAQ 3 -->
        <div class="faq-item border border-stone-200 rounded-2xl overflow-hidden">
          <button class="faq-btn w-full flex items-center justify-between p-6 text-left" onclick="toggleFaq(this)">
            <span class="font-serif text-lg text-emerald-950 pr-4">Bagaimana struktur biaya konsultasi?</span>
            <span class="iconify flex-shrink-0 text-stone-400 transition-transform duration-300" data-icon="lucide:chevron-down" data-width="20"></span>
          </button>
          <div class="faq-content max-h-0 overflow-hidden transition-all duration-500">
            <div class="px-6 pb-6 text-stone-500 font-light leading-relaxed">
              Kami menawarkan model biaya yang fleksibel — berbasis proyek, retainer bulanan, atau berbasis hasil. Setiap proposal disesuaikan dengan kebutuhan dan budget klien. Konsultasi awal selalu gratis tanpa komitmen.
            </div>
          </div>
        </div>
        <!-- FAQ 4 -->
        <div class="faq-item border border-stone-200 rounded-2xl overflow-hidden">
          <button class="faq-btn w-full flex items-center justify-between p-6 text-left" onclick="toggleFaq(this)">
            <span class="font-serif text-lg text-emerald-950 pr-4">Apakah ada garansi hasil dari konsultasi?</span>
            <span class="iconify flex-shrink-0 text-stone-400 transition-transform duration-300" data-icon="lucide:chevron-down" data-width="20"></span>
          </button>
          <div class="faq-content max-h-0 overflow-hidden transition-all duration-500">
            <div class="px-6 pb-6 text-stone-500 font-light leading-relaxed">
              Kami menetapkan KPI yang jelas di awal proyek dan memberikan komitmen untuk mencapainya. Jika target yang disepakati tidak tercapai karena faktor di sisi kami, kami memberikan eskalasi layanan tanpa biaya tambahan hingga hasil tercapai.
            </div>
          </div>
        </div>
        <!-- FAQ 5 -->
        <div class="faq-item border border-stone-200 rounded-2xl overflow-hidden">
          <button class="faq-btn w-full flex items-center justify-between p-6 text-left" onclick="toggleFaq(this)">
            <span class="font-serif text-lg text-emerald-950 pr-4">Apakah konsultasi bisa dilakukan secara virtual?</span>
            <span class="iconify flex-shrink-0 text-stone-400 transition-transform duration-300" data-icon="lucide:chevron-down" data-width="20"></span>
          </button>
          <div class="faq-content max-h-0 overflow-hidden transition-all duration-500">
            <div class="px-6 pb-6 text-stone-500 font-light leading-relaxed">
              Ya, kami telah berpengalaman menjalankan proyek secara hybrid maupun fully remote. Kami menggunakan perangkat kolaborasi digital dan metodologi yang terbukti efektif untuk engagement jarak jauh. Untuk beberapa tahap kunci, kami tetap menyarankan pertemuan tatap muka.
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== CTA / KONTAK ===== -->
  <section id="kontak" class="py-24 md:py-32 bg-emerald-950 relative overflow-hidden">
    <div class="absolute inset-0 dot-pattern opacity-40"></div>
    <!-- Decorative Circle -->
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] rounded-full border border-gold-400/10"></div>
    <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[400px] h-[400px] rounded-full border border-gold-400/10"></div>
    <div class="relative z-10 max-w-4xl mx-auto px-6 text-center">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-gold-400/30 bg-gold-400/5 mb-6">
        <span class="text-[10px] font-medium text-gold-400 uppercase tracking-widest">Mulai Sekarang</span>
      </div>
      <h2 class="font-serif text-3xl md:text-5xl font-normal tracking-tight text-stone-50 mb-6">Siap Mentransformasi Bisnis Anda?</h2>
      <p class="max-w-2xl mx-auto text-stone-400 font-light leading-relaxed mb-10">
        Jadwalkan konsultasi gratis bersama tim kami. Tanpa komitmen, tanpa biaya — hanya percakapan strategis tentang masa depan bisnis Anda.
      </p>

      <!-- Contact Form -->
      <form id="contactForm" class="max-w-xl mx-auto space-y-4 text-left" onsubmit="handleSubmit(event)">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <input type="text" id="nama" placeholder="Nama Lengkap" required
              class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-50 placeholder-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300">
          </div>
          <div>
            <input type="text" id="perusahaan" placeholder="Nama Perusahaan"
              class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-50 placeholder-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300">
          </div>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <input type="email" id="email" placeholder="Email" required
              class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-50 placeholder-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300">
          </div>
          <div>
            <input type="tel" id="telepon" placeholder="Nomor Telepon"
              class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-50 placeholder-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300">
          </div>
        </div>
        <div>
          <select id="layananSelect"
            class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300 appearance-none" style="background-image: url(&quot;data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 24 24' fill='none' stroke='%23a8a29e' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E&quot;); background-repeat: no-repeat; background-position: right 1rem center;">
            <option value="">Pilih Layanan yang Diminati</option>
            <option value="strategi">Strategi & Perencanaan</option>
            <option value="operasi">Optimasi Operasi</option>
            <option value="digital">Transformasi Digital</option>
            <option value="sdm">Manajemen SDM</option>
            <option value="risiko">Manajemen Risiko</option>
            <option value="ekspansi">Ekspansi Pasar</option>
          </select>
        </div>
        <div>
          <textarea id="pesan" rows="4" placeholder="Ceritakan tantangan bisnis Anda..."
            class="w-full px-4 py-3 bg-white/5 border border-white/10 rounded-xl text-stone-50 placeholder-stone-500 text-sm focus:outline-none focus:border-gold-400/50 transition-colors duration-300 resize-none"></textarea>
        </div>
        <div class="text-center pt-2">
          <button type="submit"
            class="inline-flex items-center gap-2 px-8 py-4 bg-gold-400 text-emerald-950 text-sm font-medium uppercase tracking-wide rounded-full hover:bg-gold-500 transition-colors duration-300">
            Kirim & Jadwalkan Konsultasi
            <span class="iconify" data-icon="lucide:send" data-width="16"></span>
          </button>
        </div>
      </form>
    </div>
  </section>

  <!-- ===== FOOTER ===== -->
  <footer class="py-16 bg-stone-900">
    <div class="max-w-7xl mx-auto px-6">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
        <!-- Brand -->
        <div class="md:col-span-1">
          <a href="#" class="flex items-center gap-2 mb-4">
            <div class="w-8 h-8 bg-gold-400 rounded flex items-center justify-center">
              <span class="text-emerald-950 font-serif text-lg font-semibold">S</span>
            </div>
            <span class="font-serif text-xl font-medium text-stone-50 tracking-tight">Stratagem</span>
          </a>
          <p class="text-stone-400 text-sm font-light leading-relaxed mb-6">Mitra konsultan strategi untuk pertumbuhan bisnis yang berkelanjutan dan berdampak.</p>
          <div class="flex items-center gap-3">
            <a href="#" class="w-9 h-9 rounded-full border border-stone-700 flex items-center justify-center text-stone-400 hover:text-gold-400 hover:border-gold-400/30 transition-colors duration-300">
              <span class="iconify" data-icon="lucide:linkedin" data-width="16"></span>
            </a>
            <a href="#" class="w-9 h-9 rounded-full border border-stone-700 flex items-center justify-center text-stone-400 hover:text-gold-400 hover:border-gold-400/30 transition-colors duration-300">
              <span class="iconify" data-icon="lucide:instagram" data-width="16"></span>
            </a>
            <a href="#" class="w-9 h-9 rounded-full border border-stone-700 flex items-center justify-center text-stone-400 hover:text-gold-400 hover:border-gold-400/30 transition-colors duration-300">
              <span class="iconify" data-icon="lucide:twitter" data-width="16"></span>
            </a>
          </div>
        </div>
        <!-- Layanan -->
        <div>
          <h4 class="text-base font-medium text-stone-50 mb-4">Layanan</h4>
          <ul class="space-y-3">
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Strategi & Perencanaan</a></li>
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Optimasi Operasi</a></li>
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Transformasi Digital</a></li>
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Manajemen SDM</a></li>
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Manajemen Risiko</a></li>
            <li><a href="#layanan" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Ekspansi Pasar</a></li>
          </ul>
        </div>
        <!-- Perusahaan -->
        <div>
          <h4 class="text-base font-medium text-stone-50 mb-4">Perusahaan</h4>
          <ul class="space-y-3">
            <li><a href="#tentang" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Tentang Kami</a></li>
            <li><a href="#proses" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Cara Kami Bekerja</a></li>
            <li><a href="#testimoni" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Testimoni</a></li>
            <li><a href="#" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Karir</a></li>
            <li><a href="#" class="text-sm text-stone-400 hover:text-gold-400 transition-colors duration-300 font-light">Blog</a></li>
          </ul>
        </div>
        <!-- Kontak -->
        <div>
          <h4 class="text-base font-medium text-stone-50 mb-4">Hubungi Kami</h4>
          <ul class="space-y-3">
            <li class="flex items-start gap-3">
              <span class="iconify text-gold-400 mt-0.5 flex-shrink-0" data-icon="lucide:map-pin" data-width="16"></span>
              <span class="text-sm text-stone-400 font-light">Menara Sudirman Lt. 18, Jakarta Selatan 12190</span>
            </li>
            <li class="flex items-center gap-3">
              <span class="iconify text-gold-400 flex-shrink-0" data-icon="lucide:phone" data-width="16"></span>
              <a href="tel:+62215551234" class="text-sm text-stone-400 hover:text-gold-400 transition-colors font-light">+62 21 555 1234</a>
            </li>
            <li class="flex items-center gap-3">
              <span class="iconify text-gold-400 flex-shrink-0" data-icon="lucide:mail" data-width="16"></span>
              <a href="mailto:hello@stratagem.id" class="text-sm text-stone-400 hover:text-gold-400 transition-colors font-light">hello@stratagem.id</a>
            </li>
            <li class="flex items-center gap-3">
              <span class="iconify text-gold-400 flex-shrink-0" data-icon="lucide:clock" data-width="16"></span>
              <span class="text-sm text-stone-400 font-light">Sen-Jum, 09:00 - 18:00</span>
            </li>
          </ul>
        </div>
      </div>
      <!-- Bottom -->
      <div class="pt-8 border-t border-stone-800 flex flex-col md:flex-row items-center justify-between gap-4">
        <p class="text-xs text-stone-500 font-light">&copy; 2025 Stratagem. Seluruh hak dilindungi.</p>
        <div class="flex items-center gap-6">
          <a href="#" class="text-xs text-stone-500 hover:text-stone-300 transition-colors font-light">Kebijakan Privasi</a>
          <a href="#" class="text-xs text-stone-500 hover:text-stone-300 transition-colors font-light">Syarat & Ketentuan</a>
        </div>
      </div>
    </div>
  </footer>

  <!-- ===== SCRIPTS ===== -->
  <script>
    // Navbar scroll effect
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 50) {
        navbar.style.boxShadow = '0 1px 2px 0 rgba(0,0,0,0.05)';
        navbar.style.background = 'rgba(253,252,248,0.95)';
      } else {
        navbar.style.boxShadow = 'none';
        navbar.style.background = 'rgba(253,252,248,0.9)';
      }
    });

    // Mobile menu
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenuClose = document.getElementById('mobileMenuClose');
    const mobileMenu = document.getElementById('mobileMenu');
    const mobileLinks = document.querySelectorAll('.mobile-link');

    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.remove('opacity-0', 'pointer-events-none');
      mobileMenu.classList.add('opacity-100', 'pointer-events-auto');
    });

    function closeMobileMenu() {
      mobileMenu.classList.add('opacity-0', 'pointer-events-none');
      mobileMenu.classList.remove('opacity-100', 'pointer-events-auto');
    }

    mobileMenuClose.addEventListener('click', closeMobileMenu);
    mobileLinks.forEach(link => link.addEventListener('click', closeMobileMenu));

    // FAQ Toggle
    function toggleFaq(btn) {
      const item = btn.closest('.faq-item');
      const content = item.querySelector('.faq-content');
      const icon = btn.querySelector('.iconify');
      const isOpen = content.style.maxHeight && content.style.maxHeight !== '0px';

      // Close all
      document.querySelectorAll('.faq-content').forEach(c => { c.style.maxHeight = '0px'; });
      document.querySelectorAll('.faq-btn .iconify').forEach(i => { i.style.transform = 'rotate(0deg)'; });
      document.querySelectorAll('.faq-item').forEach(i => { i.classList.remove('border-gold-400/30'); i.classList.add('border-stone-200'); });

      if (!isOpen) {
        content.style.maxHeight = content.scrollHeight + 'px';
        icon.style.transform = 'rotate(180deg)';
        item.classList.remove('border-stone-200');
        item.classList.add('border-gold-400/30');
      }
    }

    // Toast
    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.add('show');
      setTimeout(() => { toast.classList.remove('show'); }, 3500);
    }

    // Form submit
    function handleSubmit(e) {
      e.preventDefault();
      const nama = document.getElementById('nama').value;
      const email = document.getElementById('email').value;

      if (!nama || !email) {
        showToast('⚠️ Mohon lengkapi nama dan email Anda.');
        return;
      }

      // Simulate submission
      const btn = e.target.querySelector('button[type="submit"]');
      const originalText = btn.innerHTML;
      btn.innerHTML = '<span class="iconify animate-spin" data-icon="lucide:loader-2" data-width="16"></span> Mengirim...';
      btn.disabled = true;

      setTimeout(() => {
        showToast('✅ Terima kasih, ' + nama + '! Kami akan menghubungi Anda dalam 24 jam.');
        e.target.reset();
        btn.innerHTML = originalText;
        btn.disabled = false;
      }, 1500);
    }

    // Scroll reveal animation
    const observerOptions = { threshold: 0.1, rootMargin: '0px 0px -50px 0px' };
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.style.opacity = '1';
          entry.target.style.transform = 'translateY(0)';
          observer.unobserve(entry.target);
        }
      });
    }, observerOptions);

    document.querySelectorAll('section > div').forEach(el => {
      el.style.opacity = '0';
      el.style.transform = 'translateY(30px)';
      el.style.transition = 'opacity 0.8s ease-out, transform 0.8s ease-out';
      observer.observe(el);
    });
  </script>
</body>
</html>
