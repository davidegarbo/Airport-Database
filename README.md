✈️ Airport Database Project

This repository contains the implementation of a project for the Database course.
The project focuses on designing a relational model, implementing it in SQL, populating it with sample data, and running example queries.

📂 Contents

SQL script (table definitions with primary and foreign keys).

Sample inserts for all entities (airports, airlines, passengers, flights, etc.).

Example queries demonstrating SELECTs, JOINs, GROUP BY, ORDER BY, and query optimization with indexes.

🛠️ Technologies

PostgreSQL

MySQL


📊 Features

Relational model with airports, airlines, flights, passengers, reservations, and related entities.

Normalized tables to avoid redundancy.

Sample dataset with realistic values.

Example queries including:

Flights from Aerolineas Argentinas in March 2011

Passengers flying Business class to Madrid

Reservation information for a given passenger

INNER and OUTER JOIN usage

Query optimization with indexes and ENUM types

🗂️ Database Model (ER Description)

Direccion: Stores address data, linked to Aeropuerto.

Aeropuerto: Each airport has a related address and can host multiple airlines and runways.

Linea_aerea: Represents airlines, each associated with an airport.

Mostrador: Airline counters, connected to both a Linea_aerea and a Tipo_Mostrador.

Tipo_Mostrador: Describes counter services (e.g., check-in, information).

Pista: Runways linked to airports and classified by Tipo_pista.

Tipo_pista: Defines runway characteristics (capacity, category).

Avion: Aircraft linked to a Linea_aerea and a Tipo_avion.

Tipo_avion: Specifies aircraft models, seating capacity, and cargo capacity.

avion_pista: Junction table connecting aircraft with runways.

Vuelo: Flights operated by aircraft.

Tipo_vuelo: Defines flight class, range, and category.

Ciudad_salida / Ciudad_destino: Record departure and arrival cities for flights.

Pasajero: Stores passenger information.

Reserva: Links passengers to flights, with status (Confirmed, Pending, Cancelled).
