<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta name="mitgo-verification" content="47ce7730-164d-414b-8aae-da2b1c277d5d" />
    <meta name="google-site-verification" content="yI30_gS1K75uQzTqt0dLqU4i2O9_6VnaoHt5uHGhkjA" />
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopStar Global | Top Rated Gadgets, Car Tools & Smart Home Deals</title>
    <meta name="description" content="Explore best-selling car jump starters, cordless smart vacuums, solar power inverters, and wireless electronics at verified global deals.">
    <style>
        :root { --primary: #2563eb; --dark: #0f172a; --bg: #f8fafc; --card: #ffffff; --accent: #16a34a; }
        body { font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--dark); margin: 0; padding: 0; }
        header { background: var(--dark); color: white; padding: 16px 20px; display: flex; justify-content: space-between; align-items: center; }
        header h1 { margin: 0; font-size: 20px; }
        .hero { background: linear-gradient(135deg, #1e3a8a, #2563eb); color: white; padding: 32px 20px; text-align: center; }
        .hero h2 { margin: 0 0 8px; font-size: 22px; }
        .hero p { margin: 0; opacity: 0.9; font-size: 14px; max-width: 650px; margin: auto; }
        .filters { display: flex; gap: 8px; padding: 16px 20px 0; overflow-x: auto; max-width: 1100px; margin: auto; }
        .filter-btn { background: white; border: 1px solid #cbd5e1; padding: 8px 16px; border-radius: 20px; cursor: pointer; font-weight: 600; font-size: 13px; white-space: nowrap; }
        .filter-btn.active { background: var(--primary); color: white; border-color: var(--primary); }
        .container { max-width: 1100px; margin: 20px auto; padding: 0 16px 40px; }
        .products-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 18px; }
        .card { background: var(--card); border-radius: 12px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.06); border: 1px solid #e2e8f0; display: flex; flex-direction: column; justify-content: space-between; }
        .card img { width: 100%; height: 200px; object-fit: contain; background: #fff; padding: 10px; box-sizing: border-box; }
        .card-body { padding: 14px; border-top: 1px solid #f1f5f9; }
        .store-tag { display: inline-block; background: #eff6ff; color: var(--primary); font-size: 11px; font-weight: bold; padding: 3px 8px; border-radius: 4px; margin-bottom: 6px; }
        .rating { font-size: 12px; color: #d97706; font-weight: bold; margin-bottom: 6px; }
        .card-title { font-size: 15px; font-weight: bold; margin: 0 0 6px; line-height: 1.4; }
        .card-desc { font-size: 13px; color: #64748b; margin: 0; line-height: 1.4; }
        .card-footer { padding: 12px 14px; background: #f8fafc; border-top: 1px solid #f1f5f9; display: flex; justify-content: space-between; align-items: center; }
        .price { font-size: 17px; font-weight: bold; }
        .buy-btn { background: var(--accent); color: white; text-decoration: none; padding: 9px 15px; border-radius: 8px; font-weight: bold; font-size: 13px; }
        footer { text-align: center; padding: 20px; font-size: 12px; color: #64748b; border-top: 1px solid #e2e8f0; background: white; }
    </style>
</head>
<body>
<header><h1>✨ ShopStar Global</h1></header>
<div class="hero">
    <h2>Global Bestsellers & Verified Deals</h2>
    <p>Carefully curated smart electronics, car emergency tools, and modern home appliances from top global suppliers.</p>
</div>
<div class="filters">
    <button class="filter-btn active" onclick="filterItems('ALL', this)">All Deals (9)</button>
    <button class="filter-btn" onclick="filterItems('Car', this)">Car & Travel</button>
    <button class="filter-btn" onclick="filterItems('Home', this)">Smart Home</button>
    <button class="filter-btn" onclick="filterItems('Tech', this)">Gadgets & Audio</button>
</div>
<div class="container"><div class="products-grid" id="grid"></div></div>
<footer>
    <p><strong>Affiliate Disclosure:</strong> ShopStar Global participates in affiliate marketing programs. We may earn a commission on qualifying purchases at no extra cost to you.</p>
    <p>© 2026 ShopStar Global. All rights reserved.</p>
</footer>
<script>
    const ADMITAD_LINK = "https://rzekl.com" + "1e8d114494c897ca0dfc16525dc3e8/";
    const IMG_CDN = "https://aliexpress-media.com";

    const products = [
        {
            cat: "Car",
            title: "4-in-1 Car Jump Starter & Air Compressor",
            desc: "Portable 12V emergency battery booster with digital tire inflator and LED flashlight.",
            price: "€47.90",
            rating: "★ 4.9 (10,000+ Sold)",
            store: "AliExpress Choice",
            img: IMG_CDN + "Sdcaffd65892d4e78a98c032a85aaa3cen.jpg_480x480q75.jpg",
            url: ADMITAD_LINK
        },
        {
            cat: "Home",
            title: "Cordless Wet & Dry Smart Floor Washer",
            desc: "Self-cleaning cordless vacuum mop with hot wash drying and edge-to-edge cleaning.",
            price: "€268.26",
            rating: "★ 4.8 (10,000+ Sold)",
            store: "AliExpress Choice",
            img: IMG_CDN + "S0cff2fbf66d6458a927fcf200fbede3aI.jpg_480x480q75.jpg",
            url: ADMITAD_LINK
        },
        {
            cat: "Home",
            title: "Pure Sine Wave Power Inverter (12V/24V to 220V)",
            desc: "Heavy-duty portable power converter for home backup, solar systems, and camping.",
            price: "€53.05",
            rating: "★ 4.9 (10,000+ Sold)",
            store: "AliExpress Choice",
            img: IMG_CDN + "S3dee504f399748f39b8332b25fcb64dbp.jpg_480x480q75.jpg",
            url: ADMITAD_LINK
        },
        {
            cat: "Tech",
            title: "Waterproof Helmet Bluetooth Intercom Headset",
            desc: "Long-range group communication system with clear noise-cancelling stereo audio.",
            price: "€30.41",
            rating: "★ 4.9 (10,000+ Sold)",
            store: "AliExpress Choice",
            img: IMG_CDN + "S0c9e2ad19a574097a18a838be2e0764ao.jpg_480x480q75.jpg",
            url: ADMITAD_LINK
        },
        {
            cat: "Tech",
            title: "Pro Wireless Bluetooth 5.3 Noise-Cancelling Earbuds",
            desc: "Hi-Fi deep bass stereo earphones with LED battery display and fast USB-C charging.",
            price: "€19.99",
            rating: "★ 4.8 (15,000+ Sold)",
            store: "AliExpress Top Pick",
            img: "https://unsplash.com",
            url: ADMITAD_LINK
        },
        {
            cat: "Home",
            title: "Mini Portable 4K Smart Home Cinema Projector",
            desc: "Compact WiFi6 & Android projector with auto keystone correction for bedroom or outdoor.",
            price: "€64.50",
            rating: "★ 4.8 (12,000+ Sold)",
            store: "AliExpress Choice",
            img: "https://unsplash.com",
            url: ADMITAD_LINK
        },
        {
            cat: "Tech",
            title: "AMOLED Rugged GPS Smart Watch for Men & Women",
            desc: "Waterproof IP68 fitness tracker with heart rate monitor, Bluetooth calls, and 14-day battery.",
            price: "€34.90",
            rating: "★ 4.9 (8,500+ Sold)",
            store: "AliExpress Bestseller",
            img: "https://unsplash.com",
            url: ADMITAD_LINK
        },
        {
            cat: "Car",
            title: "Wireless CarPlay & Android Auto Smart Adapter",
            desc: "Plug-and-play USB dongle to convert wired factory CarPlay to fast wireless connection.",
            price: "€22.40",
            rating: "★ 4.8 (9,200+ Sold)",
            store: "AliExpress Choice",
            img: "https://unsplash.com",
            url: ADMITAD_LINK
        },
        {
            cat: "Tech",
            title: "100W GaN Fast Desktop USB-C Charging Station",
            desc: "Multi-port compact power adapter for laptops, tablets, and smartphones simultaneously.",
            price: "€28.80",
            rating: "★ 4.9 (7,400+ Sold)",
            store: "AliExpress Top Pick",
            img: "https://unsplash.com",
            url: ADMITAD_LINK
        }
    ];

    function render(cat) {
        const list = cat === 'ALL' ? products : products.filter(p => p.cat === cat);
        document.getElementById('grid').innerHTML = list.map(p => `
            <div class="card">
                <img src="${p.img}" alt="${p.title}" loading="lazy">
                <div class="card-body">
                    <span class="store-tag">${p.store}</span>
                    <div class="rating">${p.rating}</div>
                    <h3 class="card-title">${p.title}</h3>
                    <p class="card-desc">${p.desc}</p>
                </div>
                <div class="card-footer">
                    <span class="price">${p.price}</span>
                    <a href="${p.url}" target="_blank" rel="nofollow noopener" class="buy-btn">View Deal →</a>
                </div>
            </div>
        `).join('');
    }

    function filterItems(cat, btn) {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        render(cat);
    }

    render('ALL');
</script>
</body>
</html>
