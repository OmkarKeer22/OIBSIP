# Online Reservation System (Java Swing + JDBC + SQLite)

A desktop train reservation demo with login, train lookup, ticket booking, unique 10-digit PNR generation, booking confirmation, PNR lookup, and confirmed cancellation.

## Requirements
- Java JDK 17 or newer
- Maven 3.8+

## Run
Open a terminal in this folder and run:

```bash
mvn clean compile exec:java
```

The SQLite database `reservation.db` is created automatically in the working directory on first launch. No database server or manual schema setup is required.

## Demo login
- Username: `admin`
- Password: `admin123`

Change this demo credential before using the application beyond a classroom demonstration. The password is stored as a salted PBKDF2-HMAC-SHA256 hash, not plaintext.

## Sample train numbers
| Train number | Train name |
|---|---|
| 12002 | Bhopal Shatabdi Express |
| 12123 | Deccan Queen |
| 11010 | Sinhagad Express |
| 12127 | Intercity Express |
| 12263 | Duronto Express |
| 12627 | Karnataka Express |
| 12951 | Mumbai Rajdhani Express |
| 11029 | Koyna Express |

The sample train list is stored in the SQLite `trains` table. To add trains, insert rows into that table or extend the seed list in `Database.java`.

## Features
- Login with access denied for invalid credentials.
- Reservation form with train name lookup by numeric train number.
- Class selection and ISO date validation (`YYYY-MM-DD`); past dates and identical source/destination are rejected.
- Database-backed reservation insertion and unique 10-digit PNR generation.
- Confirmation dialog with complete booking details.
- PNR fetch displays the reservation belonging to the logged-in user.
- Cancellation requires explicit confirmation and deletes the active reservation.
- JDBC `PreparedStatement` is used for all values supplied to SQL statements.

## Project structure
- `src/main/java/com/reservation/app/ReservationApplication.java` — Swing screens and application entry point
- `src/main/java/com/reservation/db/Database.java` — SQLite schema and sample data initialization
- `src/main/java/com/reservation/db/ReservationRepository.java` — authentication and reservation database operations
- `src/main/java/com/reservation/model/Reservation.java` — reservation model
- `src/main/java/com/reservation/util/PasswordUtil.java` — password hashing and verification

## Notes / scope
This is a classroom-scale reservation application, not a connection to a railway operator. Train names come from the local sample database; it does not check live schedules, seat availability, fares, payments, or issue official railway tickets. Reservations are scoped to the account that created them. The SQLite file is local to the machine running the app.
