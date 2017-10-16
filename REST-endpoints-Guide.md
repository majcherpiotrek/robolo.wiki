_To pierwsza wersja tego dokumentu i powinna być traktowana jako brudnopis_

***

## REST Endpoints guides

Tworzymy własne endpointy i w związku z tym musimy uzgodnić standardy jakich będziemy się trzymali. Na tej stronce jest opisana ogólna koncepcja i dobre praktyki [RESTful API Designing guidelines](https://hackernoon.com/restful-api-designing-guidelines-the-best-practices-60e1d954e7c9)

### Project
W centrum naszego systemu jest projekt, tak więc na nim się skupimy najbardziej

|Typ zapytania    | URL         | Opis                     |
|-----------------|-------------|--------------------------|
|GET              | /projects/1 | zwróć projekt o id 1     |
|GET              | /projects/1/workers | zwróć pracowników przypisanych do projektu 1|
|GET| /projects/1/tasks | pobierz zadania z projektu 1 |
|POST | /projects/1/workers?workerId=2 | dodaj pracownika 2 do projektu 1 |
|POST | /projects/1/tasks | dodaj zadanie do projektu 1, obiekt taska przesyłamy w body (JSON) |
|PUT | /projects/1 | zaktualizuj informacje o projekcie 1 np. nazwę |
|DELETE | /projects/1 | usuń projekt 1 oraz przypisane do niego taski etc. |
|DELETE | /projects/1/worker/1 | usuń pracownika 1 z projektu o id 1 |
|DELETE | /projects/1/taksks/1 | usuń zadanie 1 z projektu 1 |

Jeżeli atrybuty projektu będą potrzebne osobno np. klient wtedy tworzymy endpoint zgodnie ze schematem GET -  /projects/1/client
W przypadku projektu /project/{id} wysyłamy obiekt ProjectStub

### Client

|Typ zapytania    | URL         | Opis                     |
|-----------------|-------------|--------------------------|
|GET | /clients/1 | pobierz klienta z id 1|
|POST| /clients | dodaj nowego klienta |
|POST| /clients/1/telephoneNumber | dodaj nowy numer telefonu klienta z id 1|
|PUT | /clients/1 | zaktualizuj dane klienta 1|
|DELETE|/clients/1 | usuń klienta 1|
|DELETE|/clients/1/phoneNumber?number=0700| usuń numer 0700 z telefonów klienta |

### Task
Tutaj część kompetencji może pokrywać się z endpointami /projects/{id}/tasks. Zobaczymy której wersji będzie nam łatwiej używać na frontendzie

|Typ zapytania    | URL         | Opis |
|---|---|---|
|GET | /tasks/1 | zwróć task z id 1 |
|PUT | /tasks/1 | zaktualizuj informacje w zadaniu o id 1 np. opis, status etc. |
|DELETE | /tasks/1 | usuń taks z id 1 | 

### User

|Typ zapytania    | URL         | Opis                     |
|-----------------|-------------|--------------------------|
|GET | /users/1 | zwróć informacje o użytkowniku 1 |
|GET | /users/1/projects | zwróć projekty użytkownika (stubs) | 
|POST| /users/register | utwórz nowe konto użytkownika |
|POST| /users/login | zaloguj użytkownika - utwórz sesję |
|POST| /users/1/projects | utwórz nowy projekt dla użytkownika 1 |
|PUT | /users/1 | zaktualizuj informacje o użytkowniku 1 np. adres email|
|DELETE| /users/1/projects/1 | usuń projekt 1 użytkownika 1 | 
|DELETE| /users/1 | usuń użytkownika 1 |

### Worker

|Typ zapytania    | URL         | Opis                     |
|-----------------|-------------|--------------------------|
|GET | /workers | zwróć wszystkich pracowników |
|GET | /workers/1 | zwróć pracownika 1 |
|POST| /workers | dodaj nowego pracownika
|POST| /workers/1/phoneNumber | dodaj numer telefonu do pracownika 1 |
|PUT | /workers/1 | zaktualizuj informacje o pracowniku 1 |
|DELETE| /workers/1 | usuń pracownika o id 1|
|DELETE| /workers/1/phoneNumbers?number=997 | usuń numer 997 z telefonów pracownika |

