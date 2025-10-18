# Portfolio App - Advanced React Course

This is a personal portfolio project built as part of the Meta Advanced React course on Coursera.

## Features

- **Header**: Fixed header with social media links and smooth scrolling navigation
- **Landing Section**: Hero section with avatar and introduction
- **Projects Section**: Grid display of featured projects
- **Contact Form**: Fully validated form with Formik and Yup
- **Responsive Design**: Built with Chakra UI for a modern, professional look
- **Animations**: Header hide/show animation based on scroll direction

## Technologies Used

- React 18
- Chakra UI
- Formik
- Yup
- Font Awesome
- Framer Motion

## Getting Started

### Installation

```bash
npm install
```

### Running the App

```bash
npm start
```

The app will open at [http://localhost:3000](http://localhost:3000).

### Building for Production

```bash
npm build
```

## Project Structure

```
src/
├── components/
│   ├── Alert.js
│   ├── Card.js
│   ├── ContactMeSection.js
│   ├── Footer.js
│   ├── FullScreenSection.js
│   ├── Header.js
│   ├── LandingSection.js
│   └── ProjectsSection.js
├── context/
│   └── alertContext.js
├── hooks/
│   └── useSubmit.js
├── App.js
└── index.js
```

## Features Implementation

### 1. Header Component
- Social media icons linking to external profiles
- Internal navigation with smooth scrolling
- Animated hide/show behavior based on scroll direction

### 2. Landing Section
- Avatar display
- Professional greeting
- Role description

### 3. Projects Section
- Grid layout of project cards
- Project images, titles, and descriptions
- Hover effects and "See more" links

### 4. Contact Form
- Formik for form state management
- Yup for validation schemas
- Real-time validation feedback
- Success/error alerts
- Form reset on successful submission

## License

This project is for educational purposes as part of the Meta Advanced React course.

