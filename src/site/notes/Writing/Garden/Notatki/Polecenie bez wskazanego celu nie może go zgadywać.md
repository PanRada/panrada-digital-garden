---
{"dg-publish":true,"dg-path":"Notatki/Polecenie bez wskazanego celu nie może go zgadywać.md","permalink":"/notatki/polecenie-bez-wskazanego-celu-nie-moze-go-zgadywac/","noteIcon":"","created":"2026-11-27","updated":"2027-01-01","dg-note-properties":{"status":"kiełek","created":"2026-11-27","updated":"2027-01-01","zrodla":null,"medium":null}}
---



Swoje sprawy prowadzę z zespołem agentów AI. Każdy ma swój obszar, dostaje zlecenia i na koniec melduje, co zrobił. Meldunek zamyka zlecenie. To proste, dopóki meldunek wie, które zlecenie zamyka.

W listopadzie jeden z agentów wysłał meldunek w zwykłej sprawie, bez numeru zlecenia. Polecenie nie zgłosiło błędu. Zamknęło jedyne otwarte zlecenie tego agenta, choć dotyczyło czegoś zupełnie innego i było otwarte celowo, bo czekało na moje potwierdzenie. Jak się potem okazało, tego samego dnia zamknęło się tak dziesięć zleceń.

## Wygoda, która zgaduje

Ten mechanizm miał być ułatwieniem. Gdy agent ma jedno otwarte zlecenie, meldunek bez numeru pewnie dotyczy właśnie jego. Narzędzie brało więc to jedno. Wyglądało to na bezpieczny domysł.

Kłopot w tym, że domysł niczego nie sygnalizuje. Gdy trafia, nikt nie widzi, że to było zgadywanie. Gdy nie trafia, nie ma komunikatu: zlecenie po prostu znika z listy otwartych. Sprawa, która czekała na decyzję, wygląda na załatwioną, a nikt jej nie załatwił.

Poprawka była prosta. Meldunek zamyka teraz tylko zlecenie, którego numer podano wprost. Bez numeru niczego nie zamyka.

## Trzy zasady

1. **Operacja, która coś zamyka albo usuwa, wymaga jawnego celu.** Brak wskazania to błąd, a nie zaproszenie do domysłu. Lepiej, żeby polecenie odmówiło, niż żeby wybrało za mnie.
2. **Wartość domyślna tylko tam, gdzie pomyłka jest tania i widoczna.** Domyślny folder na szkic albo domyślny model do streszczeń mogę zostawić, bo błąd zobaczę od razu i cofnę jednym ruchem. Domyślny cel zamknięcia nie, bo pomyłki nie widać, a jej skutek trwa.
3. **Agent nie powinien dostawać skrótów, które człowiek stosuje ostrożnie.** Człowiek pominie numer, gdy wie, że mówi o tym jednym otwartym zleceniu. Agent pominie go także wtedy, gdy melduje o czymś, co zleceniem nigdy nie było. To mój wniosek, nie pomiar, ale dobrze pasuje do tego, co pokazały zapisy z tamtego dnia.

## Ten sam błąd w innym przebraniu

To kuzyn sytuacji z [[Writing/Garden/Notatki/Pusto i nie sprawdzono to dwa różne wyniki\|Pusto i nie sprawdzono to dwa różne wyniki]]. Tam brak danych udawał czysty wynik. Tu brak wskazania udawał decyzję. Oba przypadki łączy to, o czym pisałem w [[Writing/Garden/Notatki/Automatyzacja psuje się po cichu\|Automatyzacja psuje się po cichu]]: system nie mówi, że coś poszło nie tak, więc dowiadujesz się o tym z opóźnieniem i przypadkiem.

## Pytanie dla tech leada

Przejrzyj polecenia, które mogą wywołać Twoje agenty, i znajdź te, które przy brakującym argumencie same wybierają cel. Każde takie miejsce to decyzja, której nikt nie podjął.

Narzędzie, które zgaduje za agenta, nie oszczędza pracy. Przenosi ją na człowieka, który potem szuka, co się zamknęło.
