<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="APLEX DESIGNS - Premium Creative Design Agency specializing in innovative digital solutions, branding, and web design.">
    <meta name="keywords" content="design agency, creative studio, web design, branding, digital solutions">
    <meta name="author" content="APLEX DESIGNS">
    <title>APLEX DESIGNS - Premium Creative Design Agency</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon-cyan: #00fff5;
            --neon-pink: #ff006e;
            --neon-purple: #b537f2;
            --neon-yellow: #ffea00;
            --dark-bg: #0a0a0f;
            --dark-surface: #14141f;
            --dark-card: #1a1a2e;
            --text-primary: #ffffff;
            --text-secondary: #b4b4c8;
            --glass-bg: rgba(26, 26, 46, 0.7);
            --glass-border: rgba(255, 255, 255, 0.1);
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
            font-family: 'Syne', sans-serif;
            background-color: var(--dark-bg);
            color: var(--text-primary);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Animated Background */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: linear-gradient(135deg, var(--dark-bg) 0%, #1a0a2e 100%);
        }

        .bg-animation::before {
            content: '';
            position: absolute;
            width: 500px;
            height: 500px;
            background: radial-gradient(circle, rgba(181, 55, 242, 0.15) 0%, transparent 70%);
            border-radius: 50%;
            top: -250px;
            right: -250px;
            animation: float 20s infinite ease-in-out;
        }

        .bg-animation::after {
            content: '';
            position: absolute;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(0, 255, 245, 0.1) 0%, transparent 70%);
            border-radius: 50%;
            bottom: -200px;
            left: -200px;
            animation: float 15s infinite ease-in-out reverse;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(100px, 100px) scale(1.1); }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 5%;
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
            z-index: 1000;
            transition: all 0.3s ease;
        }

        nav.scrolled {
            padding: 1rem 5%;
            box-shadow: 0 10px 40px rgba(0, 255, 245, 0.1);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: 2px;
            text-shadow: 0 0 30px rgba(0, 255, 245, 0.5);
        }

        .nav-links {
            display: flex;
            gap: 3rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-primary);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            letter-spacing: 0.5px;
            position: relative;
            transition: color 0.3s ease;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, var(--neon-cyan), var(--neon-pink));
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--neon-cyan);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .menu-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
            z-index: 1001;
        }

        .menu-toggle span {
            width: 25px;
            height: 3px;
            background: var(--neon-cyan);
            border-radius: 3px;
            transition: all 0.3s ease;
        }

        /* Hero Section */
        #home {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 5%;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 1400px;
            text-align: center;
            z-index: 1;
        }

        .hero-subtitle {
            font-size: 1rem;
            color: var(--neon-cyan);
            letter-spacing: 4px;
            text-transform: uppercase;
            margin-bottom: 1rem;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards 0.2s;
        }

        .hero-title {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(3rem, 10vw, 7rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-pink), var(--neon-purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards 0.4s;
        }

        .hero-description {
            font-size: 1.25rem;
            color: var(--text-secondary);
            max-width: 700px;
            margin: 0 auto 3rem;
            line-height: 1.8;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards 0.6s;
        }

        .hero-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards 0.8s;
        }

        .btn {
            padding: 1rem 2.5rem;
            font-size: 1rem;
            font-weight: 700;
            text-decoration: none;
            border-radius: 50px;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-family: 'Syne', sans-serif;
            letter-spacing: 0.5px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            color: var(--dark-bg);
            box-shadow: 0 10px 40px rgba(0, 255, 245, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 50px rgba(0, 255, 245, 0.5);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-primary);
            border: 2px solid var(--neon-cyan);
        }

        .btn-secondary:hover {
            background: var(--neon-cyan);
            color: var(--dark-bg);
            transform: translateY(-3px);
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Floating Elements */
        .floating-element {
            position: absolute;
            opacity: 0.1;
            animation: floatRandom 20s infinite ease-in-out;
        }

        .floating-element:nth-child(1) {
            top: 20%;
            left: 10%;
            width: 100px;
            height: 100px;
            border: 3px solid var(--neon-cyan);
            border-radius: 50%;
        }

        .floating-element:nth-child(2) {
            top: 60%;
            right: 15%;
            width: 80px;
            height: 80px;
            border: 3px solid var(--neon-pink);
            transform: rotate(45deg);
        }

        @keyframes floatRandom {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            33% { transform: translate(30px, -30px) rotate(120deg); }
            66% { transform: translate(-20px, 20px) rotate(240deg); }
        }

        /* Section Styles */
        section {
            padding: 8rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 5rem;
        }

        .section-subtitle {
            font-size: 0.9rem;
            color: var(--neon-cyan);
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 0.5rem;
        }

        .section-title {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 800;
            margin-bottom: 1rem;
        }

        .section-description {
            color: var(--text-secondary);
            font-size: 1.1rem;
            max-width: 700px;
            margin: 0 auto;
        }

        /* Glassmorphism Cards */
        .glass-card {
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            padding: 2.5rem;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .glass-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 255, 245, 0.1), transparent);
            transition: left 0.5s ease;
        }

        .glass-card:hover::before {
            left: 100%;
        }

        .glass-card:hover {
            transform: translateY(-10px);
            border-color: var(--neon-cyan);
            box-shadow: 0 20px 60px rgba(0, 255, 245, 0.2);
        }

        /* About Section */
        .about-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 4rem;
        }

        .stat-card {
            text-align: center;
        }

        .stat-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 4rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-pink));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 0.5rem;
        }

        .stat-label {
            color: var(--text-secondary);
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Services Section */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            position: relative;
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            display: inline-block;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .service-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .service-description {
            color: var(--text-secondary);
            line-height: 1.8;
        }

        /* Portfolio Section */
        .portfolio-filters {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 3rem;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 0.75rem 2rem;
            background: transparent;
            color: var(--text-secondary);
            border: 1px solid var(--glass-border);
            border-radius: 50px;
            cursor: pointer;
            font-family: 'Syne', sans-serif;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .filter-btn.active,
        .filter-btn:hover {
            background: var(--neon-cyan);
            color: var(--dark-bg);
            border-color: var(--neon-cyan);
            transform: translateY(-2px);
        }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .portfolio-item {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            height: 400px;
            cursor: pointer;
            transition: all 0.4s ease;
        }

        .portfolio-item.hidden {
            display: none;
        }

        .portfolio-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
        }

        .portfolio-item:hover .portfolio-image {
            transform: scale(1.1);
        }

        .portfolio-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(10, 10, 15, 0.95), transparent);
            padding: 2rem;
            transform: translateY(100%);
            transition: transform 0.4s ease;
        }

        .portfolio-item:hover .portfolio-overlay {
            transform: translateY(0);
        }

        .portfolio-category {
            color: var(--neon-cyan);
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 0.5rem;
        }

        .portfolio-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .portfolio-description {
            color: var(--text-secondary);
            font-size: 0.95rem;
        }

        /* Pricing Section */
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 4rem;
        }

        .pricing-card {
            position: relative;
            text-align: center;
        }

        .pricing-card.featured {
            transform: scale(1.05);
        }

        .pricing-card.featured .glass-card {
            border-color: var(--neon-cyan);
            box-shadow: 0 20px 60px rgba(0, 255, 245, 0.3);
        }

        .pricing-badge {
            position: absolute;
            top: -15px;
            right: 20px;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            color: var(--dark-bg);
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .pricing-name {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .pricing-price {
            font-size: 3rem;
            font-weight: 900;
            color: var(--neon-cyan);
            margin-bottom: 0.5rem;
        }

        .pricing-period {
            color: var(--text-secondary);
            margin-bottom: 2rem;
        }

        .pricing-features {
            list-style: none;
            margin-bottom: 2rem;
            text-align: left;
        }

        .pricing-features li {
            padding: 0.75rem 0;
            border-bottom: 1px solid var(--glass-border);
            color: var(--text-secondary);
        }

        .pricing-features li::before {
            content: '✓';
            color: var(--neon-cyan);
            font-weight: 700;
            margin-right: 1rem;
        }

        /* Testimonials */
        .testimonial-slider {
            position: relative;
            max-width: 900px;
            margin: 0 auto;
            padding: 2rem 0;
        }

        .testimonial-slide {
            display: none;
            text-align: center;
        }

        .testimonial-slide.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .testimonial-content {
            font-size: 1.3rem;
            font-style: italic;
            line-height: 1.8;
            margin-bottom: 2rem;
            color: var(--text-primary);
        }

        .testimonial-author {
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }

        .testimonial-role {
            color: var(--text-secondary);
        }

        .testimonial-nav {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .testimonial-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--glass-border);
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .testimonial-dot.active {
            background: var(--neon-cyan);
            transform: scale(1.3);
        }

        /* Contact Section */
        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        .contact-info h3 {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            margin-bottom: 1.5rem;
        }

        .contact-info p {
            color: var(--text-secondary);
            margin-bottom: 2rem;
            line-height: 1.8;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .contact-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .contact-text a {
            color: var(--text-primary);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .contact-text a:hover {
            color: var(--neon-cyan);
        }

        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .form-group label {
            font-weight: 600;
            color: var(--text-secondary);
        }

        .form-group input,
        .form-group textarea {
            padding: 1rem;
            background: var(--dark-card);
            border: 1px solid var(--glass-border);
            border-radius: 10px;
            color: var(--text-primary);
            font-family: 'Syne', sans-serif;
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--neon-cyan);
            box-shadow: 0 0 20px rgba(0, 255, 245, 0.2);
        }

        .form-group textarea {
            min-height: 150px;
            resize: vertical;
        }

        /* Footer */
        footer {
            background: var(--dark-surface);
            padding: 3rem 5%;
            text-align: center;
            border-top: 1px solid var(--glass-border);
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
        }

        .footer-logo {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 1rem;
        }

        .footer-text {
            color: var(--text-secondary);
            margin-bottom: 2rem;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-bottom: 2rem;
        }

        .social-link {
            width: 50px;
            height: 50px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-primary);
            text-decoration: none;
            font-size: 1.3rem;
            transition: all 0.3s ease;
        }

        .social-link:hover {
            background: var(--neon-cyan);
            color: var(--dark-bg);
            transform: translateY(-5px);
        }

        .copyright {
            color: var(--text-secondary);
            font-size: 0.9rem;
            padding-top: 2rem;
            border-top: 1px solid var(--glass-border);
        }

        /* Scroll to Top Button */
        .scroll-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--dark-bg);
            font-size: 1.5rem;
            cursor: pointer;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s ease;
            z-index: 999;
            box-shadow: 0 10px 30px rgba(0, 255, 245, 0.3);
        }

        .scroll-top.visible {
            opacity: 1;
            visibility: visible;
        }

        .scroll-top:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0, 255, 245, 0.5);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 0;
                right: -100%;
                width: 70%;
                height: 100vh;
                background: var(--dark-surface);
                flex-direction: column;
                padding: 5rem 2rem;
                gap: 2rem;
                transition: right 0.4s ease;
                box-shadow: -10px 0 30px rgba(0, 0, 0, 0.5);
            }

            .nav-links.active {
                right: 0;
            }

            .menu-toggle {
                display: flex;
            }

            .menu-toggle.active span:nth-child(1) {
                transform: rotate(45deg) translate(8px, 8px);
            }

            .menu-toggle.active span:nth-child(2) {
                opacity: 0;
            }

            .menu-toggle.active span:nth-child(3) {
                transform: rotate(-45deg) translate(7px, -7px);
            }

            section {
                padding: 5rem 5%;
            }

            .contact-container {
                grid-template-columns: 1fr;
            }

            .portfolio-grid {
                grid-template-columns: 1fr;
            }

            .services-grid {
                grid-template-columns: 1fr;
            }

            .pricing-grid {
                grid-template-columns: 1fr;
            }

            .pricing-card.featured {
                transform: scale(1);
            }
        }

        /* Loading Animation */
        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Background Animation -->
    <div class="bg-animation"></div>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <div class="logo">APLEX</div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#portfolio">Portfolio</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="menu-toggle" id="menuToggle">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home">
        <div class="floating-element"></div>
        <div class="floating-element"></div>
        <div class="hero-content">
            <div class="hero-subtitle">Creative Design Agency</div>
            <h1 class="hero-title">ELEVATE YOUR BRAND</h1>
            <p class="hero-description">
                We craft stunning digital experiences that captivate audiences and drive results. 
                Transform your vision into reality with cutting-edge design and innovation.
            </p>
            <div class="hero-buttons">
                <a href="#contact" class="btn btn-primary">Start Your Project</a>
                <a href="#portfolio" class="btn btn-secondary">View Our Work</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <div class="section-header reveal">
            <div class="section-subtitle">Who We Are</div>
            <h2 class="section-title">About APLEX</h2>
            <p class="section-description">
                A team of passionate designers and developers dedicated to creating 
                exceptional digital experiences that make a lasting impact.
            </p>
        </div>
        <div class="about-grid">
            <div class="glass-card stat-card reveal">
                <div class="stat-number">150+</div>
                <div class="stat-label">Projects Completed</div>
            </div>
            <div class="glass-card stat-card reveal">
                <div class="stat-number">98%</div>
                <div class="stat-label">Client Satisfaction</div>
            </div>
            <div class="glass-card stat-card reveal">
                <div class="stat-number">50+</div>
                <div class="stat-label">Happy Clients</div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="section-header reveal">
            <div class="section-subtitle">What We Do</div>
            <h2 class="section-title">Our Services</h2>
            <p class="section-description">
                Comprehensive design solutions tailored to meet your unique business needs 
                and exceed your expectations.
            </p>
        </div>
        <div class="services-grid">
            <div class="glass-card service-card reveal">
                <div class="service-icon">🎨</div>
                <h3 class="service-title">Brand Identity</h3>
                <p class="service-description">
                    Create a memorable brand identity that resonates with your target audience 
                    and sets you apart from competitors.
                </p>
            </div>
            <div class="glass-card service-card reveal">
                <div class="service-icon">💻</div>
                <h3 class="service-title">Web Design</h3>
                <p class="service-description">
                    Stunning, responsive websites that combine beautiful aesthetics with 
                    exceptional user experience and performance.
                </p>
            </div>
            <div class="glass-card service-card reveal">
                <div class="service-icon">📱</div>
                <h3 class="service-title">UI/UX Design</h3>
                <p class="service-description">
                    Intuitive interfaces designed with your users in mind, ensuring seamless 
                    interactions and maximum engagement.
                </p>
            </div>
            <div class="glass-card service-card reveal">
                <div class="service-icon">🚀</div>
                <h3 class="service-title">Digital Marketing</h3>
                <p class="service-description">
                    Strategic marketing campaigns that amplify your message and drive 
                    measurable results across all channels.
                </p>
            </div>
            <div class="glass-card service-card reveal">
                <div class="service-icon">🎬</div>
                <h3 class="service-title">Motion Graphics</h3>
                <p class="service-description">
                    Eye-catching animations and videos that bring your story to life and 
                    captivate your audience's attention.
                </p>
            </div>
            <div class="glass-card service-card reveal">
                <div class="service-icon">📊</div>
                <h3 class="service-title">Analytics & SEO</h3>
                <p class="service-description">
                    Data-driven insights and optimization strategies to improve your online 
                    visibility and performance.
                </p>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section id="portfolio">
        <div class="section-header reveal">
            <div class="section-subtitle">Our Work</div>
            <h2 class="section-title">Featured Projects</h2>
            <p class="section-description">
                Explore our diverse portfolio of successful projects across various industries.
            </p>
        </div>
        <div class="portfolio-filters reveal">
            <button class="filter-btn active" data-filter="all">All</button>
            <button class="filter-btn" data-filter="branding">Branding</button>
            <button class="filter-btn" data-filter="web">Web Design</button>
            <button class="filter-btn" data-filter="mobile">Mobile App</button>
            <button class="filter-btn" data-filter="marketing">Marketing</button>
        </div>
        <div class="portfolio-grid">
            <div class="portfolio-item reveal" data-category="branding">
                <img src="https://images.unsplash.com/photo-1558655146-9f40138edfeb?w=800&h=600&fit=crop" alt="Brand Identity Project" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Branding</div>
                    <h3 class="portfolio-title">Luxe Fashion Brand</h3>
                    <p class="portfolio-description">Complete brand identity redesign for premium fashion label</p>
                </div>
            </div>
            <div class="portfolio-item reveal" data-category="web">
                <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&h=600&fit=crop" alt="Web Design Project" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Web Design</div>
                    <h3 class="portfolio-title">Tech Startup Platform</h3>
                    <p class="portfolio-description">Modern SaaS platform with intuitive user experience</p>
                </div>
            </div>
            <div class="portfolio-item reveal" data-category="mobile">
                <img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?w=800&h=600&fit=crop" alt="Mobile App Project" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Mobile App</div>
                    <h3 class="portfolio-title">Fitness Tracking App</h3>
                    <p class="portfolio-description">Sleek iOS/Android app for health enthusiasts</p>
                </div>
            </div>
            <div class="portfolio-item reveal" data-category="branding">
                <img src="https://images.unsplash.com/photo-1542744094-3a31f272c490?w=800&h=600&fit=crop" alt="Branding Project" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Branding</div>
                    <h3 class="portfolio-title">Organic Coffee Co.</h3>
                    <p class="portfolio-description">Artisanal brand identity for specialty coffee roaster</p>
                </div>
            </div>
            <div class="portfolio-item reveal" data-category="web">
                <img src="https://images.unsplash.com/photo-1499951360447-b19be8fe80f5?w=800&h=600&fit=crop" alt="E-commerce Project" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Web Design</div>
                    <h3 class="portfolio-title">E-commerce Revolution</h3>
                    <p class="portfolio-description">High-converting online store with seamless checkout</p>
                </div>
            </div>
            <div class="portfolio-item reveal" data-category="marketing">
                <img src="https://images.unsplash.com/photo-1557838923-2985c318be48?w=800&h=600&fit=crop" alt="Marketing Campaign" class="portfolio-image">
                <div class="portfolio-overlay">
                    <div class="portfolio-category">Marketing</div>
                    <h3 class="portfolio-title">Launch Campaign</h3>
                    <p class="portfolio-description">Viral social media campaign with 2M+ reach</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section id="pricing">
        <div class="section-header reveal">
            <div class="section-subtitle">Investment</div>
            <h2 class="section-title">Pricing Plans</h2>
            <p class="section-description">
                Flexible packages designed to fit your budget and scale with your growth.
            </p>
        </div>
        <div class="pricing-grid">
            <div class="pricing-card reveal">
                <div class="glass-card">
                    <h3 class="pricing-name">Starter</h3>
                    <div class="pricing-price">₹2,999</div>
                    <div class="pricing-period">per project</div>
                    <ul class="pricing-features">
                        <li>Brand Identity Design</li>
                        <li>Logo & Visual Assets</li>
                        <li>Style Guide</li>
                        <li>Business Card Design</li>
                        <li>2 Revision Rounds</li>
                        <li>2 Week Delivery</li>
                    </ul>
                    <a href="#contact" class="btn btn-secondary">Get Started</a>
                </div>
            </div>
            <div class="pricing-card featured reveal">
                <div class="pricing-badge">POPULAR</div>
                <div class="glass-card">
                    <h3 class="pricing-name">Professional</h3>
                    <div class="pricing-price">$7,999</div>
                    <div class="pricing-period">per project</div>
                    <ul class="pricing-features">
                        <li>Everything in Starter</li>
                        <li>Complete Website Design</li>
                        <li>Responsive Development</li>
                        <li>SEO Optimization</li>
                        <li>Content Management</li>
                        <li>Unlimited Revisions</li>
                        <li>4 Week Delivery</li>
                    </ul>
                    <a href="#contact" class="btn btn-primary">Get Started</a>
                </div>
            </div>
            <div class="pricing-card reveal">
                <div class="glass-card">
                    <h3 class="pricing-name">Enterprise</h3>
                    <div class="pricing-price">Custom</div>
                    <div class="pricing-period">tailored solution</div>
                    <ul class="pricing-features">
                        <li>Everything in Professional</li>
                        <li>Custom App Development</li>
                        <li>Advanced Analytics</li>
                        <li>Marketing Strategy</li>
                        <li>Ongoing Support</li>
                        <li>Dedicated Account Manager</li>
                        <li>Priority Delivery</li>
                    </ul>
                    <a href="#contact" class="btn btn-secondary">Contact Us</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials">
        <div class="section-header reveal">
            <div class="section-subtitle">Client Feedback</div>
            <h2 class="section-title">What Clients Say</h2>
        </div>
        <div class="glass-card reveal">
            <div class="testimonial-slider">
                <div class="testimonial-slide active">
                    <p class="testimonial-content">
                        "APLEX transformed our brand identity beyond our expectations. Their attention to 
                        detail and creative vision helped us stand out in a crowded market. Absolutely exceptional work!"
                    </p>
                    <div class="testimonial-author">Sarah Johnson</div>
                    <div class="testimonial-role">CEO, TechVision Inc.</div>
                </div>
                <div class="testimonial-slide">
                    <p class="testimonial-content">
                        "Working with APLEX was a game-changer for our business. They delivered a stunning 
                        website that not only looks amazing but also converts visitors into customers. Highly recommended!"
                    </p>
                    <div class="testimonial-author">Michael Chen</div>
                    <div class="testimonial-role">Founder, GrowthLab</div>
                </div>
                <div class="testimonial-slide">
                    <p class="testimonial-content">
                        "The team at APLEX is incredibly talented and professional. They took the time to 
                        understand our vision and brought it to life with creativity and precision. Outstanding results!"
                    </p>
                    <div class="testimonial-author">Emma Rodriguez</div>
                    <div class="testimonial-role">Marketing Director, Innovate Co.</div>
                </div>
                <div class="testimonial-nav">
                    <span class="testimonial-dot active"></span>
                    <span class="testimonial-dot"></span>
                    <span class="testimonial-dot"></span>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact">
        <div class="section-header reveal">
            <div class="section-subtitle">Get In Touch</div>
            <h2 class="section-title">Let's Create Together</h2>
            <p class="section-description">
                Ready to start your project? We'd love to hear from you.
            </p>
        </div>
        <div class="contact-container">
            <div class="contact-info reveal">
                <h3>Contact Information</h3>
                <p>Have a project in mind? Let's discuss how we can bring your vision to life.</p>
                <div class="contact-details">
                    <div class="contact-item">
                        <div class="contact-icon">📧</div>
                        <div class="contact-text">
                            <a href="mailto:hello@aplexdesigns.com">mhishampv333@gmail.com</a>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📱</div>
                        <div class="contact-text">
                            <a href="tel:+1234567890">+91 9544518700</a>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📍</div>
                        <div class="contact-text">
                            <span>123 Design Street<br>Creative District, CD 12345</span>
                        </div>
                    </div>
                </div>
            </div>
            <div class="glass-card reveal">
                <form class="contact-form" id="contactForm">
                    <div class="form-group">
                        <label for="name">Your Name</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email">Email Address</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="subject">Subject</label>
                        <input type="text" id="subject" name="subject" required>
                    </div>
                    <div class="form-group">
                        <label for="message">Your Message</label>
                        <textarea id="message" name="message" required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-logo">APLEX DESIGNS</div>
            <p class="footer-text">Creating exceptional digital experiences that inspire and innovate.</p>
            <div class="social-links">
                <a href="#" class="social-link">𝕏</a>
                <a href="#" class="social-link">in</a>
                <a href="#" class="social-link">f</a>
                <a href="#" class="social-link">📷</a>
            </div>
            <div class="copyright">
                &copy; 2026 APLEX DESIGNS. All rights reserved.
            </div>
        </div>
    </footer>

    <!-- Scroll to Top Button -->
    <div class="scroll-top" id="scrollTop">↑</div>

    <script>
        // Mobile Menu Toggle
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');

        menuToggle.addEventListener('click', () => {
            menuToggle.classList.toggle('active');
            navLinks.classList.toggle('active');
        });

        // Close menu when clicking on a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                menuToggle.classList.remove('active');
                navLinks.classList.remove('active');
            });
        });

        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 100) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Scroll reveal animation
        const reveals = document.querySelectorAll('.reveal');
        
        function checkReveal() {
            reveals.forEach(element => {
                const elementTop = element.getBoundingClientRect().top;
                const elementVisible = 150;
                
                if (elementTop < window.innerHeight - elementVisible) {
                    element.classList.add('active');
                }
            });
        }

        window.addEventListener('scroll', checkReveal);
        checkReveal(); // Check on load

        // Portfolio Filter
        const filterBtns = document.querySelectorAll('.filter-btn');
        const portfolioItems = document.querySelectorAll('.portfolio-item');

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                // Remove active class from all buttons
                filterBtns.forEach(b => b.classList.remove('active'));
                // Add active class to clicked button
                btn.classList.add('active');
                
                const filter = btn.dataset.filter;
                
                portfolioItems.forEach(item => {
                    if (filter === 'all' || item.dataset.category === filter) {
                        item.classList.remove('hidden');
                    } else {
                        item.classList.add('hidden');
                    }
                });
            });
        });

        // Testimonial Slider
        const slides = document.querySelectorAll('.testimonial-slide');
        const dots = document.querySelectorAll('.testimonial-dot');
        let currentSlide = 0;

        function showSlide(index) {
            slides.forEach(slide => slide.classList.remove('active'));
            dots.forEach(dot => dot.classList.remove('active'));
            
            slides[index].classList.add('active');
            dots[index].classList.add('active');
        }

        dots.forEach((dot, index) => {
            dot.addEventListener('click', () => {
                currentSlide = index;
                showSlide(currentSlide);
            });
        });

        // Auto-advance testimonials
        setInterval(() => {
            currentSlide = (currentSlide + 1) % slides.length;
            showSlide(currentSlide);
        }, 5000);

        // Contact Form
        const contactForm = document.getElementById('contactForm');
        
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Get form data
            const formData = new FormData(contactForm);
            const data = Object.fromEntries(formData);
            
            // Show success message (in a real app, you'd send this to a server)
            alert('Thank you for your message! We\'ll get back to you soon.');
            contactForm.reset();
        });

        // Scroll to Top Button
        const scrollTop = document.getElementById('scrollTop');

        window.addEventListener('scroll', () => {
            if (window.scrollY > 500) {
                scrollTop.classList.add('visible');
            } else {
                scrollTop.classList.remove('visible');
            }
        });

        scrollTop.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
    </script>
</body>
</html>
