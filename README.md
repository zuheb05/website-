# website-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CoolAir - Premium AC Store</title>

<link rel="stylesheet" href="style.css">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<script src="https://kit.fontawesome.com/yourkit.js" crossorigin="anonymous"></script>

</head>
<body>

<header>

<div class="logo">
CoolAir
</div>

<nav>

<ul>

<li><a href="#">Home</a></li>
<li><a href="#">Products</a></li>
<li><a href="#">Brands</a></li>
<li><a href="#">Offers</a></li>
<li><a href="#">Contact</a></li>

</ul>

</nav>

<div class="icons">

<input type="text" placeholder="Search AC">

<button>🛒</button>

</div>

</header>

<section class="hero">

<div class="hero-text">

<h1>Cooling Perfected.</h1>

<p>
Premium Air Conditioners for every home.
Experience silent cooling with luxury.
</p>

<button>Explore Collection</button>

</div>

<div class="hero-image">

<img src="https://images.unsplash.com/photo-1581093588401-22d2f6d5c4d0?w=800" alt="AC">

</div>

</section>

<section class="products">

<h2>Popular Products</h2>

<div class="cards">

<div class="card">

<img src="https://images.unsplash.com/photo-1581092335397-9583eb92d232?w=500">

<h3>LG Dual Inverter</h3>

<p>1.5 Ton | 5 Star</p>

<h4>₹42,999</h4>

<button>Add to Cart</button>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1581092919535-7146ff1a590b?w=500">

<h3>Daikin Premium</h3>

<p>1.5 Ton | 3 Star</p>

<h4>₹39,999</h4>

<button>Add to Cart</button>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1581091012184-5c7f2fd0d8a7?w=500">

<h3>Voltas Smart AC</h3>

<p>2 Ton | 5 Star</p>

<h4>₹49,999</h4>

<button>Add to Cart</button>

</div>

</div>

</section>

<section class="features">

<div class="feature">

<h3>⚡ Fast Cooling</h3>

<p>Instant cooling technology.</p>

</div>

<div class="feature">

<h3>🌿 Eco Friendly</h3>

<p>Power saving inverter compressor.</p>

</div>

<div class="feature">

<h3>🛡 Warranty</h3>

<p>10 Years Compressor Warranty.</p>

</div>

</section>

<footer>

<h2>CoolAir</h2>

<p>Premium Air Conditioner Store</p>

<p>© 2026 All Rights Reserved.</p>

</footer>

<script src="script.js"></script>

</body>
</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f5f5f7;
    color:#1d1d1f;
    overflow-x:hidden;
}

/* Header */
header{
    width:100%;
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:fixed;
    top:0;
    left:0;
    background:rgba(255,255,255,0.8);
    backdrop-filter:blur(10px);
    z-index:1000;
}

.logo{
    font-size:28px;
    font-weight:700;
    color:#0071e3;
}

nav ul{
    display:flex;
    list-style:none;
    gap:30px;
}

nav ul li a{
    text-decoration:none;
    color:#1d1d1f;
    font-weight:500;
    transition:0.3s;
}

nav ul li a:hover{
    color:#0071e3;
}

.icons{
    display:flex;
    align-items:center;
    gap:10px;
}

.icons input{
    padding:10px 15px;
    border:none;
    border-radius:25px;
    outline:none;
    background:#fff;
    box-shadow:0 2px 10px rgba(0,0,0,0.05);
}

.icons button{
    padding:10px 15px;
    border:none;
    border-radius:50%;
    background:#0071e3;
    color:#fff;
    cursor:pointer;
    transition:0.3s;
}

.icons button:hover{
    transform:scale(1.1);
}

/* Hero */
.hero{
    width:100%;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:120px 8% 60px;
    gap:40px;
}

.hero-text{
    flex:1;
}

.hero-text h1{
    font-size:64px;
    font-weight:700;
    line-height:1.1;
    margin-bottom:20px;
}

.hero-text p{
    font-size:18px;
    color:#555;
    margin-bottom:30px;
    max-width:500px;
}

.hero-text button{
    padding:15px 35px;
    border:none;
    border-radius:30px;
    background:#0071e3;
    color:#fff;
    font-size:16px;
    font-weight:600;
    cursor:pointer;
    transition:0.3s;
}

.hero-text button:hover{
    background:#005bb5;
    transform:translateY(-3px);
}

.hero-image{
    flex:1;
    display:flex;
    justify-content:center;
}

.hero-image img{
    width:100%;
    max-width:550px;
    border-radius:30px;
    box-shadow:0 20px 50px rgba(0,0,0,0.15);
}

/* Products */
.products{
    padding:80px 8%;
    text-align:center;
}

.products h2{
    font-size:42px;
    margin-bottom:50px;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.card{
    background:#fff;
    border-radius:25px;
    padding:25px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,0.08);
    transition:0.4s;
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 20px 40px rgba(0,0,0,0.12);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
    border-radius:20px;
    margin-bottom:20px;
}

.card h3{
    font-size:24px;
    margin-bottom:10px;
}

.card p{
    color:#666;
    margin-bottom:10px;
}

.card h4{
    font-size:22px;
    color:#0071e3;
    margin-bottom:20px;
}

.card button{
    padding:12px 25px;
    border:none;
    border-radius:25px;
    background:#0071e3;
    color:#fff;
    font-weight:600;
    cursor:pointer;
    transition:0.3s;
}

.card button:hover{
    background:#005bb5;
}

/* Features */
.features{
    padding:80px 8%;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
}

.feature{
    background:#fff;
    padding:30px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,0.05);
}

.feature h3{
    font-size:24px;
    margin-bottom:15px;
}

/* Footer */
footer{
    background:#1d1d1f;
    color:#fff;
    text-align:center;
    padding:40px 20px;
}

footer h2{
    font-size:32px;
    margin-bottom:10px;
}

/* Responsive */
@media(max-width:900px){
    .hero{
        flex-direction:column;
        text-align:center;
    }

    .hero-text h1{
        font-size:48px;
    }

    nav ul{
        display:none;
    }
}

@media(max-width:600px){
    .hero-text h1{
        font-size:38px;
    }

    .products h2{
        font-size:32px;
    }

    header{
        padding:15px 5%;
    }
}
// Smooth scrolling for navigation links
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();

        const target = document.querySelector(this.getAttribute('href'));

        if (target) {
            target.scrollIntoView({
                behavior: 'smooth'
            });
        }
    });
});

// Header shadow on scroll
const header = document.querySelector('header');

window.addEventListener('scroll', () => {
    if (window.scrollY > 50) {
        header.style.boxShadow = '0 5px 20px rgba(0,0,0,0.1)';
    } else {
        header.style.boxShadow = 'none';
    }
});

// Add to Cart functionality
const cartButtons = document.querySelectorAll('.card button');
let cartCount = 0;

cartButtons.forEach(button => {
    button.addEventListener('click', () => {
        cartCount++;

        // Change cart icon text
        document.querySelector('.icons button').innerHTML = `🛒 ${cartCount}`;

        // Button feedback
        button.textContent = 'Added!';
        button.style.background = '#34c759';

        setTimeout(() => {
            button.textContent = 'Add to Cart';
            button.style.background = '#0071e3';
        }, 1500);
    });
});

// Search functionality
const searchInput = document.querySelector('.icons input');
const cards = document.querySelectorAll('.card');

searchInput.addEventListener('keyup', () => {
    const searchValue = searchInput.value.toLowerCase();

    cards.forEach(card => {
        const productName = card.querySelector('h3').textContent.toLowerCase();

        if (productName.includes(searchValue)) {
            card.style.display = 'block';
        } else {
            card.style.display = 'none';
        }
    });
});

// Fade-in animation on scroll
const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = '1';
            entry.target.style.transform = 'translateY(0)';
        }
    });
}, {
    threshold: 0.1
});

document.querySelectorAll('.card, .feature').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(30px)';
    el.style.transition = 'all 0.6s ease';
    observer.observe(el);
});
