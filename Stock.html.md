<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Stocks</title>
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

        .add-product-form {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 1.5rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: var(--shadow);
        }

        .add-product-form h3 {
            font-family: var(--font-secondary);
            color: var(--color-text);
            margin-bottom: 1rem;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-bottom: 1rem;
        }

        .add-product-form input {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid var(--color-border);
            border-radius: 4px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .add-product-form input:focus {
            outline: none;
            border-color: var(--color-accent);
            box-shadow: 0 0 0 3px rgba(139, 69, 19, 0.1);
        }

        .add-product-form button {
            padding: 0.8rem 1.5rem;
            background-color: var(--color-primary);
            color: white;
            border: none;
            border-radius: 4px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
        }

        .add-product-form button:hover {
            background-color: var(--color-secondary);
            transform: translateY(-2px);
        }

        table {
            max-width: 1200px;
            width: 100%;
            margin: 2rem auto;
            border-collapse: collapse;
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        table th, table td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid var(--color-border);
        }

        table th {
            background-color: var(--color-primary);
            color: white;
            font-weight: 500;
        }

        table tr:hover {
            background-color: var(--color-background);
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

        .actions {
            display: flex;
            gap: 0.5rem;
        }

        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                padding: 0 1rem;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            table {
                margin: 2rem 1rem;
                font-size: 0.9rem;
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
            
            <a href="caissiers.html">Caissiers</a>
            <a href="commandes.html">Commandes</a>
        </div>
    </nav>

    <main>
        <div class="add-product-form">
            <h3>Ajouter un produit</h3>
            <div class="form-grid">
                <input type="text" id="product-name" placeholder="Nom du produit">
                <input type="number" id="product-quantity" placeholder="Quantité">
                <input type="number" id="product-price" placeholder="Prix Unitaire">
            </div>
            <button onclick="addProduct()">Ajouter</button>
        </div>

        <table id="stock-table">
            <thead>
                <tr>
                    <th>Produit</th>
                    <th>Quantité Disponible</th>
                    <th>Prix Unitaire</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Pull en laine</td>
                    <td>25</td>
                    <td>4500 FCFA</td>
                    <td class="actions">
                        <button class="btn btn-primary" onclick="editProduct(this)">Modifier</button>
                        <button class="btn btn-outline" onclick="deleteProduct(this)">Supprimer</button>
                    </td>
                </tr>
                <tr>
                    <td>Bonnet en tricot</td>
                    <td>40</td>
                    <td>20 FCFA</td>
                    <td class="actions">
                        <button class="btn btn-primary" onclick="editProduct(this)">Modifier</button>
                        <button class="btn btn-outline" onclick="deleteProduct(this)">Supprimer</button>
                    </td>
                </tr>
            </tbody>
        </table>
    </main>

    <script>
        function addProduct() {
            const name = document.getElementById('product-name').value;
            const quantity = document.getElementById('product-quantity').value;
            const price = document.getElementById('product-price').value;

            if (name && quantity && price) {
                const table = document.getElementById('stock-table').getElementsByTagName('tbody')[0];
                const newRow = table.insertRow();

                newRow.innerHTML = `
                    <td>${name}</td>
                    <td>${quantity}</td>
                    <td>${price}€</td>
                    <td class="actions">
                        <button class="btn btn-primary" onclick="editProduct(this)">Modifier</button>
                        <button class="btn btn-outline" onclick="deleteProduct(this)">Supprimer</button>
                    </td>
                `;

                document.getElementById('product-name').value = '';
                document.getElementById('product-quantity').value = '';
                document.getElementById('product-price').value = '';
            } else {
                alert('Veuillez remplir tous les champs.');
            }
        }

        function deleteProduct(button) {
            if (confirm('Êtes-vous sûr de vouloir supprimer ce produit ?')) {
                const row = button.parentNode.parentNode;
                row.parentNode.removeChild(row);
            }
        }

        function editProduct(button) {
            const row = button.parentNode.parentNode;
            const cells = row.getElementsByTagName('td');

            const name = prompt('Modifier le nom du produit:', cells[0].innerText);
            const quantity = prompt('Modifier la quantité:', cells[1].innerText);
            const price = prompt('Modifier le prix unitaire:', cells[2].innerText.replace('€', ''));

            if (name && quantity && price) {
                cells[0].innerText = name;
                cells[1].innerText = quantity;
                cells[2].innerText = price + '€';
            }
        }
    </script>
</body>
</html>