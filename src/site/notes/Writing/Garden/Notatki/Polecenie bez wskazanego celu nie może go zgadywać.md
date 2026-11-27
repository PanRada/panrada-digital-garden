---
{"dg-publish":true,"dg-path":"Notatki/Polecenie bez wskazanego celu nie może go zgadywać.md","permalink":"/notatki/polecenie-bez-wskazanego-celu-nie-moze-go-zgadywac/","noteIcon":"","created":"2026-11-27","updated":"2026-11-27","dg-note-properties":{"status":"kiełek","created":"2026-11-27","updated":"2026-11-27","zrodla":null,"medium":null}}
---



Swoje sprawy prowadzę z zespołem agentów AI. Każdy ma swój obszar, dostaje zlecenia i na koniec melduje, co zrobił. Meldunek zamyka zlecenie. To proste, dopóki meldunek wie, które zlecenie zamyka.

W listopadzie jeden z agentów wysłał meldunek w zwykłej sprawie, bez numeru zlecenia. Polecenie nie zgłosiło błędu. Zamknęło najnowsze otwarte zlecenie tego agenta, choć dotyczyło czegoś zupełnie innego i było otwarte celowo, bo czekało na moje potwierdzenie. Tego samego dnia zdarzyło się to drugi raz. [TODO: jak to wyszło na jaw (?)]

## Wygoda, która zgaduje

Ten mechanizm miał być ułatwieniem. Agent zwykle melduje o tym, nad czym właśnie pracował, a najnowsze zlecenie to najczęściej właśnie ono. Gdy numer nie padł, narzędzie brało więc najnowsze. W większości przypadków trafiało.

Kłopot w tym, że „w większości” niczego nie sygnalizuje. Gdy trafia, nikt nie widzi, że to było zgadywanie. Gdy nie trafia, nie ma komunikatu: zlecenie po prostu znika z listy otwartych. Sprawa, która czekała na decyzję, wygląda na załatwioną, a nikt jej nie załatwił.

Poprawka była prosta. Meldunek zamyka teraz tylko zlecenie, którego numer podano wprost. Bez numeru niczego nie zamyka.

## Trzy zasady

1. **Operacja, która coś zamyka albo usuwa, wymaga jawnego celu.** Brak wskazania to błąd, a nie zaproszenie do domysłu. Lepiej, żeby polecenie odmówiło, niż żeby wybrało za mnie.
2. **Wartość domyślna tylko tam, gdzie pomyłka jest tania i widoczna.** Domyślny folder na szkic albo domyślny model do streszczeń mogę zostawić, bo błąd zobaczę od razu i cofnę jednym ruchem. Domyślny cel zamknięcia nie, bo pomyłki nie widać, a jej skutek trwa.
3. **Agent nie powinien dostawać skrótów, które człowiek stosuje ostrożnie.** Człowiek pominie numer, gdy wie, że jest jedno otwarte zlecenie. Agent pominie go także wtedy, gdy otwartych jest kilka, bo nic go nie zatrzyma. To mój wniosek, nie pomiar, ale dwa przypadki jednego dnia dobrze do niego pasują.

## Ten sam błąd w innym przebraniu

To kuzyn sytuacji z [[Writing/Garden/Notatki/Pusto i nie sprawdzono to dwa różne wyniki\|Pusto i nie sprawdzono to dwa różne wyniki]]. Tam brak danych udawał czysty wynik. Tu brak wskazania udawał decyzję. Oba przypadki łączy to, o czym pisałem w [[Writing/Garden/Notatki/Automatyzacja psuje się po cichu\|Automatyzacja psuje się po cichu]]: system nie mówi, że coś poszło nie tak, więc dowiadujesz się o tym z opóźnieniem i przypadkiem.

## Pytanie dla tech leada

Przejrzyj polecenia, które mogą wywołać Twoje agenty, i znajdź te, które przy brakującym argumencie same wybierają cel. Każde takie miejsce to decyzja, której nikt nie podjął.

Narzędzie, które zgaduje za agenta, nie oszczędza pracy. Przenosi ją na człowieka, który potem szuka, co się zamknęło.
