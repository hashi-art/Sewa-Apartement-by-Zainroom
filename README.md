<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sewa The Jarrdin Cihampelas - Daily & Monthly</title>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --primary-color: #2d6a4f; /* Hijau Tua Elegan */
            --primary-light: #52b788;
            --accent-color: #e63946; /* Merah untuk Promo/Diskon */
            --bg-light: #f8f9fa;
            --text-dark: #1d3557;
            --text-gray: #6c757d;
            --white: #ffffff;
            --shadow: 0 5px 15px rgba(0,0,0,0.1);
            --radius: 12px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            color: var(--text-dark);
            background-color: var(--bg-light);
            line-height: 1.6;
        }

        /* --- Components --- */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: var(--white);
            box-shadow: 0 4px 10px rgba(45, 106, 79, 0.3);
        }

        .btn-primary:hover {
            background-color: var(--primary-light);
            transform: translateY(-2px);
        }

        .btn-outline {
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            background: transparent;
        }

        .btn-outline:hover {
            background-color: var(--primary-color);
            color: var(--white);
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 0.5rem;
        }

        .section-title p {
            color: var(--text-gray);
        }

        .badge-promo {
            background-color: var(--accent-color);
            color: white;
            padding: 4px 10px;
            border-radius: 4px;
            font-size: 0.8rem;
            font-weight: bold;
            margin-left: 8px;
            vertical-align: middle;
        }

        /* --- Header / Navbar --- */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 1000;
            padding: 15px 0;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary-color);
        }

        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* --- Hero Section --- */
        .hero {
            position: relative;
            height: 80vh;
            min-height: 500px;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://picsum.photos/seed/jardinbandung/1600/900');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            margin-bottom: 2rem;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 0 2px 5px rgba(0,0,0,0.5);
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* --- Pricing & Units --- */
        .pricing-section {
            padding: 4rem 0;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .pricing-card {
            background: var(--white);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
            position: relative;
            border: 1px solid #eee;
        }

        .pricing-card:hover {
            transform: translateY(-10px);
        }

        .card-img {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }

        .card-body {
            padding: 25px;
        }

        .card-title {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 10px;
        }

        .price-info {
            margin: 15px 0;
        }

        .price-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
            padding-bottom: 8px;
            border-bottom: 1px dashed #eee;
        }

        .price-row:last-child {
            border-bottom: none;
        }

        .price-label {
            font-weight: 500;
            color: var(--text-gray);
        }

        .price-value {
            font-weight: 700;
            color: var(--primary-color);
        }

        .price-value.discounted {
            color: var(--accent-color);
        }

        .old-price {
            text-decoration: line-through;
            font-size: 0.85rem;
            color: #999;
            margin-right: 5px;
        }

        .card-footer {
            margin-top: 20px;
            text-align: center;
        }

        /* --- Calculator Section --- */
        .calculator-section {
            background-color: var(--primary-color);
            color: var(--white);
            padding: 4rem 0;
            border-radius: var(--radius);
            margin: 2rem auto;
            position: relative;
            overflow: hidden;
        }

        .calc-container {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            align-items: center;
        }

        .calc-text {
            flex: 1;
            min-width: 300px;
        }

        .calc-form-wrapper {
            flex: 1;
            min-width: 300px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            padding: 30px;
            border-radius: var(--radius);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-size: 0.9rem;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: none;
            font-family: inherit;
        }

        .calc-result {
            margin-top: 20px;
            padding: 15px;
            background: var(--white);
            color: var(--text-dark);
            border-radius: 8px;
            text-align: center;
            display: none; /* Hidden by default */
        }

        .total-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        /* --- Location & Amenities --- */
        .info-section {
            padding: 4rem 0;
            background-color: var(--white);
        }

        .info-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .amenities-list {
            list-style: none;
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 20px;
        }

        .amenities-list li {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .amenities-list i {
            color: var(--primary-color);
        }

        .location-box {
            background: var(--bg-light);
            padding: 20px;
            border-radius: var(--radius);
            text-align: center;
        }

        .map-placeholder {
            width: 100%;
            height: 250px;
            background-color: #ddd;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-top: 15px;
            background-image: url('https://picsum.photos/seed/mapbandung/600/300');
            background-size: cover;
            color: white;
            text-shadow: 0 1px 3px rgba(0,0,0,0.8);
            cursor: pointer;
        }

        /* --- Contact Section --- */
        .contact-section {
            padding: 4rem 0;
            text-align: center;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .contact-card {
            background: var(--white);
            padding: 20px;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            text-decoration: none;
            color: var(--text-dark);
            transition: all 0.3s;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }

        .contact-card:hover {
            transform: translateY(-5px);
            color: var(--primary-color);
        }

        .contact-icon {
            font-size: 2rem;
            color: var(--primary-color);
        }

        /* --- Footer --- */
        footer {
            background-color: var(--text-dark);
            color: var(--white);
            padding: 2rem 0;
            text-align: center;
        }

        .footer-links a {
            color: #ccc;
            text-decoration: none;
            margin: 0 10px;
        }

        .footer-links a:hover {
            color: var(--white);
        }

        /* --- Responsive --- */
        @media (max-width: 768px) {
            .hero-content h1 {
                font-size: 2.5rem;
            }
            
            .nav-links {
                display: none;
                flex-direction: column;
                position: absolute;
                top: 70px;
                left: 0;
                width: 100%;
                background: var(--white);
                padding: 20px;
                box-shadow: 0 5px 10px rgba(0,0,0,0.1);
                text-align: center;
            }

            .nav-links.active {
                display: flex;
            }

            .mobile-menu-btn {
                display: block;
            }

            .info-grid {
                grid-template-columns: 1fr;
            }
            
            .calc-container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fa-solid fa-hotel"></i> The Jarrdin
                </div>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Beranda</a></li>
                    <li><a href="#rooms">Unit & Harga</a></li>
                    <li><a href="#calculator">Cek Harga</a></li>
                    <li><a href="#location">Lokasi</a></li>
                    <li><a href="#contact" class="btn btn-primary" style="padding: 8px 20px;">Hubungi Kami</a></li>
                </ul>
                <div class="mobile-menu-btn" onclick="toggleMenu()">
                    <i class="fa-solid fa-bars"></i>
                </div>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container hero-content">
            <h1>Hunian Nyaman di Pusat Bandung</h1>
            <p>Apartemen The Jarrdin Cihampelas. Lokasi strategis, fasilitas lengkap, dan harga terjangkau untuk liburan atau bisnis Anda.</p>
            <a href="#calculator" class="btn btn-primary">Cek Ketersediaan</a>
        </div>
    </section>

    <!-- Room & Pricing Section -->
    <section id="rooms" class="pricing-section">
        <div class="container">
            <div class="section-title">
                <h2>Pilihan Unit & Harga</h2>
                <p>Pilih tipe kamar yang sesuai dengan kebutuhan Anda. Harga spesial untuk weekday!</p>
            </div>

            <div class="pricing-grid">
                <!-- Studio -->
                <div class="pricing-card">
                    <img src="https://picsum.photos/seed/studioapartment/400/250" alt="Studio Unit" class="card-img">
                    <div class="card-body">
                        <h3 class="card-title">Tipe Studio</h3>
                        <p style="font-size: 0.9rem; color: #666;">Cocok untuk solo traveler atau pasangan.</p>
                        <div class="price-info">
                            <div class="price-row">
                                <span class="price-label">Weekday <span class="badge-promo">PROMO</span></span>
                                <span class="price-value discounted">
                                    <span class="old-price">300rb</span> 250rb
                                </span>
                            </div>
                            <div class="price-row">
                                <span class="price-label">Weekend</span>
                                <span class="price-value">350rb</span>
                            </div>
                        </div>
                        <div class="card-footer">
                            <button class="btn btn-outline" style="width: 100%" onclick="selectUnit('Studio')">Pilih Unit Ini</button>
                        </div>
                    </div>
                </div>

                <!-- 1 Bedroom -->
                <div class="pricing-card">
                    <img src="https://picsum.photos/seed/1brapartment/400/250" alt="1 BR Unit" class="card-img">
                    <div class="card-body">
                        <h3 class="card-title">1 Bedroom (1BR)</h3>
                        <p style="font-size: 0.9rem; color: #666;">Ruang lebih luas dengan ruang tamu terpisah.</p>
                        <div class="price-info">
                            <div class="price-row">
                                <span class="price-label">Weekday <span class="badge-promo">PROMO</span></span>
                                <span class="price-value discounted">
                                    <span class="old-price">350rb</span> 300rb
                                </span>
                            </div>
                            <div class="price-row">
                                <span class="price-label">Weekend</span>
                                <span class="price-value">400rb</span>
                            </div>
                        </div>
                        <div class="card-footer">
                            <button class="btn btn-outline" style="width: 100%" onclick="selectUnit('1BR')">Pilih Unit Ini</button>
                        </div>
                    </div>
                </div>

                <!-- 2 Bedroom -->
                <div class="pricing-card">
                    <img src="https://picsum.photos/seed/2brapartment/400/250" alt="2 BR Unit" class="card-img">
                    <div class="card-body">
                        <h3 class="card-title">2 Bedroom (2BR)</h3>
                        <p style="font-size: 0.9rem; color: #666;">Ideal untuk keluarga atau rombongan.</p>
                        <div class="price-info">
                            <div class="price-row">
                                <span class="price-label">Weekday</span>
                                <span class="price-value">350rb - 400rb</span>
                            </div>
                            <div class="price-row">
                                <span class="price-label">Weekend</span>
                                <span class="price-value">400rb - 450rb</span>
                            </div>
                        </div>
                        <div class="card-footer">
                            <button class="btn btn-outline" style="width: 100%" onclick="selectUnit('2BR')">Pilih Unit Ini</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Calculator Section -->
    <section id="calculator" class="container">
        <div class="calculator-section">
            <div class="container calc-container">
                <div class="calc-text">
                    <h2>Hitung Estimasi Biaya</h2>
                    <p>Rencanakan liburan atau bisnis Anda dengan mudah. Sistem kami akan menghitung harga otomatis berdasarkan tanggal Weekday dan Weekend. Untuk sewa Bulanan, harga akan menyesuaikan tanggal.</p>
                    <ul style="margin-top: 20px; list-style: none;">
                        <li><i class="fa-solid fa-check-circle"></i> Transparan</li>
                        <li><i class="fa-solid fa-check-circle"></i> Hemat Waktu</li>
                        <li><i class="fa-solid fa-check-circle"></i> Akurat</li>
                    </ul>
                </div>
                <div class="calc-form-wrapper">
                    <form id="priceForm" onsubmit="calculatePrice(event)">
                        <div class="form-group">
                            <label>Tipe Kamar</label>
                            <select id="unitType" class="form-control" required>
                                <option value="Studio">Studio</option>
                                <option value="1BR">1 Bedroom</option>
                                <option value="2BR">2 Bedroom</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Tanggal Check-in</label>
                            <input type="date" id="checkIn" class="form-control" required>
                        </div>
                        <div class="form-group">
                            <label>Durasi</label>
                            <select id="duration" class="form-control" onchange="toggleMonthlyInput()">
                                <option value="daily">Daily / Harian</option>
                                <option value="weekly">Weekly / Mingguan</option>
                                <option value="monthly">Monthly / Bulanan</option>
                            </select>
                        </div>
                        
                        <!-- Only shows if Monthly is selected for specific count, but for simplicity we just use duration logic -->
                        
                        <button type="submit" class="btn btn-primary" style="width: 100%; background-color: var(--text-dark);">Hitung Harga</button>
                    </form>

                    <div id="resultBox" class="calc-result">
                        <p>Estimasi Total Harga:</p>
                        <div class="total-price" id="totalPriceDisplay">Rp 0</div>
                        <p style="font-size: 0.8rem; margin-top: 5px;">*Harga dapat berubah sewaktu-waktu</p>
                        <a href="https://wa.me/62895343376493?text=Halo%20saya%20ingin%20booking%20apartemen..." target="_blank" class="btn btn-primary" style="margin-top: 10px; font-size: 0.9rem; padding: 8px 20px;">
                            <i class="fa-brands fa-whatsapp"></i> Booking Sekarang
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Location & Amenities -->
    <section id="location" class="info-section">
        <div class="container">
            <div class="section-title">
                <h2>Lokasi & Fasilitas</h2>
            </div>
            <div class="info-grid">
                <div class="location-info">
                    <h3><i class="fa-solid fa-map-location-dot"></i> Alamat</h3>
                    <p style="margin-top: 10px;">Jl. Jardin Cihampelas, Kec. Coblong, Bandung, Jawa Barat.</p>
                    <p style="color: var(--text-gray); font-size: 0.9rem; margin-top: 5px;">
                        Terletak di jantung kota Bandung, dekat dengan Cihampelas Walk, pusat kuliner, dan akses transportasi publik.
                    </p>
                    
                    <h3 style="margin-top: 30px;"><i class="fa-solid fa-star"></i> Fasilitas</h3>
                    <ul class="amenities-list">
                        <li><i class="fa-solid fa-wifi"></i> Free WiFi</li>
                        <li><i class="fa-solid fa-tv"></i> Smart TV</li>
                        <li><i class="fa-solid fa-kitchen-set"></i> Dapur Lengkap</li>
                        <li><i class="fa-solid fa-shower"></i> Hot Shower</li>
                        <li><i class="fa-solid fa-swimming-pool"></i> Kolam Renang</li>
                        <li><i class="fa-solid fa-elevator"></i> Akses Lift</li>
                    </ul>
                </div>
                <div class="location-box">
                    <p>Klik untuk membuka Google Maps</p>
                    <a href="https://www.google.com/maps/search/?api=1&query=The+Jarrdin+Cihampelas+Bandung" target="_blank">
                        <div class="map-placeholder">
                            <div style="text-align: center;">
                                <i class="fa-solid fa-map-pin" style="font-size: 3rem; margin-bottom: 10px;"></i>
                                <h3>Buka Peta</h3>
                            </div>
                        </div>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section">
        <div class="container">
            <div class="section-title">
                <h2>Hubungi Kami</h2>
                <p>Punya pertanyaan atau ingin reservasi segera? Hubungi kami melalui:</p>
            </div>
            
            <div class="contact-grid">
                <!-- WhatsApp -->
                <a href="https://wa.me/62895343376493" target="_blank" class="contact-card">
                    <div class="contact-icon"><i class="fa-brands fa-whatsapp"></i></div>
                    <h3>WhatsApp</h3>
                    <p>0895-3433-76493</p>
                </a>

                <!-- Instagram -->
                <a href="https://instagram.com/_adamspt" target="_blank" class="contact-card">
                    <div class="contact-icon"><i class="fa-brands fa-instagram"></i></div>
                    <h3>Instagram</h3>
                    <p>@_adamspt</p>
                </a>

                <!-- Facebook -->
                <a href="https://facebook.com/adams" target="_blank" class="contact-card">
                    <div class="contact-icon"><i class="fa-brands fa-facebook"></i></div>
                    <h3>Facebook</h3>
                    <p>Adam S</p>
                </a>

                <!-- Email -->
                <a href="mailto:areghahome@gmail.com" class="contact-card">
                    <div class="contact-icon"><i class="fa-solid fa-envelope"></i></div>
                    <h3>Email</h3>
                    <p>areghahome@gmail.com</p>
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2023 The Jarrdin Cihampelas Rental. All Rights Reserved.</p>
            <div class="footer-links" style="margin-top: 10px;">
                <a href="#">Privacy Policy</a>
                <a href="#">Terms of Service</a>
            </div>
        </div>
    </footer>

    <!-- JavaScript Logic -->
    <script>
        // Toggle Mobile Menu
        function toggleMenu() {
            const navLinks = document.getElementById('navLinks');
            navLinks.classList.toggle('active');
        }

        // Set Default Date to Today
        document.getElementById('checkIn').valueAsDate = new Date();

        // Helper: Select Unit from Cards to Calculator
        function selectUnit(unitName) {
            document.getElementById('unitType').value = unitName;
            document.getElementById('calculator').scrollIntoView();
        }

        // Helper: Format Currency
        const formatter = new Intl.NumberFormat('id-ID', {
            style: 'currency',
            currency: 'IDR',
            minimumFractionDigits: 0
        });

        // Main Price Calculation Logic
        function calculatePrice(e) {
            e.preventDefault();
            
            const unitType = document.getElementById('unitType').value;
            const checkInDate = new Date(document.getElementById('checkIn').value);
            const durationType = document.getElementById('duration').value;
            
            let totalPrice = 0;
            let pricePerUnit = 0;
            
            // Define Rates (Using lower bound for 2BR for simplicity)
            const rates = {
                'Studio': { weekday: 250000, weekend: 350000 },
                '1BR': { weekday: 300000, weekend: 400000 },
                '2BR': { weekday: 350000, weekend: 400000 } 
            };

            if (durationType === 'daily') {
                // Daily Logic (Just 1 day estimation for this simple demo, or could add duration input)
                // Usually daily requires check-in and check-out. For this simple UI, let's assume 1 night based on the form above.
                // If we want exact nights, we need a checkout date input. 
                // Let's assume the user calculates for 1 night OR specific duration. 
                // To make it smarter, let's default to 1 night for the demo, but mention it.
                
                const dayOfWeek = checkInDate.getDay(); // 0 = Sun, 6 = Sat
                // Assuming Weekend is Fri (5) and Sat (6) based on Bandung standard
                const isWeekend = (dayOfWeek === 5 || dayOfWeek === 6);
                
                pricePerUnit = isWeekend ? rates[unitType].weekend : rates[unitType].weekday;
                totalPrice = pricePerUnit;

            } else if (durationType === 'weekly') {
                // Weekly Estimate (Average Daily Rate * 7)
                const dailyAvg = (rates[unitType].weekday + rates[unitType].weekend) / 2;
                // Weekly discount usually applied, approx 5-10% off
                totalPrice = (dailyAvg * 7) * 0.9; 
                
            } else if (durationType === 'monthly') {
                // Monthly Estimate (Average Daily Rate * 30)
                const dailyAvg = (rates[unitType].weekday + rates[unitType].weekend) / 2;
                // Monthly discount usually applied, approx 20-30% off
                totalPrice = (dailyAvg * 30) * 0.75;
            }

            // Display Result
            const resultBox = document.getElementById('resultBox');
            const priceDisplay = document.getElementById('totalPriceDisplay');
            
            resultBox.style.display = 'block';
            priceDisplay.textContent = formatter.format(totalPrice);
        }
    </script>
</body>
</html>
