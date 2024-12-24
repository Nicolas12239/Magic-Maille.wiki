<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Maille - Inscription Administrateur</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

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

        body {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: var(--color-background);
            font-family: var(--font-primary);
            padding: 1rem;
            line-height: 1.6;
        }

        .login-container {
            background: white;
            padding: 2.5rem;
            border-radius: 8px;
            box-shadow: var(--shadow);
            width: 100%;
            max-width: 420px;
        }

        .logo-container {
            text-align: center;
            margin-bottom: 2rem;
        }

        .logo-text {
            font-family: var(--font-secondary);
            font-size: 2rem;
            color: var(--color-primary);
            font-weight: bold;
        }

        h1 {
            font-family: var(--font-secondary);
            color: var(--color-text);
            font-size: 1.5rem;
            text-align: center;
            margin-bottom: 2rem;
        }

        .form-group {
            margin-bottom: 1.25rem;
        }

        label {
            display: block;
            font-size: 0.875rem;
            font-weight: 500;
            color: var(--color-text-light);
            margin-bottom: 0.5rem;
        }

        input {
            width: 100%;
            padding: 0.8rem;
            border: 1px solid var(--color-border);
            border-radius: 4px;
            font-size: 1rem;
            transition: all 0.3s;
        }

        input:focus {
            outline: none;
            border-color: var(--color-accent);
            box-shadow: 0 0 0 3px rgba(139, 69, 19, 0.1);
        }

        .password-field {
            position: relative;
        }

        .password-field input {
            padding-left: 2.5rem;
        }

        .password-icon {
            position: absolute;
            left: 0.75rem;
            top: 50%;
            transform: translateY(-50%);
            color: var(--color-text-light);
            width: 1.25rem;
            height: 1.25rem;
        }

        button {
            width: 100%;
            padding: 0.8rem;
            background: var(--color-primary);
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
        }

        button:hover {
            background: var(--color-secondary);
            transform: translateY(-2px);
        }

        button:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(51, 51, 51, 0.2);
        }

        .account-message {
            margin-top: 1.5rem;
            text-align: center;
            font-size: 0.875rem;
            color: var(--color-text-light);
        }

        .account-message a {
            color: var(--color-accent);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        .account-message a:hover {
            color: var(--color-primary);
            text-decoration: underline;
        }

        @media (max-width: 640px) {
            .login-container {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="login-container">
        <div class="logo-container">
            <div class="logo-text">Magic Maille</div>
        </div>

        <h1>Inscription Administrateur</h1>

        <form id="signupForm" onsubmit="return validateForm(event)">
            <div class="form-group">
                <label for="firstName">Prénom</label>
                <input 
                    type="text" 
                    id="firstName" 
                    name="firstName" 
                    autocomplete="given-name"
                    required
                >
            </div>

            <div class="form-group">
                <label for="lastName">Nom</label>
                <input 
                    type="text" 
                    id="lastName" 
                    name="lastName" 
                    autocomplete="family-name"
                    required
                >
            </div>

            <div class="form-group">
                <label for="email">Email</label>
                <input 
                    type="email" 
                    id="email" 
                    name="email" 
                    autocomplete="email"
                    required
                >
            </div>

            <div class="form-group">
                <label for="password">Mot de passe</label>
                <div class="password-field">
                    <input 
                        type="password" 
                        id="password" 
                        name="password" 
                        autocomplete="new-password"
                        required
                        minlength="8"
                    >
                    <svg class="password-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
                        <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
                    </svg>
                </div>
            </div>

            <button type="submit">S'inscrire</button>
        </form>

        <div class="account-message">
            Vous avez déjà un compte ? <a href="login.html">Connectez-vous</a>
        </div>
    </div>

    <script>
        function validateForm(event) {
            event.preventDefault();
            
            const email = document.getElementById('email').value;
            const password = document.getElementById('password').value;
            
            // Validation email
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(email)) {
                alert("Veuillez entrer une adresse email valide");
                return false;
            }
            
            // Validation mot de passe
            if (password.length < 8) {
                alert("Le mot de passe doit contenir au moins 8 caractères");
                return false;
            }
            
            // Si tout est valide, rediriger vers la page d'accueil
            window.location.href = 'index.html';
            return false;
        }
    </script>
</body>
</html>