<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>YA.STORE - Moda Indiana</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fff8f0;
}

/* HEADER */
header {
    background: #8B0000;
    color: white;
    padding: 15px;
    text-align: center;
}

header h1 {
    margin: 0;
}

/* MENU */
nav {
    display: flex;
    justify-content: center;
    background: #b22222;
}

nav a {
    color: white;
    padding: 14px 20px;
    text-decoration: none;
}

nav a:hover {
    background: #8B0000;
}

/* BANNER */
.banner {
    background: url('https://images.unsplash.com/photo-1602810318383-e386cc2a3ccf') no-repeat center/cover;
    height: 300px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 30px;
    font-weight: bold;
}

/* PRODUTOS */
.produtos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
}

.produto {
    background: white;
    border-radius: 10px;
    padding: 10px;
    text-align: center;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.produto img {
    width: 100%;
    border-radius: 10px;
}

.produto h3 {
    margin: 10px 0;
}

.botao {
    background: #8B0000;
    color: white;
    padding: 10px;
    border: none;
    cursor: pointer;
    border-radius: 5px;
}

.botao:hover {
    background: #b22222;
}

/* RODAPÉ */
footer {
    background: #8B0000;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>
</head>

<body>

<header>
    <h1>YA.STORE</h1>
    <p>Moda Indiana • Elegância e Tradição</p>
</header>

<nav>
    <a href="#">Início</a>
    <a href="#">Produtos</a>
    <a href="#">Contato</a>
</nav>

<div class="banner">
    Roupas Indianas Exclusivas
</div>

<section class="produtos">

    <div class="produto">
        <img src="https://images.unsplash.com/photo-1610030469668-5c7d4a2d5e73" alt="">
        <h3>Sari Tradicional</h3>
        <p>R$ 199,90</p>
        <button class="botao">Comprar</button>
    </div>

    <div class="produto">
        <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348" alt="">
        <h3>Vestido Indiano Luxo</h3>
        <p>R$ 249,90</p>
        <button class="botao">Comprar</button>
    </div>

    <div class="produto">
        <img src="https://images.unsplash.com/photo-1622473590773-f588134b6ce7" alt="">
        <h3>Conjunto Lehenga</h3>
        <p>R$ 299,90</p>
        <button class="botao">Comprar</button>
    </div>

</section>

<footer>
    <p>WhatsApp: (61) 99431-4148</p>
    <p>© 2026 YA.STORE</p>
</footer>

</body>
</html>
