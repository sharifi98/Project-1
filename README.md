# Flask Notes Application

A simple, secure note-taking web application built with Flask and SQLite.

## Features

- 🔐 **User Authentication**: Secure login and registration system
- 📝 **Create Notes**: Add notes with titles and content
- 📋 **List Notes**: View all your notes in one place
- 🔍 **Search Notes**: Search by keywords in titles or content
- ✏️ **Edit Notes**: Update existing notes
- 🗑️ **Delete Notes**: Remove notes you no longer need
- 💾 **SQLite Database**: Lightweight local database storage

## Requirements

- Python 3.7 or higher
- pip (Python package installer)

## Installation

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

   Or install individually:
   ```bash
   pip install Flask Flask-SQLAlchemy Werkzeug
   ```

## Running the Application

1. **Start the server**:
   ```bash
   python app.py
   ```

2. **Open your browser** and navigate to:
   ```
   http://127.0.0.1:5000
   ```

3. **Create an account** by clicking "Register here" on the login page

4. **Start creating notes!**

## Usage

### First Time Setup

1. Run the application - the SQLite database will be created automatically
2. Register a new account with a username and password
3. Login with your credentials

### Creating Notes

1. Click the "Create New Note" button
2. Enter a title and content for your note
3. Click "Save Note"

### Searching Notes

1. Use the search bar on the notes page
2. Enter keywords to search in titles or content
3. Click "Search" or press Enter
4. Click "Clear" to return to all notes

### Editing Notes

1. Click the "Edit" button on any note
2. Modify the title or content
3. Click "Update Note" to save changes

### Deleting Notes

1. Click the "Delete" button on any note
2. Confirm the deletion in the popup

## File Structure

```
.
├── app.py                  # Main Flask application
├── requirements.txt        # Python dependencies
├── notes.db               # SQLite database (created automatically)
└── templates/             # HTML templates
    ├── base.html          # Base template
    ├── login.html         # Login page
    ├── register.html      # Registration page
    ├── notes.html         # Notes list and search
    ├── create_note.html   # Create note form
    └── edit_note.html     # Edit note form
```

## Database Schema

### Users Table
- `id`: Primary key
- `username`: Unique username
- `password_hash`: Hashed password

### Notes Table
- `id`: Primary key
- `title`: Note title
- `content`: Note content
- `created_at`: Timestamp
- `user_id`: Foreign key to Users

## Security Notes

- Passwords are hashed using Werkzeug's secure password hashing
- Session-based authentication
- Each user can only view/edit their own notes
- **Important**: Change the `SECRET_KEY` in `app.py` before deploying to production

## Stopping the Application

Press `Ctrl+C` in the terminal where the server is running.

## Troubleshooting

**Port already in use**: If port 5000 is already in use, modify the last line in `app.py`:
```python
app.run(debug=True, port=5001)  # Use a different port
```

**Database errors**: Delete `notes.db` and restart the application to recreate the database.

## License

Free to use and modify for personal and commercial projects.
