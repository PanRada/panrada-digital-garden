---
{"dg-publish":true,"dg-path":"Notatki/97% tokenów agenta to wczytywanie pamięci.md","permalink":"/notatki/97-tokenow-agenta-to-wczytywanie-pamieci/","noteIcon":"","created":"2026-12-11","updated":"2026-12-11","dg-note-properties":{"status":"kiełek","created":"2026-12-11","updated":"2026-12-11","zrodla":null,"medium":null}}
---

Pod koniec listopada zmierzyłem, na co idą tokeny moich agentów AI. Jeden tydzień, 4,4 miliarda tokenów. Z tego 97% to odczyt z pamięci podręcznej, czyli ponowne wczytanie rozmowy, którą agent już zna. Odpowiedzi modelu: 0,4%.

Agent przy każdym kroku czyta od nowa wszystko, co do tej pory się wydarzyło. W długiej sesji to setki tysięcy tokenów na jedno wywołanie, nawet gdy samo zadanie zajmuje jedno zdanie. Najdroższe są więc nie trudne zadania, tylko długie rozmowy.

## 97% tokenów to nie 97% kosztu

Odczyt z pamięci podręcznej jest tani: według wag z mojego pomiaru kosztuje dziesiątą część zwykłego wejścia. Gdy przeliczyłem tokeny tymi wagami, odczyt dał około 63% szacowanego kosztu, a cały kontekst razem z zapisem do pamięci około 87%. To moje wyliczenie, nie faktura, ale kierunek jest jasny: płacę głównie za to, że agent pamięta, a nie za to, że pracuje.

Dlatego wprowadziłem zasadę: po zamkniętym etapie albo po około 600 wywołaniach agent zapisuje stan w plikach i zaczyna świeżą sesję.

## Tydzień później: połowa tokenów

Następny pomiar pokazał 2,1 miliarda tokenów. Spadek o ponad połowę. Wyglądało na sukces, dopóki nie podzieliłem tego przez pracę. Liczba wywołań też spadła prawie o połowę. Na jedno wywołanie wyszło 201 tysięcy tokenów zamiast 226, czyli o 11% mniej.

Większość spadku to po prostu mniej pracy. W tym samym tygodniu część zadań przeszła też na tańszy model. A największa sesja w obu pomiarach była tą samą rozmową, która nie została odświeżona i w drugim tygodniu zrobiła 944 wywołania. O ponad połowę więcej, niż pozwala mój własny próg.

## Trzy zasady

1. **Licz na jednostkę pracy, nie na tydzień.** Suma tokenów spada, gdy zespół mniej robi. Dopiero tokeny na wywołanie mówią, czy zmiana coś dała.
2. **Zmieniaj jedną rzecz naraz.** Gdy w tym samym tygodniu zmienia się zasada sesji i podział modeli, nie wiem, która zmiana zadziałała. Więcej o podziale modeli pisałem w [[Writing/Garden/Notatki/Model według rodzaju pracy\|Model według rodzaju pracy]].
3. **Zasada bez pilnowania to życzenie.** Próg 600 wywołań był zapisany, a największa sesja i tak go przekroczyła.

## Pytanie dla CTO

Jeśli Twój raport kosztów AI spadł w tym miesiącu, sprawdź, czy spadł koszt jednego zadania, czy liczba zadań. To dwie różne wiadomości dla zarządu.

Agent płaci głównie za pamięć. Oszczędzam dopiero wtedy, gdy mniej pamięta na każdy krok, a nie wtedy, gdy mniej robi.
