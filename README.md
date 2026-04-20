<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Tungi Yog'du | Eksklyuziv kafe & restoran</title>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #0a0a0f 0%, #1a0f0a 100%);
            color: #f0e6d8;
            scroll-behavior: smooth;
        }

        h1, h2, h3, .logo {
            font-family: 'Playfair Display', serif;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #1f1a15;
        }
        ::-webkit-scrollbar-thumb {
            background: #c2813e;
            border-radius: 10px;
        }

        /* NAVBAR - tungi uslub */
        .navbar {
            background: rgba(10, 8, 12, 0.95);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(194, 129, 62, 0.3);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            padding: 18px 0;
        }

        .logo a {
            font-size: 1.9rem;
            font-weight: 700;
            text-decoration: none;
            background: linear-gradient(135deg, #f5b042, #c2813e);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }

        .logo span {
            color: #e6a55a;
            font-weight: 400;
        }

        .nav-links {
            display: flex;
            gap: 32px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            font-weight: 500;
            color: #e6d5c3;
            transition: 0.3s;
            font-size: 1rem;
        }

        .nav-links a:hover, .nav-links a.active {
            color: #f5b042;
            text-shadow: 0 0 8px rgba(245, 176, 66, 0.5);
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
            font-size: 1.5rem;
            color: #f5b042;
        }
        .cart-count {
            position: absolute;
            top: -8px;
            right: -12px;
            background: #c2813e;
            color: white;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 0.7rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        .menu-icon {
            display: none;
            font-size: 1.8rem;
            cursor: pointer;
            color: #f5b042;
        }

        /* Hero Section - tungi */
        .hero {
            background: radial-gradient(circle at 10% 30%, #1e120c, #0a080c);
            padding: 80px 0 90px;
            position: relative;
            overflow: hidden;
        }
        .hero::before {
            content: '🌙';
            position: absolute;
            font-size: 200px;
            opacity: 0.03;
            right: 20px;
            top: -30px;
            pointer-events: none;
        }
        .hero-grid {
            display: flex;
            align-items: center;
            gap: 50px;
            flex-wrap: wrap;
        }
        .hero-text {
            flex: 1.2;
        }
        .hero-text .badge {
            background: rgba(194, 129, 62, 0.2);
            backdrop-filter: blur(4px);
            display: inline-block;
            padding: 8px 18px;
            border-radius: 40px;
            font-size: 0.85rem;
            font-weight: 600;
            color: #f5b042;
            border: 1px solid rgba(245, 176, 66, 0.4);
            margin-bottom: 20px;
        }
        .hero-text h1 {
            font-size: 3.5rem;
            font-weight: 700;
            background: linear-gradient(120deg, #ffe6b3, #c2813e);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            line-height: 1.2;
            margin-bottom: 20px;
        }
        .hero-text p {
            font-size: 1.1rem;
            line-height: 1.6;
            color: #d4c5b5;
            margin-bottom: 30px;
        }
        .btn {
            display: inline-block;
            padding: 14px 32px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: 0.25s;
            font-size: 0.95rem;
        }
        .btn-primary {
            background: linear-gradient(135deg, #f5b042, #c2813e);
            color: #0a080c;
            box-shadow: 0 6px 20px rgba(194, 129, 62, 0.4);
        }
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 28px rgba(194, 129, 62, 0.6);
        }
        .btn-outline {
            border: 1.5px solid #f5b042;
            color: #f5b042;
            background: transparent;
        }
        .btn-outline:hover {
            background: rgba(245, 176, 66, 0.1);
            transform: translateY(-2px);
        }
        .hero-image img {
            max-width: 100%;
            border-radius: 40px;
            box-shadow: 0 20px 35px rgba(0,0,0,0.5);
            border: 1px solid rgba(245, 176, 66, 0.3);
        }

        /* section title */
        .section-title {
            text-align: center;
            font-size: 2.4rem;
            margin-bottom: 50px;
            color: #f5e6d5;
        }
        .section-title:after {
            content: '☾';
            display: block;
            font-size: 1.8rem;
            color: #f5b042;
            margin-top: 8px;
        }

        /* menu tabs */
        .menu-tabs {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }
        .tab-btn {
            background: rgba(30, 20, 15, 0.8);
            border: 1px solid rgba(245, 176, 66, 0.4);
            padding: 12px 28px;
            border-radius: 40px;
            color: #e6d5c3;
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
        }
        .tab-btn.active, .tab-btn:hover {
            background: #c2813e;
            color: #0a080c;
            border-color: #f5b042;
        }
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
            gap: 30px;
        }
        .menu-card {
            background: rgba(26, 18, 14, 0.7);
            backdrop-filter: blur(8px);
            border-radius: 28px;
            padding: 24px;
            transition: all 0.3s ease;
            border: 1px solid rgba(194, 129, 62, 0.3);
            cursor: pointer;
        }
        .menu-card:hover {
            transform: translateY(-8px);
            border-color: #f5b042;
            box-shadow: 0 15px 30px rgba(0,0,0,0.4);
        }
        .menu-icon {
            font-size: 2.5rem;
            color: #f5b042;
            margin-bottom: 16px;
        }
        .menu-card h3 {
            font-size: 1.5rem;
            margin-bottom: 8px;
        }
        .price {
            font-weight: 700;
            font-size: 1.4rem;
            color: #f5b042;
            margin: 12px 0;
        }
        .add-to-cart {
            background: rgba(245, 176, 66, 0.2);
            border: 1px solid #f5b042;
            padding: 8px 16px;
            border-radius: 30px;
            width: 100%;
            margin-top: 12px;
            color: #f5b042;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
        }
        .add-to-cart:hover {
            background: #f5b042;
            color: #0a080c;
        }

        /* cart sidebar */
        .cart-sidebar {
            position: fixed;
            top: 0;
            right: -450px;
            width: 400px;
            height: 100vh;
            background: #0f0b09;
            border-left: 3px solid #f5b042;
            box-shadow: -5px 0 30px rgba(0,0,0,0.8);
            z-index: 2000;
            transition: 0.3s;
            padding: 25px;
            display: flex;
            flex-direction: column;
            overflow-y: auto;
        }
        .cart-sidebar.open {
            right: 0;
        }
        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 1px solid #c2813e;
        }
        .cart-items {
            flex: 1;
        }
        .cart-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            padding: 10px;
            background: rgba(255,255,255,0.05);
            border-radius: 12px;
        }
        .cart-total {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 2px solid #c2813e;
            font-size: 1.3rem;
            font-weight: bold;
        }
        .delivery-section {
            margin: 20px 0;
        }
        .delivery-section select, .delivery-section input {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            background: #1f1814;
            border: 1px solid #c2813e;
            color: white;
            border-radius: 12px;
        }
        .discount-badge {
            background: #c2813e;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            display: inline-block;
        }
        .close-cart {
            background: none;
            border: none;
            color: #f5b042;
            font-size: 1.8rem;
            cursor: pointer;
        }

        /* about, contact */
        .about, .contact {
            padding: 80px 0;
            background: #0d0907;
        }
        .contact-flex {
            display: flex;
            gap: 40px;
            flex-wrap: wrap;
        }
        .map {
            flex: 1;
            min-height: 300px;
            border-radius: 28px;
            overflow: hidden;
        }
        footer {
            background: #050302;
            text-align: center;
            padding: 40px;
            border-top: 1px solid #c2813e;
        }
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                width: 100%;
                flex-direction: column;
                text-align: center;
                gap: 20px;
                padding: 20px 0;
            }
            .nav-links.show {
                display: flex;
            }
            .menu-icon {
                display: block;
            }
            .cart-sidebar {
                width: 100%;
                right: -100%;
            }
            .hero-text h1 {
                font-size: 2.4rem;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="container nav-container">
            <div class="logo">
                <a href="#">Tungi <span>Yog'du</span></a>
            </div>
            <div class="menu-icon" id="menuIcon">
                <i class="fas fa-moon"></i>
            </div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home" class="active">Bosh sahifa</a></li>
                <li><a href="#menu">Menyu</a></li>
                <li><a href="#about">Biz haqimizda</a></li>
                <li><a href="#contact">Aloqa</a></li>
            </ul>
            <div class="cart-icon" id="cartIcon">
                <i class="fas fa-shopping-bag"></i>
                <span class="cart-count" id="cartCount">0</span>
            </div>
        </div>
    </nav>

    <!-- Cart Sidebar -->
    <div class="cart-sidebar" id="cartSidebar">
        <div class="cart-header">
            <h3><i class="fas fa-moon"></i> Savat <span style="font-size:0.9rem;">(Tungi Yog'du)</span></h3>
            <button class="close-cart" id="closeCartBtn">&times;</button>
        </div>
        <div class="cart-items" id="cartItemsList"></div>
        <div class="delivery-section">
            <h4>Yetkazib berish</h4>
            <select id="deliveryType">
                <option value="pickup">Olib ketish (bepul)</option>
                <option value="delivery">Yetkazib berish (+7000 so'm)</option>
            </select>
            <input type="text" id="deliveryAddress" placeholder="Manzil (yetkazib berish uchun)" style="display:none;">
        </div>
        <div class="cart-total" id="cartTotal">Umumiy: 0 so'm</div>
        <div class="discount-section" style="margin:15px 0;">
            <label>Promokod: </label>
            <input type="text" id="promoCode" placeholder="TUNGI10 yoki OYLI20">
            <button id="applyPromo" class="btn btn-primary" style="margin-top:8px; width:100%;">Chegirma qo'llash</button>
            <div id="discountMsg" style="font-size:0.8rem; margin-top:5px;"></div>
        </div>
        <button id="checkoutBtn" class="btn btn-primary" style="margin-top:20px; width:100%;"><i class="fas fa-credit-card"></i> Onlayn to'lov</button>
    </div>

    <main>
        <section id="home" class="hero">
            <div class="container hero-grid">
                <div class="hero-text">
                    <div class="badge">🌙 Tungi sehr | Yangi mavsum</div>
                    <h1>Tungi Yog'du <br> Lahzalarining ta'mi</h1>
                    <p>Eksklyuziv taomlar, maxsus qahvalar va tungi osmon ostidagi atmosfera. Biz bilan har bir kecha o'zgacha.</p>
                    <div class="btn-group">
                        <a href="#menu" class="btn btn-primary">Menyuni ko'rish</a>
                        <a href="#contact" class="btn btn-outline">Rezervatsiya</a>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://placehold.co/600x500/2c1a12/f5b042?text=🌙+Tungi+Yog'du+Atmosferasi" alt="Tungi kafe">
                </div>
            </div>
        </section>

        <section id="menu" class="about" style="background:#0d0907;">
            <div class="container">
                <h2 class="section-title">Maxsus menyu</h2>
                <div class="menu-tabs">
                    <button class="tab-btn active" data-category="all">Barchasi</button>
                    <button class="tab-btn" data-category="taomlar">Taomlar</button>
                    <button class="tab-btn" data-category="ichimliklar">Ichimliklar</button>
                </div>
                <div class="menu-grid" id="menuGrid"></div>
            </div>
        </section>

        <section id="about" class="about">
            <div class="container">
                <h2 class="section-title">Bizning falsafamiz</h2>
                <div style="display:flex; gap:30px; flex-wrap:wrap;">
                    <div style="flex:1"><p style="font-size:1.1rem;">"Tungi Yog'du" – bu shovqindan uzoq, samimiy suhbatlar va mukammal ta'm uyg'unligi. Biz eng yaxshi mahsulotlarni maxsus retseptlar bilan birlashtiramiz.</p><p>⭐ Eksklyuziv tungi menyu <br>⭐ Barista-shou va jonli musiqa <br>⭐ Chegirmalar va sodiqlik tizimi</p></div>
                    <div style="flex:1"><img src="https://placehold.co/500x400/2a1a10/f5b042?text=🌙+Tungi+atmosfera" style="width:100%; border-radius:32px;"></div>
                </div>
            </div>
        </section>

        <section id="contact" class="contact">
            <div class="container">
                <h2 class="section-title">Bog'lanish</h2>
                <div class="contact-flex">
                    <div><i class="fas fa-map-marker-alt"></i> Toshkent, Tungi Yog'du ko'ch. 7 <br><i class="fas fa-phone"></i> +998 90 777 88 99 <br><i class="fas fa-clock"></i> 12:00 - 02:00 <br><i class="fab fa-instagram"></i> @tungiyogdu.uz</div>
                    <div class="map"><iframe src="https://www.openstreetmap.org/export/embed.html?bbox=69.2401%2C41.2995%2C69.2801%2C41.3195&layer=mapnik" style="width:100%; height:100%;"></iframe></div>
                </div>
            </div>
        </section>
    </main>
    <footer>
        <p>© 2025 Tungi Yog'du — har bir kecha o'z sehriga ega. Onlayn to'lov & tez yetkazib berish</p>
    </footer>

    <script>
        // menyu ma'lumotlari (taomlar + ichimliklar)
        const fullMenu = [
            { id:1, name:"Tungi Lag'mon", category:"taomlar", price:42000, desc:"Maxsus sousli qo'ziqorinli lag'mon", icon:"fas fa-utensils" },
            { id:2, name:"Ko'mirda qovurilgan qanotchalar", category:"taomlar", price:38000, desc:"Achchiq-tatinli sous", icon:"fas fa-drumstick-bite" },
            { id:3, name:"Fillet Mignon", category:"taomlar", price:89000, desc:"Dudlangan go'sht bilan", icon:"fas fa-steak" },
            { id:4, name:"Tungi Yog'du Sushi", category:"taomlar", price:54000, desc:"Losos, avakado, maxsus krevetka", icon:"fas fa-fish" },
            { id:5, name:"Pasta Carbonara", category:"taomlar", price:48000, desc:"Klassik italyan", icon:"fas fa-pizza-slice" },
            { id:6, name:"Qora Qahva (Espresso)", category:"ichimliklar", price:18000, desc:"Italiya aralashmasi", icon:"fas fa-mug-hot" },
            { id:7, name:"Tungi Latte", category:"ichimliklar", price:26000, desc:"Dolchin va asal qo'shilgan", icon:"fas fa-coffee" },
            { id:8, name:"Matcha Oyi", category:"ichimliklar", price:29000, desc:"Yapon yashil choyi", icon:"fas fa-leaf" },
            { id:9, name:"Mevali Moxito", category:"ichimliklar", price:32000, desc:"Alkogolsiz, yalpiz", icon:"fas fa-cocktail" },
            { id:10, name:"Qulupnayli Smoothie", category:"ichimliklar", price:27000, desc:"Yangi mevalar", icon:"fas fa-blender" }
        ];

        let cart = [];
        let currentDiscount = 0;
        let discountPercent = 0;

        // render menu
        function renderMenu(category = "all") {
            const filtered = category === "all" ? fullMenu : fullMenu.filter(item => item.category === category);
            const grid = document.getElementById("menuGrid");
            grid.innerHTML = filtered.map(item => `
                <div class="menu-card">
                    <div class="menu-icon"><i class="${item.icon}"></i></div>
                    <h3>${item.name}</h3>
                    <div class="price">${item.price.toLocaleString()} so'm</div>
                    <div class="desc">${item.desc}</div>
                    <button class="add-to-cart" data-id="${item.id}" data-name="${item.name}" data-price="${item.price}">🍽️ Savatga qo'shish</button>
                </div>
            `).join('');
            document.querySelectorAll('.add-to-cart').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const id = parseInt(btn.dataset.id);
                    const name = btn.dataset.name;
                    const price = parseInt(btn.dataset.price);
                    addToCart(id, name, price);
                });
            });
        }

        function addToCart(id, name, price) {
            const existing = cart.find(i => i.id === id);
            if(existing) {
                existing.quantity++;
            } else {
                cart.push({ id, name, price, quantity: 1 });
            }
            updateCartUI();
        }

        function updateCartUI() {
            const cartContainer = document.getElementById("cartItemsList");
            if(!cartContainer) return;
            if(cart.length === 0) {
                cartContainer.innerHTML = "<p>Savat bo'sh 🌙</p>";
            } else {
                cartContainer.innerHTML = cart.map((item, idx) => `
                    <div class="cart-item">
                        <div><strong>${item.name}</strong><br>${item.price.toLocaleString()} so'm x ${item.quantity}</div>
                        <div>
                            <button style="background:#c2813e; border:none; padding:5px 10px; border-radius:20px; margin-right:5px;" onclick="changeQuantity(${idx}, -1)">-</button>
                            <span>${item.quantity}</span>
                            <button style="background:#c2813e; border:none; padding:5px 10px; border-radius:20px; margin-left:5px;" onclick="changeQuantity(${idx}, 1)">+</button>
                            <button style="background:#5a2e1a; margin-left:8px;" onclick="removeItem(${idx})">🗑️</button>
                        </div>
                    </div>
                `).join('');
            }
            updateTotalAndDelivery();
            document.getElementById("cartCount").innerText = cart.reduce((sum, i) => sum + i.quantity, 0);
        }

        window.changeQuantity = (idx, delta) => {
            let newQty = cart[idx].quantity + delta;
            if(newQty <= 0) cart.splice(idx,1);
            else cart[idx].quantity = newQty;
            updateCartUI();
        };
        window.removeItem = (idx) => {
            cart.splice(idx,1);
            updateCartUI();
        };

        function updateTotalAndDelivery() {
            let subtotal = cart.reduce((sum, i) => sum + (i.price * i.quantity), 0);
            let deliveryFee = 0;
            const deliveryType = document.getElementById("deliveryType")?.value;
            if(deliveryType === "delivery") deliveryFee = 7000;
            let discountAmount = (subtotal * discountPercent) / 100;
            let total = subtotal - discountAmount + deliveryFee;
            document.getElementById("cartTotal").innerHTML = `Umumiy: ${Math.max(0,total).toLocaleString()} so'm <br><small>Chegirma: ${discountPercent}% (${discountAmount.toLocaleString()} so'm)</small>`;
        }

        document.getElementById("deliveryType")?.addEventListener("change", (e) => {
            const addrField = document.getElementById("deliveryAddress");
            if(e.target.value === "delivery") addrField.style.display = "block";
            else addrField.style.display = "none";
            updateTotalAndDelivery();
        });

        document.getElementById("applyPromo")?.addEventListener("click", () => {
            const code = document.getElementById("promoCode").value.trim();
            if(code === "TUNGI10") { discountPercent = 10; currentDiscount=10; document.getElementById("discountMsg").innerHTML = "✅ 10% chegirma qo'llandi!"; }
            else if(code === "OYLI20") { discountPercent = 20; document.getElementById("discountMsg").innerHTML = "✅ 20% maxsus chegirma!"; }
            else { discountPercent = 0; document.getElementById("discountMsg").innerHTML = "❌ Noto'g'ri promokod"; }
            updateTotalAndDelivery();
        });

        document.getElementById("checkoutBtn")?.addEventListener("click", () => {
            if(cart.length === 0) { alert("Savat bo'sh!"); return; }
            let total = 0;
            cart.forEach(i => total += i.price * i.quantity);
            let deliveryFee = document.getElementById("deliveryType")?.value === "delivery" ? 7000 : 0;
            let finalTotal = total * (1 - discountPercent/100) + deliveryFee;
            alert(`✅ Onlayn to'lov tizimi:\nUmumiy to'lov: ${finalTotal.toLocaleString()} so'm\nYetkazib berish: ${document.getElementById("deliveryType")?.value === "delivery" ? "Boradi" : "Olib ketish"}\nRahmat! Tungi Yog'du sizni kutadi.`);
            cart = [];
            discountPercent = 0;
            updateCartUI();
            document.getElementById("promoCode").value = "";
            document.getElementById("discountMsg").innerHTML = "";
        });

        // Tabs
        document.querySelectorAll(".tab-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
                btn.classList.add("active");
                const cat = btn.dataset.category;
                renderMenu(cat);
            });
        });

        // cart sidebar toggles
        const cartIcon = document.getElementById("cartIcon");
        const cartSidebar = document.getElementById("cartSidebar");
        const closeCartBtn = document.getElementById("closeCartBtn");
        cartIcon?.addEventListener("click", () => cartSidebar.classList.add("open"));
        closeCartBtn?.addEventListener("click", () => cartSidebar.classList.remove("open"));

        // mobile menu
        const menuIconBtn = document.getElementById("menuIcon");
        const navLinksMenu = document.getElementById("navLinks");
        menuIconBtn?.addEventListener("click", () => navLinksMenu.classList.toggle("show"));

        // smooth scroll & active link
        renderMenu("all");
        updateCartUI();
    </script>
</body>
</html>
