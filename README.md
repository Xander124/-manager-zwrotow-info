# Manager Zwrotów – informacje o aplikacji

Wewnętrzna aplikacja TradeSport (wersja 1.0.1) do obsługi zwrotów i zamówień z naszych własnych kont sprzedawcy na Allegro.
Działa jako moduł firmowego systemu OneMart na serwerze firmy. Aplikacja na własne potrzeby – nie jest udostępniana innym sprzedającym.

## W skrócie
- **Połączenie z Allegro:** OAuth 2.0 Authorization Code; aplikacja nie przechowuje loginu ani hasła do Allegro.
- **Obecnie używane:** `allegro:api:orders:read` – `GET /order/checkout-forms`, `GET /order/customer-returns`, `GET /order/customer-returns/{id}`, `GET /order/customer-returns/{id}/files` (tylko odczyt).
- **Pozostałe uprawnienia:** przeznaczone dla planowanych funkcji systemu OneMart – opis każdego w punkcie 4 strony.
- **Dane:** zaszyfrowana baza na serwerze firmy, dostęp tylko dla pracowników z indywidualnym kontem; dane nie są przekazywane osobom trzecim.
