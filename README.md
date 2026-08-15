[new 1.html](https://github.com/user-attachments/files/31109040/new.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ChronoVault | Luxury Timepieces & Collectibles</title>
    <style>
        :root {
            --primary: #d4af37; /* Gold accent for luxury */
            --primary-hover: #b89728;
            --bg-dark: #0b0f19;
            --bg-card: #131b2e;
            --text-light: #f3f4f6;
            --text-muted: #9ca3af;
            --accent: #e5c158;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-light);
            line-height: 1.6;
        }

        /* Navigation */
        header {
            background: rgba(11, 15, 25, 0.95);
            backdrop-filter: blur(10px);
            position: fixed;
            top: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 5%;
            z-index: 1000;
            border-bottom: 1px solid #1e293b;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary);
            text-decoration: none;
            letter-spacing: 1px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
            align-items: center;
        }

        nav a {
            color: var(--text-light);
            text-decoration: none;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--primary);
        }

        .profile-btn {
            background: var(--primary);
            padding: 0.5rem 1rem;
            border-radius: 6px;
            cursor: pointer;
            border: none;
            color: var(--bg-dark);
            font-weight: bold;
            transition: background 0.3s;
        }

        .profile-btn:hover {
            background: var(--primary-hover);
        }

        /* Hero Section */
        .hero {
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 1rem;
            background: linear-gradient(rgba(11, 15, 25, 0.8), rgba(11, 15, 25, 0.95)), url('http://googleusercontent.com/image_collection/image_retrieval/5026120049717993464_0') no-repeat center center/cover;
            margin-top: 60px;
        }

        .hero h1 {
            font-size: 3.2rem;
            margin-bottom: 1rem;
            max-width: 800px;
            color: #ffffff;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            max-width: 600px;
        }

        .cta-btn {
            background: var(--primary);
            color: var(--bg-dark);
            padding: 0.8rem 2.2rem;
            border-radius: 4px;
            font-weight: bold;
            text-decoration: none;
            transition: transform 0.3s, background 0.3s;
        }

        .cta-btn:hover {
            transform: scale(1.05);
            background: var(--primary-hover);
        }

        /* Gallery Section */
        .container {
            max-width: 1200px;
            margin: 4rem auto;
            padding: 0 2rem;
        }

        .section-title {
            font-size: 2rem;
            margin-bottom: 2rem;
            border-left: 4px solid var(--primary);
            padding-left: 1rem;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .image-card {
            background: var(--bg-card);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.5);
            transition: transform 0.3s, box-shadow 0.3s;
            border: 1px solid #1e293b;
        }

        .image-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 8px 20px rgba(212, 175, 55, 0.15);
        }

        .image-card img {
            width: 100%;
            height: 260px;
            object-fit: cover;
        }

        .card-content {
            padding: 1.5rem;
        }

        .card-title {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            color: #ffffff;
        }

        .card-price {
            color: var(--primary);
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .buy-btn {
            display: block;
            width: 100%;
            text-align: center;
            background: transparent;
            color: var(--primary);
            border: 1px solid var(--primary);
            padding: 0.7rem;
            border-radius: 4px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
        }

        .buy-btn:hover {
            background: var(--primary);
            color: var(--bg-dark);
        }

        /* Information Section */
        .info-section {
            background: var(--bg-card);
            padding: 4rem 2rem;
            margin-top: 4rem;
            border-top: 1px solid #1e293b;
            border-bottom: 1px solid #1e293b;
        }

        .info-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2.5rem;
        }

        .info-box h3 {
            color: var(--primary);
            margin-bottom: 0.8rem;
            font-size: 1.2rem;
        }

        .info-box p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 2.5rem;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* Login Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }

        .modal-content {
            background: var(--bg-card);
            padding: 2.5rem;
            border-radius: 8px;
            width: 100%;
            max-width: 400px;
            position: relative;
            border: 1px solid #1e293b;
        }

        .modal-content h2 {
            margin-bottom: 1.5rem;
            color: #ffffff;
        }

        .form-group {
            margin-bottom: 1.2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        .form-group input {
            width: 100%;
            padding: 0.8rem;
            background: var(--bg-dark);
            border: 1px solid #334155;
            border-radius: 4px;
            color: white;
        }

        .close-modal {
            position: absolute;
            top: 1rem; right: 1rem;
            background: none; border: none;
            color: white; font-size: 1.4rem;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <!-- Header & Nav -->
    <header>
        <a href="#" class="logo">CHRONOVAULT</a>
        <nav>
            <ul>
                <li><a href="#collection">Collection</a></li>
                <li><a href="#details">Authenticity</a></li>
                <li><button class="profile-btn" onclick="toggleModal()">Sign In / Profile</button></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Timeless Elegance on Your Wrist</h1>
        <p>Explore an exclusive catalog of master-crafted timepieces with verified provenance and secure delivery.</p>
        <a href="#collection" class="cta-btn">View Timepieces</a>
    </section>

    <!-- Gallery Section -->
    <div class="container" id="collection">
        <h2 class="section-title">Exclusive Timepieces</h2>
        <div class="gallery-grid">
            
            <!-- Watch Item 1 -->
            <div class="image-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/5026120049717993464_0" alt="Luxury Chronograph Watch">
                <div class="card-content">
                    <h3 class="card-title">Aethelgard Royal Chrono</h3>
                    <div class="card-price">$4,850.00</div>
                    <a href="https://example.com/checkout-watch-1" target="_blank" class="buy-btn">Purchase Timepiece</a>
                </div>
            </div>

            <!-- Watch Item 2 -->
            <div class="image-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/5026120049717993464_1" alt="Classic Gold Watch">
                <div class="card-content">
                    <h3 class="card-title">Vanguard Heritage Gold</h3>
                    <div class="card-price">$6,200.00</div>
                    <a href="https://example.com/checkout-watch-2" target="_blank" class="buy-btn">Purchase Timepiece</a>
                </div>
            </div>

            <!-- Watch Item 3 -->
            <div class="image-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/5026120049717993464_2" alt="Modern Minimalist Watch">
                <div class="card-content">
                    <h3 class="card-title">Eclipse Minimalist Steel</h3>
                    <div class="card-price">$2,450.00</div>
                    <a href="https://example.com/checkout-watch-3" target="_blank" class="buy-btn">Purchase Timepiece</a>
                </div>
            </div>

            <!-- Watch Item 4 -->
            <div class="image-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/5026120049717993464_3" alt="Aviator Edition Watch">
                <div class="card-content">
                    <h3 class="card-title">Skyhawk Aviator Edition</h3>
                    <div class="card-price">$3,900.00</div>
                    <a href="https://example.com/checkout-watch-4" target="_blank" class="buy-btn">Purchase Timepiece</a>
                </div>
            </div>

        </div>
    </div>

    <!-- Specific Information Section -->
    <section class="info-section" id="details">
        <div class="info-grid">
            <div class="info-box">
                <h3>100% Certified Authentic</h3>
                <p>Every watch in our vault undergoes a rigorous multi-point inspection by certified master horologists to verify serial numbers and internal movements.</p>
            </div>
            <div class="info-box">
                <h3>Insured Global Shipping</h3>
                <p>We provide fully insured, trackable, and signature-required white-glove international shipping direct to your doorstep.</p>
            </div>
            <div class="info-box">
                <h3>Comprehensive Warranty</h3>
                <p>Enjoy complete peace of mind with our extended 5-year mechanical warranty, covering internal components and maintenance check-ups.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 ChronoVault Luxury Timepieces. All rights reserved.</p>
    </footer>

    <!-- Login Modal -->
    <div class="modal" id="loginModal">
        <div class="modal-content">
            <button class="close-modal" onclick="toggleModal()">&times;</button>
            <h2>Client Portal Login</h2>
            <form onsubmit="handleLogin(event)">
                <div class="form-group">
                    <label>Client Email</label>
                    <input type="email" placeholder="client@luxury.com" required>
                </div>
                <div class="form-group">
                    <label>Secure Password</label>
                    <input type="password" placeholder="••••••••" required>
                </div>
                <button type="submit" class="cta-btn" style="width: 100%; margin-top: 1rem; border: none; cursor: pointer;">Access Profile & Vault</button>
            </form>
        </div>
    </div>

    <script>
        function toggleModal() {
            const modal = document.getElementById('loginModal');
            modal.style.display = modal.style.display === 'flex' ? 'none' : 'flex';
        }

        function handleLogin(event) {
            event.preventDefault();
            alert("Successfully logged into your client profile!");
            toggleModal();
        }
    </script>
</body>
</html>
