# Rjun-
It's my first time,let change the world in my view 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="description" content="Burger King — Fresh Burgers Delivered Fast. Browse popular burgers and add them to your cart." />
  <title>Burger King</title>

  <style>
    :root{
      --brand:#d62300;
      --accent:#ffb700;
      --bg:#fff7e6;
      --card-bg:#ffffff;
      --text:#222;
      --radius:20px;
      --shadow:0 5px 15px rgba(0,0,0,.12);
      --focus: 3px solid rgba(214,35,0,.18);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
      background:var(--bg);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.4;
    }

    /* Header */
    header{
      background:var(--brand);
      color:white;
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:1rem;
      padding:18px 6%;
      position:sticky;
      top:0;
      z-index:10;
    }
    .logo{font-weight:700;font-size:1.25rem}
    nav ul{list-style:none;display:flex;gap:1rem;margin:0;padding:0;align-items:center}
    nav a{color:white;text-decoration:none;padding:6px 8px;border-radius:6px}
    nav a:focus, nav a:hover{background:rgba(255,255,255,0.08);outline:none}

    .cart{
      background:white;
      color:var(--brand);
      padding:8px 14px;
      border-radius:999px;
      font-weight:700;
      display:inline-flex;
      align-items:center;
      gap:.5rem;
      border:none;
      cursor:pointer;
    }
    .cart:focus{outline:var(--focus)}

    /* Hero */
    .hero{
      min-height:60vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      padding:4rem 6%;
      background:
        linear-gradient(rgba(0,0,0,.35),rgba(0,0,0,.35)),
        url('https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=1600') center/cover no-repeat;
      color:white;
    }
    .hero h1{
      margin:0;
      font-weight:800;
      font-size:clamp(2rem, 6vw, 4.5rem);
      line-height:1;
      letter-spacing:-0.02em;
    }
    .hero p{margin-top:.6rem;font-size:1.05rem;opacity:.95}
    .hero .cta{
      margin-top:1.6rem;
      padding:12px 28px;
      border-radius:30px;
      border:none;
      background:var(--accent);
      font-weight:600;
      cursor:pointer;
    }
    .hero .cta:focus{outline:var(--focus)}

    /* Menu */
    main{padding:4rem 6%}
    .menu h2{text-align:center;color:var(--brand);margin:0 0 2.5rem 0}

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
      gap:1.5rem;
    }

    .card{
      background:var(--card-bg);
      border-radius:var(--radius);
      overflow:hidden;
      box-shadow:var(--shadow);
      transition:transform .25s ease, box-shadow .25s ease;
      display:flex;
      flex-direction:column;
      height:100%;
    }
    .card:focus-within, .card:hover{transform:translateY(-6px);box-shadow:0 10px 30px rgba(0,0,0,.12)}

    .card img{width:100%;height:180px;object-fit:cover;display:block}

    .content{padding:1rem 1.1rem;display:flex;flex-direction:column;gap:.5rem;flex:1}
    .content h3{margin:0;font-size:1.05rem}
    .meta{display:flex;align-items:center;justify-content:space-between;gap:1rem}
    .price{color:var(--brand);font-weight:700;font-size:1.05rem}
    .add-btn{
      margin-top:12px;
      padding:10px;
      border:none;
      background:var(--brand);
      color:white;
      border-radius:10px;
      cursor:pointer;
      font-weight:600;
    }
    .add-btn:focus{outline:var(--focus)}

    /* Footer */
    footer{
      background:var(--brand);
      color:white;
      text-align:center;
      padding:18px 6%;
      margin-top:2rem;
    }

    /* Utility */
    .sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
    /* Respect reduced motion */
    @media (prefers-reduced-motion: reduce){
      .card, .card:focus-within, .card:hover{transition:none;transform:none}
    }
  </style>
</head>
<body>

<header>
  <div class="logo">Burger King</div>

  <nav aria-label="Primary">
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#menu">Menu</a></li>
      <li><a href="#offers">Offers</a></li>
    </ul>
  </nav>

  <button class="cart" id="cartBtn" aria-label="Open cart" type="button">
    🛒 <span id="count" aria-live="polite">0</span>
  </button>
</header>

<main>
  <section id="home" class="hero" role="region" aria-label="Hero">
    <div>
      <h1>Have It Your Way</h1>
      <p>Fresh Burgers Delivered Fast</p>
      <button class="cta" type="button">Order Now</button>
    </div>
  </section>

  <section id="menu" class="menu" aria-label="Menu">
    <h2>Popular Burgers</h2>

    <div class="cards" data-js-cards>

      <article class="card" aria-labelledby="whopper-title">
        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600" alt="Whopper burger with lettuce and tomato" loading="lazy">
        <div class="content">
          <h3 id="whopper-title">Whopper Burger</h3>
          <div class="meta">
            <div class="price">$8.99</div>
            <div class="sr-only">Price: 8.99 dollars</div>
          </div>
          <button class="add-btn" type="button" data-price="8.99" data-name="Whopper Burger">Add to cart</button>
        </div>
      </article>

      <article class="card" aria-labelledby="cheese-title">
        <img src="https://images.unsplash.com/photo-1550547660-d9450f859349?w=600" alt="Cheeseburger with melted cheese" loading="lazy">
        <div class="content">
          <h3 id="cheese-title">Cheese Burger</h3>
          <div class="meta">
            <div class="price">$6.99</div>
            <div class="sr-only">Price: 6.99 dollars</div>
          </div>
          <button class="add-btn" type="button" data-price="6.99" data-name="Cheese Burger">Add to cart</button>
        </div>
      </article>

      <article class="card" aria-labelledby="double-title">
        <img src="https://images.unsplash.com/photo-1572802419224-296b0aeee0d9?w=600" alt="Double burger stacked with patties" loading="lazy">
        <div class="content">
          <h3 id="double-title">Double Burger</h3>
          <div class="meta">
            <div class="price">$10.99</div>
            <div class="sr-only">Price: 10.99 dollars</div>
          </div>
          <button class="add-btn" type="button" data-price="10.99" data-name="Double Burger">Add to cart</button>
        </div>
      </article>

    </div>
  </section>
</main>

<footer>
  © 2026 Burger King
</footer>

<script>
  // Simple accessible cart with persistence. Keeps count + total price.
  (function () {
    'use strict';

    // Utilities
    const $ = (sel, root = document) => root.querySelector(sel);
    const $$ = (sel, root = document) => Array.from(root.querySelectorAll(sel));
    const formatPrice = n => n.toLocaleString(undefined, {minimumFractionDigits:2, maximumFractionDigits:2});

    // Keys & state
    const STORAGE_KEY = 'bk.cart.v1';
    let state = { count: 0, total: 0.00 };

    // Elements
    const countEl = $('#count');
    const addBtns = $$('.add-btn');
    const cartBtn = $('#cartBtn');

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) state = JSON.parse(raw);
      } catch (e) { console.warn('Could not parse cart state', e) }
    }

    function saveState() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)) } catch (e) { /* ignore */ }
    }

    function updateUI() {
      countEl.textContent = state.count;
      countEl.setAttribute('title', `${state.count} items in cart — total $${formatPrice(state.total)}`);
      // optionally show a tooltip or aria message with total
      cartBtn.setAttribute('aria-label', `Cart with ${state.count} items, total $${formatPrice(state.total)}`);
    }

    function addToCart(e) {
      const btn = e.currentTarget;
      const price = parseFloat(btn.dataset.price) || 0;
      const name = btn.dataset.name || 'Item';
      state.count += 1;
      state.total = Number((state.total + price).toFixed(2));
      saveState();
      updateUI();

      // Minimal feedback for sighted users
      btn.animate([{transform:'scale(1)'},{transform:'scale(0.98)'},{transform:'scale(1)'}], {duration:200});
      // Announce to screen reader via aria-live (countEl is aria-live)
      // Optionally show a small visual toast: quick alert()
      // For demo: console message
      console.info(`${name} added — $${formatPrice(price)} (cart: ${state.count}, total: $${formatPrice(state.total)})`);
    }

    // Attach events
    addBtns.forEach(btn => btn.addEventListener('click', addToCart, {passive:true}));

    // Example cart button action (could open a cart drawer/modal)
    cartBtn.addEventListener('click', () => {
      alert(`You have ${state.count} item(s) in your cart. Total: $${formatPrice(state.total)}.`);
    });

    // Initialize
    loadState();
    updateUI();

    // Optional: expose state for debug
    window.__BK_CART = {
      getState: () => JSON.parse(JSON.stringify(state)),
      clear: () => { state = {count:0,total:0}; saveState(); updateUI(); }
    };
  }());
</script>

</body>
</html>
