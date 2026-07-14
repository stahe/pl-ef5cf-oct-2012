# Migracja z NHibernate do Entity Framework 5 (październik 2012)

Niniejszy dokument przedstawia **elastyczną i skalowalną architekturę aplikacji ASP.NET**
oraz pokazuje, w jaki sposób można zastąpić ORM **NHibernate** przez **Entity Framework 5**
bez wprowadzania zmian w warstwie aplikacji.

📄 Plik PDF z tym dokumentem jest dostępny tutaj: https://stahe.github.io/pl-ef5cf-oct-2012/pl-ef5cf-oct-2012.pdf  
🌐 Strona internetowa poświęcona temu tematowi znajduje się pod adresem: https://stahe.github.io/pl-ef5cf-oct-2012/

---

## Kontekst

**Entity Framework** to ORM (Object Relational Mapper) pierwotnie opracowany przez firmę Microsoft,
który od lipca 2012 r. jest dostępny na licencji open source.

W ramach kursu ASP.NET niniejszy dokument opiera się na architekturze warstwowej,
dzięki czemu technologie (ORM, DBMS) można dostosowywać bez wpływu na aplikację.

---

## Ogólna architektura

Poniższy schemat przedstawia architektury wykorzystywane w aplikacji:

![Architektura ASP.NET z wykorzystaniem NHibernate i Spring.NET](https://stahe.github.io/ef5cf-oct-2012/images/10000000000007D200000183315F4E40.png)

![Architektura ASP.NET z Entity Framework 5 i Spring.NET](https://stahe.github.io/ef5cf-oct-2012/images/10000000000007D7000001825B1CF7DD.png)

### Opis warstw

- **Aplikacja ASP.NET**  
  Warstwa prezentacji i logiki aplikacji.

- **DAO (Data Access Objects)**  
  Interfejs dostępu do danych wykorzystywany przez aplikację.

- **ORM (NHibernate / Entity Framework)**  
  Odpowiada za generowanie kodu SQL i komunikację z ADO.NET.

- **ADO.NET**  
  Połączenie z systemem zarządzania bazami danych (DBMS).

- **DBMS**  
  System zarządzania bazami danych.

- **Spring.NET**  
  Zapewnia integrację warstw oraz wstrzykiwanie zależności.

---

## Dlaczego warto korzystać z ORM?

Bezpośrednie połączenie warstwy DAO z ADO.NET powoduje, że aplikacja staje się zależna od systemu DBMS:

- różnice w typach danych;
- strategie generowania kluczy głównych;
- zastrzeżony język SQL;
- biblioteki specyficzne dla danego systemu DBMS.

Dzięki ORM zmiana systemu DBMS sprowadza się w praktyce do **zmiany konfiguracji**
ORM. Warstwa DAO pozostaje niezmieniona.

---

## Rola Spring.NET

Spring.NET umożliwia:

- uzyskanie przez aplikację ASP.NET odwołania do warstwy DAO;
- utworzenie tej warstwy na podstawie pliku konfiguracyjnego;
- zastąpienie jednej implementacji DAO inną **bez zmiany kodu**,
  o ile interfejs pozostaje identyczny.

---

## Cel dokumentu

Konkretne wykazanie, że architektura:

- **jest odporna na zmiany w systemie DBMS**;
- **jest odporna na zmiany w ORM**;
- umożliwia **zastąpienie NHibernate przez Entity Framework 5**
  bez modyfikowania warstwy aplikacji ASP.NET.

---

## Podejście

Migracja przebiega w kilku etapach:

1. Zapoznanie się z **Entity Framework 5** w połączeniu z różnymi systemami DBMS;
2. Stworzenie nowej warstwy danych (**DAO2**);
3. Połączenie istniejącej aplikacji ASP.NET z tą nową warstwą DAO.

---

## Grupa docelowa

- Programiści ASP.NET
- Studenci i wykładowcy zajmujący się architekturą oprogramowania
- Wszyscy zainteresowani architekturami bezzależnymi i skalowalnymi

---

## Licencja i wykorzystanie

Dokument edukacyjny przeznaczony do celów dydaktycznych i demonstracyjnych
dotyczących skalowalnych architektur aplikacji.
