**System do zarządzania projektami inżynierskimi -- PRI -- Dokumentacja
techniczna**

1.  Wstęp

Dokumentacja techniczna prezentuje szczegółowe informacje dotyczące
systemu do zarządzania projektami inżynierskimi - PRI. System ten został
zaimplementowany przy użyciu technologii: Java, SpringBoot, Angular,
PostgreSQL. Dodatkowo wykorzystywane są m. in. rozwiązania takie jak
Docker oraz GitLab CI/CD, Swagger.

2.  Architektura Systemu (aplikacja warstwowa)

    1.  **Warstwa Backend (Java):**

> Java (Spring Boot) - Udostępnia API RESTful dla komunikacji między
> frontendem,\
> a backendem oraz zarządza obsługą logiki biznesowej, a także odpowiada
> za autoryzację (dodatkowo wykorzystywany jest tutaj także uczelniany
> LDAP)\
> i komunikację z bazą danych.

2.  **Warstwa FrontEnd (Angular):**

> Angular -- Odpowiada za komunikację z backendem za pomocą zapytań
> HTTP, kreuje interfejs użytkownika, jest środowiskiem wykonywalnym dla
> części procesów obsługiwanych po stronie klienta.

3.  Baza danych

> System wykorzystuje relacyjną bazę danych PostgreSQL do przechowywania
> informacji\
> o kryteriach ocen, szczegółach haromonogramu obron, kart
> ewaluacyjnych, linkach zewnętrznych, ocenach, uprawnieniach,
> projektach, tokenach odświeżania, rolach użytkowników, danych
> użytkowników (uczniów, opiekunów oraz koordynatora), projektach
> studenckich oraz roczniku studiów.

![pri-system-new-2](https://github.com/System-PRI/UI/assets/57013171/74c06dc4-7fa6-4d09-9315-bfc8515aad0e)

Schemat ERD wykorzystywanej bazy danych -- „pri-system".

4.  Serwer Aplikacyjny/Proxy

> Nginx -- działa jako proxy, obsługując ruch HTTP oraz odpowiada za
> jego przekierowania do HTTPS.

5.  Bezpieczeństwo

> Fundamentem bezpieczeństwa aplikacji są świadome techniki
> programistyczne, a także mechanizmy wbudowane w wykorzystywane
> technologie (zakłada się m.in., że warunkiem wystarczającym
> bezpieczeństwa aplikacji jest hermetyczność danych oraz forma
> komunikacji z tytułu wykorzystywania technologii Docker.). Dodatkowo
> proces autentykacji\
> i autoryzacji wspierany jest poprzez wykorzystywanie uwierzytelniania
> JWT -- JSON Web Token (przechowywanego w bazie danych), a także
> autoryzację poprzez LDAP. Sam proces logowania wymaga także
> zainicjowania użytkownika w bazie danych aplikacji.

6.  Opis modułów (podział ze względu na funkcjonalności)

    1.  Moduł grup projektowych - organizacja zapisów do opiekunów,
        zapisywanie oraz tworzenie grup projektowych​ i podpinanie
        studentów do grup oraz określanie ich ról\
        i technologii wykorzystywanych w projekcie.

    2.  Moduł linków zewnętrznych - organizacja zewnętrznych dokumentów
        ​i systemów.​

    3.  Moduł ocen - organizacja procesu oceny projektu - udostępnianie
        podpiętych do danej grupy projektowej kart ocen (osobne karty 
        dla różnych faz oceniania w semestrach, możliwość ukrywania, publikowania
        ocen w zależności od fazy). Dodatkowo umożliwia eksport danych ocen 
        studentów do pliku CSV.

    4.  Moduł harmonogramu obrony - organizacja zapisów grup na
        konkretne terminy obron, także edycja istniejących terminów oraz
        funkcjonalność generowania całego harmonogramu wraz z
        określaniem slotów komisji na zadany dzień. Dodatkowo wgląd na
        statystki obciążenia poszczególnych członków komisji obron.

7.  Instalacja i uruchomienie

> Założenia:

a.  Procesu instalacji:\
    > Osoba instalująca/nadzorująca/rozwijająca system w sposób biegły
    > korzysta\
    > z systemu operacyjnego Linux oraz płynnie posługuje się
    > środowiskiem kontenerowym -- Docker.

b.  Bezpieczeństwa aplikacji:

> Przyjmuje się, że aplikacja wykorzystująca środowisko Docker uznawana
> jest za bezpieczną, poprzez wzgląd na hermetyczność danych oraz
> komunikację wewnątrz\
> i pomiędzy kontenerami.
>
> Wykorzystywane narzędzia oraz stack technologiczny, wykorzystywane do
> instalacji:
>
> \- Środowisko maszyny wirtualnej -- Proxmox (wykorzystane w projekcie,
> może być dowolne inne HPV).
>
> \- System operacyjny Linux Ubuntu (wdrożenie aplikacji bazowało na
> Ubuntu 20.04 LTS).
>
> \- Pakiety do instalacji: postgresql (+opcjonalnie pgAdmin), docker,
> nodejs, gitlab-runner
>
> \- Aplikacja BackEnd: Spring boot (Java)
>
> \- Aplikacja FrontEnd: Anguar
>
> \- CI/CD -- GitLab
>
> Instrukcja konfiguracji środowiska:
>
> Specyfikacja minimalna maszyny wirtualnej/serwera: 50GB przestrzeni
> dyskowej, 2GB RAM, Linux Ubuntu 22.04
>
> Nazwa bazy danych: pri-system

1.  Instalacja systemu operacyjnego Linux (wystarczy bez GUI).

2.  Instalacja pakietów: **gitlab runner** (z dokumentacji projektu:
    https://docs.gitlab.com/runner/install/linux-manually.html),
    **docker** (z dokumentacji projektu:
    <https://docs.docker.com/engine/install/ubuntu/>), **nodejs** (z
    dokumentacji projektu
    <https://nodejs.org/en/download/package-manager>), **angular** (z
    dokumentacji projektu <https://angular.io/cli>), opcjonalnie, jeśli
    baza danych miałaby znajdować się w tym samym środowisku -
    **postgresql** (z dokumentacji projektu
    https://www.postgresql.org/download/linux/ubuntu/).

3. Konfiguracja zmiennych środowiskowych niezbędnych do prawidłowego działania
    aplikacji backendowej - lista zmiennych znajduje się w repozytorium `core` 
    w pliku `config.env.example`

4. Po poprawnej konfiguracji oraz uruchomieniu gitlab runnera, zbudować
    powinny się następujące obrazy: swagger, core-core, core-postgres,
    pri-ui.

4.  Po ich uruchomieniu należy przejść do konfiguracji bazy danych
    (można dodatkowo do łatwiejszego zarządzania posłużyć się
    opogramowaniem jak pgadmin - https://www.pgadmin.org lub dbeaver -
    <https://dbeaver.com/download/>).

5.  Aby móc zacząć korzystać z systemu należy zainicjować pierwszego
    użytkownika z rolą koordynatora.

Inicjacja użytkownika:

Tabela "user_data" - należy wypełnić pola (przykłady uzupełnienia w
nawiasach) -- id (1), creation_date (2023-05-28 00:00:00.000),
modification_date (2023-05-28 00:00:00.000), version (0), email
(dane_usera@st.amu.edu.pl), first_name (Name), index_number (lub LDAP
login), last_name (Nowak).

Nadanie użytkownikowi roli koordynatora:

Tabela "user_roles" - należy wypełnić pola (przykłady uzupełnienia w
nawiasach) - u ser_data_id (1), role_id (4).

Opis poszczególnych id ról znajduje się w tabeli role: 1 -- STUDENT, 2
-- PROJECT_ADMIN, 3 -- SUPERVISOR, 4 -- COORDINATOR.

8.  Dodatkowe przydatne działania

Dodawanie drugiego rocznika:

Dopuszczalne formy -- liquibase oraz postgres.

W przypadku liquibase -- plik -- configuration_studyYear.xml kopiujemy
insert i uzupełniamy o dane następnego rocznika np.:

```
<?xml version="1.1" encoding="UTF-8" standalone="no"?>
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd">
    <changeSet author="katarzyna.jaroszewska" id="studyYear_PART_TIME#2023 ">
        <insert tableName="study_year">
            <column name="id" value="1"/>
            <column name="creation_date" value="2023-05-28 00:00:00.00"/>
            <column name="modification_date" value="2023-05-28 00:00:00.00"/>
            <column name="version" value="0"/>
            <column name="first_semester_code" value="2023/SL"/>
            <column name="is_active" value="true"/>
            <column name="second_semester_code" value="2023/SZ"/>
            <column name="study_type" value="FULL_TIME"/>
            <column name="study_year" value="FULL_TIME#2023"/>
            <column name="subject_code" value="06-DPRILI0"/>
            <column name="subject_type" value="LAB"/>
            <column name="year" value="2023"/>
        </insert>

        <insert tableName="study_year">
            <column name="id" value="2"/>
            <column name="creation_date" value="2023-05-28 00:00:00.00"/>
            <column name="modification_date" value="2023-05-28 00:00:00.00"/>
            <column name="version" value="0"/>
            <column name="first_semester_code" value="2024/SL"/>
            <column name="is_active" value="true"/>
            <column name="second_semester_code" value="2024/SZ"/>
            <column name="study_type" value="FULL_TIME"/>
            <column name="study_year" value="FULL_TIME#2024"/>
            <column name="subject_code" value="06-DPRILI0"/>
            <column name="subject_type" value="LAB"/>
            <column name="year" value="2024"/>
        </insert>
    </changeSet>
</databaseChangeLog>
```


Kolejnym do przygotowania plikiem/zapytaniem jest
configuration_externalLinkDefinition.xml

-   Tutaj również należy dodać adekwatne wpisy dla kolejnego rocznika --
    w kolumnach study_year według przyjętego schematu FULL/PART_TIME#ROK
    np. FULL_TIME#2024.

Dodatkowo pamiętać należy o dodaniu kryteriów ocen dla danego rocznika z
poziomu data feed w systemie PRI.
