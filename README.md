# JDG_Manager — integracja z Allegro

JDG_Manager to lokalna aplikacja używana przez sprzedawcę do kontroli zamówień na własnym koncie Allegro. Nie obsługuje kont innych sprzedawców.

## Co robi aplikacja

Sprzedawca przegląda zamówienia z ostatnich 30 dni, oferty oraz operacje rozliczeniowe. Może odświeżać dane ręcznie lub co 15 minut przy uruchomionym programie. Lokalnie analizuje koszty, szacuje marżę i przygotowuje szkice faktur. Aplikacja nie zmienia danych w Allegro i nie wysyła dokumentów.

## Autoryzacja i uprawnienia

Sprzedawca loguje się na stronie Allegro i wyraża zgodę w ramach OAuth 2.0 Authorization Code z PKCE (S256). Aplikacja odświeża token przy odczycie. Wcześniejsze połączenia z dostępem do samych zamówień wymagają nowej zgody na dodatkowe odczyty.

| Zakres | Metoda | Cel |
| --- | --- | --- |
| `allegro:api:orders:read` | GET /order/checkout-forms | Test połączenia, zamówienia, pozycje, kwoty i szkice |
| `allegro:api:sale:offers:read` | GET /sale/offers | Ceny, statusy i stany magazynowe |
| `allegro:api:billing:read` | GET /billing/billing-entries | Prowizje, opłaty i analiza wyniku |

## Ochrona danych

Panel jest lokalny. Dostęp do komputera chroni konto Windows. Sekret aplikacji, tokeny i osobny plik z wybranymi danymi sprzedaży chroni Windows DPAPI. Program nie utrwala pełnych odpowiedzi API ani danych kontaktowych kupujących. Odłączenie usuwa lokalną autoryzację, a dotychczasowe zaszyfrowane pliki sprzedaży pozostają na komputerze. Sprzedawca może odwołać zgodę w Allegro.

## Kontakt

E-mail: [sklepfidgetoys@gmail.com](mailto:sklepfidgetoys@gmail.com)

W sprawach weryfikacji i działania integracji skontaktuj się z opiekunem przez [GitHub Issues](https://github.com/gooscyora/jdg-manager-docs/issues/new). Zgłoszenia są publiczne. Nie zamieszczaj w nich danych klientów, numerów zamówień, kluczy ani tokenów.
