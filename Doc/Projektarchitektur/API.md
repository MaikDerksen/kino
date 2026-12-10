# API

REST-Schnittstelle zwischen der React-Native-App und dem Spring-Boot-Backend.

> **Entwurf** – abgeleitet aus dem ERM (`Doc/ERM`) und den Use Cases (`Doc/UseCase`). Pfade und Felder werden beim Implementieren angepasst.

| Eigenschaft | Wert                        |
| ----------- | --------------------------- |
| Basis-URL   | `http://localhost:8080/api` |
| Format      | JSON                        |
| Benennung   | Pfade im Plural, kebab-case (`/movie-categories`) |

---

## Filme

| Methode  | Pfad              | Beschreibung                                  | Use Case            |
| -------- | ----------------- | --------------------------------------------- | ------------------- |
| `GET`    | `/movies`         | Alle Filme, filterbar mit `?search=` und `?categoryId=` | Film durchsuchen |
| `GET`    | `/movies/{id}`    | Details inkl. Bewertung und Trailer-Link      | Details einsehen, Filmbewertung ansehen, Trailer schauen |
| `POST`   | `/movies`         | Film anlegen                                  | –                   |
| `PUT`    | `/movies/{id}`    | Film ändern                                   | –                   |
| `DELETE` | `/movies/{id}`    | Film löschen                                  | –                   |
| `GET`    | `/movie-categories` | Alle Filmkategorien                         | Film durchsuchen    |

<details>
<summary>Beispiel: <code>GET /movies/1</code></summary>

```json
{
  "id": 1,
  "title": "Dune: Part Two",
  "description": "…",
  "durationMinutes": 166,
  "ageRating": 12,
  "rating": 4.5,
  "trailerUrl": "https://…",
  "category": { "id": 3, "name": "Science-Fiction" }
}
```
</details>

## Vorstellungen

| Methode | Pfad                       | Beschreibung                                         |
| ------- | -------------------------- | ---------------------------------------------------- |
| `GET`   | `/screenings`              | Vorstellungen, filterbar mit `?movieId=` und `?date=` |
| `GET`   | `/screenings/{id}`         | Eine Vorstellung (Film, Saal, Startzeit)             |
| `GET`   | `/screenings/{id}/seats`   | Sitzplan der Vorstellung mit Status `FREE` / `BOOKED` |

<details>
<summary>Beispiel: <code>GET /screenings/7/seats</code></summary>

```json
[
  { "seatId": 101, "row": "A", "number": 1, "placeCategory": "Parkett", "price": 9.50, "status": "FREE" },
  { "seatId": 102, "row": "A", "number": 2, "placeCategory": "Parkett", "price": 9.50, "status": "BOOKED" }
]
```
</details>

## Kinosäle & Sitzplätze

| Methode | Pfad                 | Beschreibung                      |
| ------- | -------------------- | --------------------------------- |
| `GET`   | `/rooms`             | Alle Kinosäle                     |
| `GET`   | `/rooms/{id}/seats`  | Alle Sitzplätze eines Saals       |
| `GET`   | `/place-categories`  | Platzkategorien (z. B. Parkett, Loge) |
| `GET`   | `/price-categories`  | Preisstufen                       |

## Buchungen & Tickets

| Methode  | Pfad             | Beschreibung                                   | Use Case               |
| -------- | ---------------- | ---------------------------------------------- | ---------------------- |
| `POST`   | `/orders`        | Plätze für eine Vorstellung buchen, erzeugt Tickets | Kinoplatz buchen  |
| `GET`    | `/orders/{id}`   | Bestellung mit Tickets anzeigen                | –                      |
| `DELETE` | `/orders/{id}`   | Komplette Bestellung stornieren                | Kinoplatz stornieren   |
| `DELETE` | `/tickets/{id}`  | Einzelnes Ticket stornieren                    | Kinoplatz stornieren   |

<details>
<summary>Beispiel: <code>POST /orders</code></summary>

Request:

```json
{
  "userId": 5,
  "screeningId": 7,
  "seatIds": [101, 103]
}
```

Response `201 Created`:

```json
{
  "orderId": 42,
  "totalPrice": 19.00,
  "tickets": [
    { "ticketId": 301, "seatId": 101, "price": 9.50 },
    { "ticketId": 302, "seatId": 103, "price": 9.50 }
  ]
}
```
</details>

## Besucher

| Methode | Pfad                | Beschreibung                                    |
| ------- | ------------------- | ----------------------------------------------- |
| `POST`  | `/users`            | Besucher anlegen (Name, Alter, Besuchergruppe)  |
| `GET`   | `/users/{id}`       | Besucher anzeigen                               |
| `GET`   | `/users/{id}/orders`| Alle Bestellungen eines Besuchers               |
| `GET`   | `/user-categories`  | Besuchergruppen (z. B. Kind, Student)           |

## Watchlist

| Methode  | Pfad                                | Beschreibung              |
| -------- | ----------------------------------- | ------------------------- |
| `GET`    | `/users/{userId}/watchlist`         | Merkliste eines Besuchers |
| `POST`   | `/users/{userId}/watchlist/{movieId}` | Film auf die Merkliste  |
| `DELETE` | `/users/{userId}/watchlist/{movieId}` | Film entfernen          |

---

## Statuscodes

| Code  | Bedeutung                                         |
| ----- | ------------------------------------------------- |
| `200` | OK                                                |
| `201` | Erstellt (z. B. neue Bestellung)                  |
| `204` | Gelöscht / storniert, keine Antwort               |
| `400` | Ungültige Anfrage (fehlende oder falsche Felder)  |
| `404` | Ressource nicht gefunden                          |
| `409` | Konflikt, z. B. Sitzplatz bereits gebucht         |

---