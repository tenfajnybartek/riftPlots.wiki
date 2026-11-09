<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tenfajnybartek/riftPlots/assets/riftplots-banner.png" alt="riftPlots — miasto z podświetlonymi granicami nieruchomości" width="100%">
</p>

<h1 align="center">Witaj w mieście riftPlots</h1>

<p align="center">
  <strong>Dokumentacja systemu miejskich nieruchomości</strong><br>
  Od pierwszej kamienicy po podatki, najem i rynek gracz–gracz.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dokumentacja-PL-00c6ff?style=flat-square" alt="Dokumentacja po polsku">
  <img src="https://img.shields.io/badge/plugin-1.0.0-0072ff?style=flat-square" alt="Wersja pluginu 1.0.0">
  <img src="https://img.shields.io/badge/docelowe_API-Paper_26.3-334155?style=flat-square" alt="Docelowe API Paper 26.3">
</p>

---

## Wybierz swoją ścieżkę

| 🏡 Gram na serwerze | 🏙️ Zarządzam miastem | 🛠️ Rozwijam plugin |
| :--- | :--- | :--- |
| [Pierwsze kroki gracza](https://github.com/tenfajnybartek/riftPlots/wiki/Poradnik-gracza) | [Instalacja](https://github.com/tenfajnybartek/riftPlots/wiki/Instalacja) | [API i integracje](https://github.com/tenfajnybartek/riftPlots/wiki/API-i-integracje) |
| [Kupowanie i komendy](https://github.com/tenfajnybartek/riftPlots/wiki/Komendy-gracza) | [Pierwsza działka w kilka minut](https://github.com/tenfajnybartek/riftPlots/wiki/Szybki-start) | [Budowanie i testy](https://github.com/tenfajnybartek/riftPlots/wiki/Rozwoj-i-testy) |
| [Podatki](https://github.com/tenfajnybartek/riftPlots/wiki/Podatki) i [wynajem](https://github.com/tenfajnybartek/riftPlots/wiki/Wynajem) | [Poradnik administratora](https://github.com/tenfajnybartek/riftPlots/wiki/Poradnik-administratora) | [Stan funkcji i ograniczenia](https://github.com/tenfajnybartek/riftPlots/wiki/Stan-funkcji) |

## Czym jest riftPlots?

Administrator buduje gotowe lokale i wydziela je zaznaczeniem WorldEdit. Każdy lokal otrzymuje granice, cenę, zasady dostępu i zapisany schemat pierwotnego stanu. Gracze mogą go kupić, wynająć albo nabyć od innego gracza. Miasto rejestruje podatki, czynsze i prowizje w swojej wewnętrznej księdze.

Działki są **przestrzenią 3D**. Dom, sklep na parterze i mieszkanie na piętrze mogą być odrębnymi nieruchomościami, jeśli ich granice oraz regiony WorldGuard nie kolidują. Plugin nie generuje świata ani automatycznej siatki parcel.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tenfajnybartek/riftPlots/assets/city-guide.png" alt="Ilustracja miasta z domami, mieszkaniami, sklepem i warsztatem oraz granicami lokali" width="100%">
  <sub>Ilustracja koncepcyjna. Nie jest zrzutem ekranu z serwera ani wizualizacją granic w grze.</sub>
</p>

## Co znajdziesz w wiki?

| Temat | Rozdziały |
| :--- | :--- |
| Rozpoczęcie pracy | [Instalacja](https://github.com/tenfajnybartek/riftPlots/wiki/Instalacja), [szybki start](https://github.com/tenfajnybartek/riftPlots/wiki/Szybki-start), [poradnik gracza](https://github.com/tenfajnybartek/riftPlots/wiki/Poradnik-gracza), [poradnik administratora](https://github.com/tenfajnybartek/riftPlots/wiki/Poradnik-administratora) |
| Nieruchomości i gospodarka | [Podatki](https://github.com/tenfajnybartek/riftPlots/wiki/Podatki), [wynajem](https://github.com/tenfajnybartek/riftPlots/wiki/Wynajem), [transfery](https://github.com/tenfajnybartek/riftPlots/wiki/Transfery), [aukcje](https://github.com/tenfajnybartek/riftPlots/wiki/Aukcje), [budżet i audyt](https://github.com/tenfajnybartek/riftPlots/wiki/Budzet-i-audyt) |
| Organizacja miasta | [Typy i dzielnice](https://github.com/tenfajnybartek/riftPlots/wiki/Dzielnice-i-typy), [ochrona](https://github.com/tenfajnybartek/riftPlots/wiki/Ochrona-terenu), [schematy i reset](https://github.com/tenfajnybartek/riftPlots/wiki/Schematy-i-reset), [tabliczki](https://github.com/tenfajnybartek/riftPlots/wiki/Tabliczki), [teleportacja](https://github.com/tenfajnybartek/riftPlots/wiki/Teleportacja) |
| Obsługa serwera | [Konfiguracja](https://github.com/tenfajnybartek/riftPlots/wiki/Konfiguracja), [magazyny danych](https://github.com/tenfajnybartek/riftPlots/wiki/Magazyny-danych), [migracja i kopie](https://github.com/tenfajnybartek/riftPlots/wiki/Migracja-i-kopie-zapasowe) |
| Pomoc i rozwój | [Rozwiązywanie problemów](https://github.com/tenfajnybartek/riftPlots/wiki/Rozwiazywanie-problemow), [FAQ](https://github.com/tenfajnybartek/riftPlots/wiki/FAQ), [API](https://github.com/tenfajnybartek/riftPlots/wiki/API-i-integracje), [testy](https://github.com/tenfajnybartek/riftPlots/wiki/Rozwoj-i-testy) |

## Najważniejsze zasady

> **Własność i najem to różne rzeczy.** Najemca może korzystać z lokalu zgodnie z umową, ale nie staje się jego właścicielem.

> **`trust` nie nadaje domyślnie budowania.** Zwykły współużytkownik otrzymuje interakcje, drzwi i pojemniki. Więcej w [poradniku gracza](https://github.com/tenfajnybartek/riftPlots/wiki/Poradnik-gracza).

> **Typ nie ustawia automatycznie ceny.** Po przypisaniu typu ustal cenę, podatek i okres osobnymi komendami. Aktualne zachowanie opisuje [rozdział o typach](https://github.com/tenfajnybartek/riftPlots/wiki/Dzielnice-i-typy).

## Wersja dokumentacji

Wiki opisuje implementację **riftPlots 1.0.0** po przeglądzie kodu z 9–10 listopada 2026 r. Docelowe API projektu to Paper 26.3 i Java 25. Wersje zależności oraz zakres testów znajdują się w [instalacji](https://github.com/tenfajnybartek/riftPlots/wiki/Instalacja) i [rozdziale dla programistów](https://github.com/tenfajnybartek/riftPlots/wiki/Rozwoj-i-testy).

Zacznij od [szybkiego startu](https://github.com/tenfajnybartek/riftPlots/wiki/Szybki-start), a jeśli coś nie działa — od [diagnozy problemów](https://github.com/tenfajnybartek/riftPlots/wiki/Rozwiazywanie-problemow).
