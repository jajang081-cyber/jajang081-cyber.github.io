
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Website Desa Luyu Bakti - Modern</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet" />
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/fancybox.css"
    />
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css"
    />
    <style>
      body {
        font-family: "Poppins", sans-serif;
      }

      /* CSS Untuk Animasi Marquee */
      .marquee-container {
        width: 100%;
        overflow: hidden;
        white-space: nowrap;
      }

      .marquee-text {
        display: inline-block;
        padding-left: 100%;
        animation: marquee 25s linear infinite;
      }

      @keyframes marquee {
        0% {
          transform: translateX(0);
        }
        100% {
          transform: translateX(-200%);
        } /* Atur nilai -200% atau lebih jika teks panjang */
      }
      /* Styling untuk Tombol Navigasi Swiper yang Elegan */
      .swiper-navigation-wrapper {
        display: flex;
        gap: 0.75rem; /* Jarak antar tombol */
      }

      .swiper-button-next,
      .swiper-button-prev {
        position: static; /* Hapus posisi default Swiper */
        width: 2.75rem; /* Ukuran tombol */
        height: 2.75rem; /* Ukuran tombol */
        margin: 0;
        background-color: white;
        border: 1px solid #e5e7eb; /* Warna border abu-abu */
        border-radius: 9999px; /* Membuatnya bulat sempurna */
        color: #1f2937; /* Warna panah */
        box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1);
        transition: all 0.2s ease-in-out;
      }

      .swiper-button-next:hover,
      .swiper-button-prev:hover {
        background-color: #3b82f6; /* Warna biru saat hover */
        color: white;
        border-color: #3b82f6;
      }

      /* Mengatur ukuran ikon panah di dalam tombol */
      .swiper-button-next::after,
      .swiper-button-prev::after {
        font-size: 1rem; /* Ukuran panah */
        font-weight: 700;
      }

      /* Kustomisasi Paginasi */
      .swiper-pagination-bullet-active {
        background-color: #3b82f6 !important;
      }
    </style>
  </head>
  <body class="bg-gray-50">
    <div class="bg-sky-600 text-white text-sm py-2 px-4 md:px-6">
      <div class="container mx-auto flex justify-between items-center">
        <div class="flex-grow flex items-center overflow-hidden">
          <span
            class="font-bold bg-white text-sky-600 py-1 px-3 rounded-full text-xs mr-4 flex-shrink-0"
            >TRENDING</span
          >
          <div class="w-full overflow-hidden whitespace-nowrap">
            <span
              class="inline-block animate-[marquee_25s_linear_infinite] pl-[100%]"
            >
              Selamat kepada Tim Sepak Bola Desa Luyu Bakti yang berhasil
              menjuarai Turnamen Antar Desa 2025! +++ Program UMKM Desa berhasil
              mendapatkan pendanaan dari pemerintah kabupaten.
            </span>
          </div>
          <style>
            @keyframes marquee {
              0% {
                transform: translateX(0);
              }
              100% {
                transform: translateX(-200%);
              }
            }
          </style>
        </div>
        <div class="hidden md:flex items-center space-x-4 flex-shrink-0 ml-6">
          <a
            href="#"
            aria-label="Facebook"
            class="hover:opacity-80 transition-opacity"
          >
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <path
                fill-rule="evenodd"
                d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"
                clip-rule="evenodd"
              />
            </svg>
          </a>
          <a
            href="#"
            aria-label="Instagram"
            class="hover:opacity-80 transition-opacity"
          >
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <path
                fill-rule="evenodd"
                d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.316 1.363.364 2.427.048 1.067.06 1.407.06 3.808s-.012 2.741-.06 3.808c-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.316-2.427.364-1.067.048-1.407.06-3.808.06s-2.741-.012-3.808-.06c-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.316-1.363-.364-2.427C2.013 14.741 2 14.4 2 12s.013-2.741.06-3.808c.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363.316 2.427-.364C8.933 2.013 9.273 2 12 2h.315zM12 4.869c-1.933 0-2.222.007-3.001.046-1.034.048-1.594.2-1.884.316-.33.12-.558.296-.77.515-.212.218-.395.44-.515.77-.116.29-.268.85-.316 1.884-.039.78-.046 1.068-.046 3.001s.007 2.222.046 3.001c.048 1.034.2 1.594.316 1.884.12.33.296.558.515.77.218.212.44.395.77.515.29.116.85.268 1.884.316.78.039 1.068.046 3.001.046s2.222-.007 3.001-.046c1.034-.048 1.594-.2 1.884-.316.33-.12.558-.296.77-.515.212-.218.395-.44.515-.77.116-.29.268-.85.316-1.884.039-.78.046-1.068.046-3.001s-.007-2.222-.046-3.001c-.048-1.034-.2-1.594-.316-1.884a3.097 3.097 0 00-.515-.77 3.097 3.097 0 00-.77-.515c-.29-.116-.85-.268-1.884-.316-.78-.039-1.068-.046-3.001-.046zM12 6.865a5.135 5.135 0 100 10.27 5.135 5.135 0 000-10.27zm0 8.468a3.333 3.333 0 110-6.666 3.333 3.333 0 010 6.666zm5.338-9.87a1.2 1.2 0 100-2.4 1.2 1.2 0 000 2.4z"
                clip-rule="evenodd"
              />
            </svg>
          </a>
          <a
            href="#"
            aria-label="YouTube"
            class="hover:opacity-80 transition-opacity"
          >
            <svg
              class="w-5 h-5"
              fill="currentColor"
              viewBox="0 0 24 24"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M23.495 6.205a3.007 3.007 0 0 0-2.088-2.088c-1.87-.501-9.407-.501-9.407-.501s-7.537 0-9.407.501A3.007 3.007 0 0 0 .505 6.205a31.247 31.247 0 0 0-.505 7.052c0 2.556.176 4.97.505 7.052a3.007 3.007 0 0 0 2.088 2.088c1.87.501 9.407.501 9.407.501s7.537 0 9.407-.501a3.007 3.007 0 0 0 2.088-2.088 31.247 31.247 0 0 0 .505-7.052c0-2.556-.176-4.97-.505-7.052ZM9.546 15.58V8.42l6.218 3.58-6.218 3.58Z"
              />
            </svg>
          </a>
        </div>
      </div>
    </div>

    <header
      class="bg-white/80 backdrop-blur-lg shadow-sm sticky top-0 z-50 transition-all duration-300"
    >
      <nav class="container mx-auto px-6 py-4">
        <div class="flex justify-between items-center">
          <a href="index.html" class="flex items-center space-x-3">
            <img
              src="https://picsum.photos/seed/kepaladesa/400/400"
              alt="Logo Desa Luyu Bakti"
              class="h-12 w-12 object-cover rounded-lg"
            />
            <span class="text-xl font-bold text-slate-800"
              >Desa Luyu Bakti</span
            >
          </a>

          <div class="hidden md:flex items-center space-x-6 lg:space-x-10">
            <a
              href="index.html"
              class="block px-4 py-2 text-sm text-sky-500 font-bold"
              >Home</a
            >
            <a
              href="profile.html"
              class="flex items-center text-slate-600 hover:text-sky-500 font-medium"
              >Profile Desa</a
            >
            <div class="relative group">
              <button
                class="flex items-center text-slate-600 hover:text-sky-500 font-medium"
              >
                <span>Infografis</span>
                <svg
                  class="h-5 w-5 ml-1"
                  viewBox="0 0 20 20"
                  fill="currentColor"
                >
                  <path
                    fill-rule="evenodd"
                    d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z"
                    clip-rule="evenodd"
                  />
                </svg>
              </button>
              <div
                class="absolute hidden group-hover:block bg-white shadow-lg rounded-md mt-2 py-2 w-48 z-50 border border-slate-100"
              >
                <a
                  href="infografis-penduduk.html"
                  class="block px-4 py-2 text-sm text-slate-700 hover:bg-sky-50 hover:text-sky-600"
                  >Penduduk</a
                >
                <a
                  href="infografis-apbdes.html"
                  class="block px-4 py-2 text-sm text-slate-700 hover:bg-sky-50 hover:text-sky-600"
                  >APBDes</a
                >
                <a
                  href="infografis-idm.html"
                  class="block px-4 py-2 text-sm text-slate-700 hover:bg-sky-50 hover:text-sky-600"
                  >IDM</a
                >
                <a
                  href="infografis-sdgs.html"
                  class="block px-4 py-2 text-sm text-slate-700 hover:bg-sky-50 hover:text-sky-600"
                  >SDGs</a
                >
              </div>
            </div>
        
            <a
              href="potensi-wisata.html"
              class="text-slate-600 hover:text-sky-500 font-medium"
              >Potensi & Wisata</a
            >
            <a
              href="galeri.html"
              class="text-slate-600 hover:text-sky-500 font-medium"
              >Galeri</a
            >

            <a
              href="blog.html"
              class="text-slate-600 hover:text-sky-500 font-medium transition-colors duration-300"
              >Blog</a
            >
            <a
              href="pengaduan.html"
              class="text-slate-600 hover:text-sky-500 font-medium transition-colors duration-300"
              >Pengaduan</a
            >
            <a
              href="login.html"
              class="text-slate-600 hover:text-sky-500 font-medium transition-colors duration-300"
              >Login</a
            >
          </div>

          <button
            id="mobile-menu-button"
            class="md:hidden text-slate-800 focus:outline-none"
          >
            <svg
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16m-7 6h7"
              />
            </svg>
          </button>
        </div>

        <div id="mobile-menu" class="hidden md:hidden mt-4 space-y-2"></div>
      </nav>
    </header>
    <main>
      <section
        class="relative h-[70vh] bg-cover bg-center"
        style="
          background-image: url('https://picsum.photos/seed/village-hero/1920/1080');
        "
      >
        <div class="absolute inset-0 bg-black bg-opacity-50"></div>
        <div
          class="relative h-full flex flex-col justify-center items-center text-center text-white px-4"
        >
            <h1 data-aos="fade-up" class="text-4xl md:text-6xl font-bold leading-tight mb-4">
                    Selamat Datang di Desa Luyu Bakti
          </h1>
             <p data-aos="fade-up" data-aos-delay="200"  class="text-lg md:text-xl max-w-2xl mb-8">
            Membangun desa yang mandiri, sejahtera, dan berbudaya.
          </p>
           <a data-aos="zoom-in" data-aos-delay="400"
            href="profile.html"
            class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full transition duration-300"
          >
            Jelajahi Profil Desa
          </a>
        </div>
      </section>

      <section class="py-20 bg-white">
        <div class="container mx-auto px-6">
          <div class="flex flex-col md:flex-row items-center gap-12">
             <div class="md:w-1/3 text-center" data-aos="fade-right">
              <img
                src="https://picsum.photos/seed/kepaladesa/400/400?grayscale"
                alt="Foto Kepala Desa"
                class="w-64 h-64 rounded-full mx-auto shadow-2xl object-cover"
              />
              <h3 class="text-2xl font-bold text-gray-800 mt-6">
                Bapak Ahmad Sutedjo
              </h3>
              <p class="text-gray-500">Kepala Desa Luyu Bakti</p>
            </div>
           <div class="md:w-2/3" data-aos="fade-left" data-aos-delay="150">
              <h2 class="text-3xl font-bold text-gray-800 mb-4">
                Sambutan Hangat dari Desa Kami
              </h2>
              <p class="text-gray-600 leading-relaxed mb-4">
                Assalamu'alaikum Warahmatullahi Wabarakatuh,<br />
                Puji syukur kehadirat Tuhan Yang Maha Esa, atas rahmat dan
                karunia-Nya kita semua dapat menjalankan aktivitas sehari-hari
                dalam keadaan sehat wal'afiat. Saya, selaku Kepala Desa Luyu
                Bakti, dengan bangga mempersembahkan website resmi desa kami.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Website ini kami hadirkan sebagai wujud komitmen transparansi
                informasi dan sebagai jembatan digital antara pemerintah desa
                dengan seluruh masyarakat. Melalui media ini, kami berharap
                dapat menyajikan informasi seputar program desa, berita terkini,
                potensi, serta layanan publik secara cepat dan akurat. Mari
                bersama-sama kita majukan Desa Luyu Bakti.
              </p>
            </div>
          </div>
        </div>
      </section>
      <section class="py-20" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-gray-800">
              Video Profil Desa Luyu Bakti
            </h2>
            <p class="text-gray-600 mt-2">
              Saksikan sekilas potret kehidupan dan keindahan desa kami.
            </p>
          </div>
          <div
            class="aspect-video w-full max-w-4xl mx-auto rounded-lg overflow-hidden shadow-2xl"
          >
            <iframe
              class="w-full h-full"
              src="https://www.youtube.com/embed/dQw4w9WgXcQ"
              title="YouTube video player"
              frameborder="0"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
              allowfullscreen
            ></iframe>
          </div>
        </div>
      </section>
      <!-- Berita Terbaru -->
      <section class="py-20" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="relative">
            <div class="flex justify-between items-center mb-8">
              <div class="text-left">
                <h2 class="text-3xl font-bold text-gray-800">
                  Berita & Informasi Terkini
                </h2>
                <p class="text-gray-600 mt-1">
                  Dapatkan informasi terbaru seputar kegiatan desa kami.
                </p>
              </div>
              <div class="swiper-navigation-wrapper hidden md:flex">
                <div class="swiper-button-prev"></div>
                <div class="swiper-button-next"></div>
              </div>
            </div>

            <div class="swiper beritaSwiper">
              <div class="swiper-wrapper pb-12">
                <div class="swiper-slide">
                  <div
                    class="bg-white h-full rounded-lg shadow-lg overflow-hidden"
                  >
                    <img
                      src="https://picsum.photos/seed/news1/400/300"
                      alt="Kegiatan Desa"
                      class="w-full h-48 object-cover"
                    />
                    <div class="p-6">
                      <span class="text-sm text-gray-500"
                        >Jumat, 05 Sep 2025</span
                      >
                      <h3 class="text-xl font-semibold text-gray-800 mt-2 mb-3">
                        Musyawarah Desa untuk Program Pembangunan 2026
                      </h3>
                      <p class="text-gray-600 text-sm">
                        Warga desa antusias mengikuti musyawarah untuk
                        menentukan arah pembangunan...
                      </p>
                      <a
                        href="#"
                        class="text-blue-600 hover:text-blue-700 font-semibold mt-4 inline-block"
                        >Baca Selengkapnya →</a
                      >
                    </div>
                  </div>
                </div>

                <div class="swiper-slide">
                  <div
                    class="bg-white h-full rounded-lg shadow-lg overflow-hidden"
                  >
                    <img
                      src="https://picsum.photos/seed/news2/400/300"
                      alt="Pelatihan UMKM"
                      class="w-full h-48 object-cover"
                    />
                    <div class="p-6">
                      <span class="text-sm text-gray-500"
                        >Kamis, 04 Sep 2025</span
                      >
                      <h3 class="text-xl font-semibold text-gray-800 mt-2 mb-3">
                        Pelatihan Digital Marketing untuk Pelaku UMKM Desa
                      </h3>
                      <p class="text-gray-600 text-sm">
                        Pemerintah desa mengadakan pelatihan untuk membantu UMKM
                        memasarkan produk...
                      </p>
                      <a
                        href="#"
                        class="text-blue-600 hover:text-blue-700 font-semibold mt-4 inline-block"
                        >Baca Selengkapnya →</a
                      >
                    </div>
                  </div>
                </div>

                <div class="swiper-slide">
                  <div
                    class="bg-white h-full rounded-lg shadow-lg overflow-hidden"
                  >
                    <img
                      src="https://picsum.photos/seed/news3/400/300"
                      alt="Kerja Bakti"
                      class="w-full h-48 object-cover"
                    />
                    <div class="p-6">
                      <span class="text-sm text-gray-500"
                        >Rabu, 03 Sep 2025</span
                      >
                      <h3 class="text-xl font-semibold text-gray-800 mt-2 mb-3">
                        Kerja Bakti Membersihkan Lingkungan Jelang Musim Hujan
                      </h3>
                      <p class="text-gray-600 text-sm">
                        Seluruh warga bergotong royong membersihkan saluran air
                        dan lingkungan sekitar...
                      </p>
                      <a
                        href="#"
                        class="text-blue-600 hover:text-blue-700 font-semibold mt-4 inline-block"
                        >Baca Selengkapnya →</a
                      >
                    </div>
                  </div>
                </div>

                <div class="swiper-slide">
                  <div
                    class="bg-white h-full rounded-lg shadow-lg overflow-hidden"
                  >
                    <img
                      src="https://picsum.photos/seed/news4/400/300"
                      alt="Posyandu"
                      class="w-full h-48 object-cover"
                    />
                    <div class="p-6">
                      <span class="text-sm text-gray-500"
                        >Selasa, 02 Sep 2025</span
                      >
                      <h3 class="text-xl font-semibold text-gray-800 mt-2 mb-3">
                        Kegiatan Posyandu Bulanan untuk Kesehatan Balita
                      </h3>
                      <p class="text-gray-600 text-sm">
                        Ibu-ibu dan balita rutin mengikuti kegiatan Posyandu
                        untuk memantau tumbuh kembang...
                      </p>
                      <a
                        href="#"
                        class="text-blue-600 hover:text-blue-700 font-semibold mt-4 inline-block"
                        >Baca Selengkapnya →</a
                      >
                    </div>
                  </div>
                </div>

                <div class="swiper-slide">
                  <div
                    class="bg-white h-full rounded-lg shadow-lg overflow-hidden"
                  >
                    <img
                      src="https://picsum.photos/seed/news5/400/300"
                      alt="Pendidikan"
                      class="w-full h-48 object-cover"
                    />
                    <div class="p-6">
                      <span class="text-sm text-gray-500"
                        >Senin, 01 Sep 2025</span
                      >
                      <h3 class="text-xl font-semibold text-gray-800 mt-2 mb-3">
                        Penyaluran Bantuan Pendidikan untuk Siswa Berprestasi
                      </h3>
                      <p class="text-gray-600 text-sm">
                        Pemerintah desa memberikan apresiasi berupa beasiswa
                        kepada siswa-siswi berprestasi...
                      </p>
                      <a
                        href="#"
                        class="text-blue-600 hover:text-blue-700 font-semibold mt-4 inline-block"
                        >Baca Selengkapnya →</a
                      >
                    </div>
                  </div>
                </div>
              </div>
              <div class="swiper-pagination"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Potensi -->
      <section class="py-20 bg-white" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="relative">
            <div class="flex justify-between items-center mb-8">
              <div class="text-left">
                <h2 class="text-3xl font-bold text-gray-800">
                  Potensi Unggulan Desa
                </h2>
                <p class="text-gray-600 mt-1">
                  Menjelajahi kekayaan dan potensi yang dimiliki Desa Luyu
                  Bakti.
                </p>
              </div>
              <div class="swiper-navigation-wrapper hidden md:flex">
                <div class="swiper-button-prev potensi-prev"></div>
                <div class="swiper-button-next potensi-next"></div>
              </div>
            </div>
            <div class="swiper potensiSwiper">
              <div class="swiper-wrapper pb-12">
                <div class="swiper-slide">
                  <div
                    class="relative rounded-lg overflow-hidden shadow-lg h-96"
                  >
                    <img
                      src="https://picsum.photos/seed/sawah/600/800"
                      alt="Pertanian"
                      class="w-full h-full object-cover"
                    />
                    <div
                      class="absolute inset-0 bg-black bg-opacity-40 flex items-end"
                    >
                      <div class="p-6 text-white">
                        <h3 class="text-2xl font-bold">Pertanian</h3>
                        <p>
                          Lahan sawah subur menjadi andalan utama kami dalam
                          produksi padi berkualitas.
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="relative rounded-lg overflow-hidden shadow-lg h-96"
                  >
                    <img
                      src="https://picsum.photos/seed/kebun/600/800"
                      alt="Perkebunan"
                      class="w-full h-full object-cover"
                    />
                    <div
                      class="absolute inset-0 bg-black bg-opacity-40 flex items-end"
                    >
                      <div class="p-6 text-white">
                        <h3 class="text-2xl font-bold">Perkebunan Kopi</h3>
                        <p>
                          Kopi robusta hasil perkebunan rakyat memiliki cita
                          rasa yang khas dan unik.
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="relative rounded-lg overflow-hidden shadow-lg h-96"
                  >
                    <img
                      src="https://picsum.photos/seed/kerajinan/600/800"
                      alt="Kerajinan"
                      class="w-full h-full object-cover"
                    />
                    <div
                      class="absolute inset-0 bg-black bg-opacity-40 flex items-end"
                    >
                      <div class="p-6 text-white">
                        <h3 class="text-2xl font-bold">Kerajinan Tangan</h3>
                        <p>
                          Anyaman bambu dan tikar pandan merupakan produk
                          unggulan dari pengrajin lokal.
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="relative rounded-lg overflow-hidden shadow-lg h-96"
                  >
                    <img
                      src="https://picsum.photos/seed/ternak/600/800"
                      alt="Peternakan"
                      class="w-full h-full object-cover"
                    />
                    <div
                      class="absolute inset-0 bg-black bg-opacity-40 flex items-end"
                    >
                      <div class="p-6 text-white">
                        <h3 class="text-2xl font-bold">Peternakan</h3>
                        <p>
                          Pengembangan peternakan sapi dan kambing untuk
                          mendukung ketahanan pangan desa.
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="swiper-pagination potensi-pagination"></div>
            </div>
          </div>
        </div>
      </section>
      <!-- Potensi -->
      <!-- Gallery Desa -->
      <section class="py-20" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="relative">
            <div class="flex justify-between items-center mb-8">
              <div class="text-left">
                <h2 class="text-3xl font-bold text-gray-800">
                  Galeri Kegiatan Desa
                </h2>
                <p class="text-gray-600 mt-1">
                  Momen dan aktivitas yang membangun kebersamaan warga.
                </p>
              </div>
              <div class="swiper-navigation-wrapper hidden md:flex">
                <div class="swiper-button-prev galeri-prev"></div>
                <div class="swiper-button-next galeri-next"></div>
              </div>
            </div>
            <div class="swiper galeriSwiper">
              <div class="swiper-wrapper pb-12">
                <div class="swiper-slide">
                  <a
                    href="https://picsum.photos/seed/gallery1/1200/800"
                    data-fancybox="gallery"
                    data-caption="Gotong Royong Membersihkan Saluran Irigasi"
                  >
                    <img
                      src="https://picsum.photos/seed/gallery1/600/600"
                      alt="Kegiatan 1"
                      class="w-full h-full object-cover rounded-lg"
                    />
                  </a>
                </div>
                <div class="swiper-slide">
                  <a
                    href="https://www.youtube.com/watch?v=dQw4w9WgXcQ"
                    data-fancybox="gallery"
                    data-caption="Video Dokumentasi Acara 17 Agustus"
                  >
                    <div class="relative">
                      <img
                        src="https://picsum.photos/seed/gallery2/600/600"
                        alt="Kegiatan 2"
                        class="w-full h-full object-cover rounded-lg"
                      />
                      <div
                        class="absolute inset-0 bg-black bg-opacity-40 flex items-center justify-center rounded-lg"
                      >
                        <div
                          class="w-16 h-16 bg-white bg-opacity-70 rounded-full flex items-center justify-center"
                        >
                          <svg
                            class="w-8 h-8 text-blue-600"
                            fill="currentColor"
                            viewBox="0 0 20 20"
                          >
                            <path
                              d="M6.3 2.841A1.5 1.5 0 004 4.11V15.89a1.5 1.5 0 002.3 1.269l9.344-5.89a1.5 1.5 0 000-2.538L6.3 2.84z"
                            ></path>
                          </svg>
                        </div>
                      </div>
                    </div>
                  </a>
                </div>
                <div class="swiper-slide">
                  <a
                    href="https://picsum.photos/seed/gallery3/1200/800"
                    data-fancybox="gallery"
                    data-caption="Pelatihan UMKM untuk Ibu-Ibu PKK"
                  >
                    <img
                      src="https://picsum.photos/seed/gallery3/600/600"
                      alt="Kegiatan 3"
                      class="w-full h-full object-cover rounded-lg"
                    />
                  </a>
                </div>
                <div class="swiper-slide">
                  <a
                    href="https://picsum.photos/seed/gallery4/1200/800"
                    data-fancybox="gallery"
                    data-caption="Pertandingan Final Turnamen Sepak Bola"
                  >
                    <img
                      src="https://picsum.photos/seed/gallery4/600/600"
                      alt="Kegiatan 4"
                      class="w-full h-full object-cover rounded-lg"
                    />
                  </a>
                </div>
                <div class="swiper-slide">
                  <a
                    href="https://picsum.photos/seed/gallery5/1200/800"
                    data-fancybox="gallery"
                    data-caption="Kegiatan Posyandu Bulanan"
                  >
                    <img
                      src="https://picsum.photos/seed/gallery5/600/600"
                      alt="Kegiatan 5"
                      class="w-full h-full object-cover rounded-lg"
                    />
                  </a>
                </div>
              </div>
              <div class="swiper-pagination galeri-pagination"></div>
            </div>
          </div>
        </div>
      </section>
      <!-- Gallery Desa -->
      <!-- Perangkat -->
      <section class="py-20" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="relative">
            <div class="flex justify-between items-center mb-8">
              <div class="text-left">
                <h2 class="text-3xl font-bold text-gray-800">
                  Perangkat Desa Luyu Bakti
                </h2>
                <p class="text-gray-600 mt-1">
                  Tim yang berdedikasi untuk melayani dan membangun desa.
                </p>
              </div>
              <div class="swiper-navigation-wrapper hidden md:flex">
                <div class="swiper-button-prev perangkat-prev"></div>
                <div class="swiper-button-next perangkat-next"></div>
              </div>
            </div>
            <div class="swiper perangkatSwiper">
              <div class="swiper-wrapper pb-12">
                <div class="swiper-slide">
                  <div
                    class="text-center bg-white p-6 rounded-lg shadow-lg h-full flex flex-col"
                  >
                    <img
                      src="https://picsum.photos/seed/kades-profil/400/400?grayscale"
                      alt="Kepala Desa"
                      class="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
                    />
                    <h4 class="font-bold text-lg text-gray-800">
                      Bapak Ahmad Sutedjo
                    </h4>
                    <p class="text-sm text-gray-500">Kepala Desa</p>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="text-center bg-white p-6 rounded-lg shadow-lg h-full flex flex-col"
                  >
                    <img
                      src="https://picsum.photos/seed/sekdes/400/400?grayscale"
                      alt="Sekretaris Desa"
                      class="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
                    />
                    <h4 class="font-bold text-lg text-gray-800">Siti Aminah</h4>
                    <p class="text-sm text-gray-500">Sekretaris Desa</p>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="text-center bg-white p-6 rounded-lg shadow-lg h-full flex flex-col"
                  >
                    <img
                      src="https://picsum.photos/seed/kaur-keuangan/400/400?grayscale"
                      alt="Kaur Keuangan"
                      class="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
                    />
                    <h4 class="font-bold text-lg text-gray-800">
                      Budi Santoso
                    </h4>
                    <p class="text-sm text-gray-500">Kaur Keuangan</p>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="text-center bg-white p-6 rounded-lg shadow-lg h-full flex flex-col"
                  >
                    <img
                      src="https://picsum.photos/seed/kaur-pemerintahan/400/400?grayscale"
                      alt="Kaur Pemerintahan"
                      class="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
                    />
                    <h4 class="font-bold text-lg text-gray-800">
                      Dewi Lestari
                    </h4>
                    <p class="text-sm text-gray-500">Kaur Pemerintahan</p>
                  </div>
                </div>
                <div class="swiper-slide">
                  <div
                    class="text-center bg-white p-6 rounded-lg shadow-lg h-full flex flex-col"
                  >
                    <img
                      src="https://picsum.photos/seed/kadus-satu/400/400?grayscale"
                      alt="Kepala Dusun 1"
                      class="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
                    />
                    <h4 class="font-bold text-lg text-gray-800">
                      Agus Setiawan
                    </h4>
                    <p class="text-sm text-gray-500">Kepala Dusun 1</p>
                  </div>
                </div>
              </div>
              <div class="swiper-pagination perangkat-pagination"></div>
            </div>
          </div>
        </div>
      </section>
      <!-- Perangkat -->
       <section class="py-20 bg-gray-50" data-aos="fade-up">
            <div class="container mx-auto px-6">
                <div class="relative">
                    <div class="flex justify-between items-center mb-8">
                        <div class="text-left">
                            <h2 class="text-3xl font-bold text-gray-800">
                                Pesona Wisata Desa
                            </h2>
                            <p class="text-gray-600 mt-1">
                                Nikmati keindahan alam dan budaya yang kami tawarkan.
                            </p>
                        </div>
                        <div class="swiper-navigation-wrapper hidden md:flex">
                            <div class="swiper-button-prev wisata-prev"></div>
                            <div class="swiper-button-next wisata-next"></div>
                        </div>
                    </div>
                    <div class="swiper wisataSwiper">
                        <div class="swiper-wrapper pb-12">
                            <div class="swiper-slide">
                                <div class="relative rounded-lg overflow-hidden shadow-lg h-96 group">
                                    <img src="https://picsum.photos/seed/wisata1/600/800" alt="Air Terjun" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/20"></div>
                                    <div class="absolute bottom-0 left-0 p-6 text-white">
                                        <h3 class="text-2xl font-bold">Air Terjun Pelangi</h3>
                                        <p class="text-sm mt-1">Keindahan alam yang masih asri dengan gemericik air yang menenangkan.</p>
                                    </div>
                                </div>
                            </div>
                            <div class="swiper-slide">
                                 <div class="relative rounded-lg overflow-hidden shadow-lg h-96 group">
                                    <img src="https://picsum.photos/seed/wisata2/600/800" alt="Bukit Senja" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/20"></div>
                                    <div class="absolute bottom-0 left-0 p-6 text-white">
                                        <h3 class="text-2xl font-bold">Bukit Senja</h3>
                                        <p class="text-sm mt-1">Spot terbaik untuk menikmati matahari terbenam dengan pemandangan lembah.</p>
                                    </div>
                                </div>
                            </div>
                            <div class="swiper-slide">
                                 <div class="relative rounded-lg overflow-hidden shadow-lg h-96 group">
                                    <img src="https://picsum.photos/seed/wisata3/600/800" alt="Rumah Adat" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/20"></div>
                                    <div class="absolute bottom-0 left-0 p-6 text-white">
                                        <h3 class="text-2xl font-bold">Kampung Adat</h3>
                                        <p class="text-sm mt-1">Belajar sejarah dan kearifan lokal langsung dari rumah-rumah adat peninggalan leluhur.</p>
                                    </div>
                                </div>
                            </div>
                            <div class="swiper-slide">
                                 <div class="relative rounded-lg overflow-hidden shadow-lg h-96 group">
                                    <img src="https://picsum.photos/seed/wisata4/600/800" alt="Agrowisata" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/20"></div>
                                    <div class="absolute bottom-0 left-0 p-6 text-white">
                                        <h3 class="text-2xl font-bold">Agrowisata Petik Kopi</h3>
                                        <p class="text-sm mt-1">Rasakan pengalaman memetik biji kopi robusta langsung dari kebunnya.</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="swiper-pagination wisata-pagination"></div>
                    </div>
                </div>
            </div>
        </section>
      <!-- Peta Lokasi -->
      <section class="py-20 bg-white" data-aos="fade-up">
        <div class="container mx-auto px-6">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-gray-800">
              Lokasi Desa Luyu Bakti
            </h2>
            <p class="text-gray-600 mt-2">
              Temukan kami dengan mudah melalui peta interaktif di bawah ini.
            </p>
          </div>
          <div class="w-full rounded-lg overflow-hidden shadow-2xl">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3960.902878439303!2d107.616954!3d-6.902216!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e68e64c5e8866e5%3A0x34be501c6a613293!2sGedung%20Sate!5e0!3m2!1sen!2sid!4v1662363333333!5m2!1sen!2sid"
              width="100%"
              height="450"
              style="border: 0"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </section>
      
    </main>
    <footer class="bg-gray-800 text-white">
      <div class="container mx-auto px-6 py-16">
        <div
          class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 text-center md:text-left"
        >
          <div>
            <h4 class="text-lg font-bold mb-4">Desa Luyu Bakti</h4>
            <p class="text-gray-400 leading-relaxed">
              Jl. Raya Desa Luyu Bakti No. 12, Kecamatan Atapupu, Kabupaten
              Belu, Nusa Tenggara Timur.
            </p>
            <p class="text-gray-400 mt-4">Email: info@luyubakti.desa.id</p>
            <p class="text-gray-400">Telp: (0389) 123-456</p>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-4">Berita Terbaru</h4>
            <ul class="space-y-4">
              <li>
                <a href="#" class="text-gray-400 hover:text-white transition"
                  >Musyawarah Desa untuk Program Pembangunan 2026</a
                >
                <span class="block text-gray-500 text-xs mt-1"
                  >Jumat, 05 Sep 2025</span
                >
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-white transition"
                  >Pelatihan Digital Marketing untuk Pelaku UMKM</a
                >
                <span class="block text-gray-500 text-xs mt-1"
                  >Kamis, 04 Sep 2025</span
                >
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-4">Galeri Desa</h4>
            <div class="grid grid-cols-3 gap-2">
              <a
                href="https://picsum.photos/seed/gallery1/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery1/600/600"
                  alt="Galeri 1"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
              <a
                href="https://picsum.photos/seed/gallery2/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery2/600/600"
                  alt="Galeri 2"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
              <a
                href="https://picsum.photos/seed/gallery3/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery3/600/600"
                  alt="Galeri 3"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
              <a
                href="https://picsum.photos/seed/gallery4/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery4/600/600"
                  alt="Galeri 4"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
              <a
                href="https://picsum.photos/seed/gallery5/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery5/600/600"
                  alt="Galeri 5"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
              <a
                href="https://picsum.photos/seed/gallery6/1200/800"
                data-fancybox="footer-gallery"
              >
                <img
                  src="https://picsum.photos/seed/gallery6/600/600"
                  alt="Galeri 6"
                  class="rounded-md hover:opacity-80 transition-opacity"
                />
              </a>
            </div>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-4">Langganan Newsletter</h4>
            <p class="text-gray-400 mb-4">
              Dapatkan info terbaru langsung ke email Anda.
            </p>
            <form class="flex">
              <input
                type="email"
                placeholder="Email Anda"
                class="w-full rounded-l-md border-0 py-2 px-3 text-gray-800"
                required
              />
              <button
                type="submit"
                class="bg-blue-600 hover:bg-blue-700 rounded-r-md px-4 py-2 transition-colors"
              >
                Kirim
              </button>
            </form>

            <h4 class="text-lg font-bold mt-8 mb-4">Ikuti Kami</h4>
            <div class="flex space-x-4 justify-center md:justify-start">
              <a
                href="#"
                class="text-gray-400 hover:text-white transition"
                aria-label="Facebook"
              >
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                  <path
                    fill-rule="evenodd"
                    d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"
                    clip-rule="evenodd"
                  />
                </svg>
              </a>
              <a
                href="#"
                class="text-gray-400 hover:text-white transition"
                aria-label="Instagram"
              >
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                  <path
                    fill-rule="evenodd"
                    d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.316 1.363.364 2.427.048 1.067.06 1.407.06 3.808s-.012 2.741-.06 3.808c-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.316-2.427.364-1.067.048-1.407.06-3.808.06s-2.741-.012-3.808-.06c-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.316-1.363-.364-2.427C2.013 14.741 2 14.4 2 12s.013-2.741.06-3.808c.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363.316 2.427-.364C8.933 2.013 9.273 2 12 2h.315zM12 4.869c-1.933 0-2.222.007-3.001.046-1.034.048-1.594.2-1.884.316-.33.12-.558.296-.77.515-.212.218-.395.44-.515.77-.116.29-.268.85-.316 1.884-.039.78-.046 1.068-.046 3.001s.007 2.222.046 3.001c.048 1.034.2 1.594.316 1.884.12.33.296.558.515.77.218.212.44.395.77.515.29.116.85.268 1.884.316.78.039 1.068.046 3.001.046s2.222-.007 3.001-.046c1.034-.048 1.594-.2 1.884-.316.33-.12.558-.296.77-.515.212-.218.395-.44.515-.77.116-.29.268-.85.316-1.884.039-.78.046-1.068.046-3.001s-.007-2.222-.046-3.001c-.048-1.034-.2-1.594-.316-1.884a3.097 3.097 0 00-.515-.77 3.097 3.097 0 00-.77-.515c-.29-.116-.85-.268-1.884-.316-.78-.039-1.068-.046-3.001-.046zM12 6.865a5.135 5.135 0 100 10.27 5.135 5.135 0 000-10.27zm0 8.468a3.333 3.333 0 110-6.666 3.333 3.333 0 010 6.666zm5.338-9.87a1.2 1.2 0 100-2.4 1.2 1.2 0 000 2.4z"
                    clip-rule="evenodd"
                  />
                </svg>
              </a>
            </div>
          </div>
        </div>

        <div class="mt-12 border-t border-gray-700 pt-8 text-center">
          <p class="text-gray-400 text-sm">
            &copy; 2025 Desa Luyu Bakti. All rights reserved.
          </p>
        </div>
      </div>
    </footer>
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
      AOS.init({
        duration: 600, // Durasi animasi dalam milidetik
        once: true, // Animasi hanya berjalan sekali
      });
    </script>
    <script>
      const mobileMenuButton = document.getElementById("mobile-menu-button");
      const mobileMenu = document.getElementById("mobile-menu");
      const infografisMobileButton = document.getElementById(
        "infografis-mobile-button"
      );
      const infografisMobileSubmenu = document.getElementById(
        "infografis-mobile-submenu"
      );
      const infografisArrow = document.getElementById("infografis-arrow");

      // Mengisi menu mobile dengan konten dari menu desktop untuk konsistensi
      const desktopNav = document.querySelector(
        ".hidden.md\\:flex.items-center.space-x-8"
      );
      mobileMenu.innerHTML = `
             <a href="index.html" class="block text-sky-600 font-bold bg-sky-50 py-2 px-4 rounded">Home</a>
        <a href="profile.html" class="block text-gray-600 py-2 px-4 hover:bg-gray-100 rounded">Profile Desa</a>
            <div>
                <button id="infografis-mobile-button-inner" class="w-full flex justify-between items-center text-gray-600 py-2 px-4 hover:bg-gray-100 rounded">
                    <span>Infografis</span>
                    <svg id="infografis-arrow-inner" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 transition-transform" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" /></svg>
                </button>
                <div id="infografis-mobile-submenu-inner" class="hidden pl-8 mt-1 space-y-1">
                    <a href="infografis-penduduk.html" class="block text-gray-500 py-2 px-4 hover:bg-gray-100 rounded">Penduduk</a>
                    <a href="infografis-apbdes.html" class="block text-gray-500 py-2 px-4 hover:bg-gray-100 rounded">APBDes</a>
                    <a href="infografis-idm.html" class="block text-gray-500 py-2 px-4 hover:bg-gray-100 rounded">IDM</a>
                    <a href="infografis-sdgs.html" class="block text-gray-500 py-2 px-4 hover:bg-gray-100 rounded">SDGs</a>
                </div>
            </div>
           
            <a href="potensi-wisata.html" class="block text-slate-600 py-2 px-4 hover:bg-slate-100 rounded">Potensi & Wisata</a>
            <a href="galeri.html" class="block text-slate-600 py-2 px-4 hover:bg-slate-100 rounded">Galeri</a>
           
            <a href="blog.html" class="block text-gray-600 py-2 px-4 hover:bg-gray-100 rounded">Blog</a>
            <a href="pengaduan.html" class="block text-gray-600 py-2 px-4 hover:bg-gray-100 rounded">Pengaduan</a>
            <a href="login.html" class="block text-gray-600 py-2 px-4 hover:bg-gray-100 rounded">Login</a>
        `;

      // Toggle untuk menu utama mobile
      mobileMenuButton.addEventListener("click", () => {
        mobileMenu.classList.toggle("hidden");
      });
      
      // Toggle untuk submenu Infografis di mobile
      const infografisBtnInner = document.getElementById(
        "infografis-mobile-button-inner"
      );
      const infografisSubmenuInner = document.getElementById(
        "infografis-mobile-submenu-inner"
      );
      const infografisArrowInner = document.getElementById(
        "infografis-arrow-inner"
      );

      infografisBtnInner.addEventListener("click", () => {
        infografisSubmenuInner.classList.toggle("hidden");
        infografisArrowInner.classList.toggle("rotate-180");
      });
    </script>
    <script src="https://cdn.jsdelivr.net/npm/@fancyapps/ui@5.0/dist/fancybox/fancybox.umd.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
    <script>
      // Script untuk menu mobile
      // ... (script menu mobile Anda yang sudah ada tetap di sini) ...

      // Inisialisasi Swiper untuk BERITA
      var swiperBerita = new Swiper(".beritaSwiper", {
        slidesPerView: 1,
        spaceBetween: 20,
        loop: true,
        pagination: { el: ".swiper-pagination", clickable: true },
        navigation: {
          nextEl: ".swiper-button-next",
          prevEl: ".swiper-button-prev",
        },
        breakpoints: {
          640: { slidesPerView: 2, spaceBetween: 20 },
          1024: { slidesPerView: 3, spaceBetween: 30 },
        },
      });

      // Inisialisasi Swiper untuk POTENSI DESA
      var swiperPotensi = new Swiper(".potensiSwiper", {
        slidesPerView: 1,
        spaceBetween: 20,
        loop: true,
        pagination: { el: ".potensi-pagination", clickable: true },
        navigation: { nextEl: ".potensi-next", prevEl: ".potensi-prev" },
        breakpoints: {
          768: { slidesPerView: 2, spaceBetween: 30 },
          1024: { slidesPerView: 3, spaceBetween: 30 },
        },
      });

      // Inisialisasi Swiper untuk GALERI
      var swiperGaleri = new Swiper(".galeriSwiper", {
        slidesPerView: 2,
        spaceBetween: 15,
        loop: true,
        pagination: { el: ".galeri-pagination", clickable: true },
        navigation: { nextEl: ".galeri-next", prevEl: ".galeri-prev" },
        breakpoints: {
          768: { slidesPerView: 3, spaceBetween: 15 },
          1024: { slidesPerView: 4, spaceBetween: 15 },
        },
      });
      // Inisialisasi Swiper untuk WISATA DESA
        var swiperWisata = new Swiper(".wisataSwiper", {
            slidesPerView: 1, spaceBetween: 20, loop: true,
            pagination: { el: ".wisata-pagination", clickable: true },
            navigation: { nextEl: ".wisata-next", prevEl: ".wisata-prev" },
            breakpoints: { 768: { slidesPerView: 2, spaceBetween: 30 }, 1024: { slidesPerView: 3, spaceBetween: 30 } },
        });

      // Inisialisasi Swiper untuk PERANGKAT DESA
      var swiperPerangkat = new Swiper(".perangkatSwiper", {
        slidesPerView: 1,
        spaceBetween: 20,
        loop: true,
        pagination: { el: ".perangkat-pagination", clickable: true },
        navigation: { nextEl: ".perangkat-next", prevEl: ".perangkat-prev" },
        breakpoints: {
          640: { slidesPerView: 2, spaceBetween: 20 },
          768: { slidesPerView: 3, spaceBetween: 30 },
          1024: { slidesPerView: 4, spaceBetween: 30 },
        },
      });
    </script>
  </body>
</html>
