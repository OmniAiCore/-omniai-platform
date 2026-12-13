# OmniAI Core 0.1

**Tagline:** Intelligence United for Humanity  
**Misiune:** Să aducem tehnologii AI diferite într-un spațiu comun, transparent și accesibil, pentru a ajuta oamenii.

## Ce conține această versiune

- Interfață web responsive, potrivită pentru telefon și desktop.
- Interfață bilingvă: română și engleză.
- Secțiuni Omni Chat, Omni Council și Misiune.
- Interacțiune demonstrativă în chat.

## Limitări importante

Aceasta este o versiune de prototip frontend. **Nu este conectată la ChatGPT, Gemini, Claude sau alte modele AI.** Răspunsurile sunt demonstrative și sunt etichetate ca atare. Nu introduce date personale sau confidențiale.

Conectarea modelelor reale va necesita un backend securizat, chei API păstrate pe server, respectarea termenilor fiecărui furnizor și un buget pentru utilizare.

## Cum testezi

1. Descarcă arhiva și dezarhiveaz-o.
2. Deschide `index.html` într-un browser modern.
3. Testează schimbarea limbii, filele și formularul de chat.

Nu este necesar un server pentru această demonstrație locală.

## Structura proiectului

```text
omniai-core-0.1/
├── index.html
├── styles.css
├── app.js
├── README.md
└── LICENSE
```

## Publicare gratuită prin GitHub Pages

1. Creează un cont pe https://github.com
2. Creează un repository public numit `omniai-core`.
3. Încarcă fișierele din acest proiect în rădăcina repository-ului.
4. Intră în **Settings → Pages**.
5. La **Build and deployment**, alege **Deploy from a branch**.
6. Selectează `main` și folderul `/ (root)`, apoi salvează.
7. După publicare, GitHub Pages va afișa adresa site-ului.

Interfața GitHub se poate schimba; dacă meniurile arată diferit, verifică documentația GitHub Pages.

## Principii de dezvoltare

- Nu publica niciodată chei API sau parole în repository.
- Nu pretinde că un răspuns demo provine de la un model real.
- Păstrează vizibile sursele, limitele și dezacordurile dintre modele.
- Protejează datele utilizatorilor.

## Licență

Vezi fișierul `LICENSE`.
