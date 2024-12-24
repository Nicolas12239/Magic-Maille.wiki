<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Gestion des Commandes</title>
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

        .container {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .form-container {
            background: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            margin-bottom: 2rem;
        }

        .form-container h2 {
            font-family: var(--font-secondary);
            color: var(--color-primary);
            margin-bottom: 1.5rem;
        }

        .form-group {
            margin-bottom: 1rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--color-text-light);
        }

        input, textarea {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid var(--color-border);
            border-radius: 4px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: var(--color-accent);
            box-shadow: 0 0 0 3px rgba(139, 69, 19, 0.1);
        }

        .product-list {
            margin-top: 1.5rem;
            padding-top: 1.5rem;
            border-top: 1px solid var(--color-border);
        }

        .product-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 0.5rem;
            background-color: var(--color-background);
            border-radius: 4px;
            margin-bottom: 0.5rem;
        }

        button {
            padding: 0.8rem 1.5rem;
            background-color: var(--color-primary);
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
        }

        button:hover {
            background-color: var(--color-secondary);
            transform: translateY(-2px);
        }

        button.delete {
            background-color: #dc3545;
        }

        button.delete:hover {
            background-color: #c82333;
        }

        table {
            width: 100%;
            background: white;
            border-radius: 8px;
            box-shadow: var(--shadow);
            overflow: hidden;
        }

        th {
            background-color: var(--color-primary);
            color: white;
            font-weight: 500;
            text-align: left;
            padding: 1rem;
        }

        td {
            padding: 1rem;
            border-bottom: 1px solid var(--color-border);
        }

        tr:last-child td {
            border-bottom: none;
        }

        .button-container {
            margin-top: 2rem;
            text-align: right;
        }

        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                padding: 0 1rem;
            }

            .form-container {
                padding: 1rem;
            }

            table {
                display: block;
                overflow-x: auto;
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
            <a href="products.html">Produits</a>
            <a href="stocks.html">Stocks</a>
            <a href="caissiers.html">Caissiers</a>
           
        </div>
    </nav>

    <div class="container">
        <div class="form-container">
            <h2>Nouvelle Commande</h2>
            <div class="form-group">
                <label for="client-nom">Nom du Client</label>
                <input type="text" id="client-nom" required>
            </div>
            <div class="form-group">
                <label for="client-prenom">Prénom du Client</label>
                <input type="text" id="client-prenom" required>
            </div>
            <div class="form-group">
                <label for="client-adresse">Adresse de Livraison</label>
                <textarea id="client-adresse" rows="3" required></textarea>
            </div>
            <div class="form-group">
                <label for="caissier-nom">Caissier</label>
                <input type="text" id="caissier-nom" required>
            </div>

            <div class="product-list">
                <h3>Produits</h3>
                <div class="form-group">
                    <label for="produit-nom">Produit</label>
                    <input type="text" id="produit-nom">
                </div>
                <div class="form-group">
                    <label for="produit-quantite">Quantité</label>
                    <input type="number" id="produit-quantite" min="1">
                </div>
                <button onclick="ajouterProduit()">Ajouter Produit</button>
                <div id="produits-ajoutes" class="product-items"></div>
            </div>

            <div class="button-container">
                <button onclick="ajouterCommande()">Enregistrer la Commande</button>
            </div>
        </div>

        <table>
            <thead>
                <tr>
                    <th>Client</th>
                    <th>Adresse</th>
                    <th>Caissier</th>
                    <th>Produits</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody id="table-commandes"></tbody>
        </table>

        <div class="button-container">
            <button class="delete" onclick="supprimerToutesCommandes()">Supprimer toutes les commandes</button>
        </div>
    </div>

    <script>
        let commandes = [];

        function ajouterProduit() {
            const nom = document.getElementById('produit-nom').value;
            const quantite = document.getElementById('produit-quantite').value;
            
            if (!nom || !quantite) {
                alert('Veuillez remplir tous les champs du produit');
                return;
            }

            const produitsContainer = document.getElementById('produits-ajoutes');
            const produitElement = document.createElement('div');
            produitElement.className = 'product-item';
            produitElement.innerHTML = `
                <span>${nom} - ${quantite} unité(s)</span>
                <button class="delete" onclick="this.parentElement.remove()">Supprimer</button>
            `;
            produitsContainer.appendChild(produitElement);

            document.getElementById('produit-nom').value = '';
            document.getElementById('produit-quantite').value = '';
        }

        function ajouterCommande() {
            const clientNom = document.getElementById('client-nom').value;
            const clientPrenom = document.getElementById('client-prenom').value;
            const clientAdresse = document.getElementById('client-adresse').value;
            const caissierNom = document.getElementById('caissier-nom').value;
            const produits = Array.from(document.querySelectorAll('.product-item span'))
                                .map(span => span.textContent);

            if (!clientNom || !clientPrenom || !clientAdresse || !caissierNom || produits.length === 0) {
                alert('Veuillez remplir tous les champs et ajouter au moins un produit');
                return;
            }

            commandes.push({
                client: `${clientPrenom} ${clientNom}`,
                adresse: clientAdresse,
                caissier: caissierNom,
                produits: produits
            });

            afficherCommandes();
            resetForm();
        }

        function afficherCommandes() {
            const tbody = document.getElementById('table-commandes');
            tbody.innerHTML = '';

            commandes.forEach((commande, index) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td>${commande.client}</td>
                    <td>${commande.adresse}</td>
                    <td>${commande.caissier}</td>
                    <td>${commande.produits.join('<br>')}</td>
                    <td>
                        <button onclick="modifierCommande(${index})">Modifier</button>
                        <button class="delete" onclick="supprimerCommande(${index})">Supprimer</button>
                    </td>
                `;
                tbody.appendChild(tr);
            });
        }

        function supprimerCommande(index) {
            if (confirm('Êtes-vous sûr de vouloir supprimer cette commande ?')) {
                commandes.splice(index, 1);
                afficherCommandes();
            }
        }

        function supprimerToutesCommandes() {
            if (confirm('Êtes-vous sûr de vouloir supprimer toutes les commandes ?')) {
                commandes = [];
                afficherCommandes();
            }
        }

        function resetForm() {
            document.getElementById('client-nom').value = '';
            document.getElementById('client-prenom').value = '';
            document.getElementById('client-adresse').value = '';
            document.getElementById('caissier-nom').value = '';
            document.getElementById('produits-ajoutes').innerHTML = '';
        }

        function modifierCommande(index) {
            const commande = commandes[index];
            const [prenom, nom] = commande.client.split(' ');
            
            document.getElementById('client-nom').value = nom;
            document.getElementById('client-prenom').value = prenom;
            document.getElementById('client-adresse').value = commande.adresse;
            document.getElementById('caissier-nom').value = commande.caissier;
            
            commandes.splice(index, 1);
            afficherCommandes();
            
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
    </script>
</body>
</html>