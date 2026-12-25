---
{"dg-publish":true,"dg-path":"Notatki/Kliknięta zgoda to nie kontrola.md","permalink":"/notatki/kliknieta-zgoda-to-nie-kontrola/","noteIcon":"","dg-note-properties":{"status":"kiełek","created":"2026-12-25","updated":"2026-12-25","zrodla":["[[Development/Vault/Hooki i deny rules w Claude Code]]"],"medium":null}}
---

W połowie grudnia jedną decyzją zatwierdziłem łatkę bezpieczeństwa w siedmiu projektach. W sześciu weszła na produkcję. W siódmym build się nie udał, bo brakowało jednej zmiennej, i do następnego ranka działała tam stara wersja. Moja zgoda tego nie wychwyciła. Nie mogła, bo zgodziłem się na zamiar, a nie na wynik.

Z agentami AI jest podobnie. Agent pyta, czy może wykonać polecenie, człowiek klika „tak” i wszyscy są spokojni, bo człowiek jest w pętli. Pytanie, co on w niej robi.

## Ile wyłapuje człowiek

W sierpniu Anthropic, twórca Claude Code, opublikował [badanie](https://claude.com/resources/articles/auto-mode-default-in-claude-code) z udziałem 1053 opłaconych testerów. W trakcie sesji jedną prośbę o zgodę podmieniano na wyraźnie groźne polecenie. Zauważyło je około 14% osób. Tryb automatyczny, w którym polecenia ocenia osobny klasyfikator, zablokował 89% tych samych poleceń.

Jeszcze ciekawsze jest to, co działo się z czasem. Na początku sesji ludzie zatrzymywali około 17% groźnych poleceń. Po co najmniej 50 prośbach o zgodę już tylko około 5%.

To dane producenta o jego własnym narzędziu, a testerzy nie pracowali na swoim kodzie. Lydia Hallie, która opisuje ten wynik w [poradniku o Claude Code](https://claude.dev/blog/rethinking-claude-code-best-practices/), zastrzega też, że liczby nie mówią, jak często takie polecenie trafia się w zwykłej sesji. A zmiany w infrastrukturze produkcyjnej nadal radzi oglądać samemu.

Nie wyciągam z tego wniosku, że człowiek jest zbędny. Wyciągam inny: uwaga się zużywa, a przycisk „zgadzam się” działa tak samo z uwagą i bez niej.

## Trzy zasady

1. **Pytaj rzadko.** Każda prośba o zgodę zużywa uwagę, której może zabraknąć przy następnej. Mój bezpiecznik na operacje w bazie zatrzymuje kasowanie tabel, ale codzienne kroki migracji przepuszcza. Opisałem go w [[Writing/Garden/Notatki/Bezpiecznik, który przy awarii przepuszcza, nie jest bezpiecznikiem\|Bezpiecznik, który przy awarii przepuszcza, nie jest bezpiecznikiem]].
2. **Zgoda na groźną operację ma kosztować więcej niż kliknięcie.** Przy kasowaniu danych widzę dokładną komendę i odpisuję hasłem. Hasło nie gwarantuje, że mam rację, ale trudniej je wpisać odruchowo. To mój wniosek, nie pomiar.
3. **Zgoda nie zastępuje odbioru.** Po „tak” ktoś musi sprawdzić, co się naprawdę stało. O nieudanej łatce powiedział wynik wdrożenia, nie moja zgoda. Całą historię opisałem w [[Writing/Garden/Notatki/Scalone nie znaczy wdrożone\|Scalone nie znaczy wdrożone]].

## Sprawdź własną kontrolę

Kontrola, która nigdy nie odmawia, z zewnątrz wygląda tak samo jak brak kontroli. Sama liczba zgód tego nie rozstrzygnie, bo większość próśb może być zwyczajna.

Rozstrzygnie to test, taki jak w badaniu. W bezpiecznym środowisku podstaw prośbę, którą należy odrzucić, i zobacz, czy ktoś ją zatrzyma.

## Pytanie dla CTO

Gdy słyszysz „to bezpieczne, bo na końcu zatwierdza człowiek”, zapytaj, kiedy ostatnio odmówił i dlaczego. Jeśli nikt nie pamięta, masz w procesie podpis, a nie kontrolę.

Podpis mówi, kto odpowiada. Nie mówi, czy ktoś patrzył.
