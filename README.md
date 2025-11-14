<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Horse Capital Nutrition | Premium Equine Performance Supplements</title>
    <meta name="description" content="Science-based equine nutrition supplements for peak racing performance. Champion's Edge and Hydration Elite formulas backed by veterinary science. Ocala, FL - The Horse Capital of the World.">
    <meta name="keywords" content="equine nutrition, horse supplements, racing performance, Ocala FL, Champion's Edge, horse hydration, Horse Capital">
    <meta name="author" content="Steve Sloan">
    
    <!-- Open Graph / Social Media -->
    <meta property="og:title" content="Horse Capital Nutrition | Premium Equine Performance">
    <meta property="og:description" content="Science-backed equine nutrition for racing champions. Clinical doses, veterinarian formulated. Ocala, FL.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://horsecapitalnutrition.com">
    
    <!-- Favicon -->
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🐴</text></svg>">
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #1B2951;
            --secondary: #8B4513;
            --accent: #FFD700;
            --light: #F5F5DC;
            --white: #FFFFFF;
            --text: #333333;
            --success: #28a745;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Open Sans', sans-serif;
            color: var(--text);
            line-height: 1.6;
        }
        
        h1, h2, h3, h4, h5, h6 {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
        }
        
        /* Header & Navigation */
        header {
            background: var(--primary);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .logo-icon { font-size: 2.5rem; }
        
        .logo-text {
            color: var(--white);
            font-size: 1.5rem;
            font-weight: 800;
        }
        
        .logo-text span { color: var(--accent); }
        
        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        
        .nav-links a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            transition: color 0.3s;
        }
        
        .nav-links a:hover { color: var(--accent); }
        
        .mobile-menu {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(27, 41, 81, 0.9), rgba(27, 41, 81, 0.85)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23654321" width="1200" height="600"/></svg>');
            background-size: cover;
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding-top: 80px;
            color: var(--white);
        }
        
        .hero-content { max-width: 700px; }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }
        
        .hero h1 span { color: var(--accent); }
        
        .hero p {
            font-size: 1.25rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }
        
        .cta-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }
        
        .btn {
            display: inline-block;
            padding: 1rem 2rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: 600;
            font-family: 'Montserrat', sans-serif;
            transition: all 0.3s;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }
        
        .btn-primary {
            background: var(--accent);
            color: var(--primary);
        }
        
        .btn-primary:hover {
            background: #e6c200;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(255, 215, 0, 0.4);
        }
        
        .btn-secondary {
            background: transparent;
            color: var(--white);
            border: 2px solid var(--white);
        }
        
        .btn-secondary:hover {
            background: var(--white);
            color: var(--primary);
        }
        
        section { padding: 5rem 0; }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        
        .section-title p {
            font-size: 1.1rem;
            color: #666;
            max-width: 600px;
            margin: 0 auto;
        }
        
        /* About Section */
        .about { background: var(--light); }
        
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }
        
        .about-content h3 {
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 1rem;
        }
        
        .about-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.5rem;
            margin-top: 2rem;
        }
        
        .stat-box {
            background: var(--white);
            padding: 1.5rem;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        
        .stat-box h4 {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 0.5rem;
        }
        
        .stat-box p { font-size: 0.9rem; color: #666; }
        
        /* Products Section */
        .products { background: var(--white); }
        
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }
        
        .product-card {
            background: var(--white);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }
        
        .product-header {
            background: var(--primary);
            color: var(--white);
            padding: 2rem;
            text-align: center;
        }
        
        .product-header h3 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
        }
        
        .product-header .price {
            font-size: 2.5rem;
            color: var(--accent);
            font-weight: 800;
        }
        
        .product-header .price span {
            font-size: 1rem;
            opacity: 0.8;
        }
        
        .product-body {
            padding: 2rem;
        }
        
        .product-body ul {
            list-style: none;
            margin-bottom: 1.5rem;
        }
        
        .product-body li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #eee;
        }
        
        .product-body li:before {
            content: "✓ ";
            color: var(--success);
            font-weight: bold;
        }
        
        .product-cta { text-align: center; }
        .product-cta .btn { width: 100%; }
        
        /* Benefits Section */
        .benefits {
            background: var(--primary);
            color: var(--white);
        }
        
        .benefits .section-title h2 { color: var(--white); }
        .benefits .section-title p { color: rgba(255,255,255,0.8); }
        
        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .benefit-card {
            text-align: center;
            padding: 2rem;
            background: rgba(255,255,255,0.1);
            border-radius: 10px;
            transition: background 0.3s;
        }
        
        .benefit-card:hover { background: rgba(255,255,255,0.15); }
        .benefit-icon { font-size: 3rem; margin-bottom: 1rem; }
        
        .benefit-card h4 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }
        
        /* Science Section */
        .science { background: var(--light); }
        
        .ingredients-table {
            background: var(--white);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            overflow-x: auto;
        }
        
        .ingredients-table table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .ingredients-table th,
        .ingredients-table td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        
        .ingredients-table th {
            background: var(--primary);
            color: var(--white);
            font-family: 'Montserrat', sans-serif;
        }
        
        .ingredients-table tr:hover { background: #f9f9f9; }
        
        /* Contact Section */
        .contact { background: var(--white); }
        
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }
        
        .contact-info {
            padding: 2rem;
            background: var(--primary);
            color: var(--white);
            border-radius: 10px;
        }
        
        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
            color: var(--accent);
        }
        
        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }
        
        .contact-item span { font-size: 1.5rem; }
        
        .contact-info a {
            color: var(--white);
            text-decoration: none;
        }
        
        .contact-info a:hover { color: var(--accent); }
        
        .contact-form {
            background: var(--light);
            padding: 2rem;
            border-radius: 10px;
        }
        
        .form-group { margin-bottom: 1.5rem; }
        
        .form-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }
        
        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid #ddd;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        
        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--accent);
        }
        
        .form-group textarea {
            min-height: 150px;
            resize: vertical;
        }
        
        /* Footer */
        footer {
            background: var(--primary);
            color: var(--white);
            padding: 3rem 0 1rem;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .footer-section h4 {
            color: var(--accent);
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }
        
        .footer-section ul { list-style: none; }
        .footer-section li { margin-bottom: 0.5rem; }
        
        .footer-section a {
            color: var(--white);
            text-decoration: none;
            opacity: 0.8;
            transition: opacity 0.3s;
        }
        
        .footer-section a:hover {
            opacity: 1;
            color: var(--accent);
        }
        
        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.2);
            opacity: 0.8;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: var(--primary);
                flex-direction: column;
                padding: 1rem;
                text-align: center;
            }
            
            .nav-links.active { display: flex; }
            .mobile-menu { display: block; }
            .hero h1 { font-size: 2.5rem; }
            
            .about-grid,
            .contact-grid { grid-template-columns: 1fr; }
            
            .about-stats { grid-template-columns: 1fr; }
            .product-grid { grid-template-columns: 1fr; }
            .section-title h2 { font-size: 2rem; }
            .cta-buttons { flex-direction: column; }
        }
        
        html { scroll-behavior: smooth; }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <span class="logo-icon">🐴</span>
                    <div class="logo-text">Horse Capital <span>Nutrition</span></div>
                </div>
                <ul class="nav-links">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#products">Products</a></li>
                    <li><a href="#science">Science</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
                <button class="mobile-menu" onclick="toggleMenu()">☰</button>
            </nav>
        </div>
    </header>
    
    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Elevate Your Horse's <span>Performance</span> to Championship Level</h1>
                <p>Science-backed equine nutrition formulated by veterinary experts. Premium performance supplements designed for racing champions and elite competition horses. Proudly serving Ocala, Florida - The Horse Capital of the World.</p>
                <div class="cta-buttons">
                    <a href="#products" class="btn btn-primary">Shop Products</a>
                    <a href="#contact" class="btn btn-secondary">Request Consultation</a>
                </div>
            </div>
        </div>
    </section>
    
    <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            <div class="section-title">
                <h2>Why Horse Capital Nutrition?</h2>
                <p>We combine cutting-edge sports nutrition science with proven equine health principles to deliver unmatched performance results.</p>
            </div>
            <div class="about-grid">
                <div class="about-content">
                    <h3>Premium Performance for Elite Competitors</h3>
                    <p>Located in Ocala, Florida - The Horse Capital of the World - we understand what trainers and owners need. Our formulations leverage breakthrough ingredients from human sports nutrition, adapted specifically for equine physiology.</p>
                    <p style="margin-top: 1rem;">Every ingredient is selected for maximum bioavailability and effectiveness, backed by research and tested in real-world competition environments.</p>
                    <div class="about-stats">
                        <div class="stat-box">
                            <h4>97%</h4>
                            <p>Active Ingredients</p>
                        </div>
                        <div class="stat-box">
                            <h4>12g+</h4>
                            <p>Performance Matrix</p>
                        </div>
                        <div class="stat-box">
                            <h4>100%</h4>
                            <p>Drug Test Safe</p>
                        </div>
                    </div>
                </div>
                <div class="about-image">
                    <div style="background: var(--primary); height: 400px; border-radius: 15px; display: flex; align-items: center; justify-content: center; color: var(--accent); font-size: 6rem;">🏆</div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Products Section -->
    <section id="products" class="products">
        <div class="container">
            <div class="section-title">
                <h2>Premium Product Line</h2>
                <p>Scientifically formulated supplements for peak equine performance at every level of competition.</p>
            </div>
            <div class="product-grid">
                <!-- Champion's Edge -->
                <div class="product-card">
                    <div class="product-header">
                        <h3>Champion's Edge</h3>
                        <div class="price">$199 <span>/month</span></div>
                    </div>
                    <div class="product-body">
                        <ul>
                            <li>L-Carnitine Tartrate - 4,000mg</li>
                            <li>Beta-Alanine - 3,000mg</li>
                            <li>Citrulline Malate - 2,500mg</li>
                            <li>BCAA Complex - 6,000mg</li>
                            <li>L-Glutamine - 3,000mg</li>
                            <li>HMB - 1,500mg</li>
                            <li>Enhanced Bioavailability Complex</li>
                            <li>30-Day Supply (5lb Container)</li>
                        </ul>
                        <div class="product-cta">
                            <a href="#contact" class="btn btn-primary">Order Now</a>
                        </div>
                    </div>
                </div>
                
                <!-- Hydration Elite -->
                <div class="product-card">
                    <div class="product-header">
                        <h3>Hydration Elite</h3>
                        <div class="price">$39.99 <span>/60 srv</span></div>
                    </div>
                    <div class="product-body">
                        <ul>
                            <li>Sodium (Himalayan) - 500mg</li>
                            <li>Potassium Citrate - 300mg</li>
                            <li>Magnesium Malate - 150mg</li>
                            <li>D-Ribose - 2,000mg</li>
                            <li>Taurine - 1,000mg</li>
                            <li>Coconut Water Powder - 2,000mg</li>
                            <li>Complete Trace Mineral Complex</li>
                            <li>60-Serving Container</li>
                        </ul>
                        <div class="product-cta">
                            <a href="#contact" class="btn btn-primary">Order Now</a>
                        </div>
                    </div>
                </div>
                
                <!-- Bulk/Commercial -->
                <div class="product-card">
                    <div class="product-header">
                        <h3>Commercial Bulk</h3>
                        <div class="price">Custom <span>pricing</span></div>
                    </div>
                    <div class="product-body">
                        <ul>
                            <li>25lb & 50lb Bulk Bags Available</li>
                            <li>Custom Formulations for Farms</li>
                            <li>Training Facility Packages</li>
                            <li>Racing Stable Programs</li>
                            <li>Volume Discounts Available</li>
                            <li>Monthly Auto-Ship Options</li>
                            <li>Dedicated Account Manager</li>
                            <li>Perfect for 10+ Horse Operations</li>
                        </ul>
                        <div class="product-cta">
                            <a href="#contact" class="btn btn-primary">Request Quote</a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Benefits Section -->
    <section class="benefits">
        <div class="container">
            <div class="section-title">
                <h2>The Champion's Edge Advantage</h2>
                <p>What sets our formulations apart from the competition</p>
            </div>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon">🔬</div>
                    <h4>Science-Based Formulas</h4>
                    <p>Every ingredient at clinically effective doses, not under-dosed marketing claims</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">⚡</div>
                    <h4>Enhanced Bioavailability</h4>
                    <p>Absorption accelerator complex ensures maximum nutrient utilization</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🛡️</div>
                    <h4>Drug Test Safe</h4>
                    <p>100% natural ingredients with no prohibited substances</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🏆</div>
                    <h4>Proven Results</h4>
                    <p>Measurable improvements in speed, endurance, and recovery times</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🩺</div>
                    <h4>Veterinarian Formulated</h4>
                    <p>Developed with equine physiology expertise and research backing</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">💰</div>
                    <h4>Superior ROI</h4>
                    <p>Faster horses mean more wins, premium pricing justified by results</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Science Section -->
    <section id="science" class="science">
        <div class="container">
            <div class="section-title">
                <h2>The Science Behind Performance</h2>
                <p>Breakthrough ingredients from human sports nutrition, adapted for equine excellence</p>
            </div>
            <div class="ingredients-table">
                <table>
                    <thead>
                        <tr>
                            <th>Ingredient</th>
                            <th>Amount</th>
                            <th>Performance Benefit</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>L-Carnitine Tartrate</strong></td>
                            <td>4,000mg</td>
                            <td>Enhanced fat metabolism for sustained energy without glucose crashes</td>
                        </tr>
                        <tr>
                            <td><strong>Beta-Alanine</strong></td>
                            <td>3,000mg</td>
                            <td>Buffers lactic acid, delays fatigue in anaerobic efforts</td>
                        </tr>
                        <tr>
                            <td><strong>Citrulline Malate</strong></td>
                            <td>2,500mg</td>
                            <td>Enhances nitric oxide production for improved blood flow</td>
                        </tr>
                        <tr>
                            <td><strong>BCAA Complex (2:1:1)</strong></td>
                            <td>6,000mg</td>
                            <td>Optimized ratio for equine muscle protein synthesis</td>
                        </tr>
                        <tr>
                            <td><strong>HMB</strong></td>
                            <td>1,500mg</td>
                            <td>Prevents muscle breakdown during intense training</td>
                        </tr>
                        <tr>
                            <td><strong>Astaxanthin</strong></td>
                            <td>50mg</td>
                            <td>6000x more powerful than Vitamin C for oxidative protection</td>
                        </tr>
                        <tr>
                            <td><strong>Cordyceps Mushroom</strong></td>
                            <td>1,000mg</td>
                            <td>Improves oxygen utilization and lung capacity</td>
                        </tr>
                        <tr>
                            <td><strong>Piperine (Black Pepper)</strong></td>
                            <td>10mg</td>
                            <td>Increases nutrient absorption by 30-2000%</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </section>
    
    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <div class="section-title">
                <h2>Get in Touch</h2>
                <p>Ready to elevate your horse's performance? Contact us for orders, consultations, or custom formulation requests.</p>
            </div>
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    <div class="contact-item">
                        <span>📞</span>
                        <div>
                            <strong>Phone</strong><br>
                            <a href="tel:+14075695117">(407) 569-5117</a>
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>📧</span>
                        <div>
                            <strong>Email</strong><br>
                            <a href="mailto:horsecapitalnutrition@gmail.com">horsecapitalnutrition@gmail.com</a>
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>📍</span>
                        <div>
                            <strong>Location</strong><br>
                            Ocala, Florida<br>
                            The Horse Capital of the World
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>👤</span>
                        <div>
                            <strong>Owner</strong><br>
                            Steve Sloan<br>
                            Equine Nutrition Specialist
                        </div>
                    </div>
                    <div style="margin-top: 2rem; padding-top: 1.5rem; border-top: 1px solid rgba(255,255,255,0.2);">
                        <h4 style="color: var(--accent); margin-bottom: 1rem;">Business Hours</h4>
                        <p>Monday - Friday: 8am - 6pm<br>
                        Saturday: 9am - 2pm<br>
                        Sunday: Closed</p>
                    </div>
                </div>
                <div class="contact-form">
                    <form name="contact" method="POST" data-netlify="true" netlify-honeypot="bot-field">
                        <input type="hidden" name="form-name" value="contact">
                        <p style="display:none;">
                            <label>Don't fill this out: <input name="bot-field"></label>
                        </p>
                        <div class="form-group">
                            <label for="name">Full Name *</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email Address *</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone Number</label>
                            <input type="tel" id="phone" name="phone">
                        </div>
                        <div class="form-group">
                            <label for="inquiry">Type of Inquiry *</label>
                            <select id="inquiry" name="inquiry" required>
                                <option value="">Select an option...</option>
                                <option value="product-order">Product Order</option>
                                <option value="bulk-pricing">Bulk/Commercial Pricing</option>
                                <option value="custom-formulation">Custom Formulation Request</option>
                                <option value="consultation">Nutrition Consultation</option>
                                <option value="racing-stable">Racing Stable Partnership</option>
                                <option value="training-facility">Training Facility Program</option>
                                <option value="distributor">Distributor Inquiry</option>
                                <option value="general">General Question</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="horses">Number of Horses</label>
                            <select id="horses" name="horses">
                                <option value="">Select...</option>
                                <option value="1-5">1-5 horses</option>
                                <option value="6-15">6-15 horses</option>
                                <option value="16-30">16-30 horses</option>
                                <option value="31-50">31-50 horses</option>
                                <option value="50+">50+ horses</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="message">Message *</label>
                            <textarea id="message" name="message" required placeholder="Tell us about your horses, training goals, or specific needs..."></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message</button>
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
                    <div class="logo" style="margin-bottom: 1rem;">
                        <span class="logo-icon">🐴</span>
                        <div class="logo-text">Horse Capital <span>Nutrition</span></div>
                    </div>
                    <p style="opacity: 0.8;">Premium equine nutrition supplements formulated for peak racing performance. Science-backed, veterinarian-approved, champion-proven. Proudly based in Ocala, FL - The Horse Capital of the World.</p>
                </div>
                <div class="footer-section">
                    <h4>Products</h4>
                    <ul>
                        <li><a href="#products">Champion's Edge</a></li>
                        <li><a href="#products">Hydration Elite</a></li>
                        <li><a href="#products">Bulk Programs</a></li>
                        <li><a href="#contact">Custom Formulations</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>Company</h4>
                    <ul>
                        <li><a href="#about">About Us</a></li>
                        <li><a href="#science">The Science</a></li>
                        <li><a href="#contact">Contact</a></li>
                        <li><a href="#contact">Become a Distributor</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h4>Contact</h4>
                    <ul>
                        <li><a href="tel:+14075695117">(407) 569-5117</a></li>
                        <li><a href="mailto:horsecapitalnutrition@gmail.com">horsecapitalnutrition@gmail.com</a></li>
                        <li>Ocala, Florida</li>
                        <li>Steve Sloan, Owner</li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2025 Horse Capital Nutrition. All Rights Reserved. | Ocala, FL - The Horse Capital of the World</p>
            </div>
        </div>
    </footer>
    
    <!-- JavaScript -->
    <script>
        function toggleMenu() {
            document.querySelector('.nav-links').classList.toggle('active');
        }
        
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                document.querySelector('.nav-links').classList.remove('active');
            });
        });
        
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
        
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            header.style.background = window.scrollY > 100 
                ? 'rgba(27, 41, 81, 0.98)' 
                : 'var(--primary)';
        });
    </script>
</body>
</html>
