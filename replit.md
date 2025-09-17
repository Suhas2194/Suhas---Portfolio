# Overview

This is a personal portfolio website for Suhas Bhushan, a PMP certified Program Manager. The application is built as a full-stack web application showcasing professional experience, skills, and achievements in an interactive single-page format. The portfolio highlights experience at major companies like Amazon and DoorDash, with a focus on driver growth, operational excellence, and AI innovation.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript for type safety and component-based architecture
- **Routing**: Wouter for lightweight client-side routing
- **UI Framework**: Shadcn/ui components built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for consistent theming and responsive design
- **State Management**: TanStack Query for server state management and data fetching
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Database ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Database Provider**: Neon Database serverless PostgreSQL
- **Session Management**: Built-in session handling with PostgreSQL session store
- **Development**: Full-stack development server with Vite integration and HMR support

## Data Layer
- **Database**: PostgreSQL with Drizzle schema definitions in shared directory
- **Schema**: User authentication schema with username/password fields
- **Storage Interface**: Abstracted storage layer supporting both memory and database implementations
- **Migrations**: Drizzle migrations system for schema versioning

## Component Architecture
- **Design System**: Comprehensive UI component library with consistent theming
- **Layout**: Responsive design with mobile-first approach
- **Navigation**: Smooth scrolling single-page application with section-based navigation
- **Sections**: Modular portfolio sections (Hero, About, Skills, Experience, Education, Contact)
- **Theming**: CSS custom properties with light/dark mode support

## Development Workflow
- **Type Safety**: Full TypeScript integration across frontend, backend, and shared code
- **Code Organization**: Monorepo structure with client, server, and shared directories
- **Path Aliases**: Configured import aliases for clean code organization
- **Development Tools**: ESBuild for production builds, TSX for development server

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Router (Wouter)
- **TypeScript**: Full TypeScript support across the application
- **Build Tools**: Vite, ESBuild, PostCSS, Autoprefixer

## UI and Styling
- **Component Library**: Radix UI primitives for accessibility
- **Styling**: Tailwind CSS with custom configuration
- **Icons**: Lucide React icon library
- **Fonts**: Google Fonts (Inter) integration
- **Design Tokens**: Class Variance Authority for component variants

## Backend Services
- **Database**: Neon Database serverless PostgreSQL
- **ORM**: Drizzle ORM with Drizzle Kit for migrations
- **Validation**: Zod for runtime type validation
- **Session Management**: Connect-pg-simple for PostgreSQL session storage

## Development and Deployment
- **Replit Integration**: Replit-specific plugins and development tools
- **Error Handling**: Runtime error overlay for development
- **Development Server**: Custom Vite integration with Express middleware
- **Performance**: Date-fns for date utilities, TanStack Query for caching

## Authentication and Security
- **User Management**: Username/password authentication system
- **Session Security**: Secure session handling with PostgreSQL storage
- **Type Safety**: Drizzle Zod integration for schema validation