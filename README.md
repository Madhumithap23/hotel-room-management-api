# Hotel Room Management API

A simple Hotel Room Management REST API developed using Python and Flask.

## Features

- Display all hotel rooms.
- Retrieve room details using Room ID.
- Display all available rooms.
- Display the total number of rooms.
- Filter rooms costing more than ₹2,000.
- Display all single rooms.

## Technologies Used

- Python
- Flask
- REST API
- JSON

## Installation

1. Clone this repository:
   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Install Flask:
   ```bash
   pip install flask
   ```

3. Run the application:
   ```bash
   py app.py
   ```

4. Open the API in your browser:
   ```text
   http://127.0.0.1:5000/
   ```

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/rooms/<room_id>` | Display room by ID |
| GET | `/available` | Display available rooms |
| GET | `/count` | Display total room count |
| GET | `/expensive` | Display rooms costing more than ₹2,000 |
| GET | `/single` | Display all single rooms |

## Sample Room Data

| Room ID | Type | Price | Availability |
|---|---|---:|---|
| 101 | Single | ₹1,500 | Available |
| 102 | Double | ₹2,500 | Available |
| 103 | Deluxe | ₹3,500 | Not Available |
| 104 | Single | ₹1,800 | Available |
| 105 | Suite | ₹5,000 | Available |

## Note

This project uses a Python list for temporary data storage. Room information resets when the Flask server restarts.

## Author

Madhumitha P
