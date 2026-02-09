# OUR PRIME - Project Instructions

This is a React + Vite application for rail transport online bookings.

## Project Overview

**Name**: OUR PRIME - Rail Transport Online Bookings
**Type**: React Web Application
**Build Tool**: Vite 5.0.8
**Framework**: React 18.2.0

## Project Setup

The project includes:
- React 18.2.0 with React Router for navigation
- Vite as the build tool for fast development
- Modern CSS with responsive design
- Mock data for train bookings demonstration

## Running the Project

```bash
npm install      # Install dependencies
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## File Structure

- `src/` - Source code directory
  - `components/` - Reusable components (Header, Footer, TrainCard)
  - `pages/` - Page components (Home, SearchResults, Booking, Payment)
  - `App.jsx` - Main application component
  - `main.jsx` - Application entry point

- `index.html` - HTML template
- `vite.config.js` - Vite configuration
- `package.json` - Dependencies and scripts
- `README.md` - Project documentation

## Key Features Implemented

1. **Home Page** - Train search interface with filters
2. **Search Results** - Display trains with filtering options
3. **Booking Page** - Seat selection and passenger details
4. **Payment Gateway** - Payment method selection and processing

## Styling

- Global styles in `index.css`
- Component-specific CSS files
- CSS custom properties for theming
- Mobile-responsive design

## Navigation Routes

- `/` - Home page
- `/search` - Search results page
- `/booking/:trainId` - Booking page
- `/payment` - Payment page

## Technology Stack

- **Frontend Framework**: React 18.2.0
- **Routing**: React Router DOM 6.20.0
- **Build Tool**: Vite 5.0.8
- **Styling**: CSS3
- **State Management**: React Hooks (useState, useLocation, useNavigate)

## Development Tips

1. Use `npm run dev` to start the development server
2. All components are in functional form using hooks
3. CSS files are co-located with components
4. Mock data is included in the page components
5. Responsive design with mobile-first approach

## Future Enhancements

- Backend API integration
- User authentication system
- Real payment gateway
- Database for train data
- User profile management
- Booking history
- Email notifications

## Notes

- This is a demo application with mock data
- All payment processing is simulated
- No real transactions are processed
- Suitable for learning and demonstration purposes
