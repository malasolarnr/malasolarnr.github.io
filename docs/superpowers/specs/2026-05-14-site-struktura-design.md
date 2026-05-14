# Mala šola rokenrola — Site struktura

**Datum:** 2026-05-14  
**Avtor:** Davorin Pavlica  
**Status:** Approved

---

## URL struktura

```
/                  → Landing page (podkast manifest + CTA)
/casovnica/        → Časovnica slovenskega rocka (že obstaja)
/zgodovina/        → Zgodba slovenskega rocka (narativni esej)
/podkast/          → Podcast landing — seznam epizod
/001/              → Epizoda 001 (statična, linki na platforme)
/002/              → Epizoda 002
...
```

## Landing page (`/index.html`)

**Ostane:** vinyl animacija, Bebas Neue tipografija, manifest "O čem" sekcija.

**Spremembe:**
- CTA gumb → `/casovnica/` — narediti VEČJI, bolj dominanten
- "Zakaj" sekcija (tekst o 60 letih zgodb) → premakne v `/zgodovina/`, na landingu postane CTA link → `/zgodovina/`
- Stil: ohrani osnovo, malo "spimpa" spacing in tipografske poudarke

## `/casovnica/` (že obstaja)

**Narejeno:**
- Preimenovana iz `kronologija/`
- Member layout: 3/4 vsebina + 1/4 člani, desno poravnano, en pod drugim
- Nota kontrast: `var(--surface2)` ozadje namesto rdečega tinta
- "Dodaj informacije" gumb → `mailto:mala@zvpl.com`

**Ostane:** sidebar navigacija, decade accordion, scroll spy, tema toggle.

## `/zgodovina/` (novo)

Narativna stran — bolj berljiv tekst, manj tabel.  
Gradi se iz `casovnica.md` in `_sources/` virov.  
Sekcije po desetletjih, prozno opisane.

## `/podkast/` (novo)

Landing za podcast.  
Seznam epizod z linki.  
Epizode statično na root: `/001/`, `/002/`, itd.

Vsaka epizoda: naslov, gost, datum, opis + linki (Spotify, Apple Podcasts, YouTube).  
Stil: podobno "Opravičujemo se" — enostavno, funkcionalno.

## Workflow dodajanja virov

Tipi virov:
- Linki na strani (Wiki, spletne strani)
- Kopirani teksti
- Slike iz člankov
- Zvočni zapisi (transkripcija)
- Mešano

Proces: vir se pasta v klepet → Claude shrani v `_sources/VIRA-xx_naziv.md` → posodobi `casovnica.md` → regenerira `casovnica/index.html`.

## Stil

**Ne menjamo** osnove: Bebas Neue + EB Garamond + Barlow Condensed, dark/light tema, CSS custom properties.  
Manjše izboljšave spacing-a in tipografskih poudarkov na landingu.
