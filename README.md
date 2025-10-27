# Working Hours Web Application

A web application built with Express.js that is only accessible during working hours (Monday to Friday, 9 AM to 5 PM).

## Features

- **Three Pages**: Home, Our Services, and Contact Us
- **Working Hours Restriction**: The application is only accessible Monday-Friday, 9 AM - 5 PM
- **Responsive Design**: Modern and clean UI with gradient colors
- **Navigation Bar**: Easy navigation between all pages

## Project Structure

```
vide_1/
├── server.js              # Express server and middleware
├── package.json           # Project dependencies
├── views/                 # HTML pages
│   ├── home.html
│   ├── services.html
│   └── contact.html
├── public/                # Static files
│   ├── closed.html       # Page shown outside working hours
│   └── css/
│       └── style.css     # Styles for all pages
└── README.md
```

## Installation

1. Install dependencies:
```bash
npm install
```

## Usage

2. Start the server:
```bash
npm start
```

3. Open your browser and navigate to:
- http://localhost:3000/ - Home page
- http://localhost:3000/services - Our Services page
- http://localhost:3000/contact - Contact Us page

## How It Works

- The application uses a custom middleware `checkWorkingHours` that verifies:
  - Current day is Monday through Friday (day 1-5)
  - Current time is between 9 AM and 5 PM (hour 9-16)
  
- If accessed outside working hours, users will see the "We're Currently Closed" page
- All routes are protected by this middleware

## Technologies Used

- **Express.js**: Web server framework
- **HTML/CSS**: Frontend markup and styling
- **Node.js**: Runtime environment

