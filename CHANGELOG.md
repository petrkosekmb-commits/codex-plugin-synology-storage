# Changelog

## 0.1.2

- Příkaz `verify` odmítne porovnání souboru se sebou samým i přes jiný alias nebo rozpoznaný pevný odkaz.
- Před potvrzením shody znovu zkontroluje oba soubory. Změnu zdroje během čtení cíle ohlásí jako chybu.

## 0.1.1

- náhled i provedení vytvoření složky odmítají cestu blokovanou souborem;
- stav synchronizace vyžaduje seznam chyb a zveřejňuje pouze jeho počet.
