<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Natal Premiado SENALBA-MA</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: url('https://www.sitename.com/background-natal.png') no-repeat center center fixed;
            background-size: cover;
        }
        header {
            background-color: #d32f2f;
            color: white;
            padding: 15px;
            text-align: center;
        }
        header img {
            width: 80px;
            vertical-align: middle;
        }
        header h1 {
            display: inline-block;
            margin-left: 15px;
            font-size: 24px;
            vertical-align: middle;
        }
        .container {
            max-width: 1200px;
            margin: 20px auto;
            padding: 20px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
        }
        .hero {
            text-align: center;
            padding: 30px;
        }
        .hero h2 {
            color: #d32f2f;
            font-size: 32px;
        }
        .hero p {
            font-size: 18px;
            margin: 15px 0;
        }
        .countdown {
            font-size: 24px;
            font-weight: bold;
            color: #b71c1c;
        }
        .btn {
            display: inline-block;
            padding: 15px 25px;
            background-color: #d32f2f;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-size: 16px;
            margin: 10px 5px;
            cursor: pointer;
        }
        .btn:hover {
            background-color: #b71c1c;
        }
        .section {
            margin: 30px 0;
        }
        .prizes img {
            width: 100px;
            margin: 10px;
        }
        footer {
            background-color: #b71c1c;
            color: white;
            text-align: center;
            padding: 10px;
        }
        footer a {
            color: white;
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <header>
        <img src="LOGO_SENALBA.png" alt="Logo SENALBA-MA">
        <h1>SENALBA-MA</h1>
    </header>

    <div class="container">
        <div class="hero">
            <h2>Natal Premiado SENALBA-MA 🎄</h2>
            <p>Fili-se agora e participe do sorteio de incríveis prêmios de Natal!</p>
            <p class="countdown" id="countdown">Faltam: 28 dias 4 horas 12 minutos</p>
            <a href="#formulario" class="btn">Filie-se Agora</a>
        </div>

        <div class="section prizes">
            <h3>Prêmios Especiais</h3>
            <p>Veja os prêmios que podem ser seus:</p>
            <div>
                <img src="https://www.example.com/tv.png" alt="TV 4K">
                <img src="https://www.example.com/smartphone.png" alt="Smartphone">
                <img src="https://www.example.com/vale-compras.png" alt="Vale Compras">
            </div>
        </div>

        <div class="section rules">
            <h3>Como Participar</h3>
            <ol>
                <li>Fili-se ao SENALBA-MA.</li>
                <li>Atualize seus dados cadastrais.</li>
                <li>Aguarde o sorteio no dia 20/12/2024 às 10h.</li>
            </ol>
        </div>

        <div class="section form" id="formulario">
            <h3>Formulário de Filiação</h3>
            <form action="/submit_filiation" method="POST">
                <label for="nome">Nome Completo:</label>
                <input type="text" id="nome" name="nome" required>

                <label for="cpf">CPF:</label>
                <input type="text" id="cpf" name="cpf" required>

                <label for="telefone">Telefone:</label>
                <input type="text" id="telefone" name="telefone" required>

                <label for="email">E-mail:</label>
                <input type="email" id="email" name="email" required>

                <label for="empresa">Empresa onde trabalha:</label>
                <input type="text" id="empresa" name="empresa" required>

                <label for="cargo">Cargo:</label>
                <input type="text" id="cargo" name="cargo" required>

                <button type="submit" class="btn">Enviar Filiação</button>
            </form>
        </div>
    </div>

    <footer>
        <p>Entre em contato: WhatsApp: (98) 99901-3667 | <a href="https://www.instagram.com/senalbama">Instagram</a> | <a href="https://www.facebook.com/senalbama">Facebook</a></p>
        <p>Email: senalba.ma2021@gmail.com</p>
    </footer>

    <script>
        // Atualiza o cronômetro regressivo
        const countdown = document.getElementById('countdown');
        const eventDate = new Date('2024-12-20T00:00:00').getTime();

        function updateCountdown() {
            const now = new Date().getTime();
            const distance = eventDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            countdown.innerHTML = `Faltam: ${days} dias ${hours} horas ${minutes} minutos ${seconds} segundos`;

            if (distance < 0) {
                countdown.innerHTML = "O sorteio começou!";
            }
        }

        setInterval(updateCountdown, 1000);
    </script>
</body>
</html>
