<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Nos Produits</title>
    <p1>Produits de l'entreprise</p1>
    <style>
        :root {
            --color-primary: #333333;
            --color-secondary: #666666;
            --color-accent: #8B4513;
            --color-background: #f8f8f8;
            --color-text: #333333;
            --color-text-light: #666666;
            --color-border: #dddddd;
            --font-primary: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            --font-secondary: Georgia, serif;
            --shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-primary);
            background-color: var(--color-background);
            color: var(--color-text);
            line-height: 1.6;
        }

        header {
            background-color: white;
            padding: 1rem;
            box-shadow: var(--shadow);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: var(--font-secondary);
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--color-primary);
        }

        nav {
            background-color: white;
            padding: 0.5rem 0;
            border-bottom: 1px solid var(--color-border);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            gap: 2rem;
        }

        nav a {
            color: var(--color-text);
            text-decoration: none;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: all 0.3s;
        }

        nav a:hover {
            background-color: var(--color-background);
            color: var(--color-accent);
        }

        .products-grid {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s ease;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-title {
            font-family: var(--font-secondary);
            font-size: 1.25rem;
            color: var(--color-primary);
            margin-bottom: 0.5rem;
        }

        .product-description {
            color: var(--color-text-light);
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }

        .product-price {
            font-size: 1.25rem;
            font-weight: bold;
            color: var(--color-accent);
            margin-bottom: 1rem;
        }

        .product-actions {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.5rem 1rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .btn-primary {
            background-color: var(--color-primary);
            color: white;
        }

        .btn-primary:hover {
            background-color: var(--color-secondary);
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--color-primary);
            color: var(--color-primary);
        }

        .btn-outline:hover {
            background-color: var(--color-primary);
            color: white;
        }

        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                padding: 0 1rem;
            }

            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <div class="logo">Magic Maille</div>
        </div>
    </header>

    <nav>
        <div class="nav-container">
            <a href="index.html">Accueil</a>
            
            <a href="stocks.html">Stocks</a>
            <a href="caissiers.html">Caissiers</a>
            <a href="commandes.html">Commandes</a>
        </div>
    </nav>

    <main class="products-grid">
        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1584030373081-f37b7bb4fa8e" alt="Pull en laine" class="product-image">
            <div class="product-info">
                <h3 class="product-title">Pull en laine</h3>
                <p class="product-description">Un pull doux et confortable fait main avec de la laine mérinos de première qualité.</p>
                <div class="product-price">45 FCFA</div>
                <div class="product-actions">
                    <button class="btn btn-primary">Modifier</button>
                    <button class="btn btn-outline">Supprimer</button>
                </div>
            </div>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1576871337632-b9aef4c17ab9" alt="Bonnet en tricot" class="product-image">
            <div class="product-info">
                <h3 class="product-title">Bonnet en tricot</h3>
                <p class="product-description">Un bonnet chaud et élégant, parfait pour les journées d'hiver.</p>
                <div class="product-price">20 FCFA</div>
                <div class="product-actions">
                    <button class="btn btn-primary">Modifier</button>
                    <button class="btn btn-outline">Supprimer</button>
                </div>
            </div>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1607613009820-a29f7bb81c04" alt="Écharpe en laine" class="product-image">
            <div class="product-info">
                <h3 class="product-title">Écharpe en laine</h3>
                <p class="product-description">Une écharpe douce et chaude, tissée avec soin dans une laine de qualité.</p>
                <div class="product-price">30 FCFA</div>
                <div class="product-actions">
                    <button class="btn btn-primary">Modifier</button>
                    <button class="btn btn-outline">Supprimer</button>
                </div>
            </div>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1578948856697-db91d246b7b8" alt="Gants en tricot" class="product-image">
            <div class="product-info">
                <h3 class="product-title">Gants en tricot</h3>
                <p class="product-description">Des gants élégants et chauds pour affronter l'hiver avec style.</p>
                <div class="product-price">15 FCFA</div>
                <div class="product-actions">
                    <button class="btn btn-primary">Modifier</button>
                    <button class="btn btn-outline">Supprimer</button>
                </div>
            </div>
        </div>
    </main>

    <script>
        function modifierProduit(id) {
            // Logique de modification à implémenter
            console.log('Modifier produit:', id);
        }

        function supprimerProduit(id) {
            if (confirm('Êtes-vous sûr de vouloir supprimer ce produit ?')) {
                // Logique de suppression à implémenter
                console.log('Supprimer produit:', id);
            }
        }
    </script>
</body>
</html>