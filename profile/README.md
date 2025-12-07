# HackNation25 – Inteligentny przewodnik po Bydgoszczy


## O projekcie

### Film demo [YouTube](https://youtube.com/shorts/KCpQbbl4B1s)

Naszym celem jest stworzenie inteligentnego, intuicyjnego przewodnika po Bydgoszczy, który pozwala odkrywać miasto w sposób spersonalizowany i angażujący.

Aplikacja webowa łączy:

- **algorytm rekomendacji** – podpowiada kolejne miejsca dopasowane do zainteresowań i tempa zwiedzania użytkownika  
- **interfejs oparty na mechanice „swipe”** – znanej z popularnych aplikacji mobilnych  
- **interaktywną mapę** – do podglądu wybranych punktów i tras

Dzięki temu użytkownik może w prosty sposób budować **własne trasy spacerowe** po Bydgoszczy.

---

## Funkcjonalności

- **Spersonalizowane rekomendacje miejsc** na podstawie interakcji użytkownika (polubienia / odrzucenia propozycji).
- **Tworzenie tras spacerowych** dopasowanych do:
  - indywidualnych zainteresowań,
  - preferencji tematycznych,
  - tempa zwiedzania.
- **Interaktywna mapa** z zaznaczonymi punktami:
  - miejsca pamięci,
  - murale,
  - parki,
  - kamienice,
  - inne elementy przestrzeni miejskiej.
- Możliwość odkrywania zarówno **najbardziej znanych**, jak i **mniej oczywistych** miejsc na mapie miasta.
- Dostępność dla różnych grup odbiorców:
  - **turyści** – szybkie przygotowanie planu zwiedzania,
  - **mieszkańcy** – poznawanie nowych miejsc,
  - **młodzież** – interakcja z miastem w formie zbliżonej do popularnych aplikacji mobilnych.

---

## Gotowość do wdrożenia

Projekt jest **funkcjonalnie gotowy do wdrożenia**.  
Do uruchomienia w środowisku produkcyjnym wymagane jest głównie:

- przygotowanie i konfiguracja środowiska produkcyjnego,
- zarządzanie dostępem do API,
- rozdzielenie ról użytkowników.

W dłuższej perspektywie rozwiązanie może stać się:

- **stałym, cyfrowym przewodnikiem po Bydgoszczy**,  
- narzędziem wspierającym:
  - turystykę,
  - edukację,
  - promocję kultury,
  - codzienną eksplorację miasta,  

rozwijanym we współpracy z **lokalnymi instytucjami i administracją**.

---

## Architektura i repozytoria

Projekt składa się z dwóch głównych części:

### Frontend

- Technologia: **React + TypeScript**
- Odpowiada za:
  - interfejs użytkownika (swipe, mapa, widoki tras),
  - obsługę interakcji (wybór kategorii, polubienia/odrzucenia miejsc),
  - komunikację z API.

Repozytorium frontendu:  
👉 https://github.com/HackNation25/front-app

### Backend (API)

- Technologia: **Nest.js**
- Odpowiada za:
  - udostępnianie API dla frontendu,
  - przechowywanie i obsługę bazy atrakcji,
  - logikę algorytmu rekomendacji opartą o interakcje użytkownika,
  - zarządzanie profilami użytkowników i ich preferencjami.

Repozytorium backendu:  
👉 https://github.com/HackNation25/back-api

### Ogólna architektura

```mermaid
flowchart LR
  user["User"]
  browser["Browser"]
  frontend["Frontend (React + TypeScript)"]
  backend["Backend (Nest.js API)"]
  db["Database"]
  cdn["Static hosting (frontend)"]
  tiles["Map tiles server"]
  gmaps["Google Maps"]

  user --> browser
  browser --> cdn
  cdn --> frontend

  frontend --> backend
  backend --> db

  frontend --> tiles
  frontend --> gmaps
```

---

## Zespół

Projekt stworzony przez:

- **Mateusz Marcinkowski**  
  Discord: `matevsz2137`  
  E-mail: `mateuszmarcinkowski44@gmail.com`

- **Norbert Kulus**  
  Discord: `42zeroo`  
  E-mail: `norbert.kuluss@gmail.com`

- **Maciej Malik**  
  Discord: `coredumped7893`  
  E-mail: `poczta@maciekmalik.pl`

- **Bartosz Solka**  
  Discord: `soli1313`  
  E-mail: `bartosz.solka@gmail.com`
