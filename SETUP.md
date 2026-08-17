# Setup Guide — AnalystVarun Website

**IMPORTANT: Poori website ab sirf `index.html` me hai.** Saara CSS aur JavaScript
usi ke andar inline hai. `script.js` aur `style.css` ab USE NAHI hote — repo se
delete kar do. Koi bhi setting change karni ho to `index.html` kholo.

---

## Repo me kya rakhna hai

```
index.html            ← poori site (CSS + JS isi me)
CNAME                 ← GitHub Pages custom domain
robots.txt
sitemap.xml
varun_photo.webp
og-cover.png          ← social share preview image (naya)
apple-touch-icon.png  ← iPhone home-screen icon (naya)
images/projects/      ← 3 project thumbnails (atm, election, zomato)
privacy.html          ← privacy policy (naya — AdSense ke liye zaroori)
404.html              ← branded not-found page (naya)
dax-cheatsheet.pdf    ← free lead magnet PDF (naya — push karna zaroori)
.gitignore
```

## Kya DELETE karna hai

- `script.js` — purani site ka code, ab load hi nahi hota
- `style.css` — same
- `config.example.js` / `config.js` — ab zaroorat nahi (EmailJS config inline hai)
- `SETUP-EARNING.md` — is file se replace ho gaya

⚠️ Check karo ki `images/projects/` folder me ye 9 files repo me push hui hain,
warna project cards par photo ki jagah fallback graphic dikhega:
atm, blinkit, election, ipl, ola, social-media-Performance, Spotify, weather,
zomato (sab .webp).

---

## 1. Templates bechna (Gumroad) 💰

1. [gumroad.com](https://gumroad.com) par free account banao.
2. Har template ka ZIP banao: `.pbix` + sample data + setup PDF.
3. **`index.html` kholo** → search karo `var PRODUCTS` → har product ke `link`
   me apna Gumroad link daalo.
   - Jab tak link me `YOUR_GUMROAD` hai, button "Ask to Buy — Coming Soon"
     dikhata hai — koi broken link nahi.

## 2. Buy Me a Coffee / UPI

`index.html` me `var MONETIZE` dhundo:

```js
var MONETIZE = {
  supportLink: 'https://www.buymeacoffee.com/YOUR_USERNAME',
  upiId: ''  // ya 'apnaname@okhdfcbank'
};
```

Buymeacoffee link daalo, **ya** sirf `upiId` bharo (mobile visitors ke liye
UPI app khulegi).

## 3. Contact form email (EmailJS)

`index.html` me `var EMAILJS_CONFIG` dhundo aur `publicKey: ''` me apni
EmailJS public key daalo. Key public hoti hai — chhupana zaroori nahi.
**Zaroor karo:** EmailJS dashboard → Account → Security → apni site ka domain
whitelist karo (`www.analystvarun.com`) taaki koi aur tumhari key misuse na kare.
Key khaali chhodo to mailto fallback chalta hai (user ka email app khulta hai).

## 4. Google Reviews

`index.html` me `var GOOGLE_REVIEWS` — instructions wahi comments me likhe hain.
`reviewLink` pehle se set hai; reviews auto-show ke liye `placeId` + `apiKey`
bharni hogi (Places API key ko HTTP-referrer se restrict karna mat bhoolna).

## 5. Lead popup + Google Sheet

- Popup ab **45% scroll par** khulta hai (ya 30 sec baad) — 8 sec wala timer
  hata diya, bounce kam hoga.
- Har lead ke JSON me ab `secret: 'AV-2026-LEAD'` jaata hai (spam protection).
- **NAYA: Har visitor bhi Google Sheet me record hota hai** — session me ek baar,
  "Visits" tab me: time, page, kahan se aaya (referrer), city, mobile/desktop.
- Dono ke liye Apps Script me ye UPDATED code paste karo:

```js
var OWNER_EMAIL = 'varunchaubey34@gmail.com'; // apna email (daily report yahan aayegi)

function doPost(e){
  var d = JSON.parse(e.postData.contents);
  if (d.secret !== 'AV-2026-LEAD') return ContentService.createTextOutput('no');
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  function tab(n){ return ss.getSheetByName(n) || ss.insertSheet(n); }

  if (d.type === 'visit') {
    tab('Visits').appendRow([new Date(), d.page, d.src || '', d.ref, d.city, d.device]);

  } else if (d.type === 'notify') {
    tab('Waitlist').appendRow([new Date(), d.email, d.product]);
    // AUTO-REPLY — signup ko turant welcome email
    try {
      MailApp.sendEmail({
        to: d.email,
        subject: "You're on the list — AnalystVarun",
        body: "Hi!\n\nThanks for your interest in \"" + d.product + "\".\n" +
          "You're on the early list — you'll get launch access and a discount before anyone else.\n\n" +
          "Need a custom Power BI dashboard meanwhile? Just reply to this email " +
          "or WhatsApp us: https://wa.me/919473733774\n\n" +
          "— Varun\nAnalystVarun Studio | www.analystvarun.com"
      });
    } catch (err) {}

  } else if (d.type === 'wa_click') {
    tab('Clicks').appendRow([new Date(), 'whatsapp', d.page]);

  } else {
    tab('Leads').appendRow([new Date(), d.name, d.phone, d.designation, d.city, d.page]);
  }
  return ContentService.createTextOutput('ok');
}

// DAILY SUMMARY — roz raat tumhe ek report email
function dailySummary(){
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var today = new Date(); today.setHours(0,0,0,0);
  function count(name){
    var sh = ss.getSheetByName(name); if (!sh || sh.getLastRow() < 1) return 0;
    var vals = sh.getRange(1, 1, sh.getLastRow(), 1).getValues(), n = 0;
    for (var i = 0; i < vals.length; i++){
      var v = vals[i][0];
      if (v instanceof Date && v >= today) n++;
    }
    return n;
  }
  var body = 'Aaj ka report — analystvarun.com\n\n' +
    'Visitors: ' + count('Visits') + '\n' +
    'Leads: ' + count('Leads') + '\n' +
    'Waitlist signups: ' + count('Waitlist') + '\n' +
    'WhatsApp clicks: ' + count('Clicks');
  MailApp.sendEmail(OWNER_EMAIL, 'Daily site report — ' +
    Utilities.formatDate(new Date(), 'Asia/Kolkata', 'dd MMM'), body);
}
```

**Daily report chalu karne ke liye (ek baar):** Apps Script editor me left side
**clock icon (Triggers)** → **+ Add Trigger** → Function: `dailySummary` →
Event source: **Time-driven** → **Day timer** → **9pm–10pm** → Save.
Pehli baar Google permission maangega (MailApp ke liye) — Allow kar dena.

**Auto-reply note:** Waitlist/PDF signup karne walon ko turant welcome email
jaati hai. Lead popup walon ko nahi ja sakti (unse sirf phone lete hain, email
nahi) — unhe tum WhatsApp par khud reply karte ho, jo already hota hai.

Sheet me 4 tabs banenge (khud ban jaate hain): **Leads** (audit popup),
**Visits** (har visitor), **Waitlist** (template launch emails — yahi tumhari
launch-day buyer list hai), **Clicks** (WhatsApp button clicks).

Update karke **naya deployment** banana padega (Deploy → Manage deployments →
Edit → New version), warna purana code hi chalta rahega.

## 6. Visitor counter

- "Total visitors" REAL hai (CounterAPI). Deploy ke baad ek baar check karo ki
  number badh raha hai — agar nahi, to counterapi.dev par v1 endpoint retire ho
  gaya hoga; tab batana, main v2 code de dunga.
- Fake "online now" HATA diya gaya hai — sirf real total dikhta hai.
  Real live count chahiye to Firebase Realtime DB (free) lagega.

## 7. Naye features (is update me)

- **₹/$ auto-pricing** — India ke bahar ke visitors ko templates aur plans
  USD me dikhte hain, Indian visitors ko ₹ me. Kuch nahi karna, auto hai.
- **Notify Me (waitlist)** — jab tak Gumroad link nahi daala, har template
  card par email box dikhta hai. Emails Sheet ke "Waitlist" tab me jaati hain.
  Launch ke din inhe discount code ke saath mail karna.
- **Calendar booking** — cal.com par FREE account banao, apna link
  `index.html` me `var BOOKING` ke `calLink` me daalo — "Claim Free Audit" /
  "Get Started" buttons seedha calendar kholenge. Khaali chhodo to form khulega.
- **Google Analytics** — `<head>` me commented GA4 snippet hai.
  analytics.google.com par property banake apna `G-XXXX` ID daalo.
- **privacy.html** — repo me push karo (AdSense approval ke liye zaroori hai).
  Footer me link already hai.
- **404.html** — repo me push karo, GitHub Pages ise khud use karega.
- **Reviews section wapas** — "★ Review us on Google" button ke saath (tumhara
  g.page review link already set hai — yahi link purane clients ko WhatsApp
  karo). Jab Google par reviews aa jayein, `GOOGLE_REVIEWS` me placeId + apiKey
  bharo to reviews site par AUTO dikhengi. Fake testimonials nahi rakhe.
- **DAX Cheat Sheet (lead magnet)** — Templates ke niche free PDF section hai.
  Visitor email deta hai → PDF download hota hai → email Waitlist tab me +
  auto-reply jaati hai. `dax-cheatsheet.pdf` repo root me push karna zaroori hai.
- **UTM tracking** — jab bhi link share karo, aage `?utm_source=linkedin` (ya
  twitter/instagram) laga do — Visits tab ke "src" column me dikhega kaunsa
  platform traffic laya. E.g.: `https://www.analystvarun.com/?utm_source=linkedin`
- **Template screenshots** — `PRODUCTS` me har item ka `img:''` hai. Apne
  dashboard ka 16:9 screenshot (approx 1200×675) `images/templates/` me daalke
  path bharo, e.g. `img:'images/templates/sales.webp'` — card par preview aa
  jayega. Khaali chhodo to sirf icon dikhta hai (kuch nahi tootta).

## 8. AdSense (baad me)

Pehle jaisa hi — `<head>` me commented script hai, approval ke baad `ca-pub` ID
daalke comment hatao aur dono `ad-box` divs se `hidden` class hatao.
5,000+ monthly visitors se pehle mat lagao.

## 9. Social share image

`og-cover.png` ab har WhatsApp/LinkedIn/Twitter share par preview me dikhega.
Deploy ke baad [opengraph.xyz](https://www.opengraph.xyz) par apna URL daal ke
check kar lena. Design badalna ho to 1200×630 px ki koi bhi PNG isi naam se
replace kar do.

## 10. Testimonials (manual kaam — sirf tum kar sakte ho)

Abhi testimonials anonymous hain ("Manager", "Stakeholder") — clients ko ye
fake lag sakte hain. Apne purane managers/colleagues se LinkedIn recommendation
maango, phir `index.html` me `var TST` me real naam + designation daal do.
Best fix: Google Business Profile banao (Section 4) — verified reviews sabse
zyada trust deti hain.

## Deploy

Upar "Repo me kya rakhna hai" wali saari files push karo, delete wali delete
karo — bas.