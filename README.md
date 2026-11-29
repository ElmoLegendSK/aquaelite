# AquaElite – Demo web vstupeniek 🌊

Luxusný aquapark s QR systémom vstupeniek.

## Čo je pripravené

- **index.html** – úvodná stránka s logom a typmi vstupeniek (BASIC / VIP / FAMILY)
- **check.html** – stránka kontroly QR kódu  
  - zelené **VSTUP POVOLENÝ**  
  - červené **VSTUP ZAMIETNUTÝ**
- **tickets.html** – 50 unikátnych demo QR lístkov (pripravené na tlač)
- **style.css** – moderný dizajn

### 50 demo lístkov
- 20 × BASIC (`AE-B-001` až `AE-B-020`)
- 15 × VIP (`AE-V-001` až `AE-V-015`)
- 15 × FAMILY (`AE-F-001` až `AE-F-015`)

## Ako to funguje (demo)

1. Otvoríte `tickets.html` a naskenujete QR kód telefónom.
2. Telefón otvorí `check.html?code=AE-xxx`.
3. Stránka overí kód a zobrazí výsledok.
4. Použitý lístok sa uloží do `localStorage` prehliadača (len na tomto zariadení).

> **Dôležité:** Toto je **demo**. Jednorazové overenie na všetkých zariadeniach a recepciách potrebuje databázu (Firebase, Supabase, alebo vlastný backend). To nastavíme neskôr.

## Zverejnenie zadarmo na GitHub Pages

1. Vytvorte účet na [GitHub.com](https://github.com) (ak ešte nemáte).
2. Vytvorte **nový repozitár** s názvom napr. `aquaelite` (alebo `aquaelite.github.io`).
3. Nahrajte všetky súbory z tohto priečinka (`index.html`, `check.html`, `tickets.html`, `style.css`, `README.md`).
4. V nastaveniach repozitára → **Pages** → Source: **Deploy from a branch** → branch `main` → folder `/ (root)`.
5. Po 1–2 minútach bude web dostupný na adrese:
   - `https://VASE-UZIVATELSKE-MENO.github.io/aquaelite/`
   - alebo `https://aquaelite.github.io/` (ak ste vytvorili repo s týmto názvom a ste vlastník).

### Dôležité po zverejnení
Po tom, ako bude web online, otvorte `tickets.html` a **vytlačte** QR lístky znova (alebo ich vygenerujte).  
QR kódy automaticky použijú správnu adresu vášho webu.

## Testovanie lokálne

Jednoducho otvorte `index.html` v prehliadači.  
QR kódy budú fungovať až keď bude stránka dostupná cez HTTP(S) (nie `file://`).

## Ďalšie kroky (neskôr)

- Vlastná doména `.sk` (voliteľné)
- Databáza pre skutočné jednorazové overenie (s pomocou rodiča)
- Online predaj vstupeniek
- Administrácia (zoznam použitých lístkov)

---

**AquaElite** 🌊💎  
Demo verzia pripravená zadarmo.
