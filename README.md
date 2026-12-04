# CPS 310 Final Project
## Recipe & Meal Planner

A command-line app for browsing, searching, filtering, scaling, and randomly picking recipes stored in JSON.

## Features

- listing all recipes
- searching recipes by name
- searching recipes by ingredient
- filtering recipes by category
- viewing recipe details
- scaling a recipe to a new number of servings
- picking a random recipe

## Prerequisites

- Python 3.12 or newer
- Docker (only needed to run the app in a container)

## Setup

### Windows

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Run the App

With the virtual environment activated, run this from the project folder:

### Windows

```powershell
python app.py
```

### macOS

```bash
python3 app.py
```

## Usage

When you run the app, it shows this menu:

```
1. List all recipes
2. Search recipes by name
3. Search recipes by ingredients
4. Filter recipes by category
5. View recipe details
6. Scale recipe servings
7. Pick a random recipe
8. Exit
```

## Run Tests

### Windows

```powershell
python -m pytest -v
```

### macOS

```bash
python3 -m pytest -v
```

Tests run automatically on every push and pull request through GitHub Actions.

## Run with Docker

Build the image from the project folder:

```bash
docker build -t recipe-planner .
```

Run the container:

```bash
docker run -it --rm recipe-planner
```

The `-it` flag is required because the app reads menu choices from the keyboard. `--rm` removes the container when you exit.
