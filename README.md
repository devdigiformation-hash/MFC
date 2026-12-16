# MFC Website — Complete Package

MFC (Pizza, Burgers & Fast Food) ki mukammal website, ek hi pack mein:
mukammal code, saari tasveerein aur saare assets. Koi server, database ya
build step nahi chahiye — ye ek static website hai.

## Pack mein kya hai

- `index.html` — poori website ka mukammal code (HTML + CSS + JavaScript,
  menu data, search, cart, WhatsApp order, AI assistant, sab isi ek file mein)
- `assets/` — saari tasveerein aur MFC logo (hero, Dil Wala Burger, deals,
  pizzas, fast food, nuggets & tenders, fries)
- `README.md` — ye file

**Zaroori:** `index.html` aur `assets/` folder hamesha saath rakhein, isi
tarah jaisay pack mein hain. Agar `assets/` alag ho gaya ya naam badal gaya
to tasveerein blank nazar aayengi.

## Website mein kya hai

- Hero: **Dil Wala Burger** (Dil Wala Shami Burger sab se pehle)
- 28 menu items: 8 deals/combos (Gourmet Cola ke saath), mashhoor pizzas
  (Chicken Tikka, Chicken Fajita, Seekh Kabab, Chicken Supreme, Special
  Spin Roll, Cheesy Creamy Tikka, Crown Crust), fast food, Nuggets &
  Tenders (Chicken Nuggets, Tender Pops, Trendy Nuggets, Chicken Tenders —
  MFC packing aur sauce dips ke saath), Large aur Loaded Fries
- Har packaging par MFC branding/logo
- Menu search, category filters, pizza sizes (Small/Medium/Large)
- Cart se seedha WhatsApp order — number **0316 4467464**
- Mobile aur desktop dono ke liye tayyar

## Deploy karne ka tareeqa

### 1. GitHub + Vercel (recommended)

1. Is ZIP ko computer par unzip karein.
2. GitHub par ek naya repository banayein (masalan `MFC`).
3. Unzip kiye hue folder ke **andar ki saari cheezein** (`index.html`,
   `assets/`, `README.md`) repository mein upload/push karein.
   Dhyaan dein: `index.html` repository ki **root** mein hona chahiye,
   kisi sub-folder ke andar nahi. Tasveerein bhi saath upload karein —
   sirf code upload kiya to tasveerein nahi aayengi.
4. Vercel par "Add New Project" se ye GitHub repository import karein.
   Framework preset: **Other**. Build command aur output directory
   khaali chhor dein (koi build nahi chahiye).
5. Deploy dabayein — website live ho jayegi. Apna domain Vercel ke
   Project Settings > Domains se connect kar lein.

### 2. Sirf Vercel / Netlify drag-and-drop

Unzip kiya hua folder Netlify Drop ya Vercel par drag-and-drop kar dein,
website waisi ki waisi live ho jayegi.

### 3. Apne computer par chalana

Unzip karke `index.html` par double-click karein, ya folder mein ye
command chalayein:

```
python3 -m http.server 8000
```

Phir browser mein `http://localhost:8000` kholein.

## Notes

- Fonts Google Fonts se internet par load hotay hain, is liye live website
  ke liye internet chahiye (tasveerein aur code sab pack ke andar hain).
- Order number har jagah **0316 4467464** hai. Badalna ho to `index.html`
  mein `923164467464` aur `0316 4467464` search karke replace kar dein.
- Nuggets & tenders ki prices menu ke hisaab se rakhi hain (Chicken
  Nuggets Rs. 320, Tender Pops Rs. 300, Trendy Nuggets Rs. 380, Chicken
  Tenders Rs. 450) — owner se confirm karke zaroorat ho to `index.html`
  ke menu data mein badal dein.
