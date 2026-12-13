# Ordnerstruktur

Aufbau des Kino-Projekts. Build-Ordner (`target`, `node_modules`) und `.git` sind nicht aufgeführt.

```
Kino/
├── backend/                         Spring-Boot-Backend (Java)
│   └── src/
│       ├── main/
│       │   ├── java/de/kino/
│       │   │   ├── Cinema.java      Einstiegspunkt der Anwendung
│       │   │   ├── movie/
│       │   │   ├── movieCategorie/
│       │   │   ├── order/
│       │   │   ├── placeCategorie/
│       │   │   ├── priceCategorie/
│       │   │   ├── room/
│       │   │   ├── screening/
│       │   │   ├── seat/
│       │   │   ├── ticket/
│       │   │   ├── user/
│       │   │   ├── userCategorie/
│       │   │   └── watchlist/
│       │   └── ressources/
│       │       └── db/migration/
│       │           └── V1_init.sql  Initiales Datenbankschema
│       └── test/                    Tests
├── frontend/                        React-Native-App (TypeScript)
├── Doc/                             Projektdokumentation
│   ├── ERM/
│   │   ├── Kino-ERD.drawio
│   │   └── Kino-ERD.png
│   ├── Projektarchitektur/
│   │   ├── API.md
│   │   ├── Ordnerstruktur.md
│   │   └── Techstack.md
│   ├── UseCase/
│   │   ├── Kinosaal_Gruppe3_Finalv2.drawio
│   │   └── Kinosaal_UML_Gruppe3.pdf
│   └── Projektplan 2026 ITFO2.xlsx
├── .gitignore
└── README.md
```

---

## Backend – Fachpakete

Das Backend ist **nach Fachlichkeit** aufgeteilt: Jedes Paket unter `de.kino` bündelt alles zu einer Entität (z. B. Entity, Repository, Service, Controller).

| Paket            | Inhalt                                   |
| ---------------- | ---------------------------------------- |
| `movie`          | Filme                                    |
| `movieCategorie` | Filmkategorien / Genres                  |
| `order`          | Bestellungen                             |
| `placeCategorie` | Platzkategorien (z. B. Parkett, Loge)    |
| `priceCategorie` | Preiskategorien                          |
| `room`           | Kinosäle                                 |
| `screening`      | Vorstellungen                            |
| `seat`           | Sitzplätze                               |
| `ticket`         | Tickets                                  |
| `user`           | Benutzer                                 |
| `userCategorie`  | Benutzerkategorien (z. B. Kind, Student) |
| `watchlist`      | Merkliste                                |

## Datenbank-Migrationen

SQL-Skripte liegen versioniert in `backend/src/main/ressources/db/migration` und folgen dem Schema `V<Nummer>_<Beschreibung>.sql`.

## Dokumentation

| Ordner / Datei            | Inhalt                                  |
| ------------------------- | --------------------------------------- |
| `Doc/ERM`                 | Entity-Relationship-Modell der Datenbank |
| `Doc/UseCase`             | Use-Case-Diagramme (UML)                |
| `Doc/Projektarchitektur`  | Techstack, API und Ordnerstruktur       |
| `Projektplan 2026 ITFO2.xlsx` | Zeit- und Aufgabenplanung           |

---