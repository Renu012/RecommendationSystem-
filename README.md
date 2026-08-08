# RecommendationSystem

A simple Java console application that recommends movies to a user based on their favorite genre. It uses a small in-memory movie database and matches movies whose genre corresponds to the user's stated preference.

## Features

- Prompts the user for their favorite movie genre
- Recommends all movies from the database matching that genre
- Also lists other popular movies outside the chosen genre as additional suggestions
- Simple, self-contained — no external dependencies or files needed

## How It Works

The program stores a small hardcoded list of movies, each with a `title` and a `genre`:

| Title             | Genre     |
|-------------------|-----------|
| Inception         | Sci-Fi    |
| The Dark Knight   | Action    |
| Interstellar      | Sci-Fi    |
| Avengers          | Action    |
| Coco              | Animation |
| Toy Story         | Animation |

When run, it:

1. Asks the user to enter their favorite genre (e.g., `Action`, `Sci-Fi`, `Romance`, `Animation`).
2. Prints all movies matching that genre under **"Recommended Movies for you."**
3. Prints all remaining movies under **"Other popular movies you might like."**

Genre matching is case-insensitive.

## Requirements

- Java Development Kit (JDK) 8 or later

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Renu012/RecommendationSystem-.git
cd RecommendationSystem-
```

### 2. Compile the program

```bash
javac RecommendationSystem.java
```

### 3. Run the program

```bash
java RecommendationSystem
```

### 4. Enter your favorite genre when prompted

Example session:

```
Enter your favorite genre (e.g., Action, Sci-Fi, Romance, Animation):
Sci-Fi

Recommended Movies for you:
 - Inception (Sci-Fi)
 - Interstellar (Sci-Fi)

Other popular movies you might like:
 - The Dark Knight (Action)
 - Titanic (Romance)
 - The Notebook (Romance)
 - Avengers (Action)
 - Coco (Animation)
 - Toy Story (Animation)
```

## Project Structure

```
RecommendationSystem-/
└── RecommendationSystem.java   # Main source file with movie data and recommendation logic
```

## Possible Improvements

- Load the movie database from an external file (CSV/JSON) instead of hardcoding it
- Support multiple genre preferences at once
- Add ratings or popularity scores to rank recommendations
- Build a more advanced recommendation approach (e.g., collaborative filtering)

## License

No license specified. Feel free to fork and adapt for your own use, or add a license of your choice.
