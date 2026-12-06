---
layout: post
date: 2026-12-06 12:00:00 +0100
title: "Fabrica mea de clipuri care merge singură"
descriere: "Cum am făcut ca toate conturile mele de YouTube, TikTok, Instagram și Facebook să primească clipuri noi în fiecare zi, fără să apăs eu pe nimic."
eticheta: "Automatizare"
---

Acum câteva luni făceam fiecare clip de mână: scriam textul, făceam vocea, căutam poze, montam, urcam pe fiecare platformă. Un clip îmi lua o seară. Acum am o „fabrică” care face asta singură, de patru ori pe zi, cât timp Mac-ul e pornit.

Nu sunt programator. Am construit-o vorbind cu un asistent AI (Claude), pas cu pas, și am învățat din mers.

## Ce face, pe scurt

<svg viewBox="0 0 700 150" role="img" aria-label="Ciclul fabricii: inventar, scor, plan, producție, programare, înapoi la inventar" style="font-family:Inter,sans-serif">
  <defs><marker id="s" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#a0522d"/></marker></defs>
  <g font-size="14" text-anchor="middle">
    <rect x="5"   y="40" width="115" height="54" rx="10" fill="#fffaf2" stroke="#ddd2bf"/><text x="62"  y="64" font-weight="600">Inventar</text><text x="62"  y="82" fill="#6d6256" font-size="12">cifre + comentarii</text>
    <rect x="150" y="40" width="115" height="54" rx="10" fill="#fffaf2" stroke="#ddd2bf"/><text x="207" y="64" font-weight="600">Scor</text><text x="207" y="82" fill="#6d6256" font-size="12">ce a mers</text>
    <rect x="295" y="40" width="115" height="54" rx="10" fill="#fffaf2" stroke="#ddd2bf"/><text x="352" y="64" font-weight="600">Plan</text><text x="352" y="82" fill="#6d6256" font-size="12">ce fac azi</text>
    <rect x="440" y="40" width="115" height="54" rx="10" fill="#fffaf2" stroke="#ddd2bf"/><text x="497" y="64" font-weight="600">Producție</text><text x="497" y="82" fill="#6d6256" font-size="12">text, voce, montaj</text>
    <rect x="585" y="40" width="110" height="54" rx="10" fill="#a0522d"/><text x="640" y="64" font-weight="600" fill="#f6f1e7">Programare</text><text x="640" y="82" fill="#f6f1e7" font-size="12">pe toate conturile</text>
  </g>
  <g stroke="#a0522d" stroke-width="2" fill="none" marker-end="url(#s)">
    <path d="M120 67 H146"/><path d="M265 67 H291"/><path d="M410 67 H436"/><path d="M555 67 H581"/>
    <path d="M640 94 V128 H62 V98"/>
  </g>
</svg>

1. **Inventar** — dimineața se uită pe toate conturile: vizualizări, aprecieri, comentarii, abonați.
2. **Scor** — compară fiecare clip cu un clip obișnuit de pe același cont. 1,0 înseamnă „normal”.
3. **Plan** — seriile care merg bine se fac mai des, cele slabe mai rar, iar cele care nu merg deloc intră pe pauză.
4. **Producție** — scrie textul, face vocile, pozele și montajul, verifică rezultatul.
5. **Programare** — urcă și programează clipul pe YouTube, TikTok, Instagram și Facebook, la ora potrivită pentru fiecare cont.

## Regula „ce merge se face mai des”

| Scorul seriei | Ce se întâmplă |
|---|---|
| peste 1,5 | prioritar — de două ori mai des |
| 0,8 – 1,5 | normal |
| 0,4 – 0,8 | mai rar |
| sub 0,4 (după 4 clipuri) | pauză; după 14 zile primește un clip de probă |

În plus, la fiecare al cincilea clip încearcă ceva nou, iar dacă cineva cere în comentarii un subiect („fă și despre Artemis”), ăla se face primul.

## Seriile de acum

- **Mituri și zodii** — povești din mitologie și horoscop, de trei ori pe zi. Cea mai bună serie.
- **Nea Turbo și Coana Tanța** — un moș șmecher și nevastă-sa: istorie, bârfa săptămânii, „cum a apărut X”.
- **Povești istorice** cu poze reale și grafice făcute din cod.
- **General Knowledge Daily** — în engleză, cu formate diferite: ecran împărțit, grafice, personaje de lut.
- **Lecții de germană**, de la A1 spre B1.

## Cu ce e făcută

- **Claude Code** — „creierul”: sarcini programate care pornesc singure la 09:30, 14:30, 18:30 și 21:30 și urmează un ghid scris.
- **Python** — calculează scorurile, face planul, montează clipurile și desenează graficele.
- **Gemini** — pozele personajelor; vocile vin din ElevenLabs și Gemini.
- **API-urile YouTube și Meta** — pentru programare; unde nu se poate programa (Instagram), fabrica publică la ora din plan.

## Ce am învățat

- **Un ghid scris bate orice memorie.** Toate regulile stau într-un fișier pe care fiecare rulare îl citește de la zero.
- **Cifrele decid, nu eu.** Unele serii la care țineam n-au mers; acum stau pe pauză și nu mai consumă timp.
- **Pe fiecare cont, separat.** Același clip poate merge pe TikTok și să cadă pe YouTube.

În articolele următoare intru în detalii: cum se face vocea, cum se montează un clip din cod și cum am legat platformele.
