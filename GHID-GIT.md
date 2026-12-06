# Ghidul meu de Git și GitHub

## 1. Ce e fiecare lucru

| Cuvânt | Ce înseamnă |
|---|---|
| **Git** | Program care ține minte toate versiunile fișierelor dintr-un folder. Poți oricând să te întorci la o versiune veche. |
| **GitHub** | Site-ul unde îți urci folderele cu Git. E ca un Google Drive pentru proiecte, plus site-uri gratuite. |
| **Repository (repo)** | Un proiect = un folder pe GitHub. Ale tale: `vrlplescan-bit.github.io` (blogul), `pian`, `fitjurnal`, `plescan-photo`... |
| **Commit** | O „salvare cu notiță”: „am adăugat articolul despre fabrică”. |
| **Push** | Trimiți salvările de pe Mac pe GitHub. |
| **Pull** | Iei de pe GitHub ce s-a schimbat (de ex. dacă ai scris ceva direct pe site). |
| **Clone** | Descarci un repo întreg pe Mac, prima dată. |
| **GitHub Pages** | GitHub face din repo un site: `vrlplescan-bit.github.io/<nume>`. |
| **Star ⭐** | „Îmi place / vreau să-l găsesc mai târziu.” |
| **Watch 👁** | Primești notificări când proiectul se schimbă. |
| **Fork** | Îți faci copia ta a proiectului altcuiva, ca să-l modifici. |

## 2. Cum public un articol pe blog — din browser (cel mai simplu)

1. Intră pe **github.com/vrlplescan-bit/vrlplescan-bit.github.io**.
2. Deschide folderul **`_posts`**.
3. Apasă **Add file → Create new file**.
4. Numele fișierului: **`2026-12-10-titlul-meu.md`** (data, liniuțe, fără diacritice, se termină în `.md`).
5. Scrie sus, exact așa:

   ```
   ---
   layout: post
   title: "Titlul articolului"
   descriere: "O propoziție despre ce e vorba."
   eticheta: "Automatizare"
   ---

   Aici scrii textul. Un rând gol = paragraf nou.

   ## Un subtitlu

   **text îngroșat**, *text înclinat*, [un link](https://exemplu.ro)
   - o listă
   - cu puncte
   ```

6. Apasă **Commit changes** → **Commit changes**.
7. Peste 1–2 minute articolul e pe **https://vrlplescan-bit.github.io**.

O poză: în folderul `assets`, **Add file → Upload files**, apoi în articol scrii `![descriere](/assets/poza.jpg)`.

## 3. Același lucru din Terminal (ca să înveți Git de-adevăratelea)

Folderul blogului pe Mac: `~/Desktop/Blog Viorel.nosync`

```bash
cd ~/Desktop/"Blog Viorel.nosync"
git pull                                   # iei ce e nou de pe GitHub
open -e _posts/2026-12-10-titlul-meu.md    # scrii articolul (sau îl faci în orice editor)
git status                                 # vezi ce s-a schimbat
git add .                                  # pregătești toate schimbările
git commit -m "Articol nou: titlul meu"    # salvezi cu o notiță
git push                                   # trimiți pe GitHub → apare pe blog
```

Alte comenzi utile:

```bash
git log --oneline        # istoria salvărilor
git diff                 # ce ai schimbat și n-ai salvat încă
git clone https://github.com/cineva/proiect.git   # descarci un proiect de pe GitHub
```

Ciornele le ții în folderul **`ciorne/`** — nu se urcă pe GitHub (e trecut în `.gitignore`). Când e gata, muți fișierul în `_posts/`.

## 4. Cum vezi ce construiesc alții (și poți folosi și tu)

- **Trending:** https://github.com/trending — cele mai urmărite proiecte de azi / săptămâna asta. Poți alege limbajul (de ex. Python).
- **Explore:** https://github.com/explore — GitHub îți recomandă proiecte după ce ți-a plăcut.
- **Topics:** https://github.com/topics/automation · https://github.com/topics/youtube · https://github.com/topics/claude-code
- **Star ⭐** pe ce îți place → le găsești toate pe https://github.com/vrlplescan-bit?tab=stars
- **Watch → Custom → Releases** → primești email doar când apare o versiune nouă a proiectului.
- **Follow** pe oameni → pe pagina ta de start (github.com) vezi ce au creat sau ce le-a plăcut.
- Pe telefon: aplicația **GitHub** (iOS/Android) îți arată notificările.

Înainte să folosești ceva găsit: uită-te la **README** (ce face și cum se instalează), la **License** (dacă ai voie să-l folosești) și la câte stele are și când a fost actualizat ultima dată.
