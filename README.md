<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Putu Pandhu Entertainment | Event Organizer Sragen</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }
        
        .hero-gradient {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&q=80&w=1920');
            background-size: cover;
            background-position: center;
        }

        .service-card, .package-card, .portfolio-item {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .service-card:hover, .package-card:hover, .portfolio-item:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }

        .nav-link {
            position: relative;
        }

        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: #fbbf24;
            transition: width 0.3s ease;
        }

        .nav-link:hover::after {
            width: 100%;
        }

        .img-overlay {
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-white/90 backdrop-blur-md shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex-shrink-0 flex items-center">
                    <span class="text-2xl font-bold text-indigo-900">Putu Pandhu <span class="text-yellow-500">Ent.</span></span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-6">
                        <a href="#home" class="nav-link px-3 py-2 text-sm font-medium hover:text-yellow-500">Beranda</a>
                        <a href="#packages" class="nav-link px-3 py-2 text-sm font-medium hover:text-yellow-500">Paket</a>
                        <a href="#services" class="nav-link px-3 py-2 text-sm font-medium hover:text-yellow-500">Layanan</a>
                        <a href="#portfolio" class="nav-link px-3 py-2 text-sm font-medium hover:text-yellow-500">Portofolio</a>
                        <a href="#contact" class="bg-indigo-900 text-white px-6 py-2 rounded-full text-sm font-medium hover:bg-indigo-800 transition">Pesan Sekarang</a>
                    </div>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-button" class="text-gray-600 focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <div id="mobile-menu" class="hidden md:hidden bg-white px-4 pt-2 pb-4 space-y-2 border-t">
            <a href="#home" class="block px-3 py-2 text-base font-medium">Beranda</a>
            <a href="#packages" class="block px-3 py-2 text-base font-medium">Paket</a>
            <a href="#services" class="block px-3 py-2 text-base font-medium">Layanan</a>
            <a href="#portfolio" class="block px-3 py-2 text-base font-medium">Portofolio</a>
            <a href="#contact" class="block px-3 py-2 text-base font-medium text-indigo-900">Kontak</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero-gradient h-[90vh] flex items-center justify-center text-center text-white px-4">
        <div>
            <h1 class="text-4xl md:text-6xl font-bold mb-4 tracking-tight">Putu Pandhu Entertainment</h1>
            <p class="text-lg md:text-xl mb-4 max-w-2xl mx-auto text-yellow-400 font-semibold uppercase tracking-widest">Sragen, Jawa Tengah</p>
            <p class="text-lg md:text-xl mb-8 max-w-2xl mx-auto text-gray-200">Solusi Profesional untuk Pernikahan, Hiburan, dan Dokumentasi Event Anda.</p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#packages" class="bg-yellow-500 text-indigo-900 px-8 py-3 rounded-full font-bold hover:bg-yellow-400 transition transform hover:scale-105">Lihat Pilihan Paket</a>
                <a href="#portfolio" class="bg-white/20 backdrop-blur-md text-white border border-white/30 px-8 py-3 rounded-full font-bold hover:bg-white/40 transition transform hover:scale-105">Hasil Kerja Kami</a>
            </div>
        </div>
    </section>

    <!-- Pricing Packages Section -->
    <section id="packages" class="py-24 px-4 bg-white">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-indigo-900 mb-4">Pilihan Paket Pemesanan</h2>
                <div class="w-20 h-1 bg-yellow-500 mx-auto mb-6"></div>
                <p class="text-gray-600 max-w-2xl mx-auto">Paket lengkap yang dirancang untuk memudahkan perencanaan acara Anda tanpa ribet.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Paket C -->
                <div class="package-card bg-white rounded-3xl border border-gray-100 shadow-sm overflow-hidden flex flex-col">
                    <img src="https://images.unsplash.com/photo-1459749411177-042180ce673c?auto=format&fit=crop&q=80&w=600" alt="Paket Musik" class="w-full h-48 object-cover">
                    <div class="p-8 flex-grow">
                        <h3 class="text-2xl font-bold text-indigo-900 mb-2">Paket C</h3>
                        <p class="text-gray-500 mb-6 italic text-sm">Minimalis & Esensial</p>
                        <ul class="space-y-3 mb-10">
                            <li class="flex items-center gap-3"><i class="fas fa-check text-green-500"></i> Sound System Profesional</li>
                            <li class="flex items-center gap-3"><i class="fas fa-check text-green-500"></i> Hiburan Musik (Varian Bebas)</li>
                        </ul>
                    </div>
                    <div class="p-8 pt-0">
                        <a href="#contact" class="block text-center border-2 border-indigo-900 text-indigo-900 font-bold py-3 rounded-xl hover:bg-indigo-900 hover:text-white transition">Pilih Paket C</a>
                    </div>
                </div>

                <!-- Paket A -->
                <div class="package-card bg-indigo-900 rounded-3xl shadow-2xl overflow-hidden flex flex-col text-white transform scale-105 relative z-10">
                    <div class="absolute top-4 right-4 bg-yellow-500 text-indigo-900 text-[10px] font-bold px-3 py-1 rounded-full uppercase tracking-widest">Paling Populer</div>
                    <img src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&q=80&w=600" alt="Paket Wedding" class="w-full h-48 object-cover">
                    <div class="p-8 flex-grow">
                        <h3 class="text-2xl font-bold mb-2">Paket A (Komplit)</h3>
                        <p class="text-indigo-200 mb-6 italic text-sm">Full Wedding Organizer Service</p>
                        <ul class="space-y-2 mb-10 text-sm">
                            <li class="flex items-start gap-3"><i class="fas fa-check-circle text-yellow-500 mt-1"></i> Sound & Musik (Bebas Pilih)</li>
                            <li class="flex items-start gap-3"><i class="fas fa-check-circle text-yellow-500 mt-1"></i> Dokumentasi Foto & Video Shooting</li>
                            <li class="flex items-start gap-3"><i class="fas fa-check-circle text-yellow-500 mt-1"></i> Dekorasi Pelaminan & Panggung</li>
                            <li class="flex items-start gap-3"><i class="fas fa-check-circle text-yellow-500 mt-1"></i> Rias & Baju Pengantin</li>
                            <li class="flex items-start gap-3"><i class="fas fa-check-circle text-yellow-500 mt-1"></i> Baju Keluarga (Jas/Beskap)</li>
                        </ul>
                    </div>
                    <div class="p-8 pt-0">
                        <a href="#contact" class="block text-center bg-yellow-500 text-indigo-900 font-bold py-3 rounded-xl hover:bg-yellow-400 transition">Pesan Sekarang</a>
                    </div>
                </div>

                <!-- Paket B -->
                <div class="package-card bg-white rounded-3xl border border-gray-100 shadow-sm overflow-hidden flex flex-col">
                    <img src="https://images.unsplash.com/photo-1527529482837-4698179dc6ce?auto=format&fit=crop&q=80&w=600" alt="Paket Multimedia" class="w-full h-48 object-cover">
                    <div class="p-8 flex-grow">
                        <h3 class="text-2xl font-bold text-indigo-900 mb-2">Paket B</h3>
                        <p class="text-gray-500 mb-6 italic text-sm">Multimedia & Musik</p>
                        <ul class="space-y-3 mb-10">
                            <li class="flex items-center gap-3"><i class="fas fa-check text-green-500"></i> Sound System & Musik</li>
                            <li class="flex items-center gap-3"><i class="fas fa-check text-green-500"></i> Video Shooting Cinematic</li>
                            <li class="flex items-center gap-3"><i class="fas fa-check text-green-500"></i> Dokumentasi Foto</li>
                        </ul>
                    </div>
                    <div class="p-8 pt-0">
                        <a href="#contact" class="block text-center border-2 border-indigo-900 text-indigo-900 font-bold py-3 rounded-xl hover:bg-indigo-900 hover:text-white transition">Pilih Paket B</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Additional Tools & Logistics -->
    <section class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4">
            <h3 class="text-2xl font-bold text-center text-indigo-900 mb-12">Layanan Logistik & Tambahan</h3>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                <!-- Panggung -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm group">
                    <div class="h-40 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1470225620780-dba8ba36b745?auto=format&fit=crop&q=80&w=400" alt="Panggung" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    </div>
                    <div class="p-4 text-center">
                        <span class="font-bold text-indigo-900">Panggung</span>
                    </div>
                </div>
                <!-- Meja & Kursi -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm group">
                    <div class="h-40 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1519167758481-83f550bb49b3?auto=format&fit=crop&q=80&w=400" alt="Meja Kursi" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    </div>
                    <div class="p-4 text-center">
                        <span class="font-bold text-indigo-900">Meja & Kursi</span>
                    </div>
                </div>
                <!-- Tenda -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm group">
                    <div class="h-40 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?auto=format&fit=crop&q=80&w=400" alt="Tenda" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    </div>
                    <div class="p-4 text-center">
                        <span class="font-bold text-indigo-900">Tenda / Kajang</span>
                    </div>
                </div>
                <!-- Terot -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-sm group">
                    <div class="h-40 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1549417229-aa67d3263c09?auto=format&fit=crop&q=80&w=400" alt="Terot" class="w-full h-full object-cover group-hover:scale-110 transition duration-500">
                    </div>
                    <div class="p-4 text-center">
                        <span class="font-bold text-indigo-900">Terot Lengkap</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section id="portfolio" class="py-24 bg-white px-4">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-indigo-900 mb-4">Portofolio & Dokumentasi</h2>
                <div class="w-20 h-1 bg-yellow-500 mx-auto mb-6"></div>
                <p class="text-gray-600 max-w-2xl mx-auto">Intip momen-momen spesial yang telah kami tangani di berbagai wilayah Sragen dan sekitarnya.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Portfolio 1 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&q=80&w=800" alt="Wedding Sragen" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Wedding EO</span>
                        <h4 class="text-white text-xl font-bold">Resepsi Adat Jawa Modern</h4>
                        <p class="text-gray-300 text-sm">Gedung SMS, Sragen</p>
                    </div>
                </div>
                <!-- Portfolio 2 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1501281668745-f7f57925c3b4?auto=format&fit=crop&q=80&w=800" alt="Music Event" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Music Event</span>
                        <h4 class="text-white text-xl font-bold">Konser Musik Campursari</h4>
                        <p class="text-gray-300 text-sm">Alun-alun Sragen</p>
                    </div>
                </div>
                <!-- Portfolio 3 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&q=80&w=800" alt="Video Shooting" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Multimedia</span>
                        <h4 class="text-white text-xl font-bold">Live Streaming & Videotron</h4>
                        <p class="text-gray-300 text-sm">Gedung Kartini, Sragen</p>
                    </div>
                </div>
                <!-- Portfolio 4 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1469334031218-e382a71b716b?auto=format&fit=crop&q=80&w=800" alt="Dekorasi" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Decoration</span>
                        <h4 class="text-white text-xl font-bold">Dekorasi Outdoor Rustic</h4>
                        <p class="text-gray-300 text-sm">Gemolong, Sragen</p>
                    </div>
                </div>
                <!-- Portfolio 5 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?auto=format&fit=crop&q=80&w=800" alt="Party" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Party Service</span>
                        <h4 class="text-white text-xl font-bold">Tenda & Sound Peresmian</h4>
                        <p class="text-gray-300 text-sm">Masaran, Sragen</p>
                    </div>
                </div>
                <!-- Portfolio 6 -->
                <div class="portfolio-item relative group rounded-2xl overflow-hidden h-80 shadow-lg">
                    <img src="https://images.unsplash.com/photo-1520523839897-bd0b52f945a0?auto=format&fit=crop&q=80&w=800" alt="Organ Tunggal" class="w-full h-full object-cover">
                    <div class="absolute inset-0 img-overlay opacity-0 group-hover:opacity-100 transition duration-300 flex flex-col justify-end p-6">
                        <span class="text-yellow-400 text-sm font-bold uppercase tracking-wider">Music Service</span>
                        <h4 class="text-white text-xl font-bold">Organ Tunggal Khitanan</h4>
                        <p class="text-gray-300 text-sm">Tanon, Sragen</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Music Varieties Section -->
    <section id="music" class="py-24 bg-indigo-50 px-4">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-indigo-900 mb-4">Pilihan Hiburan Musik</h2>
                <div class="w-20 h-1 bg-yellow-500 mx-auto mb-6"></div>
                <p class="text-gray-600 max-w-2xl mx-auto">Aliran musik yang variatif untuk menghidupkan suasana pesta Anda.</p>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-music text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Dangdut</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-guitar text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Campursari</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-keyboard text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Organ Tunggal</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-drum text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Tayub</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-bell text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Klenengan</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-compact-disc text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Keroncong</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-microphone-alt text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Pop</h4>
                </div>
                <div class="bg-white p-6 rounded-2xl text-center shadow-sm border border-indigo-100 group hover:bg-indigo-900 hover:text-white transition duration-300">
                    <i class="fas fa-plus-circle text-3xl mb-4 text-indigo-600 group-hover:text-yellow-400"></i>
                    <h4 class="font-bold">Lainnya</h4>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24 px-4 max-w-7xl mx-auto">
        <div class="bg-indigo-900 rounded-[3rem] p-8 md:p-20 text-white grid lg:grid-cols-2 gap-16 items-center shadow-2xl relative overflow-hidden">
            <div class="absolute -top-24 -left-24 w-64 h-64 bg-indigo-800 rounded-full blur-3xl opacity-50"></div>
            <div class="relative z-10">
                <h2 class="text-4xl md:text-5xl font-bold mb-6">Mulai Rencana Acara Anda</h2>
                <p class="text-indigo-100 mb-10 text-lg">Jangan ragu untuk berkonsultasi mengenai paket yang paling sesuai dengan budget dan keinginan Anda. Kami siap memberikan yang terbaik untuk wilayah Sragen dan sekitarnya.</p>
                <div class="space-y-6">
                    <a href="https://wa.me/6287895986540" target="_blank" class="flex items-center gap-6 group">
                        <div class="w-14 h-14 bg-indigo-800 rounded-2xl flex items-center justify-center group-hover:bg-yellow-500 transition duration-300 text-2xl">
                            <i class="fab fa-whatsapp"></i>
                        </div>
                        <div>
                            <p class="text-indigo-300 text-sm">WhatsApp Fast Response</p>
                            <p class="text-xl font-bold">0878-9598-6540</p>
                        </div>
                    </a>
                    <div class="flex items-center gap-6">
                        <div class="w-14 h-14 bg-indigo-800 rounded-2xl flex items-center justify-center text-2xl">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <p class="text-indigo-300 text-sm">Lokasi Kantor</p>
                            <p class="text-xl font-bold">Sragen, Jawa Tengah</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="bg-white rounded-3xl p-8 text-gray-800 shadow-lg relative z-10">
                <h3 class="text-2xl font-bold mb-6 text-indigo-900 text-center">Formulir Pemesanan</h3>
                <form id="contact-form" class="space-y-5">
                    <div>
                        <label class="block text-sm font-semibold mb-2">Nama Lengkap</label>
                        <input type="text" placeholder="Nama Anda" class="w-full px-5 py-3 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-yellow-500 transition">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold mb-2">Pilih Paket</label>
                        <select class="w-full px-5 py-3 rounded-xl bg-gray-50 border-none focus:ring-2 focus:ring-yellow-500 transition">
                            <option>Paket A (Komplit Wedding)</option>
                            <option>Paket B (Multimedia & Musik)</option>
                            <option>Paket C (Esensial Musik)</option>
                            <option>Custom / Hanya Tambahan</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-sm font-semibold mb-2">Detail Pesanan</label>
                        <textarea placeholder="Contoh: Tambah Tenda 3 Plong, Panggung 6x8m, Musik Campursari" class="w-full px-5 py-3 rounded-xl bg-gray-50 border-none h-32 focus:ring-2 focus:ring-yellow-500 transition"></textarea>
                    </div>
                    <button type="button" onclick="handleSubmit()" class="w-full bg-indigo-900 text-white font-bold py-4 rounded-xl hover:bg-indigo-800 transition shadow-lg shadow-indigo-900/20">Kirim Penawaran</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-white py-16 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4">
            <div class="flex flex-col md:flex-row justify-between items-center gap-10 mb-12">
                <div class="text-3xl font-bold text-indigo-900">
                    Putu Pandhu <span class="text-yellow-500">Ent.</span>
                </div>
                <div class="flex gap-10 font-semibold text-gray-600">
                    <a href="#home" class="hover:text-indigo-900">Beranda</a>
                    <a href="#packages" class="hover:text-indigo-900">Paket</a>
                    <a href="#portfolio" class="hover:text-indigo-900">Portofolio</a>
                </div>
                <div class="flex gap-4">
                    <a href="#" class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-600 hover:bg-indigo-900 hover:text-white transition"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-600 hover:bg-indigo-900 hover:text-white transition"><i class="fab fa-facebook-f"></i></a>
                    <a href="#" class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-gray-600 hover:bg-indigo-900 hover:text-white transition"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
            <div class="text-center text-gray-400 text-sm">
                <p>&copy; 2024 Putu Pandhu Entertainment - Solusi Event Organizer Terbaik di Sragen.</p>
            </div>
        </div>
    </footer>

    <!-- Success Toast -->
    <div id="toast" class="fixed bottom-10 left-1/2 -translate-x-1/2 bg-indigo-900 text-white px-10 py-5 rounded-2xl shadow-2xl transform translate-y-32 opacity-0 transition-all duration-500 z-[100] border border-indigo-700 flex items-center gap-4">
        <div class="w-8 h-8 bg-green-500 rounded-full flex items-center justify-center text-xs">
            <i class="fas fa-check"></i>
        </div>
        <span class="font-bold">Permintaan Berhasil Dikirim!</span> Tim kami akan segera menghubungi Anda.
    </div>

    <script>
        const btn = document.getElementById('mobile-menu-button');
        const menu = document.getElementById('mobile-menu');

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });

        function handleSubmit() {
            const toast = document.getElementById('toast');
            toast.classList.remove('translate-y-32', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            document.getElementById('contact-form').reset();
            setTimeout(() => {
                toast.classList.add('translate-y-32', 'opacity-0');
                toast.classList.remove('translate-y-0', 'opacity-100');
            }, 5000);
        }

        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.classList.add('shadow-lg', 'bg-white');
            } else {
                nav.classList.remove('shadow-lg');
            }
        });
    </script>
</body>
</html>
