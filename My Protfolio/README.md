# Vicky Kumar — Portfolio

Ek hi file ki website hai: `index.html`. Koi build/npm nahi chahiye — seedha GitHub Pages pe chal jayegi.

## GitHub Pages pe free mein live karna (5 minute)

1. GitHub pe login karo (account: **vickyverse10**).
2. Upar right mein **+ → New repository**.
3. Repository name bilkul yeh likho: **`vickyverse10.github.io`**
   - **Public** select karo (free plan mein Pages sirf public repo pe chalta hai).
   - **Create repository** dabao.
4. Naye repo page pe **"uploading an existing file"** link dabao.
5. Zip extract karo, phir **`index.html`** aur **`assets`** folder dono ko drag-drop karo → neeche **Commit changes**.
6. Repo mein **Settings → Pages** kholo:
   - Source: **Deploy from a branch**
   - Branch: **main** aur folder **/ (root)** → **Save**
7. 1–2 minute baad website yahan live hogi: **https://vickyverse10.github.io**

## Photo

Aapki photo `assets/vicky.jpg` mein pehle se lagi hai (crop karke). Badalni ho to nayi photo isi naam se `assets` folder mein daal do — portrait (khadi) photo, lagbhag 720×1000 px.

## Kuch badalna ho to

`index.html` ko GitHub pe hi khol ke ✏️ (Edit) se badal sakte ho, phir Commit:

- App ka status ("Live on Google Play", "In closed testing"…) → `app-status` wali line dhoondo.
- Play Store link → `Open on Google Play` wali line ka `href`.
- WhatsApp number → `wa.me/917461078178` (2 jagah hai, dono badlo).
- Email → `ervickyyadav2456@gmail.com` (3 jagah).

## Optional: apna domain (vicky.nixaro.in)

1. Cloudflare → nixaro.in → DNS → **CNAME** record: Name `vicky`, Target `vickyverse10.github.io`, Proxy **off (DNS only)**.
2. GitHub repo → Settings → Pages → **Custom domain** mein `vicky.nixaro.in` → Save → "Enforce HTTPS" on.
3. `index.html` mein `https://vickyverse10.github.io/` ko naye address se replace kar do (canonical + og:url + JSON-LD).

## Tech

GSAP 3.13 (ScrollTrigger, SplitText), Lenis smooth scroll, Bricolage Grotesque + Rozha One fonts — sab jsDelivr CDN se load hote hain.
Mobile, desktop aur "reduce motion" setting — teeno pe test kiya gaya hai.
