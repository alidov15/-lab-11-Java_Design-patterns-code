# -lab-11-Java_Design-patterns-code
# MovieFlix – Observer Design Pattern (Java)

A simple Java implementation demonstrating the **Observer Design Pattern** using a movie streaming notification system (`MovieFlix`). When a new movie is uploaded, registered users are notified based on their favorite genres.

## Overview

The system decouples the movie platform (`Subject`) from its subscribers (`Observer`):
- **Subjects** manage a list of observers and broadcast updates when a new movie is uploaded.
- **Observers** receive updates and handle notifications based on their personal genre preferences.

## Architecture & Classes

### Interfaces

#### `Subject`
Defines the contract for managing and notifying observers.
- `+ addObserver(o: Observer): void` — Registers a new observer.
- `+ removeObserver(o: Observer): void` — Unregisters an existing observer.
- `+ notifyObservers(movie: String, genre: String): void` — Notifies all registered observers of a new movie release.

#### `Observer`
Defines the contract for objects that receive updates from a `Subject`.
- `+ update(movie: String, genre: String): void` — Called when a new movie is uploaded.

---

### Concrete Classes

#### `MovieFlix` *(implements `Subject`)*
Represents the streaming platform that tracks subscribers and publishes movies.
- **Attributes:**
  - `- observers: ArrayList<Observer>` — List of subscribed observers.
- **Methods:**
  - `+ addObserver(o: Observer): void`
  - `+ removeObserver(o: Observer): void`
  - `+ notifyObservers(movie: String, genre: String): void`
  - `+ uploadMovie(movie: String, genre: String): void` — Uploads a new movie and triggers observer notifications.

#### `User` *(implements `Observer`)*
Represents a subscriber who tracks favorite movie genres.
- **Attributes:**
  - `- name: String` — The user's name.
  - `- favorites: ArrayList<String>` — The user's list of favorite genres.
- **Methods:**
  - `+ User(name: String)` — Constructor to initialize a user.
  - `+ addFavoriteGenre(genre: String): void` — Adds a genre to the user's favorites.
  - `+ removeFavoriteGenre(genre: String): void` — Removes a genre from the user's favorites.
  - `+ update(movie: String, genre: String): void` — Receives the uploaded movie notification.

#### `MovieFlix1` *(Driver Class)*
The entry point of the application that creates and uses `MovieFlix` and `User` instances.
- `+ main(args: String[]): void`

## Relationships

- `MovieFlix` **implements** `Subject`.
- `User` **implements** `Observer`.
- `Subject` **notifies** zero or more (`*`) `Observer` instances.
- `MovieFlix1` **creates / uses** `MovieFlix` and `User`.

## How to Run

1. Make sure all Java source files (`Subject.java`, `Observer.java`, `MovieFlix.java`, `User.java`, and `MovieFlix1.java`) are in the same directory.
2. Compile the files:
   ```bash
   javac *.java
