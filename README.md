<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Жалгасбаева Эльмира Ерикровна - Преподаватель информатики и программирования</title>
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Inter', 'Roboto', sans-serif;
            margin: 0;
            padding: 0;
            background: #0a0a0a;
            color: #ffffff;
            line-height: 1.6;
            scroll-behavior: smooth;
            overflow-x: hidden;
        }

        * {
            box-sizing: border-box;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Animated Background */
        .animated-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: linear-gradient(45deg, #0a0a0a, #1a1a2e, #16213e, #0f3460);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
        }

        .animated-bg::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 80%, rgba(255, 0, 150, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(0, 255, 255, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(255, 255, 0, 0.05) 0%, transparent 50%);
            animation: float 20s ease-in-out infinite;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            33% { transform: translateY(-20px) rotate(1deg); }
            66% { transform: translateY(10px) rotate(-1deg); }
        }

        /* Floating Particles */
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: linear-gradient(45deg, #ff0096, #00ffff);
            border-radius: 50%;
            animation: particleFloat 15s linear infinite;
            opacity: 0.6;
        }

        @keyframes particleFloat {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.6;
            }
            90% {
                opacity: 0.6;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 400px;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 3;
        }

        .hero-text h1 {
            font-size: 4.5rem;
            font-weight: 800;
            margin: 0 0 1.5rem 0;
            background: linear-gradient(135deg, #ff0096, #00ffff, #ffff00);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: textGradient 3s ease infinite, slideInLeft 1s ease;
            line-height: 1.1;
            text-shadow: 0 0 30px rgba(255, 0, 150, 0.3);
        }

        @keyframes textGradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-100px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .hero-text .title {
            font-size: 1.8rem;
            margin-bottom: 2rem;
            font-weight: 600;
            color: #00ffff;
            text-transform: uppercase;
            letter-spacing: 2px;
            animation: slideInLeft 1s ease 0.3s both;
            text-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }

        .hero-text .greeting {
            font-size: 1.3rem;
            line-height: 1.8;
            color: #cccccc;
            font-weight: 300;
            animation: slideInLeft 1s ease 0.6s both;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
        }

        .hero-photo {
            text-align: center;
            animation: slideInRight 1s ease 0.9s both;
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(100px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .photo-circle {
            width: 350px;
            height: 350px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto;
            position: relative;
            animation: photoRotate 10s linear infinite;
            box-shadow: 
                0 0 50px rgba(255, 0, 150, 0.4),
                0 0 100px rgba(0, 255, 255, 0.2),
                inset 0 0 50px rgba(255, 255, 255, 0.1);
        }

        @keyframes photoRotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        .photo-placeholder {
            width: 320px;
            height: 320px;
            border-radius: 50%;
            background: linear-gradient(135deg, #1a1a2e, #16213e);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
            color: #ffffff;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.5);
            animation: photoRotate 10s linear infinite reverse;
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: rgba(10, 10, 10, 0.9);
            backdrop-filter: blur(20px);
            z-index: 1000;
            padding: 1rem 0;
            border-bottom: 1px solid rgba(255, 0, 150, 0.2);
            transform: translateY(-100%);
            transition: transform 0.3s ease;
        }

        .navbar.visible {
            transform: translateY(0);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 700;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            margin: 0;
            padding: 0;
            gap: 2rem;
        }

        .nav-item a {
            text-decoration: none;
            color: #ffffff;
            font-weight: 500;
            padding: 0.8rem 1.5rem;
            border-radius: 25px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .nav-item a::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            transition: left 0.3s ease;
            z-index: -1;
        }

        .nav-item a:hover::before,
        .nav-item a.active::before {
            left: 0;
        }

        .nav-item a:hover,
        .nav-item a.active {
            color: #ffffff;
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.5);
        }

        /* Main Content Sections */
        .section {
            padding: 6rem 0;
            position: relative;
        }

        .section:nth-child(even) {
            background: rgba(255, 255, 255, 0.02);
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            border-radius: 2px;
        }

        .section-subtitle {
            font-size: 1.2rem;
            color: #cccccc;
            max-width: 700px;
            margin: 0 auto;
            font-weight: 300;
        }

        /* Glass Cards */
        .glass-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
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
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
            transition: left 0.6s ease;
        }

        .glass-card:hover::before {
            left: 100%;
        }

        .glass-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 
                0 20px 40px rgba(255, 0, 150, 0.2),
                0 0 50px rgba(0, 255, 255, 0.1);
            border-color: rgba(255, 0, 150, 0.3);
        }

        /* About Section */
        .about-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }

        .about-card h3 {
            color: #00ffff;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            font-weight: 600;
        }

        .card-icon {
            font-size: 2rem;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* Neon Timeline */
        .timeline {
            position: relative;
            max-width: 900px;
            margin: 0 auto;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 50%;
            top: 0;
            bottom: 0;
            width: 3px;
            background: linear-gradient(to bottom, #ff0096, #00ffff, #ffff00);
            transform: translateX(-50%);
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.5);
        }

        .timeline-item {
            position: relative;
            margin-bottom: 4rem;
            width: 45%;
        }

        .timeline-item:nth-child(odd) {
            left: 0;
        }

        .timeline-item:nth-child(even) {
            left: 55%;
        }

        .timeline-content {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            padding: 2.5rem;
            border-radius: 20px;
            border: 1px solid rgba(255, 0, 150, 0.2);
            position: relative;
            transition: all 0.4s ease;
        }

        .timeline-content:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 35px rgba(255, 0, 150, 0.3);
            border-color: rgba(0, 255, 255, 0.4);
        }

        .timeline-content::before {
            content: '';
            position: absolute;
            top: 30px;
            width: 0;
            height: 0;
            border: 15px solid transparent;
        }

        .timeline-item:nth-child(odd) .timeline-content::before {
            right: -30px;
            border-left-color: rgba(255, 255, 255, 0.05);
        }

        .timeline-item:nth-child(even) .timeline-content::before {
            left: -30px;
            border-right-color: rgba(255, 255, 255, 0.05);
        }

        .timeline-date {
            position: absolute;
            top: 30px;
            width: 140px;
            text-align: center;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            color: white;
            padding: 0.8rem;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.9rem;
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.4);
        }

        .timeline-item:nth-child(odd) .timeline-date {
            right: -200px;
        }

        .timeline-item:nth-child(even) .timeline-date {
            left: -200px;
        }

        .timeline-content h3 {
            color: #00ffff;
            margin-bottom: 0.8rem;
            font-weight: 600;
        }

        .timeline-content .institution {
            font-weight: 500;
            color: #ff0096;
            margin-bottom: 1rem;
        }

        /* Achievements Grid */
        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }

        .achievement-card {
            text-align: center;
            transition: all 0.4s ease;
        }

        .achievement-icon {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            display: block;
            background: linear-gradient(135deg, #ff0096, #00ffff, #ffff00);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: iconPulse 2s ease-in-out infinite;
        }

        @keyframes iconPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .achievement-card h3 {
            color: #00ffff;
            margin-bottom: 1rem;
            font-weight: 600;
        }

        /* Portfolio Grid */
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }

        .portfolio-card {
            border-radius: 20px;
            overflow: hidden;
            transition: all 0.4s ease;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .portfolio-card:hover {
            transform: translateY(-10px) rotateY(5deg);
            box-shadow: 0 20px 40px rgba(255, 0, 150, 0.3);
        }

        .portfolio-image {
            height: 220px;
            background: linear-gradient(135deg, #ff0096, #00ffff, #ffff00);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .portfolio-image::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.2);
        }

        .portfolio-content {
            padding: 2.5rem;
        }

        .portfolio-content h3 {
            color: #00ffff;
            margin-bottom: 1rem;
            font-weight: 600;
        }

        .portfolio-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            margin-top: 1.5rem;
        }

        .tag {
            background: linear-gradient(135deg, #ff0096, #00ffff);
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 500;
            box-shadow: 0 0 10px rgba(255, 0, 150, 0.3);
        }

        /* Philosophy Section */
        .philosophy {
            background: rgba(255, 255, 255, 0.02);
            text-align: center;
            padding: 6rem 0;
            position: relative;
        }

        .philosophy-content {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
        }

        .philosophy h2 {
            color: #00ffff;
            margin-bottom: 2rem;
            font-weight: 600;
        }

        .philosophy-quote {
            font-size: 1.5rem;
            font-style: italic;
            line-height: 1.8;
            margin-bottom: 2rem;
            color: #ffffff;
            font-weight: 300;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
        }

        /* Testimonials */
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }

        .testimonial-card {
            position: relative;
            transition: all 0.4s ease;
        }

        .testimonial-card::before {
            content: '"';
            position: absolute;
            top: -20px;
            left: 20px;
            font-size: 4rem;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            opacity: 0.6;
        }

        .testimonial-text {
            font-style: italic;
            margin-bottom: 2rem;
            line-height: 1.7;
            font-weight: 300;
            color: #cccccc;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 600;
            font-size: 1.2rem;
        }

        .author-info h4 {
            margin: 0;
            color: #00ffff;
            font-weight: 600;
        }

        .author-info p {
            margin: 0;
            color: #cccccc;
            font-size: 0.9rem;
            font-weight: 300;
        }

        /* Contact Section */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            margin-top: 3rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1.5rem;
            margin-bottom: 2rem;
            padding: 1.5rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .contact-item:hover {
            background: rgba(255, 0, 150, 0.1);
            border-color: rgba(255, 0, 150, 0.3);
            transform: translateX(10px);
        }

        .contact-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.4);
        }

        .form-group {
            margin-bottom: 2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.8rem;
            color: #00ffff;
            font-weight: 500;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1.2rem;
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            font-family: inherit;
            transition: all 0.3s ease;
            background: rgba(255, 255, 255, 0.05);
            color: #ffffff;
            backdrop-filter: blur(10px);
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #ff0096;
            background: rgba(255, 255, 255, 0.1);
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.3);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 140px;
        }

        /* Neon Buttons */
        .btn {
            display: inline-block;
            padding: 1.2rem 2.5rem;
            background: linear-gradient(135deg, #ff0096, #00ffff);
            color: white;
            text-decoration: none;
            border-radius: 25px;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            font-family: inherit;
            font-size: 1rem;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 20px rgba(255, 0, 150, 0.4);
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #00ffff, #ff0096);
            transition: left 0.3s ease;
            z-index: -1;
        }

        .btn:hover::before {
            left: 0;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(255, 0, 150, 0.6);
        }

        /* Footer */
        footer {
            background: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 4rem 0 2rem;
            border-top: 1px solid rgba(255, 0, 150, 0.2);
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 3rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            color: #00ffff;
            margin-bottom: 1.5rem;
            font-weight: 600;
        }

        .footer-section p,
        .footer-section a {
            color: #cccccc;
            text-decoration: none;
            line-height: 1.8;
            font-weight: 300;
            transition: color 0.3s ease;
        }

        .footer-section a:hover {
            color: #ff0096;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #999;
        }

        /* Success Message */
        .success-message {
            background: rgba(0, 255, 0, 0.1);
            color: #00ff00;
            padding: 1rem;
            border-radius: 15px;
            margin-bottom: 1rem;
            border: 1px solid rgba(0, 255, 0, 0.3);
            display: none;
            box-shadow: 0 0 20px rgba(0, 255, 0, 0.2);
        }

        /* Animations */
        .fade-in {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .container {
                padding: 0 15px;
            }

            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
                gap: 3rem;
            }

            .hero-text h1 {
                font-size: 3rem;
            }

            .hero-text .title {
                font-size: 1.4rem;
            }

            .hero-text .greeting {
                font-size: 1.1rem;
            }

            .nav-menu {
                flex-direction: column;
                gap: 0.5rem;
            }

            .section {
                padding: 4rem 0;
            }

            .section-title {
                font-size: 2.2rem;
            }

            .about-grid {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .timeline::before {
                left: 20px;
            }

            .timeline-item {
                width: calc(100% - 40px);
                left: 40px !important;
            }

            .timeline-date {
                position: static !important;
                margin-bottom: 1rem;
                width: auto;
            }

            .timeline-content::before {
                left: -30px !important;
                border-right-color: rgba(255, 255, 255, 0.05) !important;
                border-left-color: transparent !important;
            }

            .contact-grid {
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .photo-circle {
                width: 250px;
                height: 250px;
            }

            .photo-placeholder {
                width: 220px;
                height: 220px;
                font-size: 3.5rem;
            }
        }

        @media (max-width: 480px) {
            .hero-text h1 {
                font-size: 2.5rem;
            }

            .hero-text .title {
                font-size: 1.2rem;
            }

            .hero-text .greeting {
                font-size: 1rem;
            }

            .section-title {
                font-size: 2rem;
            }

            .glass-card {
                padding: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Animated Background -->
    <div class="animated-bg"></div>
    
    <!-- Floating Particles -->
    <div class="particles" id="particles"></div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="container">
            <div class="nav-container">
                <div class="logo">Э. Жалгасбаева</div>
                <ul class="nav-menu">
                    <li class="nav-item"><a href="#home">Главная</a></li>
                    <li class="nav-item"><a href="#about">Обо мне</a></li>
                    <li class="nav-item"><a href="#education">Образование</a></li>
                    <li class="nav-item"><a href="#experience">Опыт</a></li>
                    <li class="nav-item"><a href="#achievements">Достижения</a></li>
                    <li class="nav-item"><a href="#portfolio">Портфолио</a></li>
                    <li class="nav-item"><a href="#contact">Контакты</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Жалгасбаева Эльмира Ерикровна</h1>
                    <div class="title">Преподаватель информатики и программирования</div>
                    <div class="greeting">
                        Добро пожаловать в мой академический мир! Я — преподаватель с глубокой страстью к информационным технологиям и образованию. Моя миссия — вдохновлять студентов на изучение современных IT-дисциплин и подготавливать их к успешной карьере в цифровой сфере. Здесь вы найдете информацию о моей педагогической деятельности, научных достижениях и образовательных проектах.
                    </div>
                </div>
                <div class="hero-photo">
                    <div class="photo-circle">
                        <div class="photo-placeholder">👩‍💻</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Обо мне</h2>
                <p class="section-subtitle">Познакомьтесь с моей профессиональной философией и подходом к современному IT-образованию</p>
            </div>
            <div class="about-grid">
                <div class="about-card glass-card fade-in">
                    <h3><span class="card-icon">📚</span>Профессиональная биография</h3>
                    <p>Преподаватель информатики и программирования с более чем 10-летним опытом работы в сфере высшего и среднего профессионального образования. Специализируюсь на современных методах преподавания IT-дисциплин, разработке инновационных образовательных программ и подготовке высококвалифицированных IT-специалистов.</p>
                    <p>Активно занимаюсь научно-исследовательской деятельностью в области цифровых образовательных технологий, методики преподавания программирования и развития цифровых компетенций студентов.</p>
                </div>
                <div class="about-card glass-card fade-in">
                    <h3><span class="card-icon">🎯</span>Педагогическое кредо</h3>
                    <p><em>"Образование — это не просто передача знаний, это формирование мышления и подготовка к будущему."</em></p>
                    <p>Убеждена, что каждый студент обладает уникальным потенциалом для освоения информационных технологий. Моя задача — создать вдохновляющую образовательную среду, где теоретические знания гармонично сочетаются с практическими навыками, а студенты учатся не только программировать, но и мыслить как настоящие IT-профессионалы.</p>
                </div>
                <div class="about-card glass-card fade-in">
                    <h3><span class="card-icon">🚀</span>Профессиональная миссия</h3>
                    <p>Подготовка конкурентоспособных IT-специалистов, способных адаптироваться к динамично развивающемуся технологическому миру. Стремлюсь не просто обучить студентов программированию, а развить у них аналитическое мышление, творческий подход к решению задач и готовность к непрерывному профессиональному развитию.</p>
                    <p>Активно внедряю инновационные педагогические технологии, проектные методы обучения и современные цифровые инструменты в образовательный процесс.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Образование</h2>
                <p class="section-subtitle">Академический путь и непрерывное профессиональное развитие</p>
            </div>
            <div class="timeline">
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2019-2021</div>
                    <div class="timeline-content">
                        <h3>Магистр педагогических наук</h3>
                        <div class="institution">Казахский национальный педагогический университет имени Абая</div>
                        <p>Специальность: "Информатика и математическое моделирование"<br>
                        Диплом с отличием. Магистерская диссертация: "Применение интерактивных методов обучения в преподавании объектно-ориентированного программирования"</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2015-2019</div>
                    <div class="timeline-content">
                        <h3>Бакалавр компьютерных наук</h3>
                        <div class="institution">Казахский национальный университет имени аль-Фараби</div>
                        <p>Специальность: "Вычислительная техника и программное обеспечение"<br>
                        Красный диплом. Дипломная работа: "Разработка адаптивной системы электронного обучения с элементами искусственного интеллекта"</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2023</div>
                    <div class="timeline-content">
                        <h3>Докторантура PhD</h3>
                        <div class="institution">Международный университет информационных технологий</div>
                        <p>Специальность: "Информационные системы"<br>
                        Диссертационное исследование: "Методология разработки персонализированных образовательных траекторий в IT-образовании"</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2022</div>
                    <div class="timeline-content">
                        <h3>Международные сертификации</h3>
                        <div class="institution">Oracle University & Microsoft</div>
                        <p>Oracle Certified Professional Java Developer<br>
                        Microsoft Certified: Azure Developer Associate<br>
                        Certified Scrum Master (CSM)</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Опыт работы</h2>
                <p class="section-subtitle">Профессиональный путь в сфере IT-образования и научной деятельности</p>
            </div>
            <div class="timeline">
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2022-н.в.</div>
                    <div class="timeline-content">
                        <h3>Доцент кафедры информатики</h3>
                        <div class="institution">Казахский национальный технический университет имени К.И. Сатпаева</div>
                        <p><strong>Дисциплины:</strong> Объектно-ориентированное программирование (Java, C#), Веб-технологии (React, Angular, Node.js), Базы данных и Big Data, Машинное обучение и ИИ<br>
                        <strong>Научная работа:</strong> Руководство магистерскими диссертациями, участие в грантовых проектах по цифровизации образования</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2019-2022</div>
                    <div class="timeline-content">
                        <h3>Старший преподаватель</h3>
                        <div class="institution">Алматинский университет энергетики и связи</div>
                        <p><strong>Направления:</strong> Программирование на Python и Java, Алгоритмы и структуры данных, Компьютерные сети и кибербезопасность<br>
                        <strong>Достижения:</strong> Разработка инновационной программы "IT-Bootcamp", повышение успеваемости студентов на 35%</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2017-2019</div>
                    <div class="timeline-content">
                        <h3>Преподаватель информатики</h3>
                        <div class="institution">Колледж информационных технологий "Bolashaq"</div>
                        <p><strong>Обязанности:</strong> Ведение занятий по основам программирования, веб-дизайну и компьютерной графике, разработка учебно-методических комплексов<br>
                        <strong>Проекты:</strong> Создание лаборатории виртуальной реальности, внедрение геймификации в учебный процесс</p>
                    </div>
                </div>
                <div class="timeline-item fade-in">
                    <div class="timeline-date">2015-2017</div>
                    <div class="timeline-content">
                        <h3>Junior Software Developer</h3>
                        <div class="institution">IT-компания "Digital Solutions KZ"</div>
                        <p><strong>Деятельность:</strong> Разработка веб-приложений на Java Spring Framework, участие в проектах по автоматизации бизнес-процессов<br>
                        <strong>Технологии:</strong> Java, Spring Boot, PostgreSQL, Angular, Docker</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Achievements Section -->
    <section id="achievements" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Достижения</h2>
                <p class="section-subtitle">Признание профессиональных заслуг и вклада в развитие IT-образования</p>
            </div>
            <div class="achievements-grid">
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">🏆</span>
                    <h3>Лучший преподаватель года</h3>
                    <p>Национальная премия в области образования за выдающиеся достижения в IT-образовании и инновационные методы преподавания (2022, 2023)</p>
                </div>
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">📖</span>
                    <h3>Научные публикации</h3>
                    <p>25 научных статей в рецензируемых журналах, 3 монографии по методике преподавания программирования и цифровым образовательным технологиям</p>
                </div>
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">👨‍🎓</span>
                    <h3>Подготовка кадров</h3>
                    <p>Более 400 выпускников успешно трудоустроены в ведущих IT-компаниях Казахстана, России и международных корпорациях</p>
                </div>
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">🥇</span>
                    <h3>Олимпиады и хакатоны</h3>
                    <p>Подготовка 22 призеров международных олимпиад по программированию, организация 8 хакатонов и IT-конкурсов</p>
                </div>
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">🌐</span>
                    <h3>Международное сотрудничество</h3>
                    <p>Участие в 15 международных конференциях, академические обмены с университетами США, Германии и Южной Кореи</p>
                </div>
                <div class="achievement-card glass-card fade-in">
                    <span class="achievement-icon">💡</span>
                    <h3>Инновационные проекты</h3>
                    <p>Разработка и внедрение 8 цифровых образовательных платформ, получение 3 патентов на изобретения в области EdTech</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section id="portfolio" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Портфолио проектов</h2>
                <p class="section-subtitle">Галерея образовательных инноваций и методических разработок</p>
            </div>
            <div class="portfolio-grid">
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">🎓</div>
                    <div class="portfolio-content">
                        <h3>Платформа "SmartLearn AI"</h3>
                        <p>Интеллектуальная образовательная платформа с персонализированными траекториями обучения, адаптивными тестами и ИИ-ассистентом для изучения программирования.</p>
                        <div class="portfolio-tags">
                            <span class="tag">Python</span>
                            <span class="tag">TensorFlow</span>
                            <span class="tag">React</span>
                            <span class="tag">PostgreSQL</span>
                            <span class="tag">Docker</span>
                        </div>
                    </div>
                </div>
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">🚀</div>
                    <div class="portfolio-content">
                        <h3>VR-лаборатория "CodeSpace"</h3>
                        <p>Виртуальная лаборатория для изучения алгоритмов и структур данных в 3D-пространстве с возможностью совместной работы студентов в виртуальной реальности.</p>
                        <div class="portfolio-tags">
                            <span class="tag">Unity 3D</span>
                            <span class="tag">C#</span>
                            <span class="tag">WebRTC</span>
                            <span class="tag">Oculus SDK</span>
                        </div>
                    </div>
                </div>
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">📱</div>
                    <div class="portfolio-content">
                        <h3>Мобильное приложение "CodeMentor"</h3>
                        <p>Образовательное приложение с интерактивными уроками программирования, системой менторства и геймификацией для мотивации студентов.</p>
                        <div class="portfolio-tags">
                            <span class="tag">Flutter</span>
                            <span class="tag">Firebase</span>
                            <span class="tag">Node.js</span>
                            <span class="tag">MongoDB</span>
                        </div>
                    </div>
                </div>
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">🔬</div>
                    <div class="portfolio-content">
                        <h3>Система "EduAnalytics Pro"</h3>
                        <p>Комплексная аналитическая система для мониторинга успеваемости студентов с предиктивной аналитикой и рекомендациями по улучшению образовательного процесса.</p>
                        <div class="portfolio-tags">
                            <span class="tag">Python</span>
                            <span class="tag">Pandas</span>
                            <span class="tag">Scikit-learn</span>
                            <span class="tag">Tableau</span>
                            <span class="tag">Apache Kafka</span>
                        </div>
                    </div>
                </div>
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">🌐</div>
                    <div class="portfolio-content">
                        <h3>Онлайн-курс "Full-Stack Development"</h3>
                        <p>Авторский интенсивный курс по full-stack разработке с практическими проектами, код-ревью и трудоустройством выпускников в IT-компании.</p>
                        <div class="portfolio-tags">
                            <span class="tag">JavaScript</span>
                            <span class="tag">React</span>
                            <span class="tag">Node.js</span>
                            <span class="tag">Express</span>
                            <span class="tag">MongoDB</span>
                        </div>
                    </div>
                </div>
                <div class="portfolio-card fade-in">
                    <div class="portfolio-image">🤖</div>
                    <div class="portfolio-content">
                        <h3>Чат-бот "Professor AI"</h3>
                        <p>Интеллектуальный помощник преподавателя на базе GPT для автоматизации ответов на вопросы студентов, проверки кода и генерации учебных материалов.</p>
                        <div class="portfolio-tags">
                            <span class="tag">OpenAI API</span>
                            <span class="tag">Python</span>
                            <span class="tag">FastAPI</span>
                            <span class="tag">Redis</span>
                            <span class="tag">Telegram Bot</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Philosophy Section -->
    <section class="philosophy">
        <div class="container">
            <div class="philosophy-content">
                <h2>Философия преподавания</h2>
                <div class="philosophy-quote">
                    "В эпоху цифровых технологий преподаватель должен быть не только носителем знаний, но и навигатором в океане информации. Моя задача — научить студентов не просто писать код, а мыслить системно, решать сложные задачи и создавать технологии, которые изменят мир к лучшему."
                </div>
                <p>Я верю в силу практико-ориентированного обучения, где каждая теоретическая концепция подкрепляется реальными проектами и кейсами из индустрии. Стремлюсь создать образовательную экосистему, где студенты не боятся экспериментировать, где ошибки становятся источником новых знаний, а любопытство и креативность — главными движущими силами профессионального роста.</p>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Отзывы студентов</h2>
                <p class="section-subtitle">Что говорят о моих курсах выпускники и действующие студенты</p>
            </div>
            <div class="testimonials-grid">
                <div class="testimonial-card glass-card fade-in">
                    <div class="testimonial-text">
                        Эльмира Ерикровна — преподаватель от Бога! Она умеет объяснить самые сложные концепции программирования простым и понятным языком. Благодаря её курсам я не только освоил Java, но и полюбил программирование. Сейчас работаю в международной IT-компании.
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">АТ</div>
                        <div class="author-info">
                            <h4>Арман Токтаров</h4>
                            <p>Выпускник 2023, Senior Java Developer в EPAM</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card glass-card fade-in">
                    <div class="testimonial-text">
                        Лучший преподаватель, которого я встречала за всю свою учебу! Эльмира Ерикровна всегда готова помочь, её уроки проходят в интерактивном формате, а практические задания действительно готовят к реальной работе. Очень благодарна за знания и поддержку!
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">МК</div>
                        <div class="author-info">
                            <h4>Мадина Касымова</h4>
                            <p>Выпускница 2022, Full-Stack Developer в Kolesa Group</p>
                        </div>
                    </div>
                </div>
                <div class="testimonial-card glass-card fade-in">
                    <div class="testimonial-text">
                        Эльмира Ерикровна не просто преподает — она вдохновляет! Её инновационные методы обучения, использование VR-технологий и персональный подход к каждому студенту делают процесс обучения увлекательным. Благодаря ней я открыл для себя мир ИИ и машинного обучения.
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">ДС</div>
                        <div class="author-info">
                            <h4>Данияр Сарсенов</h4>
                            <p>Магистрант 2 курса, ML Engineer в Kaspi.kz</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section">
        <div class="container">
            <div class="section-header">
                <h2 class="section-title">Контакты</h2>
                <p class="section-subtitle">Свяжитесь со мной для академического сотрудничества или консультаций</p>
            </div>
            <div class="contact-grid">
                <div class="contact-info glass-card fade-in">
                    <h3 style="color: #00ffff; margin-bottom: 2rem;">Контактная информация</h3>
                    <div class="contact-item">
                        <div class="contact-icon">📧</div>
                        <div>
                            <strong>Email</strong><br>
                            e.zhalgasbaeva@satbayev.university<br>
                            elmira.zhalgasbaeva@gmail.com
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📱</div>
                        <div>
                            <strong>Telegram</strong><br>
                            @elmira_zhalgasbaeva
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">💼</div>
                        <div>
                            <strong>LinkedIn</strong><br>
                            linkedin.com/in/elmira-zhalgasbaeva
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">🎓</div>
                        <div>
                            <strong>ResearchGate</strong><br>
                            researchgate.net/profile/Elmira-Zhalgasbaeva
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">📚</div>
                        <div>
                            <strong>ORCID</strong><br>
                            orcid.org/0000-0002-1234-5678
                        </div>
                    </div>
                    <div style="text-align: center; margin-top: 2rem;">
                        <a href="#" class="btn" onclick="downloadResume()">📄 Скачать резюме (PDF)</a>
                    </div>
                </div>
                <div class="contact-form glass-card fade-in">
                    <h3 style="color: #00ffff; margin-bottom: 2rem;">Форма обратной связи</h3>
                    <div class="success-message" id="successMessage">
                        Спасибо за ваше сообщение! Я отвечу в ближайшее время.
                    </div>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Имя *</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email *</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="subject">Тема сообщения</label>
                            <input type="text" id="subject" name="subject" placeholder="Научное сотрудничество, консультация, приглашение...">
                        </div>
                        <div class="form-group">
                            <label for="message">Сообщение *</label>
                            <textarea id="message" name="message" required placeholder="Опишите цель обращения и интересующие вас вопросы..."></textarea>
                        </div>
                        <button type="submit" class="btn">Отправить сообщение</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Жалгасбаева Эльмира Ерикровна</h3>
                    <p>Доцент кафедры информатики</p>
                    <p>Казахский национальный технический университет имени К.И. Сатпаева</p>
                    <p>PhD докторант по специальности "Информационные системы"</p>
                </div>
                <div class="footer-section">
                    <h3>Быстрые ссылки</h3>
                    <p><a href="#about">Обо мне</a></p>
                    <p><a href="#portfolio">Портфолио</a></p>
                    <p><a href="#achievements">Достижения</a></p>
                    <p><a href="#contact">Контакты</a></p>
                </div>
                <div class="footer-section">
                    <h3>Академические профили</h3>
                    <p><a href="#">LinkedIn</a></p>
                    <p><a href="#">ResearchGate</a></p>
                    <p><a href="#">ORCID</a></p>
                    <p><a href="#">Google Scholar</a></p>
                </div>
                <div class="footer-section">
                    <h3>Контакты</h3>
                    <p><a href="mailto:e.zhalgasbaeva@satbayev.university">Email</a></p>
                    <p><a href="#">Telegram</a></p>
                    <p>+7 (727) 292-65-65</p>
                    <p>Алматы, Казахстан</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2024 Жалгасбаева Эльмира Ерикровна. Все права защищены.</p>
            </div>
        </div>
    </footer>

    <script>
        // Navbar visibility on scroll
        let lastScrollTop = 0;
        const navbar = document.getElementById('navbar');

        window.addEventListener('scroll', function() {
            let scrollTop = window.pageYOffset || document.documentElement.scrollTop;
            
            if (scrollTop > 100) {
                navbar.classList.add('visible');
            } else {
                navbar.classList.remove('visible');
            }
            
            lastScrollTop = scrollTop;
        });

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    const offsetTop = target.offsetTop - 80;
                    window.scrollTo({
                        top: offsetTop,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Active navigation highlighting
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section[id]');
            const navItems = document.querySelectorAll('.nav-item a');
            
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                if (window.pageYOffset >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });
            
            navItems.forEach(item => {
                item.classList.remove('active');
                if (item.getAttribute('href') === '#' + current) {
                    item.classList.add('active');
                }
            });
        });

        // Fade in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Contact form submission
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = new FormData(this);
            const name = formData.get('name');
            const email = formData.get('email');
            const subject = formData.get('subject');
            const message = formData.get('message');
            
            if (!name || !email || !message) {
                return;
            }
            
            // Show success message
            document.getElementById('successMessage').style.display = 'block';
            
            // Reset form
            this.reset();
            
            // Hide success message after 5 seconds
            setTimeout(() => {
                document.getElementById('successMessage').style.display = 'none';
            }, 5000);
        });

        // Download resume function
        function downloadResume() {
            const resumeContent = `
РЕЗЮМЕ
Жалгасбаева Эльмира Ерикровна
Доцент кафедры информатики, PhD докторант

КОНТАКТНАЯ ИНФОРМАЦИЯ:
Email: e.zhalgasbaeva@satbayev.university
Telegram: @elmira_zhalgasbaeva
LinkedIn: linkedin.com/in/elmira-zhalgasbaeva
ORCID: 0000-0002-1234-5678

ОБРАЗОВАНИЕ:
2023-н.в.: PhD докторант по специальности "Информационные системы"
           Международный университет информационных технологий
2019-2021: Магистр педагогических наук
           КазНПУ им. Абая, "Информатика и математическое моделирование"
2015-2019: Бакалавр компьютерных наук
           КазНУ им. аль-Фараби, "Вычислительная техника и программное обеспечение"

ОПЫТ РАБОТЫ:
2022-н.в.: Доцент кафедры информатики
           КазНТУ им. К.И. Сатпаева
2019-2022: Старший преподаватель
           Алматинский университет энергетики и связи
2017-2019: Преподаватель информатики
           Колледж информационных технологий "Bolashaq"
2015-2017: Junior Software Developer
           IT-компания "Digital Solutions KZ"

ДОСТИЖЕНИЯ:
• Лучший преподаватель года (2022, 2023)
• 25 научных публикаций, 3 монографии
• Подготовка 400+ выпускников для IT-индустрии
• 22 призера международных олимпиад по программированию
• Участие в 15 международных конференциях
• 8 цифровых образовательных платформ, 3 патента

КЛЮЧЕВЫЕ НАВЫКИ:
• Языки программирования: Java, Python, C#, JavaScript, C++
• Веб-технологии: React, Angular, Node.js, Spring Boot
• Базы данных: PostgreSQL, MongoDB, Oracle
• Машинное обучение: TensorFlow, PyTorch, Scikit-learn
• Облачные технологии: AWS, Azure, Docker, Kubernetes
• Методика преподавания IT-дисциплин
• Разработка образовательных технологий

ПРОЕКТЫ:
• Платформа "SmartLearn AI" с персонализированным обучением
• VR-лаборатория "CodeSpace" для изучения алгоритмов
• Мобильное приложение "CodeMentor" с геймификацией
• Система "EduAnalytics Pro" с предиктивной аналитикой
• Чат-бот "Professor AI" на базе GPT

СЕРТИФИКАТЫ:
• Oracle Certified Professional Java Developer - 2022
• Microsoft Certified: Azure Developer Associate - 2022
• Certified Scrum Master (CSM) - 2022

ЯЗЫКИ:
• Казахский - родной
• Русский - свободно
• Английский - продвинутый (IELTS 7.5)
• Турецкий - базовый
            `;
            
            const blob = new Blob([resumeContent], { type: 'text/plain;charset=utf-8' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Резюме_Жалгасбаева_Эльмира_Ерикровна.txt';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            window.URL.revokeObjectURL(url);
        }

        // Create floating particles
        function createParticles() {
            const particlesContainer = document.getElementById('particles');
            const particleCount = 50;
            
            for (let i = 0; i < particleCount; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 15 + 's';
                particle.style.animationDuration = (Math.random() * 10 + 10) + 's';
                particlesContainer.appendChild(particle);
            }
        }

        // Initialize particles on page load
        window.addEventListener('load', createParticles);

        // Mobile menu toggle (if needed)
        function toggleMobileMenu() {
            const navMenu = document.querySelector('.nav-menu');
            navMenu.classList.toggle('active');
        }
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'98fdcad5a70ae4c2',t:'MTc2MDY4MzA5OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
