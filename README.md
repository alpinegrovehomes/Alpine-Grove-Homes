``html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Alpine Grove Homes — Japandi-inspired homes in Alamosa, Colorado. Minimalist design meeting mountain living, 800 to 2,500 sq ft.">
    <title>Alpine Grove Homes | Japandi-Inspired Living in Alamosa, CO</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        /* ========== DESIGN TOKENS ========== */
        :root {
            --color-bg: #FAF8F5;
            --color-bg-alt: #F0ECE6;
            --color-bg-dark: #2C2C2B;
            --color-text: #2C2C2B;
            --color-text-light: #6B6560;
            --color-text-inverse: #FAF8F5;
            --color-accent: #8B9E84;
            --color-accent-dark: #6E8468;
            --color-warm: #C4A882;
            --color-warm-light: #DDD0BE;
            --color-border: #DDD8D0;
            --font-sans: 'Inter', -apple-system, sans-serif;
            --font-serif: 'Playfair Display', Georgia, serif;
            --spacing-xs: 0.5rem;
            --spacing-sm: 1rem;
            --spacing-md: 2rem;
            --spacing-lg: 4rem;
            --spacing-xl: 6rem;
            --spacing-2xl: 8rem;
            --radius: 2px;
            --transition: 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }

        /* ========== RESET ========== */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: var(--font-sans);
            color: var(--color-text);
            background: var(--color-bg);
            line-height: 1.7;
            font-weight: 300;
            overflow-x: hidden;
        }

        img { max-width: 100%; display: block; }
        a { color: inherit; text-decoration: none; }

        /* ========== UTILITIES ========== */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 var(--spacing-md);
        }

        .section-label {
            font-size: 0.7rem;
            letter-spacing: 0.25em;
            text-transform: uppercase;
            color: var(--color-accent);
            font-weight: 500;
            margin-bottom: var(--spacing-sm);
            display: block;
        }

        .section-title {
            font-family: var(--font-serif);
            font-size: clamp(1.8rem, 4vw, 3rem);
            font-weight: 400;
            line-height: 1.2;
            margin-bottom: var(--spacing-md);
            color: var(--color-text);
        }

        .section-subtitle {
            font-size: 1.05rem;
            color: var(--color-text-light);
            max-width: 560px;
            line-height: 1.8;
        }

        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }
        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* ========== NAVIGATION ========== */
        .nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: var(--spacing-sm) 0;
            transition: background var(--transition), box-shadow var(--transition), padding var(--transition);
        }

        .nav.scrolled {
            background: rgba(250, 248, 245, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 1px 0 var(--color-border);
            padding: 0.6rem 0;
        }

        .nav .container {
            display: flex;

Alpine Grove bot, [2/24/26 2:01 PM]
align-items: center;
            justify-content: space-between;
        }

        .nav-logo {
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .nav-logo-text {
            font-family: var(--font-serif);
            font-size: 1.15rem;
            font-weight: 500;
            letter-spacing: 0.02em;
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: var(--spacing-md);
            list-style: none;
        }

        .nav-links a {
            font-size: 0.82rem;
            font-weight: 400;
            letter-spacing: 0.06em;
            text-transform: uppercase;
            color: var(--color-text-light);
            transition: color var(--transition);
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--color-accent);
            transition: width var(--transition);
        }

        .nav-links a:hover { color: var(--color-text); }
        .nav-links a:hover::after { width: 100%; }

        .nav-cta {
            font-size: 0.8rem !important;
            padding: 0.6rem 1.4rem;
            border: 1px solid var(--color-text);
            transition: all var(--transition) !important;
        }

        .nav-cta:hover {
            background: var(--color-text) !important;
            color: var(--color-bg) !important;
        }

        .nav-cta::after { display: none !important; }

        .hamburger {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
            background: none;
            border: none;
            padding: 4px;
        }

        .hamburger span {
            width: 24px;
            height: 1.5px;
            background: var(--color-text);
            transition: var(--transition);
        }

        .mobile-menu {
            display: none;
            position: fixed;
            inset: 0;
            background: var(--color-bg);
            z-index: 999;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: var(--spacing-md);
        }

        .mobile-menu.active { display: flex; }

        .mobile-menu a {
            font-family: var(--font-serif);
            font-size: 1.6rem;
            color: var(--color-text);
        }

        .mobile-close {
            position: absolute;
            top: var(--spacing-sm);
            right: var(--spacing-md);
            font-size: 1.8rem;
            background: none;
            border: none;
            cursor: pointer;
            color: var(--color-text);
        }

        /* ========== HERO ========== */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #E8E4DE 0%, #D4CFC6 50%, #C5BFB5 100%);
        }

        .hero-bg {
            position: absolute;
            inset: 0;
            z-index: 0;
        }

        .hero-bg::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 50%;
            background:
                linear-gradient(155deg, transparent 40%, rgba(139,158,132,0.15) 40%, rgba(139,158,132,0.15) 42%, transparent 42%),
                linear-gradient(170deg, transparent 30%, rgba(139,158,132,0.1) 30%, rgba(139,158,132,0.1) 35%, transparent 35%),
                linear-gradient(140deg, transparent 55%, rgba(196,168,130,0.1) 55%, rgba(196,168,130,0.1) 60%, transparent 60%);
        }

        .hero-bg::after {
            content: '';
            position: absolute;
            top: 15%;
            right: 10%;

Alpine Grove bot, [2/24/26 2:01 PM]
width: 200px;
            height: 200px;
            border: 1px solid rgba(139,158,132,0.2);
            border-radius: 50%;
            animation: float 8s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }

        .hero .container {
            position: relative;
            z-index: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: var(--spacing-lg);
            align-items: center;
            padding-top: 80px;
        }

        .hero-content { max-width: 540px; }

        .hero-tagline {
            font-size: 0.7rem;
            letter-spacing: 0.3em;
            text-transform: uppercase;
            color: var(--color-accent);
            font-weight: 500;
            margin-bottom: var(--spacing-md);
            display: flex;
            align-items: center;
            gap: var(--spacing-sm);
        }

        .hero-tagline::before {
            content: '';
            width: 40px;
            height: 1px;
            background: var(--color-accent);
        }

        .hero-title {
            font-family: var(--font-serif);
            font-size: clamp(2.5rem, 5.5vw, 4.2rem);
            font-weight: 400;
            line-height: 1.1;
            margin-bottom: var(--spacing-md);
        }

        .hero-title em {
            font-style: italic;
            color: var(--color-accent-dark);
        }

        .hero-description {
            font-size: 1.05rem;
            color: var(--color-text-light);
            line-height: 1.9;
            margin-bottom: var(--spacing-lg);
            max-width: 440px;
        }

        .hero-actions {
            display: flex;
            gap: var(--spacing-sm);
            align-items: center;
            flex-wrap: wrap;
        }

        .btn-primary {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.9rem 2rem;
            background: var(--color-text);
            color: var(--color-bg);
            font-size: 0.82rem;
            font-weight: 500;
            letter-spacing: 0.1em;
            text-transform: uppercase;
            border: none;
            cursor: pointer;
            transition: all var(--transition);
            font-family: var(--font-sans);
        }

        .btn-primary:hover {
            background: var(--color-accent-dark);
            transform: translateY(-1px);
        }

        .btn-secondary {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.9rem 2rem;
            background: transparent;
            color: var(--color-text);
            font-size: 0.82rem;
            font-weight: 500;
            letter-spacing: 0.1em;
            text-transform: uppercase;
            border: 1px solid var(--color-border);
            cursor: pointer;
            transition: all var(--transition);
            font-family: var(--font-sans);
        }

        .btn-secondary:hover { border-color: var(--color-text); }

        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
        }

        .hero-house {
            width: 100%;
            max-width: 480px;
            aspect-ratio: 4/5;
            background: linear-gradient(180deg, #D4CFC6 0%, #C5BFB5 100%);
            border: 1px solid var(--color-border);
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .hero-house-inner {
            text-align: center;
            padding: var(--spacing-md);
        }

        .hero-house svg {
            width: 100%;
            max-width: 320px;
            opacity: 0.9;
        }

        .hero-stats {
            position: absolute;

Alpine Grove bot, [2/24/26 2:01 PM]
bottom: -20px;
            left: -20px;
            background: var(--color-bg);
            padding: var(--spacing-md);
            display: flex;
            gap: var(--spacing-md);
            box-shadow: 0 4px 30px rgba(0,0,0,0.05);
        }

        .hero-stat { text-align: center; }

        .hero-stat-number {
            font-family: var(--font-serif);
            font-size: 1.6rem;
            color: var(--color-text);
            line-height: 1;
        }

        .hero-stat-label {
            font-size: 0.65rem;
            letter-spacing: 0.15em;
            text-transform: uppercase;
            color: var(--color-text-light);
            margin-top: 0.3rem;
        }

        .hero-stat-divider {
            width: 1px;
            background: var(--color-border);
        }

        /* ========== PHILOSOPHY ========== */
        .philosophy {
            padding: var(--spacing-2xl) 0;
        }

        .philosophy .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: var(--spacing-xl);
            align-items: center;
        }

        .philosophy-visual { position: relative; }

        .philosophy-image {
            width: 100%;
            aspect-ratio: 3/4;
            background: linear-gradient(135deg, var(--color-bg-alt), var(--color-warm-light));
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .philosophy-image svg {
            width: 70%;
            opacity: 0.7;
        }

        .philosophy-accent {
            position: absolute;
            top: -20px;
            right: -20px;
            width: 120px;
            height: 120px;
            border: 1px solid var(--color-accent);
            opacity: 0.3;
        }

        .philosophy-values {
            display: flex;
            flex-direction: column;
            gap: var(--spacing-md);
            margin-top: var(--spacing-lg);
        }

        .philosophy-value {
            display: flex;
            gap: var(--spacing-sm);
            align-items: flex-start;
        }

        .philosophy-value-icon {
            width: 40px;
            height: 40px;
            min-width: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-accent);
        }

        .philosophy-value h4 {
            font-size: 0.95rem;
            font-weight: 500;
            margin-bottom: 0.2rem;
        }

        .philosophy-value p {
            font-size: 0.88rem;
            color: var(--color-text-light);
        }

        /* ========== HOME PLANS ========== */
        .plans {
            padding: var(--spacing-2xl) 0;
            background: var(--color-bg-alt);
        }

        .plans-header {
            text-align: center;
            margin-bottom: var(--spacing-xl);
        }

        .plans-header .section-subtitle { margin: 0 auto; }

        .plans-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: var(--spacing-md);
        }

        .plan-card {
            background: var(--color-bg);
            padding: var(--spacing-md);
            transition: all var(--transition);
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .plan-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 40px rgba(0,0,0,0.06);
        }

        .plan-card-image {
            width: 100%;
            aspect-ratio: 16/10;
            background: linear-gradient(135deg, var(--color-bg-alt), var(--color-warm-light));
            margin-bottom: var(--spacing-md);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .plan-card-image svg {

Alpine Grove bot, [2/24/26 2:01 PM]
width: 80%;
            opacity: 0.6;
        }

        .plan-card-tag {
            position: absolute;
            top: var(--spacing-sm);
            left: var(--spacing-sm);
            background: var(--color-bg);
            font-size: 0.65rem;
            letter-spacing: 0.15em;
            text-transform: uppercase;
            padding: 0.3rem 0.8rem;
            font-weight: 500;
        }

        .plan-card h3 {
            font-family: var(--font-serif);
            font-size: 1.3rem;
            font-weight: 400;
            margin-bottom: 0.5rem;
        }

        .plan-card-details {
            display: flex;
            gap: var(--spacing-sm);
            margin-bottom: var(--spacing-sm);
            flex-wrap: wrap;
        }

        .plan-card-detail {
            font-size: 0.78rem;
            color: var(--color-text-light);
            display: flex;
            align-items: center;
            gap: 0.3rem;
        }

        .plan-card-detail svg {
            width: 14px;
            height: 14px;
            color: var(--color-accent);
        }

        .plan-card-description {
            font-size: 0.88rem;
            color: var(--color-text-light);
            margin-bottom: var(--spacing-md);
        }

        .plan-card-link {
            font-size: 0.78rem;
            font-weight: 500;
            letter-spacing: 0.1em;
            text-transform: uppercase;
            color: var(--color-accent-dark);
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: gap var(--transition);
        }

        .plan-card:hover .plan-card-link { gap: 0.8rem; }

        /* ========== FEATURES ========== */
        .features {
            padding: var(--spacing-2xl) 0;
        }

        .features-header {
            text-align: center;
            margin-bottom: var(--spacing-xl);
        }

        .features-header .section-subtitle { margin: 0 auto; }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: var(--spacing-md);
        }

        .feature-item {
            text-align: center;
            padding: var(--spacing-md);
            border: 1px solid transparent;
            transition: all var(--transition);
        }

        .feature-item:hover {
            border-color: var(--color-border);
            background: var(--color-bg-alt);
        }

        .feature-icon {
            width: 48px;
            height: 48px;
            margin: 0 auto var(--spacing-sm);
            color: var(--color-accent);
        }

        .feature-item h4 {
            font-size: 0.95rem;
            font-weight: 500;
            margin-bottom: 0.5rem;
        }

        .feature-item p {
            font-size: 0.85rem;
            color: var(--color-text-light);
            line-height: 1.7;
        }

        /* ========== TESTIMONIAL ========== */
        .testimonial {
            padding: var(--spacing-2xl) 0;
            background: var(--color-bg-alt);
        }

        .testimonial .container {
            max-width: 800px;
            text-align: center;
        }

        .testimonial-quote {
            font-family: var(--font-serif);
            font-size: clamp(1.3rem, 3vw, 1.8rem);
            font-weight: 400;
            line-height: 1.6;
            color: var(--color-text);
            margin-bottom: var(--spacing-md);
            position: relative;
            padding-top: var(--spacing-lg);
        }

        .testimonial-quote::before {
            content: '"';
            font-family: var(--font-serif);
            font-size: 5rem;
            color: var(--color-accent);
            opacity: 0.3;
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            line-height: 1;
        }

        .testimonial-author {
            font-size: 0.85rem;
            color: var(--color-text-light)

Alpine Grove bot, [2/24/26 2:01 PM]
;
        }

        .testimonial-author strong {
            font-weight: 500;
            color: var(--color-text);
        }

        /* ========== CTA ========== */
        .cta {
            padding: var(--spacing-2xl) 0;
            background: var(--color-bg-dark);
            color: var(--color-text-inverse);
            position: relative;
            overflow: hidden;
        }

        .cta::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 400px;
            height: 400px;
            border: 1px solid rgba(139,158,132,0.15);
            border-radius: 50%;
        }

        .cta .container {
            position: relative;
            z-index: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: var(--spacing-lg);
            align-items: center;
        }

        .cta .section-title { color: var(--color-text-inverse); }
        .cta .section-subtitle { color: rgba(250,248,245,0.6); }

        .cta-form {
            display: flex;
            flex-direction: column;
            gap: var(--spacing-sm);
        }

        .cta-form input,
        .cta-form select,
        .cta-form textarea {
            padding: 0.85rem 1rem;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.12);
            color: var(--color-text-inverse);
            font-family: var(--font-sans);
            font-size: 0.9rem;
            font-weight: 300;
            transition: border-color var(--transition);
            outline: none;
        }

        .cta-form input::placeholder,
        .cta-form textarea::placeholder {
            color: rgba(250,248,245,0.35);
        }

        .cta-form input:focus,
        .cta-form select:focus,
        .cta-form textarea:focus {
            border-color: var(--color-accent);
        }

        .cta-form select {
            appearance: none;
            cursor: pointer;
        }

        .cta-form select option {
            background: var(--color-bg-dark);
            color: var(--color-text-inverse);
        }

        .cta-form textarea {
            resize: vertical;
            min-height: 100px;
        }

        .cta-form .btn-primary {
            align-self: flex-start;
            background: var(--color-accent);
            color: white;
        }

        .cta-form .btn-primary:hover {
            background: var(--color-accent-dark);
        }

        /* ========== FOOTER ========== */
        .footer {
            padding: var(--spacing-lg) 0 var(--spacing-md);
            background: var(--color-bg-dark);
            color: rgba(250,248,245,0.5);
            border-top: 1px solid rgba(255,255,255,0.06);
        }

        .footer .container {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: var(--spacing-lg);
        }

        .footer-brand-name {
            font-family: var(--font-serif);
            font-size: 1.15rem;
            font-weight: 500;
            color: var(--color-text-inverse);
        }

        .footer-brand p {
            font-size: 0.88rem;
            line-height: 1.8;
            margin-top: var(--spacing-sm);
            max-width: 280px;
        }

        .footer-heading {
            font-size: 0.7rem;
            letter-spacing: 0.2em;
            text-transform: uppercase;
            color: rgba(250,248,245,0.7);
            font-weight: 500;
            margin-bottom: var(--spacing-sm);
        }

        .footer-links {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .footer-links a {
            font-size: 0.85rem;
            transition: color var(--transition);
        }

        .footer-links a:hover { color: var(--color-text-inverse); }

        .footer-bottom {
            margin-top: var(--spacing-lg);
            padding-top: var(--sp

Alpine Grove bot, [2/24/26 2:01 PM]
acing-md);
            border-top: 1px solid rgba(255,255,255,0.06);
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.78rem;
        }

        /* ========== RESPONSIVE ========== */
        @media (max-width: 1024px) {
            .features-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hamburger { display: flex; }

            .hero .container {
                grid-template-columns: 1fr;
                text-align: center;
                padding-top: 120px;
            }

            .hero-content { max-width: 100%; }

            .hero-tagline { justify-content: center; }

            .hero-description {
                max-width: 100%;
                margin-left: auto;
                margin-right: auto;
            }

            .hero-actions { justify-content: center; }

            .hero-visual { order: -1; }

            .hero-house { max-width: 320px; margin: 0 auto; }

            .hero-stats {
                position: relative;
                bottom: auto;
                left: auto;
                margin: var(--spacing-md) auto 0;
                justify-content: center;
            }

            .philosophy .container {
                grid-template-columns: 1fr;
            }

            .plans-grid {
                grid-template-columns: 1fr;
                max-width: 480px;
                margin: 0 auto;
            }

            .features-grid {
                grid-template-columns: 1fr 1fr;
            }

            .cta .container {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .cta .section-subtitle { margin: 0 auto; }
            .cta-form .btn-primary { align-self: center; }

            .footer .container {
                grid-template-columns: 1fr 1fr;
            }

            .footer-bottom {
                flex-direction: column;
                gap: var(--spacing-xs);
                text-align: center;
            }
        }

        @media (max-width: 480px) {
            .features-grid { grid-template-columns: 1fr; }

            .footer .container { grid-template-columns: 1fr; }

            .hero-actions {
                flex-direction: column;
                width: 100%;
            }

            .hero-actions .btn-primary,
            .hero-actions .btn-secondary {
                width: 100%;
                justify-content: center;
            }
        }
    </style>
</head>
<body>

    <!-- ========== NAVIGATION ========== -->
    <nav class="nav" id="nav">
        <div class="container">
            <a href="#" class="nav-logo">
                <svg class="nav-logo-icon" width="36" height="36" viewBox="0 0 36 36" fill="none">
                    <path d="M18 3L3 18H9V33H15V24H21V33H27V18H33L18 3Z" stroke="#8B9E84" stroke-width="1.5" fill="none"/>
                    <line x1="18" y1="3" x2="18" y2="12" stroke="#8B9E84" stroke-width="1" opacity="0.5"/>
                </svg>
                <span class="nav-logo-text">Alpine Grove Homes</span>
            </a>
            <ul class="nav-links">
                <li><a href="#philosophy">Philosophy</a>
