---
{"dg-publish":true,"dg-path":"Notatki/Awaria usługi to nie błąd zadania.md","permalink":"/notatki/awaria-uslugi-to-nie-blad-zadania/","noteIcon":"","created":"2027-01-01","updated":"2027-01-01","dg-note-properties":{"status":"kiełek","created":"2027-01-01","updated":"2027-01-01","zrodla":null,"medium":null}}
---

W drugi dzień świąt przegląd aplikacji w wersji testowej pokazał, że jedna z jej funkcji stoi od 22 grudnia. Model AI czyta tam krótkie teksty i dopisuje do nich oznaczenia. Wcześniej przybywało ich od 10 do 21 dziennie. Od 22 grudnia, przy 102 nowych tekstach, nie przybyło ani jedno.

Przyczyna była prosta: na koncie usługi AI skończył się miesięczny limit wydatków. Limit zadziałał tak, jak powinien. Źle zachował się mój kod.

## Trzy próby w pół godziny

Każdy tekst miał trzy próby, po jednej co dziesięć minut. To rozsądne zabezpieczenie: tekst, z którym model sobie nie radzi, nie powinien wracać w nieskończoność.

Tyle że kod liczył każdy błąd tak samo. Usługa odmawiała, a próbę tracił tekst. Po około 30 minutach wypadał z kolejki na stałe. Gdyby dostęp wrócił następnego dnia, te teksty i tak by na tym nie skorzystały. Chwilowa awaria zamieniała się w trwałą stratę.

Pomylić się było łatwo. Według [dokumentacji Claude API](https://platform.claude.com/docs/en/api/errors) kod 400 oznacza problem z formatem albo treścią zapytania. Ten sam kod wraca jednak także wtedy, gdy skończy się limit wydatków ustawiony przez właściciela konta. Jeden numer, dwie różne winy.

## Trzy zasady

1. **Próbę zużywa tylko błąd samego zadania.** Limit, zły klucz, sieć i awaria serwera zostawiają tekst w kolejce. Niepoprawna odpowiedź modelu dla konkretnego tekstu zabiera mu próbę. Limit wydatków kod rozpoznaje po treści komunikatu, bo sam numer 400 go nie odróżnia.
2. **Gdy kod błędu nie wystarcza, patrzę na sąsiadów.** Jeśli jedno zapytanie odpada, a inne w tym samym przebiegu przechodzi, winny jest tekst. Jeśli odpadają wszystkie, zepsuło się coś wspólnego. Pojedynczego tekstu nie ma z czym porównać, więc on próbę nadal traci.
3. **Awaria wspólna daje jeden sygnał.** Kontrola co dziesięć minut wysyła jedno powiadomienie na awarię i jedno po powrocie, a nie osobne dla każdego tekstu.

## Czego poprawka nie naprawiła

Poprawka weszła tego samego dnia, a próby zostały przywrócone. Dwa dni później na powrót usługi czekało 131 tekstów. Funkcja patrzy jednak tylko siedem dni wstecz, więc około stu z nich miało wypaść z tego okna przed odnowieniem limitu. Kolejka przetrwała awarię, ale część pracy straciła termin.

Została też druga strona tej samej pomyłki. Tekst, który zawsze przekracza limit czasu, wygląda po poprawce jak awaria usługi i wraca co dziesięć minut, aż minie siedem dni. Potrzebuje osobnego licznika, a ta poprawka go nie dodała.

Limitu nie podniosłem, więc aplikacja musi umieć na niego poczekać. To, że przez cztery dni nikt o tym nie wiedział, to już historia z notatki [[Writing/Garden/Notatki/Automatyzacja psuje się po cichu\|Automatyzacja psuje się po cichu]].

## Pytanie dla tech leada

Znajdź w swoim systemie licznik prób przy wywołaniu modelu i zapytaj, co się z nim stanie, gdy dostawca odmówi wszystkim przez cały dzień. Jeśli zadania po prostu się skończą, awaria dostawcy skasuje Ci kolejkę.

Ponawianie chroni przed chwilowym błędem. Przed długą awarią chroni dopiero wiedza, czyj to błąd.
