---
{"dg-publish":true,"dg-path":"Notatki/Scalone nie znaczy wdrożone.md","permalink":"/notatki/scalone-nie-znaczy-wdrozone/","noteIcon":"","created":"2026-12-18","updated":"2026-12-18","dg-note-properties":{"status":"kiełek","created":"2026-12-18","updated":"2026-12-18","zrodla":null,"medium":null}}
---

W połowie grudnia Next.js dostał kolejne poprawki bezpieczeństwa: pięć o wysokiej wadze, trzy o średniej. Łatka weszła do siedmiu moich projektów. Zatwierdziłem ją rano jedną decyzją, dla wszystkich naraz.

Sześć projektów przeszło gładko, jeden po ponowieniu, bo przy budowaniu na chwilę nie dało się pobrać czcionek. W siódmym build produkcji się nie udał. Brakowało adresu bazy danych: zmienna była ustawiona tylko dla środowiska podglądu. Usterka starsza niż łatka. Łatka ją tylko odsłoniła, bo wymusiła nowy build.

Poprawka była scalona, testy zielone, zadanie wyglądało na zamknięte. A produkcja do następnego ranka działała na wersji z podatnościami, aż dodałem zmienną i wdrożenie poszło jeszcze raz.

## Rozjazd w drugą stronę

Dwa dni później w innym projekcie scalałem cztery gałęzie do głównej. Okazało się, że panel, baza i aplikacja testowa miały ten kod, zanim trafił do głównej gałęzi. Produkcja była przed repozytorium. Za to dwie funkcje w chmurze były za nim: działały bez filtra, który kod w repozytorium już miał. Wpis przeznaczony tylko do jednego miejsca mógł na chwilę trafić na ogólną listę. Wdrożyłem je ponownie.

W pierwszym projekcie produkcja była za główną gałęzią. W drugim jednocześnie przed nią i za nią. W żadnym główna gałąź nie mówiła prawdy o tym, co działa.

## Trzy zasady

1. **Dowód wdrożenia pochodzi z produkcji, nie z repozytorium.** Scalenie i zielone testy mówią, że kod jest gotowy. Że działa, mówi dopiero odpowiedź działającego adresu, wersja na produkcji albo log po wdrożeniu. Przy limicie zapytań sprawdziłem na produkcji, że jedenaste zapytanie dostaje odmowę, i przejrzałem logi z dziesięciu minut po wdrożeniu.
2. **Decyzja zbiorcza, odbiór osobny.** Jedną decyzją mogę zatwierdzić łatkę dla siedmiu projektów. Odbieram każdy osobno, bo każdy psuje się na swój sposób: tu czcionki, tam zmienna ustawiona tylko dla podglądu.
3. **Każdy element ma swoją wersję.** Aplikacja, baza i funkcje w chmurze wdrażają się osobno. Główna gałąź opisuje, co powinno działać, a nie co działa. Sprawdzam każdy element, który wdrożenie miało zmienić.

## Łatka, która nie doszła

Najbardziej uczy mnie tu kolejność zdarzeń. Przy pilnej łatce cała uwaga idzie w to, co do niej wpuścić. Pisałem o tym w [[Writing/Garden/Notatki/Łatka bezpieczeństwa nie potrzebuje najnowszych wersji\|Łatka bezpieczeństwa nie potrzebuje najnowszych wersji]]. Tym razem wersje były w porządku, a łatka i tak nie dotarła tam, gdzie była potrzebna. Błąd był, tylko nie tam, gdzie widać zielony PR, a w wyniku wdrożenia. Gdyby nikt tam nie zajrzał, zostałaby cisza, o której pisałem w [[Writing/Garden/Notatki/Automatyzacja psuje się po cichu\|Automatyzacja psuje się po cichu]].

## Pytanie dla CTO

Gdy zespół melduje „łatka wdrożona”, zapytaj, skąd to wie. Jeśli odpowiedź brzmi „PR scalony”, to wiadomość o kodzie, nie o produkcji.

Scalenie to obietnica. Wdrożenie to fakt, który sprawdzam tam, gdzie działa.
