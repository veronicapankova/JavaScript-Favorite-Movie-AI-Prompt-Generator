# Favorite Movie AI Prompt Generator

A web application that generates AI prompts for creating movie posters based on user's favorite movie information.

## Overview

This application collects information about a user's favorite movie including title, country of origin, release year, and favorite characters, then generates a customized AI prompt for creating a movie poster. It demonstrates client-side form validation, local storage management, cookie handling, and dynamic content generation.

## Features

- **Dynamic Form Validation**: Real-time validation for movie release years (1895-2025)
- **Data Persistence**: Uses cookies to remember user inputs across sessions
- **Local Storage Management**: Stores movie information in browser's local storage
- **Country Selection**: Dropdown with 30+ countries for movie origin
- **Interactive UI**: Responsive design with hover effects and animations
- **Error Handling**: User-friendly error messages for invalid inputs
- **AI Prompt Generation**: Creates formatted prompts for AI poster generation

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Local Storage API
- Cookie Management
- Responsive Web Design

## Project Structure

```
├── favoriteMovie.html    # Main application file with HTML, CSS, and JavaScript
├── background.png        # Background image for the application
├── .gitignore           # Git ignore rules
└── README.md            # Project documentation
```

## How It Works

1. **Form Input**: Users enter movie title, select country, input release year, and describe favorite characters
2. **Validation**: Application validates year range (1895-2025) and required fields
3. **Cookie Storage**: Valid inputs are saved as cookies for 100 days
4. **Data Persistence**: Form fields are automatically populated from cookies on page reload
5. **Prompt Generation**: Creates formatted AI prompt for movie poster creation
6. **Local Storage**: Stores initial form data structure in browser storage

## Usage

1. Open `favoriteMovie.html` in a web browser
2. Fill in the movie information:
   - Enter movie title
   - Select country from dropdown
   - Enter release year (1895-2025)
   - Describe favorite characters
3. Click "Submit" to generate the AI prompt
4. View the generated prompt in the "Your AI prompt" section
5. Form data will be remembered for future visits

## Sample Output

```
Your prompt: Create a poster of the movie "The Godfather" filmed in United States and released in 1972 with the following characters: Vito Corleone, Michael Corleone, Sonny Corleone
```

## Key Programming Concepts Demonstrated

- **DOM Manipulation**: Dynamic content updates and form handling
- **Event Handling**: Form submission and validation
- **Browser Storage**: Local storage and cookie management
- **Input Validation**: Pattern matching and range validation
- **Error Handling**: User-friendly error messaging
- **Responsive Design**: CSS media queries and flexible layouts
- **Data Persistence**: Cross-session data retention

## Author

Veronica Pankova  
Date: March 2025