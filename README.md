# Contact Manager App

A simple and elegant web-based contact management application that allows you to add, view, and delete contacts with persistent storage.

## Features

- **Add Contacts**: Create new contacts with name, email, phone number, and profile image
- **View Contacts**: Display all saved contacts in an organized list format
- **Delete Contacts**: Remove contacts from your list
- **Persistent Storage**: All contacts are saved in browser's localStorage, so data persists across sessions
- **Theme Switching**: Toggle between light and dark themes with preference saved
- **Responsive Design**: Clean, modern UI with responsive layout
- **Icons**: Font Awesome icons for enhanced visual design

## Tech Stack

- **HTML5**: Markup and structure
- **CSS3**: Styling with CSS variables for theming
- **JavaScript**: Core functionality and DOM manipulation
- **LocalStorage API**: Client-side data persistence
- **Font Awesome**: Icon library

## Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Open `index.html` in your web browser

No server or dependencies required - it runs entirely in the browser!

## Usage

### Adding a Contact

1. Fill in the contact form with the following information:
   - **Name**: Full name of the contact
   - **Email**: Email address
   - **Phone**: Phone number
   - **Image URL**: Link to a profile image

2. Click the submit button to add the contact
3. The contact will appear in the contact list on the left side

### Viewing Contacts

All your contacts are displayed in the left panel with:
- Profile image (circular thumbnail)
- Contact name
- Email address
- Phone number

### Deleting Contacts

Click the delete icon (trash bin) on any contact to remove it from your list.

### Switching Themes

Use the theme toggle switch to switch between light and dark modes. Your preference is automatically saved.

## Project Structure

```
Contact manager app/
├── index.html      # Main HTML file with form and contact list
├── script.js       # JavaScript logic for contact management
├── style.css       # Styling and theme configuration
└── README.md       # Project documentation
```

## Features in Detail

### LocalStorage Integration
- Contacts are automatically saved to browser's localStorage
- Data persists even after closing the browser
- Retrieved and displayed automatically on page load

### Responsive Layout
- Two-column layout: contact list on the left, form on the right
- Mobile-friendly design
- Flexible styling with CSS variables

### Theme Support
- Light and dark theme options
- User preference saved in localStorage
- CSS variables for easy theme customization

## Browser Compatibility

Works on all modern browsers that support:
- ES6 JavaScript
- LocalStorage API
- CSS Grid/Flexbox

## Future Enhancements

- Search functionality
- Edit existing contacts
- Export/Import contacts
- Contact categories or groups
- Advanced filtering options
- Form validation improvements


## Author

Contact Manager App - A simple web-based contact management solution.
