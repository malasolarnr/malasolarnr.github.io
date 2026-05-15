# Mala šola rokenrola — Site struktura Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Zgradi polno site strukturo — večji CTA na landingu, /zgodovina/, /podkast/, epizoda /001/.

**Architecture:** Čisti statični HTML/CSS brez build toola. Vsaka stran je `<dir>/index.html`. CSS je razdeljen: `landing.css` (landing + /zgodovina/ + /podkast/ + epizode), `style.css` (casovnica). Skupne Google Fonts že naložene.

**Tech Stack:** HTML5, CSS custom properties, Bebas Neue + EB Garamond + Barlow Condensed (Google Fonts), brez JS frameworkov.

---

## File Map

```
index.html           ← MODIFY: večji CTA, zamenjaj "Zakaj" col
landing.css          ← MODIFY: .cta-main, .cta-secondary, .nav-links
zgodovina/
  index.html         ← CREATE: narativna stran z intro tekstom
podkast/
  index.html         ← CREATE: podcast landing z epizodami
001/
  index.html         ← CREATE: template za epizodo
```

---

## Task 1: Landing page — večji CTA gumb

**Files:**
- Modify: `index.html`
- Modify: `landing.css`

- [ ] **Step 1: Zamenjaj .cta blok v index.html**

Poišči ta blok:
```html
  <div class="cta">
    <a href="casovnica/index.html">Kronologija slovenskega rocka</a>
  </div>
```

Zamenjaj z:
```html
  <div class="cta-main">
    <a href="casovnica/index.html">Časovnica slovenskega rocka</a>
  </div>
  <div class="cta-secondary">
    <a href="zgodovina/index.html">Zgodba slovenskega rocka →</a>
    <a href="podkast/index.html">Podcast →</a>
  </div>
```

- [ ] **Step 2: Dodaj CSS za .cta-main in .cta-secondary v landing.css**

Na konec `landing.css` dodaj:
```css
.cta-main{margin-top:clamp(2.5rem,6vh,5rem);animation:up .8s .4s ease both}
.cta-main a{display:inline-flex;align-items:center;gap:.8rem;background:var(--red);color:#fff;font-family:'Bebas Neue',Impact,sans-serif;font-size:clamp(1.5rem,3.5vw,2.2rem);letter-spacing:.08em;padding:.4em 1.1em .35em;text-decoration:none;transition:opacity .15s}
.cta-main a::after{content:'→';font-size:.85em;transition:transform .2s}
.cta-main a:hover{opacity:.88}
.cta-main a:hover::after{transform:translateX(5px)}
.cta-secondary{margin-top:1.2rem;display:flex;gap:2rem;animation:up .8s .5s ease both}
.cta-secondary a{font-family:'Barlow Condensed',sans-serif;font-size:.82rem;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);text-decoration:none;transition:color .15s}
.cta-secondary a:hover{color:var(--cream)}
```

- [ ] **Step 3: Zamenjaj "Zakaj" col z linkom na /zgodovina/**

V `index.html` poišči:
```html
    <div class="manifest-col">
      <h2>Zakaj</h2>
      <p>Slovenska rokenrol scena ima šest desetletij zgodb, ki so večinoma nepovedane ali razpršene po arhivih, spominih, kletnih prostorih in zakloniščih.</p>
      <p>Z vsakim intervjujem tkemo skupaj del te zgodovine - preden se izgubi.</p>
    </div>
```

Zamenjaj z:
```html
    <div class="manifest-col">
      <h2>Zgodba</h2>
      <p>Slovenska rokenrol scena ima šest desetletij zgodb — nepovedanih, razpršenih po arhivih in zakloniščih.</p>
      <p><a href="zgodovina/index.html" class="text-link">Preberi zgodbo →</a></p>
    </div>
```

- [ ] **Step 4: Dodaj .text-link CSS v landing.css**

```css
.text-link{color:var(--red);text-decoration:none;font-family:'Barlow Condensed',sans-serif;font-size:.9rem;font-weight:600;letter-spacing:.08em;text-transform:uppercase;transition:opacity .15s}
.text-link:hover{opacity:.75}
```

- [ ] **Step 5: Vizualni pregled**

Odpri `index.html` v brskalniku. Preveri:
- CTA gumb je velik, rdeč, dominanten
- "Zgodba" col ima link na /zgodovina/
- .cta-secondary prikazuje linke na Podcast in Zgodbo

- [ ] **Step 6: Commit**
```bash
git add index.html landing.css
git commit -m "feat: večji CTA na landingu, dodan link na /zgodovina/ in /podkast/"
```

---

## Task 2: /zgodovina/ stran

**Files:**
- Create: `zgodovina/index.html`

- [ ] **Step 1: Ustvari mapo in index.html**

```bash
mkdir -p zgodovina
```

- [ ] **Step 2: Napiši zgodovina/index.html**

```html
<!DOCTYPE html>
<html lang="sl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zgodba slovenskega rocka — Mala šola rokenrola</title>
<meta name="description" content="Šest desetletij slovenskega rocka — od prvih kitarskih akordov do danes.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=EB+Garamond:ital,wght@0,400;0,500;1,400;1,500&family=Barlow+Condensed:wght@300;400;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="../landing.css">
<style>
.zgodovina-body{max-width:720px;margin:0 auto;padding:0}
.zgodovina-body h1{font-family:'Bebas Neue',Impact,sans-serif;font-size:clamp(3rem,10vw,7rem);line-height:.92;margin-bottom:.3em}
.zgodovina-body h1 em{color:var(--red);font-style:normal}
.zgodovina-body .lead{font-size:clamp(1.1rem,2vw,1.35rem);line-height:1.75;color:var(--cream);opacity:.85;margin-bottom:2.5rem;font-style:italic}
.zgodovina-body .decade{margin-top:4rem;margin-bottom:1.5rem;display:flex;align-items:center;gap:1.2rem}
.zgodovina-body .decade h2{font-family:'Bebas Neue',Impact,sans-serif;font-size:2.8rem;color:var(--red);white-space:nowrap}
.zgodovina-body .decade::after{content:'';flex:1;height:1px;background:var(--rule)}
.zgodovina-body p{font-size:1.1rem;line-height:1.8;opacity:.85;margin-bottom:1rem}
.back-nav{font-family:'Barlow Condensed',sans-serif;font-size:.75rem;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--red);text-decoration:none;display:inline-flex;align-items:center;gap:.4rem;margin-bottom:3rem;transition:opacity .15s}
.back-nav:hover{opacity:.7}
</style>
</head>
<body>
<main>
  <div class="top-bar"><span class="label">malasola.si</span></div>
  <div class="zgodovina-body">
    <a href="../index.html" class="back-nav">← Nazaj</a>
    <h1>Zgodba slovenskega<br><em>rocka</em></h1>
    <p class="lead">Slovenska rokenrol scena ima šest desetletij zgodb, ki so večinoma nepovedane ali razpršene po arhivih, spominih, kletnih prostorih in zakloniščih. Z vsakim intervjujem tkemo skupaj del te zgodovine — preden se izgubi.</p>

    <div class="decade"><h2>60. leta</h2></div>
    <p>Ko so Shadows leta 1961 v Mariboru prvič zazveneli iz radijskega sprejemnika, je Franc Rojs vedel, kaj mora narediti. Iz starih radijskih aparatov je sestavil ojačevalce, našel kitariste — in mariborska beat scena je bila rojena. Mesto, ki so ga mladi sami začeli klicati "jugoslovanski Liverpool", je imelo policijsko uro za koncerte.</p>
    <p>V Kopru je medtem pet gimnazijcev vadilo na podstrešju pri gospe Olgi Ogrin na Župančičevi 31. Kameleoni (1965–1969) so v treh letih postali referenčna točka za celo Jugoslavijo — 100.000 ljudi na Kalamegdanu, dva tedna ob Jimiju Hendrixu v Piper Clubu v Milanu, dopis iz Apple Recordsa.</p>

    <div class="decade"><h2>70. leta</h2></div>
    <p>Po razpadu prvih bendov so glasbeniki začeli krožiti med zasedbaini. Mladi levi, September, Srce, Bumerang — ista peščica ljudi, ki so skupaj gradila zvok. September je postal "ambasador jugoslovanskega rocka v tujini" s turnejami po Kubi, ZDA in Nemčiji. Buldožer je iz Franka Zappe in slovenskega pesništva naredil nekaj, česar Zahod ni pričakoval.</p>

    <div class="decade"><h2>80. leta</h2></div>
    <p>Punk je prišel. Pankrti so septembra 1977 odigrali prvi nastop v gimnaziji Moste — recenziji sta izšli v Melody Makerju in NME. Vzporedno: Laibach iz Trbovlja, Videosex, Martin Krpan, Lačni Franz. Slovenska scena 80. let je bila ena najbolj živahnih v Jugoslaviji.</p>

    <div class="decade"><h2>90. leta in naprej</h2></div>
    <p>V zaklonišču Šentviške gimnazije je Tomi dobil kitaro 30. decembra 1993. Demo kaseta se je zavrtela v K4. Siddharta je zavrnila vsaka slovenska založba — danes napolnijo Bežigrajski stadion.</p>

    <p style="margin-top:3rem"><a href="../casovnica/index.html" class="back-nav">→ Podrobna časovnica</a></p>
  </div>
</main>
<footer>
  <span>© Mala šola rokenrola</span>
  <span><a href="../podkast/index.html" style="color:inherit;text-decoration:none">Podcast</a></span>
</footer>
</body>
</html>
```

- [ ] **Step 3: Vizualni pregled**

Odpri `zgodovina/index.html`. Preveri:
- Tipografija konsistentna z landingom
- Rdeč CTA na casovnico deluje
- Back nav kaže na /

- [ ] **Step 4: Commit**
```bash
git add zgodovina/index.html
git commit -m "feat: dodaj /zgodovina/ stran z narativnim tekstom"
```

---

## Task 3: /podkast/ landing

**Files:**
- Create: `podkast/index.html`

- [ ] **Step 1: Ustvari mapo**
```bash
mkdir -p podkast
```

- [ ] **Step 2: Napiši podkast/index.html**

```html
<!DOCTYPE html>
<html lang="sl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Podcast — Mala šola rokenrola</title>
<meta name="description" content="Video podcast o slovenskem rokenrolu. Pogovori z glasbeniki.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=EB+Garamond:ital,wght@0,400;0,500;1,400;1,500&family=Barlow+Condensed:wght@300;400;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="../landing.css">
<style>
.podcast-body{max-width:720px;margin:0 auto}
.podcast-body h1{font-family:'Bebas Neue',Impact,sans-serif;font-size:clamp(3rem,10vw,7rem);line-height:.92;margin-bottom:.4em}
.podcast-body h1 em{color:var(--red);font-style:normal}
.podcast-body .lead{font-size:clamp(1rem,1.8vw,1.25rem);line-height:1.75;color:var(--cream);opacity:.75;margin-bottom:3rem;font-style:italic}
.ep-list{list-style:none;padding:0;margin:0}
.ep-item{border-top:1px solid var(--rule);padding:1.5rem 0;display:grid;grid-template-columns:auto 1fr;gap:.8rem 1.5rem;align-items:baseline}
.ep-num{font-family:'Bebas Neue',Impact,sans-serif;font-size:1.4rem;color:var(--red);letter-spacing:.04em;white-space:nowrap}
.ep-info{}
.ep-title{font-family:'Bebas Neue',Impact,sans-serif;font-size:1.6rem;letter-spacing:.04em;color:var(--cream);text-decoration:none;display:block;transition:color .15s;line-height:1.1;margin-bottom:.3em}
.ep-title:hover{color:var(--red)}
.ep-guest{font-family:'Barlow Condensed',sans-serif;font-size:.8rem;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-bottom:.5rem}
.ep-desc{font-size:.97rem;line-height:1.65;opacity:.75;margin-bottom:.7rem}
.ep-links{display:flex;gap:1rem;flex-wrap:wrap}
.ep-links a{font-family:'Barlow Condensed',sans-serif;font-size:.72rem;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);text-decoration:none;border:1px solid rgba(240,233,214,.15);padding:.25em .8em;transition:border-color .15s,color .15s}
.ep-links a:hover{border-color:var(--cream);color:var(--cream)}
.ep-prihaja{font-family:'Barlow Condensed',sans-serif;font-size:.8rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);opacity:.5;margin-top:3rem;padding-top:1.5rem;border-top:1px solid var(--rule)}
.back-nav{font-family:'Barlow Condensed',sans-serif;font-size:.75rem;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--red);text-decoration:none;display:inline-flex;align-items:center;gap:.4rem;margin-bottom:3rem;transition:opacity .15s}
.back-nav:hover{opacity:.7}
</style>
</head>
<body>
<main>
  <div class="top-bar"><span class="label">malasola.si</span></div>
  <div class="podcast-body">
    <a href="../index.html" class="back-nav">← Nazaj</a>
    <h1>Mala šola<br><em>rokenrola</em></h1>
    <p class="lead">Pogovori s slovenskimi glasbeniki — o rokodelstvu, pisanju, poslu in življenju za ali pred inštrumentom.</p>

    <ul class="ep-list">
      <!-- Epizode se dodajajo sem. Primer: -->
      <!--
      <li class="ep-item">
        <span class="ep-num">001</span>
        <div class="ep-info">
          <a href="../001/index.html" class="ep-title">Naslov epizode</a>
          <div class="ep-guest">Ime Priimek</div>
          <p class="ep-desc">Kratek opis epizode.</p>
          <div class="ep-links">
            <a href="#">Spotify</a>
            <a href="#">YouTube</a>
            <a href="#">Apple Podcasts</a>
          </div>
        </div>
      </li>
      -->
    </ul>

    <p class="ep-prihaja">Prve epizode prihajajo kmalu.</p>
  </div>
</main>
<footer>
  <span>© Mala šola rokenrola</span>
  <span><a href="../casovnica/index.html" style="color:inherit;text-decoration:none">Časovnica</a></span>
</footer>
</body>
</html>
```

- [ ] **Step 3: Vizualni pregled**

Odpri `podkast/index.html`. Preveri:
- Naslov, lead, back nav delujejo
- Ep-list je prazen (pravilno — brez epizod zaenkrat)
- Footer link na casovnico deluje

- [ ] **Step 4: Commit**
```bash
git add podkast/index.html
git commit -m "feat: dodaj /podkast/ landing stran"
```

---

## Task 4: Epizoda /001/ — template

**Files:**
- Create: `001/index.html`

- [ ] **Step 1: Ustvari mapo**
```bash
mkdir -p 001
```

- [ ] **Step 2: Napiši 001/index.html**

```html
<!DOCTYPE html>
<html lang="sl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>001 — Mala šola rokenrola</title>
<meta name="description" content="Epizoda 001 — Mala šola rokenrola.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=EB+Garamond:ital,wght@0,400;0,500;1,400;1,500&family=Barlow+Condensed:wght@300;400;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="../landing.css">
<style>
.ep-body{max-width:720px;margin:0 auto}
.ep-eyebrow{font-family:'Barlow Condensed',sans-serif;font-size:.75rem;font-weight:600;letter-spacing:.2em;text-transform:uppercase;color:var(--red);margin-bottom:.5rem}
.ep-body h1{font-family:'Bebas Neue',Impact,sans-serif;font-size:clamp(2.8rem,9vw,6rem);line-height:.92;margin-bottom:.4em}
.ep-body h1 em{color:var(--red);font-style:normal}
.ep-meta{font-family:'Barlow Condensed',sans-serif;font-size:.8rem;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-bottom:2rem}
.ep-platforms{display:flex;gap:1rem;flex-wrap:wrap;margin-bottom:3rem}
.ep-platforms a{font-family:'Barlow Condensed',sans-serif;font-size:.78rem;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:#fff;background:var(--red);text-decoration:none;padding:.4em 1.1em;transition:opacity .15s}
.ep-platforms a:hover{opacity:.82}
.ep-platforms a.secondary{background:transparent;color:var(--muted);border:1px solid rgba(240,233,214,.2)}
.ep-platforms a.secondary:hover{color:var(--cream);border-color:rgba(240,233,214,.5)}
.ep-embed{margin-bottom:2.5rem;background:rgba(240,233,214,.04);border:1px solid var(--rule);aspect-ratio:16/9;display:flex;align-items:center;justify-content:center}
.ep-embed span{font-family:'Barlow Condensed',sans-serif;font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);opacity:.4}
.ep-desc{font-size:1.08rem;line-height:1.8;opacity:.82;margin-bottom:1rem}
.ep-gost{margin-top:2.5rem;padding-top:1.5rem;border-top:1px solid var(--rule)}
.ep-gost h3{font-family:'Bebas Neue',Impact,sans-serif;font-size:1.4rem;letter-spacing:.05em;color:var(--muted);margin-bottom:.4rem}
.ep-gost p{font-size:1rem;line-height:1.75;opacity:.75}
.back-nav{font-family:'Barlow Condensed',sans-serif;font-size:.75rem;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:var(--red);text-decoration:none;display:inline-flex;align-items:center;gap:.4rem;margin-bottom:3rem;transition:opacity .15s}
.back-nav:hover{opacity:.7}
</style>
</head>
<body>
<main>
  <div class="top-bar"><span class="label">malasola.si / podcast</span></div>
  <div class="ep-body">
    <a href="../podkast/index.html" class="back-nav">← Vse epizode</a>
    <div class="ep-eyebrow">Epizoda 001</div>
    <h1>Naslov<br><em>epizode</em></h1>
    <div class="ep-meta">Datum · Gost: Ime Priimek</div>

    <div class="ep-platforms">
      <a href="#">YouTube</a>
      <a href="#" class="secondary">Spotify</a>
      <a href="#" class="secondary">Apple Podcasts</a>
    </div>

    <div class="ep-embed">
      <span>Video embed</span>
    </div>

    <p class="ep-desc">Opis epizode — o čem smo se pogovarjali, zakaj ta gost, kaj je ključna zgodba.</p>

    <div class="ep-gost">
      <h3>Gost</h3>
      <p>Kratek bio gosta — kdo je, kaj je naredil, zakaj je tu.</p>
    </div>
  </div>
</main>
<footer>
  <span>© Mala šola rokenrola</span>
  <span><a href="../podkast/index.html" style="color:inherit;text-decoration:none">← Podcast</a></span>
</footer>
</body>
</html>
```

- [ ] **Step 3: Poveži epizodo v /podkast/**

V `podkast/index.html` odkomentiraj primer epizode in ga prilagodi za 001 (ko bo epizoda resnično posneta — zaenkrat ostane komentirano).

- [ ] **Step 4: Vizualni pregled**

Odpri `001/index.html`. Preveri:
- Eyebrow "Epizoda 001" nad naslovom
- Platform gumbi vidni
- Embed placeholder viden
- Back nav kaže na /podkast/

- [ ] **Step 5: Commit**
```bash
git add 001/index.html
git commit -m "feat: dodaj /001/ epizoda template"
```

---

## Self-Review

**Spec coverage:**
- ✅ Landing — večji CTA, zamenjaj "Zakaj" col
- ✅ /casovnica/ — že narejeno (prejšnji commit)
- ✅ /zgodovina/ — Task 2
- ✅ /podkast/ — Task 3
- ✅ /001/ template — Task 4
- ✅ Epizode na root level (ne /podkast/001/ ampak /001/)
- ✅ Stil ohranjen (landing.css base, iste fonte)

**Placeholder scan:** Nobenih TBD ali TODO v kodi. Epizoda ima placeholder tekst (primerno za template).

**Consistency:** landing.css je skupna osnova za vse nove strani. `.back-nav` in `.label` class se ponavljata — konsistentno.
