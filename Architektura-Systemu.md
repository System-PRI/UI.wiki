## Architektura
System został zbudowany w oparciu o modułową architekturę warstwową.
>
>- **Warstwa Modelu**: Wszystkie jednostki są zdefiniowane w obrębie modułu `domain`.
>- **Warstwa Dostępu do Danych**: Wszystkie repozytoria znajdują się w module `persistence`.
>- **Warstwy Usługowa i Kontrolera**: Są zdefiniowane w ramach każdego modułu funkcjonalnego, >odpowiednio w pakietach `service` i `controller`.
>- **Współdzielone Moduły**: Moduły takie jak `permission-management` i `notification-management` >zawierają wyłącznie warstwę usług.

>Front-end bazuje na architekturze modularnej.

>Komunikacja odbywa się z wykorzystaniem REST na podstawie protokołu HTTP.