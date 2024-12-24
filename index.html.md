<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Tricot Artisanal</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
        }

        /* Navigation */
        nav {
            position: fixed;
            width: 100%;
            background: white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            z-index: 1000;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            font-family: Georgia, serif;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #666;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            position: relative;
            color: white;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), 
                        url('https://images.unsplash.com/photo-1584030373081-f37b7bb4fa8e?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80');
            background-size: cover;
            background-position: center;
            z-index: -1;
        }

        .hero-content {
            max-width: 800px;
            padding: 2rem;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            font-family: Georgia, serif;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        .buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
        }

        .btn {
            padding: 1rem 2rem;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s;
            cursor: pointer;
        }

        .btn-primary {
            background: white;
            color: #333;
        }

        .btn-secondary {
            border: 2px solid white;
            color: white;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        /* Features Section */
        .features {
            padding: 5rem 2rem;
            background: white;
        }

        .features-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .features-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .features-header h2 {
            font-size: 2.5rem;
            color: #333;
            margin-bottom: 1rem;
            font-family: Georgia, serif;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            text-align: center;
            padding: 2rem;
        }

        .feature-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 1.5rem;
            background: #f8f8f8;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
        }

        .feature-card h3 {
            margin-bottom: 1rem;
            color: #333;
        }

        .feature-card p {
            color: #666;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .buttons {
                flex-direction: column;
            }

            .btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="nav-container">
            <div class="logo">Magic Maille</div>
            <div class="nav-links">
                <a href="index.html">Accueil</a>
                <a href="products.html">Produits</a>
                <a href="stocks.html">Stocks</a>
                <a href="caissiers.html">Caissiers</a>
                <a href="commandes.html">Commandes</a>
            </div>
        </div>
    </nav>

    <section class="hero">
        <div class="hero-content">
            <h1>L'élégance du tricot artisanal</h1>
            <p>Découvrez nos créations uniques en maille, fabriquées avec passion et savoir-faire. 
               Chaque pièce raconte une histoire de tradition et de modernité.</p>
           
        </div>
    </section>

    <section class="features">
        <div class="features-container">
            <div class="features-header">
                <h2>Pourquoi choisir Magic Maille ?</h2>
                <p>Notre passion pour le tricot artisanal se reflète dans chaque création, 
                   avec une attention particulière portée à la qualité et aux détails.</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">❤️</div>
                    <h3>Fait main avec amour</h3>
                    <p>Chaque pièce est confectionnée à la main avec le plus grand soin 
                       et une attention particulière aux détails.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🏆</div>
                    <h3>Qualité premium</h3>
                    <p>Nous sélectionnons les meilleures matières premières pour 
                       garantir confort et durabilité.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">⏰</div>
                    <h3>Sur mesure</h3>
                    <p>Nous créons des pièces personnalisées adaptées à vos mesures 
                       et à vos envies.</p>
                </div>
            </div>
        </div>
    </section>
</body>
</html>