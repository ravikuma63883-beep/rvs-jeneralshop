<!doctype html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ravi Shankar General Shop - Online Shopping</title>
  <style>
    body{margin:0;font-family:system-ui;background:#f3f4f6;color:#111}
    header{background:#ffcc00;padding:20px;text-align:center;font-size:28px;font-weight:700;color:#000}
    nav{background:#222;padding:10px;text-align:center}
    nav a{color:#fff;margin:0 10px;text-decoration:none;font-size:18px}
    section{padding:20px;background:#fff;margin:20px;border-radius:12px;box-shadow:0 0 10px #0001}
    h2{margin-top:0;font-size:24px;color:#333}
    .product{border:1px solid #ddd;margin:10px;padding:10px;border-radius:10px}
    footer{text-align:center;padding:20px;background:#222;color:#fff;margin-top:20px}
    img.logo{width:120px;height:auto;border-radius:10px}
  </style>
</head>
<body>

<header>
  Ravi Shankar General Shop <br> Online Shopping Website
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#products">Products</a>
  <a href="#payment">Payment</a>
  <a href="#owner">Owner Info</a>
  <a href="#location">Customer Location</a>
  <a href="#contact">Contact</a>
</nav>

<section id="home">
  <h2>🏪 दुकान विवरण</h2>
  <p><b>दुकान:</b> Ravi Shankar General Shop</p>
  <p><b>लोकेशन:</b> Lauband Arangpani, Myorpur, Sonbhadra (UP)</p>
  <p><b>कैटेगरी:</b> Electronics, Clothes, Shoes, किराना</p>
  <p><b>सर्विस एरिया:</b> आपके लोकेशन से 30 KM के अंदर</p>
  <p><b>Logo:</b></p>
  <img class="logo" src="LOGO_IMAGE_HERE" alt="Logo" />
</section>

<section id="products">
  <h2>🛒 सभी प्रोडक्ट्स (फोटो + रेट)</h2>

  <div class="product">
    <h3>Product 1</h3>
    <img src="PRODUCT1_IMAGE" width="150" />
    <p>Price: ₹999</p>
  </div>

  <div class="product">
    <h3>Product 2</h3>
    <img src="PRODUCT2_IMAGE" width="150" />
    <p>Price: ₹799</p>
  </div>

  <p>आप चाहें तो Add Photo का Option भी काम करेगा →</p>
  <input type="file" />
</section>

<section id="payment">
  <h2>💳 पेमेंट पेज</h2>
  <p>✔ Cash On Delivery</p>
  <p>✔ UPI पेमेंट</p>
  <p><b>UPI ID:</b> owner@upi</p>
  <p>Product Select करने के बाद पेमेंट Confirm करें।</p>
</section>

<section id="owner">
  <h2>🔒 ओनर डैशबोर्ड (केवल ओनर जाने)</h2>
  <p>• Orders List</p>
  <p>• Customer Details</p>
  <p>• Profit Report</p>
  <p>• एक्स्ट्रा जानकारी जो केवल ओनर को दिखे</p>
</section>

<section id="location">
  <h2>📍 ग्राहक लोकेशन ट्रेस</h2>
  <button onclick="getLocation()">ग्राहक का लोकेशन प्राप्त करें</button>
  <p id="loc">लोकेशन यहाँ दिखाई देगी...</p>

<script>
function getLocation(){
  if(navigator.geolocation){
    navigator.geolocation.getCurrentPosition(showPosition);
  } else {
    document.getElementById('loc').innerHTML = "आपके ब्राउज़र में GPS नहीं है";
  }
}
function showPosition(position){
  document.getElementById('loc').innerHTML =
    "Latitude: " + position.coords.latitude +
    "<br>Longitude: " + position.coords.longitude;
}
</script>
</section>

<section id="contact">
  <h2>📞 संपर्क</h2>
  <p><b>WhatsApp Catalog:</b> https://wa.me/c/916388342510</p>
  <p><b>Owner:</b> Ravi Shankar</p>
  <p><b>Mobile:</b> 916388342510</p>
</section>

<footer>
  © 2025 Ravi Shankar General Shop
</footer>

</body>
</html>
<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ravi Shankar Electronic Shop</title>
  <style>
    :root{
      --bg:#0b0b0b; /* black */
      --gold:#d4af37;
      --muted:#f5f5f5;
      --card:#ffffff;
      --accent:#111827;
      --radius:14px;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,"Noto Sans",Arial; background:#fafafa;color:#111}
    header{background:var(--bg); color:var(--muted); padding:14px 18px; display:flex; align-items:center; gap:16px; justify-content:space-between}
    .logo {display:flex; gap:12px; align-items:center}
    .logo img{height:48px; width:48px; border-radius:8px; object-fit:cover; background:linear-gradient(135deg,#000 0,#333 100%)}
    .brand {font-weight:800; color:var(--gold); font-size:20px; letter-spacing:0.6px}
    .search {flex:1; margin:0 18px}
    .search input{width:100%; padding:10px 12px; border-radius:10px; border:1px solid #e5e7eb}
    nav{display:flex; gap:14px; align-items:center}
    nav button{background:transparent; color:var(--muted); border:1px solid transparent; padding:8px 12px; border-radius:10px; cursor:pointer}
    nav button.cta{background:var(--gold); color:var(--bg); font-weight:700}
    main{max-width:1100px;margin:22px auto;padding:0 18px}
    .hero{background:linear-gradient(90deg,#f7f1df, #f3e9c9); border-radius:16px; padding:36px; text-align:center}
    .hero h1{margin:0;font-size:34px;color:#111}
    .hero p{margin:8px 0 0;color:#444}
    .grid{display:grid; gap:18px}
    .categories{grid-template-columns:repeat(auto-fit,minmax(180px,1fr)); margin-top:18px}
    .cat{background:var(--card); padding:18px; border-radius:12px; box-shadow:0 6px 18px rgba(15,15,15,0.06); text-align:center; font-weight:700}
    .products{grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); margin-top:22px}
    .product{background:var(--card); border-radius:12px; padding:12px; box-shadow:0 6px 18px rgba(15,15,15,0.06); display:flex; flex-direction:column; gap:10px}
    .product .img{background:#eee; height:160px; border-radius:10px; display:flex; align-items:center; justify-content:center; font-weight:700; color:#777}
    .product h4{margin:0;font-size:16px}
    .price{color:var(--gold); font-weight:800}
    .btn{display:inline-block;padding:10px 12px;border-radius:10px;border:0;cursor:pointer}
    .btn.primary{background:var(--bg); color:var(--muted); font-weight:700}
    .btn.ghost{background:transparent;border:1px solid #e5e7eb}
    footer{margin-top:32px;padding:28px;background:#111;color:#eee;border-top:4px solid var(--gold)}
    .two{display:grid; grid-template-columns:1fr 320px; gap:18px; align-items:start}
    .card{background:var(--card); padding:16px; border-radius:12px; box-shadow:0 6px 18px rgba(15,15,15,0.06)}
    .contact-list p{margin:6px 0}
    /* cart sidebar */
    .cart-side{position:fixed; right:18px; top:84px; width:340px; max-height:70vh; overflow:auto; background:var(--card); border-radius:12px; box-shadow:0 20px 40px rgba(2,6,23,0.2); padding:12px; display:none; z-index:60}
    .cart-side h3{margin:0 0 8px}
    .cart-item{display:flex; gap:12px; align-items:center; padding:8px 0; border-bottom:1px dashed #eee}
    .cart-item:last-child{border-bottom:0}
    .qty{display:flex; gap:6px; align-items:center}
    /* modal */
    .modal{position:fixed; inset:0; background:rgba(0,0,0,0.5); display:none; align-items:center; justify-content:center; z-index:80}
    .modal .box{background:var(--card); padding:18px; width:96%; max-width:720px; border-radius:12px}
    /* responsive */
    @media(max-width:880px){ .two{grid-template-columns:1fr} .search{display:none} header{padding:10px} .logo img{height:40px;width:40px}}
  </style>
</head>
<body>

  <header>
    <div class="logo">
      <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='64' height='64'><rect width='64' height='64' fill='%23000000'/><text x='50%' y='55%' fill='%23d4af37' font-size='20' font-family='Arial' text-anchor='middle' font-weight='700'>RVS</text></svg>" alt="logo" />
      <div>
        <div class="brand">Ravi Shankar Electronic Shop</div>
        <div style="font-size:12px; color:#ddd">Lauband, Arangpani, Myorpur</div>
      </div>
    </div>

    <div class="search"><input id="searchInput" placeholder="Search products, e.g. mobile, charger..." /></div>

    <nav>
      <button onclick="scrollToSection('home')">Home</button>
      <button onclick="scrollToSection('products')">Products</button>
      <button onclick="scrollToSection('about')">About</button>
      <button onclick="scrollToSection('contact')">Contact</button>
      <button class="cta" id="cartBtn" onclick="toggleCart()">Cart 🛒 <span id="cartCount" style="margin-left:6px;background:#fff;color:#111;padding:2px 8px;border-radius:8px;font-weight:700">0</span></button>
    </nav>
  </header>

  <main id="home">
    <section class="hero card">
      <h1>Mega Festival Sale 2025</h1>
      <p>Electronics • Clothes • Kirana • Home Essentials — 30 KM Delivery Available</p>
      <div style="margin-top:14px">
        <button class="btn primary" onclick="scrollToSection('products')">Shop Now</button>
        <button class="btn ghost" style="margin-left:8px" onclick="scrollToSection('contact')">Contact Us</button>
      </div>
    </section>

    <section style="margin-top:18px">
      <h2 style="margin:6px 0 12px">Top Categories</h2>
      <div class="grid categories">
        <div class="cat">Electronics</div>
        <div class="cat">Clothes</div>
        <div class="cat">Kirana Items</div>
        <div class="cat">Home Accessories</div>
      </div>
    </section>

    <section id="products" style="margin-top:28px">
      <h2 style="margin:6px 0 12px">Trending Products</h2>
      <div class="grid products" id="productGrid">
        <!-- products inserted by JS -->
      </div>
    </section>

    <section style="margin-top:28px" id="about" class="card">
      <h2>About Us</h2>
      <p>
        <strong>Ravi Shankar Electronic Shop</strong> — Lauband, Arangpani, Myorpur, Sonbhadra, Uttar Pradesh.
        Owner: <strong>Ravi Shankar</strong>. हम Electronics, Clothes और Kirana सामान बेचते हैं।
        Delivery हमारी तरफ़ से 30 KM के दायरे में उपलब्ध है। Payment options: Cash on Delivery और UPI।
      </p>
    </section>

    <section style="margin-top:18px" id="contact" class="card two">
      <div>
        <h2>Contact & Policies</h2>
        <div class="contact-list">
          <p>📍 Address: Lauband, Arangpani, Myorpur, Sonbhadra, Uttar Pradesh</p>
          <p>👤 Owner: Ravi Shankar</p>
          <p>📞 Phone / WhatsApp: <strong>6388342510</strong></p>
          <p>💳 Payments: Cash on Delivery, UPI (GooglePay/PhonePe/Paytm)</p>
        </div>

        <h3 style="margin-top:14px">Policies</h3>
        <ul>
          <li>Delivery केवल 30 KM के अंदर।</li>
          <li>Return/Replacement: केवल defective या wrong item पर 2-3 दिनों के अंदर replacement।</li>
          <li>Privacy: ग्राहक डेटा केवल ऑर्डर प्रोसेसिंग के लिए उपयोग होगा।</li>
        </ul>
      </div>

      <div>
        <div class="card">
          <h3>Send Message</h3>
          <form id="contactForm" onsubmit="submitContact(event)">
            <input id="cname" placeholder="नाम" required style="width:100%;padding:10px;margin-bottom:8px;border-radius:8px;border:1px solid #e5e7eb" />
            <input id="cphone" placeholder="फोन नंबर" required style="width:100%;padding:10px;margin-bottom:8px;border-radius:8px;border:1px solid #e5e7eb" />
            <textarea id="cmsg" placeholder="संदेश" required style="width:100%;padding:10px;margin-bottom:8px;border-radius:8px;border:1px solid #e5e7eb"></textarea>
            <button class="btn primary" type="submit" style="width:100%">Send</button>
          </form>
        </div>
      </div>
    </section>

  </main>

  <!-- Cart Sidebar -->
  <aside class="cart-side" id="cartSide">
    <h3>Cart <small id="cartCount2">0 items</small></h3>
    <div id="cartItems"></div>
    <div style="margin-top:12px; border-top:1px solid #eee; padding-top:12px">
      <div style="display:flex;justify-content:space-between"><strong>Total</strong><strong id="cartTotal">₹0</strong></div>
      <button onclick="openCheckout()" class="btn primary" style="margin-top:12px; width:100%">Proceed to Checkout</button>
    </div>
  </aside>

  <!-- Product Modal -->
  <div class="modal" id="productModal">
    <div class="box">
      <button style="float:right" onclick="closeModal()">✕</button>
      <div id="modalContent"></div>
    </div>
  </div>

  <!-- Checkout Modal -->
  <div class="modal" id="checkoutModal">
    <div class="box">
      <button style="float:right" onclick="closeCheckout()">✕</button>
      <h3>Checkout</h3>
      <div id="checkoutSummary" style="margin-bottom:12px"></div>
      <form id="checkoutForm" onsubmit="placeOrder(event)">
        <input id="addr" placeholder="Delivery Address" required style="width:100%;padding:10px;margin-bottom:8px;border-radius:8px;border:1px solid #e5e7eb" value="Lauband, Arangpani, Myorpur, Sonbhadra" />
        <label style="display:block;margin-bottom:8px">Payment Method:</label>
        <label><input type="radio" name="pay" value="COD" checked /> Cash on Delivery</label><br/>
        <label><input type="radio" name="pay" value="UPI" /> UPI (GooglePay/PhonePe/Paytm)</label>
        <div style="margin-top:12px"><button class="btn primary" type="submit" style="width:100%">Place Order</button></div>
      </form>
      <p style="font-size:12px;color:#555;margin-top:10px">Note: Delivery available within 30 KM radius.</p>
    </div>
  </div>

  <footer>
    <div style="max-width:1100px;margin:0 auto;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
      <div>© 2025 Ravi Shankar Electronic Shop</div>
      <div>Terms &nbsp;|&nbsp; Privacy &nbsp;|&nbsp; Contact: 6388342510</div>
    </div>
  </footer>

<script>
  // -------------------------
  // Sample products (you can replace / extend)
  const PRODUCTS = [
    { id:1, name:"Smartphone Model A", price:7999, cat:"Electronics", img:"" },
    { id:2, name:"LED TV 32 inch", price:16999, cat:"Electronics", img:"" },
    { id:3, name:"Men's Shirt", price:799, cat:"Clothes", img:"" },
    { id:4, name:"Earbuds Wireless", price:1199, cat:"Electronics", img:"" },
    { id:5, name:"Washing Powder 2kg", price:299, cat:"Kirana", img:"" },
    { id:6, name:"Bluetooth Speaker", price:1899, cat:"Electronics", img:"" },
  ];

  let cart = [];

  // render products
  const productGrid = document.getElementById('productGrid');
  function renderProducts(list=PRODUCTS){
    productGrid.innerHTML = '';
    for(const p of list){
      const div = document.createElement('div'); div.className='product';
      div.innerHTML = `
        <div class="img">${p.img? `<img src="${p.img}" style="max-width:100%;height:100%;object-fit:cover;border-radius:8px"/>` : p.name.split(' ').slice(0,2).join(' ')}</div>
        <h4>${p.name}</h4>
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div class="price">₹ ${format(p.price)}</div>
          <div>
            <button class="btn ghost" onclick="openProduct(${p.id})">Details</button>
            <button class="btn primary" onclick="addToCart(${p.id})">Add</button>
          </div>
        </div>
      `;
      productGrid.appendChild(div);
    }
  }
  renderProducts();

  // helpers
  function format(n){ return n.toString().replace(/\B(?=(\d{3})+(?!\d))/g,","); }

  // product modal
  function openProduct(id){
    const p = PRODUCTS.find(x=>x.id===id);
    document.getElementById('modalContent').innerHTML = `
      <div style="display:flex;gap:12px;flex-wrap:wrap">
        <div style="flex:1; min-width:220px">
          <div style="background:#eee;height:260px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-weight:700">${p.name}</div>
        </div>
        <div style="flex:1; min-width:220px">
          <h2 style="margin:0 0 8px">${p.name}</h2>
          <div style="color:${getComputedStyle(document.documentElement).getPropertyValue('--gold')};font-weight:800">₹ ${format(p.price)}</div>
          <p style="margin-top:8px">यहाँ प्रोडक्ट का विवरण आएगा — मॉडल स्पेसिफिकेशन, वारंटी और प्रमुख फीचर लिखें।</p>
          <div style="margin-top:12px">
            <button class="btn primary" onclick="addToCart(${p.id}); closeModal()">Add to Cart</button>
            <button class="btn ghost" onclick="closeModal()">Close</button>
          </div>
        </div>
      </div>
    `;
    document.getElementById('productModal').style.display='flex';
  }
  function closeModal(){ document.getElementById('productModal').style.display='none'; }

  // cart functions
  function addToCart(id){
    const p = PRODUCTS.find(x=>x.id===id);
    const existing = cart.find(x=>x.id===id);
    if(existing){ existing.qty += 1; }
    else cart.push({...p, qty:1});
    updateCartUI();
    showCartBrief();
  }
  function removeFromCart(id){
    cart = cart.filter(x=>x.id!==id);
    updateCartUI();
  }
  function changeQty(id, delta){
    const it = cart.find(x=>x.id===id);
    if(!it) return;
    it.qty += delta;
    if(it.qty < 1) removeFromCart(id);
    updateCartUI();
  }
  function updateCartUI(){
    const cnt = cart.reduce((s,i)=>s+i.qty,0);
    document.getElementById('cartCount').innerText = cnt;
    document.getElementById('cartCount2').innerText = cnt + " items";
    const el = document.getElementById('cartItems'); el.innerHTML='';
    let total = 0;
    for(const it of cart){
      total += it.price * it.qty;
      const div = document.createElement('div'); div.className='cart-item';
      div.innerHTML = `
        <div style="width:58px;height:58px;background:#f3f3f3;border-radius:8px;display:flex;align-items:center;justify-content:center;font-weight:700">${it.name.split(' ')[0]}</div>
        <div style="flex:1">
          <div style="font-weight:700">${it.name}</div>
          <div style="color:#666">₹ ${format(it.price)} x ${it.qty} = <strong>₹ ${format(it.price*it.qty)}</strong></div>
          <div class="qty" style="margin-top:6px">
            <button class="btn ghost" onclick="changeQty(${it.id}, -1)">−</button>
            <div style="padding:6px 10px;border-radius:8px;border:1px solid #eee">${it.qty}</div>
            <button class="btn ghost" onclick="changeQty(${it.id}, 1)">+</button>
            <button class="btn" style="margin-left:8px;background:transparent;color:#d00;border:0" onclick="removeFromCart(${it.id})">Remove</button>
          </div>
        </div>
      `;
      el.appendChild(div);
    }
    document.getElementById('cartTotal').innerText = '₹ ' + format(total);
    // auto hide if empty
    if(cart.length===0){
      document.getElementById('cartSide').style.display='none';
    }
  }
  function toggleCart(){
    const cs = document.getElementById('cartSide');
    cs.style.display = (cs.style.display==='block') ? 'none' : 'block';
  }
  function showCartBrief(){
    const cs = document.getElementById('cartSide');
    cs.style.display='block';
  }

  // checkout
  function openCheckout(){
    if(cart.length===0){ alert('Cart empty — पहले कुछ आइटम जोड़ें।'); return; }
    const sum = cart.reduce((s,i)=>s+i.price*i.qty,0);
    const summary = document.getElementById('checkoutSummary');
    summary.innerHTML = `<div><strong>Items:</strong> ${cart.length} | <strong>Total:</strong> ₹ ${format(sum)}</div>`;
    document.getElementById('checkoutModal').style.display='flex';
  }
  function closeCheckout(){ document.getElementById('checkoutModal').style.display='none'; }

  function placeOrder(e){
    e.preventDefault();
    const addr = document.getElementById('addr').value.trim();
    const pay = document.querySelector('input[name="pay"]:checked').value;
    if(!addr){ alert('Address डालें'); return; }
    // simple order confirmation
    const sum = cart.reduce((s,i)=>s+i.price*i.qty,0);
    alert(`Order Placed!\nAmount: ₹ ${format(sum)}\nPayment: ${pay}\nAddress: ${addr}\nहम जल्द ही कन्फर्मेशन भेजेंगे।`);
    // reset
    cart = []; updateCartUI(); closeCheckout(); document.getElementById('cartSide').style.display='none';
  }

  // contact form
  function submitContact(e){
    e.preventDefault();
    const name = document.getElementById('cname').value.trim();
    const phone = document.getElementById('cphone').value.trim();
    const msg = document.getElementById('cmsg').value.trim();
    if(!name || !phone || !msg){ alert('सभी फील्ड भरें'); return; }
    alert('धन्यवाद! आपका संदेश भेज दिया गया है। हम शीघ्र संपर्क करेंगे।');
    document.getElementById('contactForm').reset();
  }

  // search
  document.getElementById('searchInput').addEventListener('input', function(e){
    const q = e.target.value.trim().toLowerCase();
    if(!q) renderProducts();
    else renderProducts(PRODUCTS.filter(p=>p.name.toLowerCase().includes(q) || p.cat.toLowerCase().includes(q)));
  });

  // scroll helper
  function scrollToSection(id){
    const el = document.getElementById(id);
    if(el) el.scrollIntoView({behavior:'smooth', block:'start'});
  }

  // small utility to close modals on background click
  document.querySelectorAll('.modal').forEach(m=>{
    m.addEventListener('click', (ev)=>{ if(ev.target === m) m.style.display='none'; });
  });

  // initial
  updateCartUI();

</script>
</body>
</html>
