---
{"dg-publish":true,"dg-path":"Notatki/Zdanie w ofercie to wymaganie dla kodu.md","permalink":"/notatki/zdanie-w-ofercie-to-wymaganie-dla-kodu/","noteIcon":"","created":"2026-12-04","updated":"2026-12-04","dg-note-properties":{"status":"kiełek","created":"2026-12-04","updated":"2026-12-04","zrodla":null,"medium":null}}
---

Przy pracy nad ofertą jednego z moich produktów padło zdanie o tym, jakie dane program bierze od użytkownika. Krótkie i uspokajające: tylko tyle, ile potrzeba. Zanim trafiło do klienta, agent, który pracuje nad ofertą, oddał je do sprawdzenia agentowi, który prowadzi u mnie kod. Zdanie po zdaniu, w kodzie.

Werdykt brzmiał: częściowo. Część obietnicy się zgadzała. Reszta nie: program zbierał więcej, niż mówiło zdanie, i trzymał to dłużej, niż było trzeba. Także wtedy, gdy wynik został odrzucony albo coś poszło nie tak.

## Dwa wyjścia, jedna decyzja

Rozjazd między ofertą a kodem da się zamknąć na dwa sposoby. Można zmienić zdanie, i agent od razu podał uczciwszą wersję. Można zmienić kod tak, żeby zdanie stało się prawdą.

Wybrałem kod. Zmiana była mała: surowe dane znikają w chwili, gdy program kończy z nimi pracę, przy każdym wyniku. Sukces, odrzucenie, błąd, przerwanie. Poprawka weszła tego samego popołudnia i przeszła dwie próby na zbudowanym programie.

Najciekawsze jest to, gdzie siedziała luka. Dane zostawały za długo nie tylko po udanym przebiegu, ale też na ścieżkach, o których nikt nie myśli, pisząc ofertę: odrzucenie, błąd, przerwanie.

## Trzy zasady

1. **Zdanie w ofercie to wymaganie, a nie opis.** Jeśli obiecuje coś o danych albo bezpieczeństwie, ktoś musi wskazać miejsce w kodzie, które tego pilnuje. Bez tego to tylko ładne zdanie.
2. **Sprawdzaj wszystkie zakończenia, nie tylko sukces.** Obietnica „kasujemy” musi działać przy odrzuceniu, błędzie i przerwaniu. Gwarancja, która znika na ścieżce błędu, to ten sam problem, o którym pisałem w [[Writing/Garden/Notatki/Bezpiecznik, który przy awarii przepuszcza, nie jest bezpiecznikiem\|Bezpiecznik, który przy awarii przepuszcza, nie jest bezpiecznikiem]].
3. **Rozjazd to decyzja biznesowa, nie poprawka w tekście.** Rola CTO polega tu na tym, żeby pokazać oba wyjścia z kosztem: zmiana zdania jest darmowa, ale osłabia ofertę; zmiana kodu kosztuje, ale daje obietnicę, której można bronić.

## Kto pisze ofertę, a kto ją podpisuje

Ofertę zwykle piszą ludzie od sprzedaży albo marketingu, coraz częściej z pomocą AI. Zdania o prywatności i bezpieczeństwie brzmią w niej najlepiej, bo właśnie tego klient chce usłyszeć. A to są dokładnie te zdania, których autor tekstu nie potrafi sprawdzić sam.

Po tej sprawie chcę trzymać prostą kolejność: zdanie o danych idzie do kodu, zanim pójdzie do klienta. Agent czyta kod, daje werdykt do każdego zdania i wskazuje plik. Ja decyduję, czy poprawiamy tekst, czy program.

## Pytanie dla CTO

Weź swoją stronę ofertową i zaznacz każde zdanie o danych użytkowników. Przy ilu z nich umiesz wskazać miejsce w kodzie, które tę obietnicę spełnia, także wtedy, gdy coś pójdzie nie tak?

Oferta mówi, co obiecujesz. Kod mówi, co naprawdę robisz. Dobrze, gdy przed wysyłką ktoś przeczyta oba.
