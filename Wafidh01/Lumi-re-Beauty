<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lumière Beauty Studio — Beauty That Matches You</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Great Vibes & Cormorant Garamond for romantic script/serif, Plus Jakarta Sans for clean body -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Great+Vibes&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            script: ['"Great Vibes"', 'cursive'],
            serif: ['"Cormorant Garamond"', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            lumiere: {
              blush: '#FDF2F8',
              petal: '#FCE7F3',
              rose: '#F9A8D4',
              magenta: '#DB2777',
              plum: '#4A153B',
              deep: '#2E0B24',
              pearl: '#FFF9FC',
            }
          }
        }
      }
    };
  </script>
  <style>
    /* Pearlescent silk & satin background gradients */
    body {
      background-color: #FFF7FB;
      background-image:
        radial-gradient(at 0% 0%, rgba(244, 114, 182, 0.25) 0px, transparent 50%),
        radial-gradient(at 100% 15%, rgba(219, 39, 119, 0.18) 0px, transparent 50%),
        radial-gradient(at 50% 45%, rgba(251, 207, 232, 0.45) 0px, transparent 60%),
        radial-gradient(at 85% 85%, rgba(190, 24, 93, 0.16) 0px, transparent 55%),
        radial-gradient(at 15% 95%, rgba(249, 168, 212, 0.3) 0px, transparent 50%);
      color: #4A153B;
      overflow-x: hidden;
    }

    /* Glassmorphism pearl cards */
    .pearl-card {
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.85), rgba(253, 232, 244, 0.68));
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1.5px solid rgba(255, 255, 255, 0.9);
      box-shadow:
        0 12px 32px -8px rgba(157, 23, 77, 0.14),
        inset 0 1px 2px rgba(255, 255, 255, 0.95);
    }

    .pearl-card-hover {
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
    }
    .pearl-card-hover:hover {
      transform: translateY(-4px);
      box-shadow:
        0 18px 38px -8px rgba(190, 24, 93, 0.22),
        inset 0 1px 2px rgba(255, 255, 255, 1);
    }

    /* Satin glossy pill button */
    .satin-btn {
      background: linear-gradient(135deg, #F472B6 0%, #DB2777 50%, #9D174D 100%);
      box-shadow:
        0 8px 20px -4px rgba(219, 39, 119, 0.45),
        inset 0 1px 1px rgba(255, 255, 255, 0.6);
      transition: all 0.25s ease;
    }
    .satin-btn:hover {
      transform: translateY(-2px);
      box-shadow:
        0 12px 26px -4px rgba(219, 39, 119, 0.6),
        inset 0 1px 2px rgba(255, 255, 255, 0.8);
      filter: brightness(1.05);
    }

    /* Subtle floating sparkle animation */
    @keyframes twinkle {
      0%, 100% { opacity: 0.35; transform: scale(0.85) rotate(0deg); }
      50% { opacity: 1; transform: scale(1.15) rotate(12deg); }
    }
    .sparkle-anim {
      animation: twinkle 3.6s ease-in-out infinite;
    }
    .sparkle-delay-1 { animation-delay: 0.9s; }
    .sparkle-delay-2 { animation-delay: 1.8s; }
    .sparkle-delay-3 { animation-delay: 2.7s; }

    /* Ribbon header pill matching brochure */
    .ribbon-pill {
      background: linear-gradient(90deg, rgba(255,255,255,0.65) 0%, rgba(252,231,243,0.92) 50%, rgba(255,255,255,0.65) 100%);
      border: 1.5px solid rgba(255, 255, 255, 0.95);
      box-shadow: 0 6px 20px rgba(157, 23, 77, 0.12), inset 0 1px 2px #fff;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-pink-300 selection:text-lumiere-deep">

  <!-- Decorative Floating Sparkles Background -->
  <div class="pointer-events-none fixed inset-0 z-0 overflow-hidden" aria-hidden="true">
    <svg class="sparkle-anim absolute top-20 left-[8%] w-6 h-6 text-pink-400" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z"/>
    </svg>
    <svg class="sparkle-anim sparkle-delay-1 absolute top-44 right-[10%] w-8 h-8 text-white drop-shadow" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z"/>
    </svg>
    <svg class="sparkle-anim sparkle-delay-2 absolute top-[55%] left-[5%] w-5 h-5 text-pink-300" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z"/>
    </svg>
    <svg class="sparkle-anim sparkle-delay-3 absolute bottom-28 right-[7%] w-7 h-7 text-pink-400/70" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 0L14.59 9.41L24 12L14.59 14.59L12 24L9.41 14.59L0 12L9.41 9.41L12 0Z"/>
    </svg>
  </div>

  <!-- Sticky Navigation Bar -->
  <header class="sticky top-0 z-40 border-b border-white/70 bg-white/70 backdrop-blur-lg">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3 sm:px-6">
      <a href="#" class="flex items-center gap-2 group">
        <span class="font-script text-3xl sm:text-4xl text-lumiere-plum drop-shadow-sm group-hover:text-lumiere-magenta transition-colors">Lumière</span>
        <span class="hidden sm:inline-block text-[10px] uppercase tracking-[0.25em] text-pink-700 font-semibold border-l border-pink-300 pl-2">Beauty Studio</span>
      </a>

      <!-- Desktop Nav -->
      <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-lumiere-plum">
        <a href="#about" class="hover:text-lumiere-magenta transition-colors">About Us</a>
        <a href="#services" class="hover:text-lumiere-magenta transition-colors">Services</a>
        <a href="#packages" class="hover:text-lumiere-magenta transition-colors">Packages &amp; Promos</a>
        <a href="#guarantee" class="hover:text-lumiere-magenta transition-colors">Our Guarantee</a>
        <a href="#contact" class="hover:text-lumiere-magenta transition-colors">Contact</a>
      </nav>

      <div class="flex items-center gap-2 sm:gap-3">
        <!-- My Bookings Button with badge -->
        <button id="openPassDrawerBtn" type="button" class="relative rounded-full border border-pink-200 bg-white/80 px-3.5 py-2 text-xs sm:text-sm font-semibold text-lumiere-plum hover:bg-pink-50 transition flex items-center gap-1.5 shadow-sm">
          <i data-lucide="ticket" class="w-4 h-4 text-lumiere-magenta"></i>
          <span>My Pass</span>
          <span id="bookingCountBadge" class="hidden ml-0.5 rounded-full bg-lumiere-magenta px-1.5 py-0.2 text-[10px] font-bold text-white">0</span>
        </button>

        <a href="#booking" class="satin-btn rounded-full px-4 py-2 text-xs sm:text-sm font-semibold text-white">
          Book Now
        </a>

        <!-- Mobile Menu Toggle -->
        <button id="mobileMenuBtn" type="button" aria-label="Toggle Menu" class="md:hidden rounded-xl p-2 text-lumiere-plum hover:bg-pink-100/70">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div id="mobileMenu" class="hidden md:hidden border-t border-pink-100 bg-white/95 px-4 py-4 space-y-2.5 text-sm font-medium text-lumiere-plum">
      <a href="#about" class="block rounded-xl px-3 py-2 hover:bg-pink-50 mobile-link">About Us</a>
      <a href="#services" class="block rounded-xl px-3 py-2 hover:bg-pink-50 mobile-link">Our Services</a>
      <a href="#packages" class="block rounded-xl px-3 py-2 hover:bg-pink-50 mobile-link">Packages &amp; Promos</a>
      <a href="#guarantee" class="block rounded-xl px-3 py-2 hover:bg-pink-50 mobile-link">Our Guarantee</a>
      <a href="#booking" class="block rounded-xl px-3 py-2 hover:bg-pink-50 font-semibold text-lumiere-magenta mobile-link">Book Appointment</a>
      <a href="#contact" class="block rounded-xl px-3 py-2 hover:bg-pink-50 mobile-link">Contact Us</a>
    </div>
  </header>

  <main class="relative z-10">

    <!-- 1. HERO SECTION -->
    <section class="relative overflow-hidden pt-10 pb-16 sm:pt-16 sm:pb-24">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="pearl-card relative overflow-hidden rounded-[2rem] p-6 sm:p-12 lg:p-14">
          <!-- Soft silk highlight overlay -->
          <div class="pointer-events-none absolute -top-24 -right-24 h-80 w-80 rounded-full bg-gradient-to-br from-pink-300/40 via-rose-200/30 to-transparent blur-2xl"></div>
          <div class="pointer-events-none absolute -bottom-24 -left-24 h-80 w-80 rounded-full bg-gradient-to-tr from-fuchsia-300/30 via-pink-200/30 to-transparent blur-2xl"></div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">
            <!-- Left Hero Copy -->
            <div class="lg:col-span-7 text-center lg:text-left space-y-5">
              <div class="inline-flex items-center gap-2 rounded-full border border-white bg-white/80 px-4 py-1.5 text-xs font-semibold uppercase tracking-widest text-lumiere-magenta shadow-sm">
                <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                <span>Pavilion Bukit Bintang • Kuala Lumpur</span>
              </div>

              <div>
                <h1 class="font-script text-6xl sm:text-7xl lg:text-8xl text-lumiere-plum leading-none drop-shadow-sm">
                  Lumière
                </h1>
                <p class="mt-1 text-xs sm:text-sm font-bold uppercase tracking-[0.35em] text-pink-700">
                  ✦ Beauty Studio ✦
                </p>
              </div>

              <p class="font-serif italic text-2xl sm:text-3xl text-lumiere-magenta font-semibold">
                “Beauty That Matches You.” ♡
              </p>

              <p class="text-sm sm:text-base text-lumiere-plum/85 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                Step into your personal sanctuary of radiance. From AI-powered skin diagnostics to bespoke seasonal colour draping and custom makeup artistry—crafted exclusively around your unique features.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5 pt-2">
                <a href="#booking" class="satin-btn w-full sm:w-auto rounded-full px-7 py-3.5 text-sm sm:text-base font-semibold text-white flex items-center justify-center gap-2">
                  <i data-lucide="calendar-heart" class="w-5 h-5"></i>
                  <span>Book Your Appointment Today! ♡</span>
                </a>
                <a href="#packages" class="w-full sm:w-auto rounded-full border border-pink-300 bg-white/85 px-7 py-3.5 text-sm sm:text-base font-semibold text-lumiere-plum hover:bg-pink-50 transition flex items-center justify-center gap-2 shadow-sm">
                  <span>Explore Packages</span>
                  <i data-lucide="arrow-down-right" class="w-4 h-4 text-lumiere-magenta"></i>
                </a>
              </div>

              <div class="pt-3 flex flex-wrap items-center justify-center lg:justify-start gap-4 text-xs font-medium text-pink-800/80">
                <span class="flex items-center gap-1.5"><i data-lucide="heart" class="w-3.5 h-3.5 text-lumiere-magenta fill-pink-400"></i> Because your beauty is our priority</span>
                <span class="hidden sm:inline text-pink-300">•</span>
                <span class="flex items-center gap-1.5"><i data-lucide="gem" class="w-3.5 h-3.5 text-lumiere-magenta"></i> More Than Just Beauty</span>
              </div>
            </div>

            <!-- Right Hero Visual Showcase -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-sm">
                <div class="rounded-[2rem] border-2 border-white bg-gradient-to-b from-pink-200/70 via-rose-100/80 to-white/90 p-3 shadow-xl">
                  <div class="relative overflow-hidden rounded-[1.5rem] aspect-[4/5]">
                    <img
                      src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=800&q=80"
                      alt="Lumière Beauty Studio Aesthetic"
                      onerror="this.src='https://placehold.co/600x750/FCE7F3/9D174D?text=Lumiere+Beauty+Studio'"
                      class="h-full w-full object-cover object-center"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-lumiere-deep/75 via-lumiere-plum/15 to-transparent"></div>
                    <div class="absolute bottom-4 left-4 right-4 rounded-2xl border border-white/60 bg-white/85 backdrop-blur-md p-3.5 text-center shadow-lg">
                      <p class="font-serif italic text-lg font-semibold text-lumiere-plum">Personalised AI Skin &amp; Colour Match</p>
                      <p class="text-xs text-pink-700 mt-0.5">Express Scans starting from <span class="font-bold text-lumiere-magenta">RM 15</span></p>
                    </div>
                  </div>
                </div>

                <!-- Floating Heart Charm Badge -->
                <div class="absolute -top-4 -right-3 sm:-right-5 rounded-2xl border border-white bg-white/90 px-4 py-2.5 shadow-lg backdrop-blur-md flex items-center gap-2">
                  <span class="flex h-8 w-8 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                    <i data-lucide="sparkles" class="w-4 h-4"></i>
                  </span>
                  <div class="text-left">
                    <p class="text-[11px] font-bold uppercase tracking-wider text-pink-700">14-Day</p>
                    <p class="text-xs font-semibold text-lumiere-plum">Perfect Shade Guarantee</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. ABOUT US & WHY CHOOSE US -->
    <section id="about" class="py-12 sm:py-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8">
          <!-- About Us Card -->
          <div class="pearl-card rounded-[2rem] p-7 sm:p-9 flex flex-col justify-between">
            <div>
              <div class="ribbon-pill inline-block rounded-full px-5 py-1.5 mb-5">
                <h2 class="font-serif italic text-2xl sm:text-3xl font-semibold text-lumiere-plum">About Us ♡</h2>
              </div>
              <p class="text-base sm:text-lg text-lumiere-plum/90 leading-relaxed">
                <strong class="font-semibold text-lumiere-magenta">Lumière Beauty Studio</strong> is your one-stop beauty destination, offering personalised skincare, makeup, and colour consultations to help you look and feel your best.
              </p>
              <p class="mt-4 text-sm sm:text-base text-lumiere-plum/80 leading-relaxed">
                We combine gentle, data-driven AI skin diagnostics with the artistry of certified colour analysts and makeup stylists—so every shade, serum, and brushstroke harmonises effortlessly with your natural glow.
              </p>
            </div>
            <div class="mt-6 pt-5 border-t border-pink-200/70 flex items-center justify-between">
              <span class="font-serif italic text-xl text-lumiere-magenta font-semibold">“Because your beauty is our priority ♡”</span>
              <span class="rounded-full bg-pink-100 p-2 text-lumiere-magenta">
                <i data-lucide="heart" class="w-5 h-5 fill-pink-400"></i>
              </span>
            </div>
          </div>

          <!-- Why Choose Us Card -->
          <div class="pearl-card rounded-[2rem] p-7 sm:p-9 flex flex-col justify-between">
            <div>
              <div class="ribbon-pill inline-block rounded-full px-5 py-1.5 mb-5">
                <h2 class="font-serif italic text-2xl sm:text-3xl font-semibold text-lumiere-plum">Why Choose Us? ♡</h2>
              </div>
              <ul class="space-y-4">
                <li class="flex items-start gap-3.5 rounded-2xl bg-white/65 border border-white p-4 shadow-sm">
                  <span class="mt-0.5 flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-lumiere-magenta text-white shadow">
                    <i data-lucide="check" class="w-4 h-4"></i>
                  </span>
                  <div>
                    <h3 class="font-semibold text-lumiere-plum text-base">AI-Powered Skin Analysis</h3>
                    <p class="text-xs sm:text-sm text-lumiere-plum/75 mt-0.5">Precision undertone, hydration, and texture mapping for genuinely personalised skincare advice.</p>
                  </div>
                </li>
                <li class="flex items-start gap-3.5 rounded-2xl bg-white/65 border border-white p-4 shadow-sm">
                  <span class="mt-0.5 flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-lumiere-magenta text-white shadow">
                    <i data-lucide="check" class="w-4 h-4"></i>
                  </span>
                  <div>
                    <h3 class="font-semibold text-lumiere-plum text-base">Expert Makeup &amp; Colour Consultation</h3>
                    <p class="text-xs sm:text-sm text-lumiere-plum/75 mt-0.5">Discover your true seasonal palette and flattering everyday or occasion makeup looks.</p>
                  </div>
                </li>
                <li class="flex items-start gap-3.5 rounded-2xl bg-white/65 border border-white p-4 shadow-sm">
                  <span class="mt-0.5 flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-lumiere-magenta text-white shadow">
                    <i data-lucide="check" class="w-4 h-4"></i>
                  </span>
                  <div>
                    <h3 class="font-semibold text-lumiere-plum text-base">Premium Products &amp; Professional Service</h3>
                    <p class="text-xs sm:text-sm text-lumiere-plum/75 mt-0.5">Curated skin-loving formulas paired with warm, unhurried studio hospitality.</p>
                  </div>
                </li>
              </ul>
            </div>
            <div class="mt-5 text-right">
              <span class="font-serif italic text-lg text-pink-700">More Than Just Beauty ♡</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. OUR SERVICES (4 CORE PILLARS) -->
    <section id="services" class="py-12 sm:py-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="text-center mb-10">
          <div class="ribbon-pill inline-block rounded-full px-7 py-2 mb-3">
            <h2 class="font-serif italic text-3xl sm:text-4xl font-semibold text-lumiere-plum">Our Services ♡</h2>
          </div>
          <p class="text-sm sm:text-base text-lumiere-plum/80 max-w-2xl mx-auto">
            Discover a full range of beauty services tailored for you, from advanced skin analysis to professional makeup styling and colour consultation.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
          <!-- Service 1 -->
          <div class="pearl-card pearl-card-hover rounded-[1.75rem] p-6 text-center flex flex-col items-center justify-between">
            <div>
              <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-full border-2 border-white bg-gradient-to-br from-pink-100 to-rose-200 text-lumiere-magenta shadow-md">
                <i data-lucide="scan-face" class="w-8 h-8"></i>
              </div>
              <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Skincare Analysis</h3>
              <p class="mt-2 text-xs sm:text-sm text-lumiere-plum/80 leading-relaxed">
                Deep AI diagnostic scan evaluating moisture levels, pores, sensitivity, and true skin undertone with a tailored routine guide.
              </p>
            </div>
            <button type="button" onclick="selectServiceAndScroll('Skincare Analysis (Individual Session)')" class="mt-5 inline-flex items-center gap-1 text-xs font-bold uppercase tracking-wider text-lumiere-magenta hover:text-lumiere-plum transition">
              <span>Book Service</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>

          <!-- Service 2 -->
          <div class="pearl-card pearl-card-hover rounded-[1.75rem] p-6 text-center flex flex-col items-center justify-between">
            <div>
              <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-full border-2 border-white bg-gradient-to-br from-pink-100 to-rose-200 text-lumiere-magenta shadow-md">
                <i data-lucide="brush" class="w-8 h-8"></i>
              </div>
              <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Makeup Styling</h3>
              <p class="mt-2 text-xs sm:text-sm text-lumiere-plum/80 leading-relaxed">
                Soft-glam, luminous everyday, or special occasion makeup artistry designed to enhance your natural bone structure.
              </p>
            </div>
            <button type="button" onclick="selectServiceAndScroll('Makeup Styling (Individual Session)')" class="mt-5 inline-flex items-center gap-1 text-xs font-bold uppercase tracking-wider text-lumiere-magenta hover:text-lumiere-plum transition">
              <span>Book Service</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>

          <!-- Service 3 -->
          <div class="pearl-card pearl-card-hover rounded-[1.75rem] p-6 text-center flex flex-col items-center justify-between">
            <div>
              <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-full border-2 border-white bg-gradient-to-br from-pink-100 to-rose-200 text-lumiere-magenta shadow-md">
                <i data-lucide="palette" class="w-8 h-8"></i>
              </div>
              <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Personal Colour Analysis</h3>
              <p class="mt-2 text-xs sm:text-sm text-lumiere-plum/80 leading-relaxed">
                Professional seasonal colour draping (Spring, Summer, Autumn, Winter) to find your most flattering wardrobe &amp; cosmetic tones.
              </p>
            </div>
            <button type="button" onclick="selectServiceAndScroll('Personal Colour Analysis (Individual Session)')" class="mt-5 inline-flex items-center gap-1 text-xs font-bold uppercase tracking-wider text-lumiere-magenta hover:text-lumiere-plum transition">
              <span>Book Service</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>

          <!-- Service 4 -->
          <div class="pearl-card pearl-card-hover rounded-[1.75rem] p-6 text-center flex flex-col items-center justify-between">
            <div>
              <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-full border-2 border-white bg-gradient-to-br from-pink-100 to-rose-200 text-lumiere-magenta shadow-md">
                <i data-lucide="gem" class="w-8 h-8"></i>
              </div>
              <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Custom Makeup</h3>
              <p class="mt-2 text-xs sm:text-sm text-lumiere-plum/80 leading-relaxed">
                Bespoke foundation shade blending and custom lip colour matching trials tailored strictly to your skin chemistry.
              </p>
            </div>
            <button type="button" onclick="selectServiceAndScroll('Custom Makeup (Individual Session)')" class="mt-5 inline-flex items-center gap-1 text-xs font-bold uppercase tracking-wider text-lumiere-magenta hover:text-lumiere-plum transition">
              <span>Book Service</span>
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. OUR PACKAGES & PROMOS -->
    <section id="packages" class="py-12 sm:py-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="text-center mb-10">
          <div class="ribbon-pill inline-block rounded-full px-7 py-2 mb-3">
            <h2 class="font-serif italic text-3xl sm:text-4xl font-semibold text-lumiere-plum">Our Packages &amp; Promos ♡</h2>
          </div>
          <p class="text-sm sm:text-base text-lumiere-plum/80 max-w-xl mx-auto">
            Curated studio experiences combining AI precision and luxury beauty consultation at exclusive introductory rates.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 sm:gap-7">
          <!-- Package 1: Lumière Express Scan -->
          <div class="pearl-card pearl-card-hover rounded-[2rem] overflow-hidden flex flex-col justify-between">
            <div>
              <div class="relative h-48 overflow-hidden">
                <img
                  src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=700&q=80"
                  alt="Lumière Express Scan"
                  onerror="this.src='https://placehold.co/600x400/FCE7F3/9D174D?text=Lumiere+Express+Scan'"
                  class="h-full w-full object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-lumiere-plum/60 via-transparent to-transparent"></div>
                <span class="absolute top-3.5 left-3.5 rounded-full bg-white/90 px-3 py-1 text-xs font-bold text-lumiere-magenta shadow">
                  15 Mins • Quick Glow
                </span>
                <div class="absolute bottom-3 left-4 text-white">
                  <p class="text-2xl font-bold tracking-tight">RM 15</p>
                </div>
              </div>

              <div class="p-6">
                <div class="flex items-center justify-between gap-2">
                  <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Lumière Express Scan</h3>
                  <span class="text-lumiere-magenta text-lg">✦</span>
                </div>
                <p class="mt-2.5 text-sm text-lumiere-plum/85 leading-relaxed">
                  Quick AI skin type &amp; undertone scan + instant digital skin report and budget-friendly product recommendations.
                </p>
                <ul class="mt-4 space-y-2 text-xs text-lumiere-plum/80">
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> AI Skin Type &amp; Undertone Detection</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Instant Digital Skin Report</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Budget-Friendly Product Matches</li>
                </ul>
              </div>
            </div>

            <div class="px-6 pb-6">
              <button
                type="button"
                onclick="selectPackageAndScroll('Lumière Express Scan — RM 15 (15 mins)')"
                class="w-full rounded-full border-2 border-lumiere-magenta bg-white/90 py-3 text-sm font-bold text-lumiere-magenta hover:bg-lumiere-magenta hover:text-white transition shadow-sm"
              >
                Select &amp; Book • RM 15
              </button>
            </div>
          </div>

          <!-- Package 2: Colour & Shade Match -->
          <div class="pearl-card pearl-card-hover rounded-[2rem] overflow-hidden flex flex-col justify-between relative ring-2 ring-pink-300/80">
            <div>
              <div class="relative h-48 overflow-hidden">
                <img
                  src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?auto=format&fit=crop&w=700&q=80"
                  alt="Colour & Shade Match"
                  onerror="this.src='https://placehold.co/600x400/FCE7F3/9D174D?text=Colour+%26+Shade+Match'"
                  class="h-full w-full object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-lumiere-plum/60 via-transparent to-transparent"></div>
                <span class="absolute top-3.5 left-3.5 rounded-full bg-lumiere-magenta px-3 py-1 text-xs font-bold text-white shadow">
                  Most Popular • 30 Mins
                </span>
                <div class="absolute bottom-3 left-4 text-white">
                  <p class="text-2xl font-bold tracking-tight">RM 39</p>
                </div>
              </div>

              <div class="p-6">
                <div class="flex items-center justify-between gap-2">
                  <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Colour &amp; Shade Match</h3>
                  <span class="text-lumiere-magenta text-lg">✦</span>
                </div>
                <p class="mt-2.5 text-sm text-lumiere-plum/85 leading-relaxed">
                  AI scan + personal seasonal colour analysis + custom foundation &amp; lip shade matching trial.
                </p>
                <ul class="mt-4 space-y-2 text-xs text-lumiere-plum/80">
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Full AI Skin &amp; Undertone Scan</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Personal Seasonal Colour Analysis</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Custom Foundation &amp; Lip Shade Trial</li>
                </ul>
              </div>
            </div>

            <div class="px-6 pb-6">
              <button
                type="button"
                onclick="selectPackageAndScroll('Colour & Shade Match — RM 39 (30 mins)')"
                class="satin-btn w-full rounded-full py-3 text-sm font-bold text-white"
              >
                Select &amp; Book • RM 39
              </button>
            </div>
          </div>

          <!-- Package 3: Complete Lumière Makeover -->
          <div class="pearl-card pearl-card-hover rounded-[2rem] overflow-hidden flex flex-col justify-between">
            <div>
              <div class="relative h-48 overflow-hidden">
                <img
                  src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?auto=format&fit=crop&w=700&q=80"
                  alt="Complete Lumière Makeover"
                  onerror="this.src='https://placehold.co/600x400/FCE7F3/9D174D?text=Complete+Lumiere+Makeover'"
                  class="h-full w-full object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-lumiere-plum/60 via-transparent to-transparent"></div>
                <span class="absolute top-3.5 left-3.5 rounded-full bg-white/90 px-3 py-1 text-xs font-bold text-lumiere-magenta shadow">
                  60 Mins • Signature VIP
                </span>
                <div class="absolute bottom-3 left-4 text-white">
                  <p class="text-2xl font-bold tracking-tight">RM 69</p>
                </div>
              </div>

              <div class="p-6">
                <div class="flex items-center justify-between gap-2">
                  <h3 class="font-serif text-2xl font-bold text-lumiere-plum">Complete Lumière Makeover</h3>
                  <span class="text-lumiere-magenta text-lg">✦</span>
                </div>
                <p class="mt-2.5 text-sm text-lumiere-plum/85 leading-relaxed">
                  Full AI scan + mini hydrating facial + seasonal colour draping + everyday makeup styling + Digital Lumière Passport.
                </p>
                <ul class="mt-4 space-y-2 text-xs text-lumiere-plum/80">
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Full AI Scan + Mini Hydrating Facial</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Seasonal Colour Draping &amp; Makeup Styling</li>
                  <li class="flex items-center gap-2"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-lumiere-magenta"></i> Exclusive Digital Lumière Passport</li>
                </ul>
              </div>
            </div>

            <div class="px-6 pb-6">
              <button
                type="button"
                onclick="selectPackageAndScroll('Complete Lumière Makeover — RM 69 (60 mins)')"
                class="w-full rounded-full border-2 border-lumiere-magenta bg-white/90 py-3 text-sm font-bold text-lumiere-magenta hover:bg-lumiere-magenta hover:text-white transition shadow-sm"
              >
                Select &amp; Book • RM 69
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. OUR GUARANTEE -->
    <section id="guarantee" class="py-12 sm:py-16">
      <div class="mx-auto max-w-5xl px-4 sm:px-6">
        <div class="pearl-card rounded-[2rem] p-7 sm:p-11 text-center">
          <div class="ribbon-pill inline-block rounded-full px-7 py-2 mb-8">
            <h2 class="font-serif italic text-3xl sm:text-4xl font-semibold text-lumiere-plum">Our Guarantee ♡</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <!-- Badge 1 -->
            <div class="rounded-3xl border border-white bg-white/70 p-6 shadow-sm flex flex-col items-center">
              <div class="mb-3.5 flex h-16 w-16 items-center justify-center rounded-full bg-gradient-to-b from-pink-100 to-rose-200 border-2 border-white text-lumiere-plum shadow">
                <i data-lucide="shield-check" class="w-8 h-8 text-lumiere-magenta"></i>
              </div>
              <h3 class="font-bold text-base sm:text-lg text-lumiere-plum">14-Day Perfect Shade &amp; Skin Guarantee</h3>
              <p class="mt-1.5 text-xs sm:text-sm text-lumiere-plum/75">
                Not completely in love with your shade match? Visit us within 14 days for a complimentary re-calibration.
              </p>
            </div>

            <!-- Badge 2 -->
            <div class="rounded-3xl border border-white bg-white/70 p-6 shadow-sm flex flex-col items-center">
              <div class="mb-3.5 flex h-16 w-16 items-center justify-center rounded-full bg-gradient-to-b from-pink-100 to-rose-200 border-2 border-white text-lumiere-plum shadow">
                <i data-lucide="heart-handshake" class="w-8 h-8 text-lumiere-magenta"></i>
              </div>
              <h3 class="font-bold text-base sm:text-lg text-lumiere-plum">Free 30-Day Progress Re-Scan</h3>
              <p class="mt-1.5 text-xs sm:text-sm text-lumiere-plum/75">
                Track your hydration and skin clarity improvements with a free AI progress comparison scan.
              </p>
            </div>

            <!-- Badge 3 -->
            <div class="rounded-3xl border border-white bg-white/70 p-6 shadow-sm flex flex-col items-center">
              <div class="mb-3.5 flex h-16 w-16 items-center justify-center rounded-full bg-gradient-to-b from-pink-100 to-rose-200 border-2 border-white text-lumiere-plum shadow">
                <i data-lucide="gift" class="w-8 h-8 text-lumiere-magenta"></i>
              </div>
              <h3 class="font-bold text-base sm:text-lg text-lumiere-plum">Complimentary Follow-Up Scan Within 30 Days</h3>
              <p class="mt-1.5 text-xs sm:text-sm text-lumiere-plum/75">
                Enjoy a dedicated 1-on-1 check-in session to fine-tune your skincare and makeup routine.
              </p>
            </div>
          </div>

          <p class="mt-8 font-serif italic text-lg sm:text-xl text-lumiere-plum/85 max-w-2xl mx-auto">
            “Discover a full range of beauty services tailored for you, from advanced skin analysis to professional makeup styling and colour consultation.”
          </p>
        </div>
      </div>
    </section>

    <!-- 6. INTERACTIVE APPOINTMENT BOOKING SYSTEM -->
    <section id="booking" class="py-12 sm:py-16">
      <div class="mx-auto max-w-5xl px-4 sm:px-6">
        <div class="text-center mb-10">
          <div class="ribbon-pill inline-block rounded-full px-7 py-2 mb-3">
            <h2 class="font-serif italic text-3xl sm:text-4xl font-semibold text-lumiere-plum">Book Your Appointment Today! ♡</h2>
          </div>
          <p class="text-sm sm:text-base text-lumiere-plum/80">
            Reserve your personalised beauty session at Pavilion Bukit Bintang in under a minute.
          </p>
        </div>

        <div class="pearl-card rounded-[2rem] p-6 sm:p-10">
          <form id="bookingForm" class="space-y-6" novalidate>
            <!-- Step 1: Select Package or Service -->
            <div>
              <label for="serviceSelect" class="block text-sm font-bold text-lumiere-plum mb-2">
                1. Choose Your Package or Individual Service <span class="text-lumiere-magenta">*</span>
              </label>
              <div class="relative">
                <select
                  id="serviceSelect"
                  required
                  class="w-full appearance-none rounded-2xl border border-pink-200 bg-white/90 px-4 py-3.5 pr-10 text-sm sm:text-base font-medium text-lumiere-plum shadow-sm focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                >
                  <optgroup label="✨ Signature Packages & Promos">
                    <option value="Lumière Express Scan — RM 15 (15 mins)">Lumière Express Scan — RM 15 (15 mins)</option>
                    <option value="Colour & Shade Match — RM 39 (30 mins)" selected>Colour &amp; Shade Match — RM 39 (30 mins)</option>
                    <option value="Complete Lumière Makeover — RM 69 (60 mins)">Complete Lumière Makeover — RM 69 (60 mins)</option>
                  </optgroup>
                  <optgroup label="🌸 Individual Services">
                    <option value="Skincare Analysis (Individual Session)">Skincare Analysis — Consultation</option>
                    <option value="Makeup Styling (Individual Session)">Makeup Styling — Custom Look</option>
                    <option value="Personal Colour Analysis (Individual Session)">Personal Colour Analysis — Seasonal Draping</option>
                    <option value="Custom Makeup (Individual Session)">Custom Makeup — Foundation &amp; Lip Blending</option>
                  </optgroup>
                </select>
                <i data-lucide="chevron-down" class="pointer-events-none absolute right-3.5 top-1/2 -translate-y-1/2 w-5 h-5 text-lumiere-magenta"></i>
              </div>
            </div>

            <!-- Step 2: Date & Interactive Time Slot Picker -->
            <div class="grid grid-cols-1 md:grid-cols-12 gap-6">
              <div class="md:col-span-5">
                <label for="bookingDate" class="block text-sm font-bold text-lumiere-plum mb-2">
                  2. Preferred Date <span class="text-lumiere-magenta">*</span>
                </label>
                <input
                  type="date"
                  id="bookingDate"
                  required
                  class="w-full rounded-2xl border border-pink-200 bg-white/90 px-4 py-3 text-sm sm:text-base font-medium text-lumiere-plum shadow-sm focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                />
                <p class="mt-1.5 text-xs text-pink-700 flex items-center gap-1">
                  <i data-lucide="clock" class="w-3.5 h-3.5"></i>
                  <span>Open Daily: 10:00 AM – 9:30 PM</span>
                </p>
              </div>

              <div class="md:col-span-7">
                <span class="block text-sm font-bold text-lumiere-plum mb-2">
                  3. Select Available Time Slot <span class="text-lumiere-magenta">*</span>
                </span>
                <div id="timeSlotsGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
                  <!-- Populated via JS -->
                </div>
                <input type="hidden" id="selectedTimeSlot" value="2:00 PM" />
              </div>
            </div>

            <!-- Step 3: Client Details -->
            <div class="pt-2 border-t border-pink-200/60">
              <h3 class="text-sm font-bold text-lumiere-plum mb-3.5">4. Your Contact Details</h3>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div>
                  <label for="clientName" class="block text-xs font-semibold text-lumiere-plum mb-1">Full Name <span class="text-lumiere-magenta">*</span></label>
                  <input
                    type="text"
                    id="clientName"
                    placeholder="e.g. Aina Sofea"
                    required
                    class="w-full rounded-2xl border border-pink-200 bg-white/90 px-4 py-3 text-sm text-lumiere-plum placeholder:text-pink-300 focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                  />
                </div>
                <div>
                  <label for="clientPhone" class="block text-xs font-semibold text-lumiere-plum mb-1">Phone / WhatsApp <span class="text-lumiere-magenta">*</span></label>
                  <input
                    type="tel"
                    id="clientPhone"
                    placeholder="e.g. +60 12-345 6789"
                    required
                    class="w-full rounded-2xl border border-pink-200 bg-white/90 px-4 py-3 text-sm text-lumiere-plum placeholder:text-pink-300 focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                  />
                </div>
                <div>
                  <label for="clientEmail" class="block text-xs font-semibold text-lumiere-plum mb-1">Email Address <span class="text-lumiere-magenta">*</span></label>
                  <input
                    type="email"
                    id="clientEmail"
                    placeholder="e.g. aina@email.com"
                    required
                    class="w-full rounded-2xl border border-pink-200 bg-white/90 px-4 py-3 text-sm text-lumiere-plum placeholder:text-pink-300 focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                  />
                </div>
              </div>

              <div class="mt-4">
                <label for="clientNotes" class="block text-xs font-semibold text-lumiere-plum mb-1">Optional Notes (Skin concerns, sensitive skin, or special occasion)</label>
                <textarea
                  id="clientNotes"
                  rows="2"
                  placeholder="Tell us anything you'd like our beauty consultant to prepare for you..."
                  class="w-full rounded-2xl border border-pink-200 bg-white/90 px-4 py-3 text-sm text-lumiere-plum placeholder:text-pink-300 focus:border-lumiere-magenta focus:outline-none focus:ring-2 focus:ring-pink-300"
                ></textarea>
              </div>
            </div>

            <!-- Inline Validation Banner -->
            <div id="formErrorBanner" class="hidden rounded-2xl border border-rose-300 bg-rose-50 px-4 py-3 text-xs sm:text-sm font-medium text-rose-800 flex items-center gap-2">
              <i data-lucide="alert-circle" class="w-4 h-4 shrink-0 text-rose-600"></i>
              <span id="formErrorText">Please fill in all required fields.</span>
            </div>

            <!-- Submit Button -->
            <div class="flex flex-col sm:flex-row items-center justify-between gap-4 pt-2">
              <p class="text-xs text-lumiere-plum/75">
                ✦ Instant confirmation • Free rescheduling up to 4 hours prior
              </p>
              <button type="submit" class="satin-btn w-full sm:w-auto rounded-full px-8 py-4 text-sm sm:text-base font-bold text-white flex items-center justify-center gap-2">
                <i data-lucide="sparkles" class="w-5 h-5"></i>
                <span>Confirm Appointment &amp; Get Digital Pass</span>
              </button>
            </div>
          </form>
        </div>
      </div>
    </section>

    <!-- 7. CONTACT US & AI SCAN QR CARD -->
    <section id="contact" class="py-12 sm:py-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6">
        <div class="pearl-card rounded-[2rem] p-7 sm:p-11">
          <div class="text-center mb-8">
            <div class="ribbon-pill inline-block rounded-full px-7 py-2">
              <h2 class="font-serif italic text-3xl sm:text-4xl font-semibold text-lumiere-plum">Contact Us ♡</h2>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <!-- Contact Details -->
            <div class="lg:col-span-7 space-y-4">
              <div class="flex items-start gap-4 rounded-2xl bg-white/70 border border-white p-4">
                <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                  <i data-lucide="map-pin" class="w-5 h-5"></i>
                </span>
                <div>
                  <h3 class="text-sm font-bold text-lumiere-plum">Studio Location</h3>
                  <p class="text-sm text-lumiere-plum/85">Lot 2-18, Level 2, Pavilion Bukit Bintang, 55100 Kuala Lumpur</p>
                </div>
              </div>

              <div class="flex items-start gap-4 rounded-2xl bg-white/70 border border-white p-4">
                <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                  <i data-lucide="clock" class="w-5 h-5"></i>
                </span>
                <div>
                  <h3 class="text-sm font-bold text-lumiere-plum">Opening Hours</h3>
                  <p class="text-sm text-lumiere-plum/85">Daily, 10:00 AM – 9:30 PM</p>
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3.5 rounded-2xl bg-white/70 border border-white p-4">
                  <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                    <i data-lucide="phone" class="w-5 h-5"></i>
                  </span>
                  <div>
                    <h3 class="text-sm font-bold text-lumiere-plum">Phone / WhatsApp</h3>
                    <a href="tel:+60123456789" class="text-sm font-medium text-lumiere-magenta hover:underline">+60 12-345 6789</a>
                  </div>
                </div>

                <div class="flex items-start gap-3.5 rounded-2xl bg-white/70 border border-white p-4">
                  <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                    <i data-lucide="mail" class="w-5 h-5"></i>
                  </span>
                  <div>
                    <h3 class="text-sm font-bold text-lumiere-plum">Email</h3>
                    <a href="mailto:hello@lumierestudio.my" class="text-sm font-medium text-lumiere-magenta hover:underline">hello@lumierestudio.my</a>
                  </div>
                </div>
              </div>

              <div class="flex items-start gap-4 rounded-2xl bg-white/70 border border-white p-4">
                <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-pink-100 text-lumiere-magenta">
                  <i data-lucide="globe" class="w-5 h-5"></i>
                </span>
                <div>
                  <h3 class="text-sm font-bold text-lumiere-plum">Website &amp; Socials</h3>
                  <p class="text-sm text-lumiere-plum/85">www.lumierestudio.my &nbsp;|&nbsp; <span class="font-semibold text-lumiere-magenta">@LumiereStudio.my</span></p>
                </div>
              </div>
            </div>

            <!-- Interactive AI Skin Analysis QR Card -->
            <div class="lg:col-span-5">
              <div class="rounded-3xl border-2 border-white bg-gradient-to-br from-white/95 via-pink-50/90 to-rose-100/80 p-6 text-center shadow-md">
                <p class="font-serif italic text-2xl font-bold text-lumiere-plum mb-1">
                  Scan here for AI Skin Analysis! ♡
                </p>
                <p class="text-xs text-lumiere-plum/75 mb-4">
                  Preview your quick pre-visit skin &amp; undertone check right from your phone
                </p>

                <!-- Crisp Styled SVG QR Code -->
                <div class="mx-auto w-44 h-44 rounded-2xl border-2 border-pink-200 bg-white p-3 shadow-inner flex items-center justify-center">
                  <svg viewBox="0 0 100 100" class="w-full h-full text-lumiere-deep" fill="currentColor" aria-label="AI Skin Analysis QR Code">
                    <!-- Top Left Finder -->
                    <path d="M5,5 h25 v25 h-25 z M10,10 v15 h15 v-15 z M14,14 h7 v7 h-7 z"/>
                    <!-- Top Right Finder -->
                    <path d="M70,5 h25 v25 h-25 z M75,10 v15 h15 v-15 z M79,14 h7 v7 h-7 z"/>
                    <!-- Bottom Left Finder -->
                    <path d="M5,70 h25 v25 h-25 z M10,75 v15 h15 v-15 z M14,79 h7 v7 h-7 z"/>
                    <!-- Data Modules -->
                    <rect x="36" y="7" width="6" height="6"/>
                    <rect x="48" y="7" width="6" height="12"/>
                    <rect x="60" y="13" width="6" height="6"/>
                    <rect x="36" y="19" width="6" height="12"/>
                    <rect x="54" y="25" width="12" height="6"/>
                    <rect x="7" y="36" width="12" height="6"/>
                    <rect x="25" y="36" width="6" height="12"/>
                    <rect x="36" y="36" width="12" height="6"/>
                    <rect x="54" y="36" width="6" height="12"/>
                    <rect x="66" y="36" width="12" height="6"/>
                    <rect x="84" y="36" width="11" height="6"/>
                    <rect x="13" y="48" width="6" height="12"/>
                    <rect x="36" y="54" width="6" height="6"/>
                    <rect x="48" y="48" width="12" height="12"/>
                    <rect x="72" y="48" width="6" height="12"/>
                    <rect x="84" y="54" width="11" height="6"/>
                    <rect x="36" y="66" width="12" height="6"/>
                    <rect x="54" y="66" width="6" height="12"/>
                    <rect x="66" y="66" width="12" height="12"/>
                    <rect x="84" y="66" width="11" height="6"/>
                    <rect x="36" y="84" width="6" height="11"/>
                    <rect x="48" y="78" width="12" height="6"/>
                    <rect x="60" y="89" width="12" height="6"/>
                    <rect x="78" y="84" width="17" height="11"/>
                  </svg>
                </div>

                <button
                  type="button"
                  id="openAiPreviewBtn"
                  class="mt-4 inline-flex items-center gap-1.5 rounded-full bg-pink-100 px-4 py-2 text-xs font-bold text-lumiere-magenta hover:bg-pink-200/80 transition"
                >
                  <i data-lucide="scan-face" class="w-4 h-4"></i>
                  <span>Launch Interactive AI Mini-Quiz</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="relative z-10 border-t border-white/80 bg-white/60 backdrop-blur-md py-8 text-center">
    <div class="mx-auto max-w-6xl px-4">
      <p class="font-script text-4xl text-lumiere-plum">Lumière</p>
      <p class="text-[11px] font-bold uppercase tracking-[0.3em] text-pink-700 mt-1">✦ Lumière Beauty Studio ✦</p>
      <p class="mt-2 font-serif italic text-base text-lumiere-magenta">Beauty That Matches You. ♡</p>
      <p class="mt-4 text-xs text-lumiere-plum/65">
        Lot 2-18, Level 2, Pavilion Bukit Bintang, 55100 Kuala Lumpur • Open Daily 10:00 AM – 9:30 PM
      </p>
    </div>
  </footer>

  <!-- MODAL 1: INSTANT DIGITAL APPOINTMENT PASS / CONFIRMATION -->
  <div id="confirmationModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-lumiere-deep/50 backdrop-blur-sm p-4">
    <div class="pearl-card relative w-full max-w-md rounded-[2rem] p-6 sm:p-8 shadow-2xl border-2 border-white animate-[fadeIn_0.25s_ease-out]">
      <button type="button" onclick="closeModal('confirmationModal')" aria-label="Close modal" class="absolute top-4 right-4 rounded-full bg-white/80 p-2 text-lumiere-plum hover:bg-pink-100">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>

      <div class="text-center">
        <div class="mx-auto mb-3 flex h-14 w-14 items-center justify-center rounded-full bg-gradient-to-br from-pink-400 to-lumiere-magenta text-white shadow-lg">
          <i data-lucide="check" class="w-7 h-7"></i>
        </div>
        <span class="text-[11px] font-bold uppercase tracking-widest text-lumiere-magenta">Booking Confirmed ♡</span>
        <h3 class="font-serif text-3xl font-bold text-lumiere-plum mt-0.5">Digital Lumière Pass</h3>
      </div>

      <!-- Ticket Pass Card -->
      <div id="digitalPassDetails" class="mt-5 rounded-3xl border border-pink-200 bg-white/90 p-5 shadow-inner space-y-3 text-sm">
        <!-- Populated dynamically -->
      </div>

      <div class="mt-5 flex flex-col sm:flex-row gap-2.5">
        <button type="button" id="copyPassBtn" class="flex-1 rounded-full border border-pink-300 bg-white py-2.5 px-4 text-xs font-bold text-lumiere-plum hover:bg-pink-50 transition flex items-center justify-center gap-1.5">
          <i data-lucide="copy" class="w-4 h-4 text-lumiere-magenta"></i>
          <span>Copy Pass Details</span>
        </button>
        <button type="button" onclick="closeModal('confirmationModal')" class="satin-btn flex-1 rounded-full py-2.5 px-4 text-xs font-bold text-white">
          Done ♡
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL 2: MY BOOKINGS DRAWER / PASS VIEWER -->
  <div id="myBookingsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-lumiere-deep/50 backdrop-blur-sm p-4">
    <div class="pearl-card relative w-full max-w-lg rounded-[2rem] p-6 sm:p-8 shadow-2xl border-2 border-white max-h-[85vh] flex flex-col">
      <div class="flex items-center justify-between pb-4 border-b border-pink-200/70">
        <div>
          <h3 class="font-serif text-2xl sm:text-3xl font-bold text-lumiere-plum">My Appointment Passes ♡</h3>
          <p class="text-xs text-lumiere-plum/75">Saved locally for your upcoming studio visits</p>
        </div>
        <button type="button" onclick="closeModal('myBookingsModal')" aria-label="Close passes" class="rounded-full bg-white/80 p-2 text-lumiere-plum hover:bg-pink-100">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div id="savedBookingsList" class="mt-4 space-y-3 overflow-y-auto pr-1 flex-1">
        <!-- Populated dynamically -->
      </div>
    </div>
  </div>

  <!-- MODAL 3: INTERACTIVE AI SKIN & UNDERTONE MINI-PREVIEW -->
  <div id="aiQuizModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-lumiere-deep/50 backdrop-blur-sm p-4">
    <div class="pearl-card relative w-full max-w-md rounded-[2rem] p-6 sm:p-8 shadow-2xl border-2 border-white">
      <button type="button" onclick="closeModal('aiQuizModal')" aria-label="Close AI Preview" class="absolute top-4 right-4 rounded-full bg-white/80 p-2 text-lumiere-plum hover:bg-pink-100">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>

      <div class="text-center mb-4">
        <span class="inline-flex items-center gap-1 rounded-full bg-pink-100 px-3 py-1 text-[11px] font-bold text-lumiere-magenta">
          <i data-lucide="sparkles" class="w-3.5 h-3.5"></i> Pre-Visit AI Skin Match
        </span>
        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-lumiere-plum mt-2">Quick Beauty Recommendation</h3>
        <p class="text-xs text-lumiere-plum/75 mt-1">Select your primary beauty goal to find your ideal Lumière package:</p>
      </div>

      <div class="space-y-2.5" id="aiQuizOptions">
        <button type="button" onclick="recommendPackage('scan')" class="w-full text-left rounded-2xl border border-pink-200 bg-white/85 p-3.5 hover:border-lumiere-magenta hover:bg-pink-50 transition">
          <p class="text-sm font-bold text-lumiere-plum">💧 Understand my skin type &amp; hydration</p>
          <p class="text-xs text-lumiere-plum/70 mt-0.5">Quick skin report &amp; affordable skincare picks</p>
        </button>
        <button type="button" onclick="recommendPackage('colour')" class="w-full text-left rounded-2xl border border-pink-200 bg-white/85 p-3.5 hover:border-lumiere-magenta hover:bg-pink-50 transition">
          <p class="text-sm font-bold text-lumiere-plum">💄 Find my exact foundation &amp; lip shades</p>
          <p class="text-xs text-lumiere-plum/70 mt-0.5">Seasonal colour analysis &amp; custom shade trial</p>
        </button>
        <button type="button" onclick="recommendPackage('makeover')" class="w-full text-left rounded-2xl border border-pink-200 bg-white/85 p-3.5 hover:border-lumiere-magenta hover:bg-pink-50 transition">
          <p class="text-sm font-bold text-lumiere-plum">👑 Full glow-up, facial &amp; everyday styling</p>
          <p class="text-xs text-lumiere-plum/70 mt-0.5">Complete 60-min transformation + Digital Passport</p>
        </button>
      </div>

      <div id="aiQuizResult" class="hidden mt-4 rounded-2xl border border-pink-300 bg-pink-50/90 p-4 text-center">
        <p class="text-xs font-bold uppercase tracking-wider text-lumiere-magenta">Recommended For You</p>
        <h4 id="aiRecTitle" class="font-serif text-xl font-bold text-lumiere-plum mt-1"></h4>
        <p id="aiRecDesc" class="text-xs text-lumiere-plum/80 mt-1"></p>
        <button type="button" id="aiRecBookBtn" class="satin-btn mt-3 w-full rounded-full py-2.5 text-xs font-bold text-white">
          Book This Package Now ♡
        </button>
      </div>
    </div>
  </div>

  <!-- Toast Notification -->
  <div id="toastMsg" class="fixed bottom-5 right-5 z-50 hidden rounded-full bg-lumiere-plum px-5 py-3 text-xs font-semibold text-white shadow-xl">
    Copied to clipboard! ♡
  </div>

  <script>
    // Initialize Lucide icons
    lucide.createIcons();

    // State & Constants
    const TIME_SLOTS = ['10:30 AM', '12:00 PM', '2:00 PM', '4:00 PM', '6:00 PM', '8:00 PM'];
    let savedBookings = [];
    try {
      savedBookings = JSON.parse(localStorage.getItem('lumiere_bookings') || '[]');
    } catch (e) {
      savedBookings = [];
    }

    // Set default date to tomorrow
    const dateInput = document.getElementById('bookingDate');
    const today = new Date();
    const tomorrow = new Date(today);
    tomorrow.setDate(today.getDate() + 1);
    const yyyy = tomorrow.getFullYear();
    const mm = String(tomorrow.getMonth() + 1).padStart(2, '0');
    const dd = String(tomorrow.getDate()).padStart(2, '0');
    const minYyyy = today.getFullYear();
    const minMm = String(today.getMonth() + 1).padStart(2, '0');
    const minDd = String(today.getDate()).padStart(2, '0');
    dateInput.min = `${minYyyy}-${minMm}-${minDd}`;
    dateInput.value = `${yyyy}-${mm}-${dd}`;

    // Render Interactive Time Slots
    const timeSlotsGrid = document.getElementById('timeSlotsGrid');
    const selectedTimeSlotInput = document.getElementById('selectedTimeSlot');

    function renderTimeSlots() {
      timeSlotsGrid.innerHTML = '';
      TIME_SLOTS.forEach((slot) => {
        const isSelected = selectedTimeSlotInput.value === slot;
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = slot;
        btn.className = isSelected
          ? 'rounded-xl border-2 border-lumiere-magenta bg-lumiere-magenta py-2.5 px-3 text-xs sm:text-sm font-bold text-white shadow-sm transition'
          : 'rounded-xl border border-pink-200 bg-white/90 py-2.5 px-3 text-xs sm:text-sm font-semibold text-lumiere-plum hover:border-pink-400 hover:bg-pink-50 transition';
        btn.addEventListener('click', () => {
          selectedTimeSlotInput.value = slot;
          renderTimeSlots();
        });
        timeSlotsGrid.appendChild(btn);
      });
    }
    renderTimeSlots();

    // Mobile Menu Toggle
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenu.classList.toggle('hidden');
    });
    document.querySelectorAll('.mobile-link').forEach((link) => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // Helper: Select Package/Service from cards and smooth-scroll to Booking section
    function selectPackageAndScroll(packageValue) {
      const select = document.getElementById('serviceSelect');
      select.value = packageValue;
      document.getElementById('booking').scrollIntoView({ behavior: 'smooth' });
      select.classList.add('ring-4', 'ring-pink-300');
      setTimeout(() => select.classList.remove('ring-4', 'ring-pink-300'), 1200);
    }

    function selectServiceAndScroll(serviceValue) {
      selectPackageAndScroll(serviceValue);
    }

    // Update Saved Pass Badge
    function updateBookingBadge() {
      const badge = document.getElementById('bookingCountBadge');
      if (savedBookings.length > 0) {
        badge.textContent = savedBookings.length;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }
    }
    updateBookingBadge();

    // Form Submission & Digital Pass Generation
    const bookingForm = document.getElementById('bookingForm');
    const formErrorBanner = document.getElementById('formErrorBanner');
    const formErrorText = document.getElementById('formErrorText');
    let latestPassSummary = '';

    bookingForm.addEventListener('submit', (e) => {
      e.preventDefault();
      formErrorBanner.classList.add('hidden');

      const service = document.getElementById('serviceSelect').value;
      const dateVal = document.getElementById('bookingDate').value;
      const timeVal = selectedTimeSlotInput.value;
      const name = document.getElementById('clientName').value.trim();
      const phone = document.getElementById('clientPhone').value.trim();
      const email = document.getElementById('clientEmail').value.trim();
      const notes = document.getElementById('clientNotes').value.trim();

      if (!dateVal || !timeVal || !name || !phone || !email) {
        formErrorText.textContent = 'Please complete your preferred date, time slot, name, phone, and email.';
        formErrorBanner.classList.remove('hidden');
        return;
      }

      const refCode = 'LUM-' + Math.floor(100000 + Math.random() * 900000);
      const formattedDate = new Date(dateVal + 'T00:00:00').toLocaleDateString('en-MY', {
        weekday: 'short',
        day: 'numeric',
        month: 'short',
        year: 'numeric'
      });

      const bookingRecord = {
        refCode,
        service,
        date: formattedDate,
        time: timeVal,
        name,
        phone,
        email,
        notes: notes || 'Standard studio consultation'
      };

      savedBookings.unshift(bookingRecord);
      try {
        localStorage.setItem('lumiere_bookings', JSON.stringify(savedBookings));
      } catch (err) {
        // Ignore storage quota issues
      }
      updateBookingBadge();

      // Populate Digital Pass Modal
      const passDetails = document.getElementById('digitalPassDetails');
      passDetails.innerHTML = `
        <div class="flex items-center justify-between border-b border-dashed border-pink-200 pb-2.5">
          <span class="text-xs font-semibold text-pink-700">Booking Ref</span>
          <span class="rounded-full bg-pink-100 px-3 py-0.5 font-mono text-xs font-bold text-lumiere-magenta">${refCode}</span>
        </div>
        <div>
          <span class="text-[11px] uppercase tracking-wider text-pink-700 font-semibold">Selected Experience</span>
          <p class="font-bold text-lumiere-plum text-base">${service}</p>
        </div>
        <div class="grid grid-cols-2 gap-3 pt-1">
          <div class="rounded-2xl bg-pink-50/80 p-2.5">
            <span class="text-[11px] text-pink-700 block">Date</span>
            <span class="font-bold text-lumiere-plum text-xs sm:text-sm">${formattedDate}</span>
          </div>
          <div class="rounded-2xl bg-pink-50/80 p-2.5">
            <span class="text-[11px] text-pink-700 block">Time</span>
            <span class="font-bold text-lumiere-plum text-xs sm:text-sm">${timeVal}</span>
          </div>
        </div>
        <div class="pt-1 text-xs text-lumiere-plum/85 space-y-1">
          <p><strong>Guest:</strong> ${name} (${phone})</p>
          <p><strong>Location:</strong> Lot 2-18, Level 2, Pavilion Bukit Bintang, KL</p>
        </div>
      `;

      latestPassSummary = `Lumière Beauty Studio Pass (${refCode})\nService: ${service}\nDate & Time: ${formattedDate} at ${timeVal}\nGuest: ${name}\nLocation: Lot 2-18, Level 2, Pavilion Bukit Bintang, KL`;

      openModal('confirmationModal');
      bookingForm.reset();
      dateInput.value = `${yyyy}-${mm}-${dd}`;
      selectedTimeSlotInput.value = '2:00 PM';
      renderTimeSlots();
    });

    // Copy Pass Details using execCommand fallback
    document.getElementById('copyPassBtn').addEventListener('click', () => {
      const tempTextArea = document.createElement('textarea');
      tempTextArea.value = latestPassSummary;
      document.body.appendChild(tempTextArea);
      tempTextArea.select();
      try {
        document.execCommand('copy');
        showToast('Appointment Pass copied to clipboard! ♡');
      } catch (err) {
        showToast('Pass ready! Screenshot to save.');
      }
      document.body.removeChild(tempTextArea);
    });

    // Open My Bookings Modal
    document.getElementById('openPassDrawerBtn').addEventListener('click', () => {
      renderSavedBookings();
      openModal('myBookingsModal');
    });

    function renderSavedBookings() {
      const list = document.getElementById('savedBookingsList');
      if (savedBookings.length === 0) {
        list.innerHTML = `
          <div class="rounded-3xl border border-pink-200 bg-white/75 p-8 text-center">
            <p class="font-serif italic text-xl text-lumiere-plum">No appointments booked yet ♡</p>
            <p class="text-xs text-lumiere-plum/70 mt-1">Select a package or service below to create your Digital Lumière Pass.</p>
            <button type="button" onclick="closeModal('myBookingsModal'); document.getElementById('booking').scrollIntoView({behavior:'smooth'});" class="satin-btn mt-4 rounded-full px-5 py-2.5 text-xs font-bold text-white">
              Book First Visit
            </button>
          </div>
        `;
        return;
      }

      list.innerHTML = savedBookings
        .map(
          (b, idx) => `
          <div class="rounded-2xl border border-pink-200 bg-white/90 p-4 shadow-sm space-y-2">
            <div class="flex items-center justify-between">
              <span class="rounded-full bg-pink-100 px-2.5 py-0.5 font-mono text-[11px] font-bold text-lumiere-magenta">${b.refCode}</span>
              <button type="button" onclick="cancelBooking(${idx})" class="text-xs text-rose-500 hover:underline font-medium">Cancel</button>
            </div>
            <p class="font-bold text-sm text-lumiere-plum">${b.service}</p>
            <p class="text-xs text-lumiere-plum/80">📅 ${b.date} &nbsp;•&nbsp; ⏰ ${b.time}</p>
            <p class="text-xs text-lumiere-plum/70">👤 ${b.name} (${b.phone})</p>
          </div>
        `
        )
        .join('');
    }

    function cancelBooking(index) {
      savedBookings.splice(index, 1);
      try {
        localStorage.setItem('lumiere_bookings', JSON.stringify(savedBookings));
      } catch (e) {}
      updateBookingBadge();
      renderSavedBookings();
      showToast('Appointment cancelled.');
    }

    // AI Mini-Quiz Modal Logic
    document.getElementById('openAiPreviewBtn').addEventListener('click', () => {
      document.getElementById('aiQuizResult').classList.add('hidden');
      openModal('aiQuizModal');
    });

    function recommendPackage(type) {
      const resultBox = document.getElementById('aiQuizResult');
      const titleEl = document.getElementById('aiRecTitle');
      const descEl = document.getElementById('aiRecDesc');
      const btnEl = document.getElementById('aiRecBookBtn');

      let pkgValue = '';
      if (type === 'scan') {
        titleEl.textContent = 'Lumière Express Scan — RM 15 (15 mins)';
        descEl.textContent = 'Includes quick AI skin type & undertone scan + instant digital skin report and budget-friendly recommendations.';
        pkgValue = 'Lumière Express Scan — RM 15 (15 mins)';
      } else if (type === 'colour') {
        titleEl.textContent = 'Colour & Shade Match — RM 39 (30 mins)';
        descEl.textContent = 'Includes AI scan + personal seasonal colour analysis + custom foundation & lip shade matching trial.';
        pkgValue = 'Colour & Shade Match — RM 39 (30 mins)';
      } else {
        titleEl.textContent = 'Complete Lumière Makeover — RM 69 (60 mins)';
        descEl.textContent = 'Full AI scan + mini hydrating facial + seasonal colour draping + everyday makeup styling + Digital Lumière Passport.';
        pkgValue = 'Complete Lumière Makeover — RM 69 (60 mins)';
      }

      btnEl.onclick = () => {
        closeModal('aiQuizModal');
        selectPackageAndScroll(pkgValue);
      };
      resultBox.classList.remove('hidden');
    }

    // Modal Helpers
    function openModal(id) {
      const el = document.getElementById(id);
      el.classList.remove('hidden');
      el.classList.add('flex');
      lucide.createIcons();
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      el.classList.add('hidden');
      el.classList.remove('flex');
    }

    function showToast(msg) {
      const toast = document.getElementById('toastMsg');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 2600);
    }
  </script>
</body>
</html>
