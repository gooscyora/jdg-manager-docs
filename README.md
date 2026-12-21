# JDG_Manager — integracja z Allegro

JDG_Manager to lokalna aplikacja używana przez sprzedawcę do kontroli zamówień na własnym koncie Allegro. Nie obsługuje kont innych sprzedawców.

## Co robi aplikacja

Sprzedawca ręcznie uruchamia test połączenia lub pobiera podgląd maksymalnie 20 zamówień. Podgląd pokazuje identyfikator, status oraz kwotę do zapłaty z walutą. Aplikacja nie zmienia zamówień, ofert ani płatności i nie prowadzi synchronizacji w tle.

## Autoryzacja i uprawnienia

Sprzedawca loguje się na stronie Allegro i wyraża zgodę na dostęp w ramach OAuth 2.0 Authorization Code z PKCE (S256). Aplikacja odświeża token przy odczycie, gdy jest to potrzebne.

Obecna wersja prosi podczas autoryzacji wyłącznie o zakres `allegro:api:orders:read`. Jest on potrzebny do wywołania `GET /order/checkout-forms`. Test połączenia ogranicza wynik do jednego zamówienia i przekazuje do panelu jedynie informację o powodzeniu lub błędzie.

## Ochrona danych

Panel działa lokalnie na komputerze sprzedawcy. Dostęp do komputera chroni konto Windows. Sekret aplikacji i tokeny OAuth są szyfrowane przez Windows DPAPI, oddzielnie dla produkcji i środowiska testowego. Aplikacja przetwarza odpowiedzi w pamięci i nie zapisuje pobranych zamówień w bazie.

Sprzedawca może usunąć lokalne połączenie w panelu oraz niezależnie odwołać zgodę w Allegro.

## Kontakt

E-mail: [sklepfidgetoys@gmail.com](mailto:sklepfidgetoys@gmail.com)

W sprawach weryfikacji i działania integracji skontaktuj się z opiekunem przez [GitHub Issues](https://github.com/gooscyora/jdg-manager-docs/issues/new). Zgłoszenia są publiczne. Nie zamieszczaj w nich danych klientów, numerów zamówień, kluczy ani tokenów.
