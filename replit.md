# Roofing Cost Calculator

## Overview

This is a full-stack web application for calculating roofing costs, designed for Torrance Roofing Masters. The project includes both a React-based web application and a standalone HTML calculator that can be embedded in WordPress sites. The calculator supports both residential and commercial roofing projects with comprehensive material options, job types, and complexity factors.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React with TypeScript**: Modern React application using functional components and hooks
- **Vite Build System**: Fast development server and optimized production builds
- **UI Component Library**: Extensive use of Radix UI primitives with custom styling
- **Styling**: Tailwind CSS with shadcn/ui component system for consistent design
- **State Management**: React Query for server state management, local state with useState/useContext
- **Routing**: Wouter for lightweight client-side routing

### Backend Architecture
- **Express.js Server**: Node.js backend with TypeScript support
- **Database Layer**: Drizzle ORM with PostgreSQL support configured for Neon Database
- **API Structure**: RESTful endpoints with Express routing
- **Session Management**: PostgreSQL-based session storage with connect-pg-simple
- **Development Tools**: Hot reload with Vite middleware integration

### Component Architecture
- **Design System**: Comprehensive UI component library based on shadcn/ui
- **Accessibility**: Radix UI primitives ensure ARIA compliance and keyboard navigation
- **Responsive Design**: Mobile-first approach with Tailwind responsive utilities
- **Form Handling**: React Hook Form with Zod validation schemas

### Standalone Calculator
- **Vanilla Implementation**: Self-contained HTML/CSS/JavaScript calculator for WordPress embedding
- **Real-time Calculations**: Dynamic cost calculations based on material, size, and complexity
- **Professional Styling**: CSS custom properties for easy theme customization
- **Responsive Design**: Works across all device sizes without external dependencies

### Data Architecture
- **Schema Definition**: Centralized database schema using Drizzle ORM
- **Type Safety**: Full TypeScript integration from database to frontend
- **Validation**: Zod schemas for runtime type checking and form validation
- **Migrations**: Database migration system with Drizzle Kit

### Configuration Management
- **Environment Variables**: Centralized configuration for database connections
- **Build Configuration**: Separate development and production build processes
- **Path Aliases**: TypeScript path mapping for clean imports
- **PostCSS Pipeline**: Automated CSS processing with Tailwind and Autoprefixer

## External Dependencies

### Core Framework Dependencies
- **React 18**: Frontend framework with TypeScript support
- **Express.js**: Backend web server framework
- **Vite**: Build tool and development server
- **Tailwind CSS**: Utility-first CSS framework

### Database and ORM
- **Neon Database**: Serverless PostgreSQL database service
- **Drizzle ORM**: Type-safe SQL ORM with migration support
- **connect-pg-simple**: PostgreSQL session store for Express

### UI and Styling Libraries
- **Radix UI**: Unstyled, accessible UI primitives
- **shadcn/ui**: Pre-built component library built on Radix UI
- **Lucide React**: Icon library for consistent iconography
- **class-variance-authority**: Type-safe variant API for component styling

### Form and Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: TypeScript-first schema validation library
- **@hookform/resolvers**: Integration between React Hook Form and validation libraries

### Developer Experience
- **TypeScript**: Static type checking across the entire stack
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing and optimization
- **Replit Integration**: Development environment integration with error overlays and debugging tools

### Additional Utilities
- **TanStack React Query**: Server state management and caching
- **date-fns**: Date manipulation and formatting utilities
- **clsx/twMerge**: Conditional class name utilities for styling