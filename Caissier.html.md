<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Gestion des Caissiers</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            background-color: #f8f8f8;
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
            color: #333;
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

        /* Main Content */
        .main-content {
            padding-top: 100px;
            max-width: 1200px;
            margin: 0 auto;
            padding-bottom: 50px;
        }

        .container {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 2rem;
            padding: 2rem;
        }

        /* Form Styles */
        .form-container {
            background: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .form-container h2 {
            font-family: Georgia, serif;
            color: #333;
            margin-bottom: 1.5rem;
        }

        .form-container input {
            width: 100%;
            padding: 0.8rem;
            margin-bottom: 1rem;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }

        .btn {
            padding: 0.8rem 1.5rem;
            border-radius: 4px;
            border: none;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1rem;
        }

        .btn-primary {
            background: #333;
            color: white;
        }

        .btn-primary:hover {
            background: #444;
            transform: translateY(-2px);
        }

        .btn-danger {
            background: #dc3545;
            color: white;
        }

        .btn-danger:hover {
            background: #c82333;
            transform: translateY(-2px);
        }

        /* Table Styles */
        .table-container {
            background: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .table-container h2 {
            font-family: Georgia, serif;
            color: #333;
            margin-bottom: 1.5rem;
        }

        .info-table {
            width: 100%;
            border-collapse: collapse;
        }

        .info-table th {
            background: #f8f8f8;
            padding: 1rem;
            text-align: left;
            font-weight: bold;
            color: #333;
        }

        .info-table td {
            padding: 1rem;
            border-bottom: 1px solid #eee;
        }

        .info-table button {
            padding: 0.5rem 1rem;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .info-table button:hover {
            transform: translateY(-2px);
        }

        .button-container {
            text-align: right;
            margin-top: 2rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }

            .nav-links {
                display: none;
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
            <a href="commandes.html">Commandes</a>
           
            </div>
        </div>
    </nav>

    <main class="main-content">
        <div class="container">
            <div class="form-container">
                <h2>Ajouter un Caissier</h2>
                <input type="text" id="nom" placeholder="Nom" />
                <input type="text" id="prenom" placeholder="Prénom" />
                <input type="password" id="motdepasse" placeholder="Mot de Passe" />
                <button class="btn btn-primary" onclick="ajouterCaissier()">Ajouter Caissier</button>
            </div>

            <div class="table-container">
                <h2>Liste des Caissiers</h2>
                <table class="info-table">
                    <thead>
                        <tr>
                            <th>Nom</th>
                            <th>Prénom</th>
                            <th>Mot de Passe</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody id="table-caissiers">
                        <!-- Les caissiers seront ajoutés ici dynamiquement -->
                    </tbody>
                </table>
                <div class="button-container">
                    <button class="btn btn-danger" onclick="supprimerTousCaissiers()">Supprimer tous les caissiers</button>
                </div>
            </div>
        </div>
    </main>

    <script>
        let caissiers = [];

        function ajouterCaissier() {
            const nom = document.getElementById('nom').value;
            const prenom = document.getElementById('prenom').value;
            const motdepasse = document.getElementById('motdepasse').value;

            if (nom && prenom && motdepasse) {
                const caissier = { nom, prenom, motdepasse };
                caissiers.push(caissier);
                afficherCaissiers();
                resetForm();
            } else {
                alert("Veuillez remplir tous les champs.");
            }
        }

        function afficherCaissiers() {
            const table = document.getElementById('table-caissiers');
            table.innerHTML = '';

            caissiers.forEach((caissier, index) => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${caissier.nom}</td>
                    <td>${caissier.prenom}</td>
                    <td>******</td>
                    <td>
                        <button class="btn btn-primary" onclick="modifierCaissier(${index})">Modifier</button>
                        <button class="btn btn-danger" onclick="supprimerCaissier(${index})">Supprimer</button>
                    </td>
                `;
                table.appendChild(row);
            });
        }

        function supprimerCaissier(index) {
            if (confirm('Êtes-vous sûr de vouloir supprimer ce caissier ?')) {
                caissiers.splice(index, 1);
                afficherCaissiers();
            }
        }

        function supprimerTousCaissiers() {
            if (confirm('Êtes-vous sûr de vouloir supprimer tous les caissiers ?')) {
                caissiers = [];
                afficherCaissiers();
            }
        }

        function resetForm() {
            document.getElementById('nom').value = '';
            document.getElementById('prenom').value = '';
            document.getElementById('motdepasse').value = '';
        }

        function modifierCaissier(index) {
            const nom = prompt("Nouveau nom :", caissiers[index].nom);
            const prenom = prompt("Nouveau prénom :", caissiers[index].prenom);
            const motdepasse = prompt("Nouveau mot de passe :", caissiers[index].motdepasse);

            if (nom && prenom && motdepasse) {
                caissiers[index] = { nom, prenom, motdepasse };
                afficherCaissiers();
            }
        }
    </script>
</body>
</html>