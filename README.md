# Coffee Rating Application

## Project Description
The Coffee Rating Application is a web-based voting system that allows users to vote for their favourite coffee. Each vote is stored in an SQLite database and the voting results are updated instantly.

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript

## Features
- Displays six coffee items.
- Allows users to vote for their favourite coffee.
- Updates vote counts immediately.
- Stores votes permanently using SQLite.
- Sorts coffees based on vote counts.
- Highlights the leading coffee.
- Returns a 404 error for unknown coffee items.

## Project Structure
```text
CoffeeRatingApplication/
├── app.py
├── coffee.db
├── templates/
│   └── index.html
├── static/
│   └── style.css
├── screenshots/
│   └── coffee-rating-app.png
└── README.md
```

## Installation

Install Flask:

```bash
py -m pip install flask
```

## How to Run

1. Open the project folder in VS Code.
2. Open the terminal.
3. Run:

```bash
py app.py
```

4. Open your browser and visit:

```text
http://127.0.0.1:5000
```
## Database
SQLite is used to store coffee names and vote counts. Votes remain saved even after restarting the server.
## API Endpoints

- `GET /items` - Displays all coffee items.
- `POST /items/&lt;id&gt;/vote` - Adds one vote to a coffee item.

## Screenshot

![Coffee Rating Application](screenshots/coffee-rating-app.png)
