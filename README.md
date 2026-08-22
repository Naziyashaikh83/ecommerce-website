<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Naziya Store</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>Naziya Store</h1>
    <nav>
        <a href="#">Home</a>
        <a href="#products">Products</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <h2>Welcome to Naziya Store</h2>
    <p>Shop your favourite products at great prices.</p>
    <button onclick="showMessage()">Shop Now</button>
</section>

<section id="products">
    <h2>Our Products</h2>

    <div class="products">

        <div class="product">
            <div class="emoji">👟</div>
            <h3>Sports Shoes</h3>
            <p>₹1,499</p>
            <button onclick="addToCart('Sports Shoes')">Add to Cart</button>
        </div>

        <div class="product">
            <div class="emoji">🎧</div>
            <h3>Headphones</h3>
            <p>₹999</p>
            <button onclick="addToCart('Headphones')">Add to Cart</button>
        </div>

        <div class="product">
            <div class="emoji">⌚</div>
            <h3>Smart Watch</h3>
            <p>₹1,999</p>
            <button onclick="addToCart('Smart Watch')">Add to Cart</button>
        </div>

    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: naziyashaikh9640@gmail.com</p>
</section>

<footer>
    <p>© 2026 Naziya Store</p>
</footer>

<script src="script.js"></script>

</body>
</html>
