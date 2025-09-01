# Overview

This is a full-stack affiliate product management system built with React, Express, and TypeScript. The application allows users to browse affiliate products from different countries and provides an admin interface for managing the product catalog. The system supports multiple affiliate links per product based on geographic regions, making it suitable for international affiliate marketing.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React 18** with TypeScript for the client-side application
- **Vite** as the build tool and development server with hot module replacement
- **Wouter** for lightweight client-side routing instead of React Router
- **TanStack Query** for server state management, caching, and API calls
- **React Hook Form** with Zod validation for form handling and validation
- **Tailwind CSS** with **shadcn/ui** component library for styling and UI components
- **Radix UI** primitives for accessible, unstyled UI components

## Backend Architecture
- **Express.js** server with TypeScript for the REST API
- **Session-based authentication** using express-session with memory store
- **In-memory storage** using a Map-based implementation for products (no database currently)
- RESTful API endpoints for product CRUD operations and authentication
- **Zod schemas** shared between client and server for type safety

## Data Models
- **Product schema** with fields for title, description, image URL, and country-specific affiliate links
- **Country links** as an array of objects containing country and affiliate link pairs
- **Session management** for admin authentication state

## Build and Deployment
- **ESBuild** for server-side bundling in production
- **Vercel deployment** configuration with separate builds for client and server
- Development and production environment configurations
- TypeScript compilation with path aliases for clean imports

## Authentication System
- Simple password-based admin authentication (password: "se24power")
- Session persistence with configurable expiration
- Protected admin routes with middleware authentication checks
- Automatic redirection for unauthenticated admin access

## Frontend Features
- **Responsive design** with mobile-first approach using Tailwind breakpoints
- **Search functionality** for filtering products by title and description
- **Image fallback handling** for broken product images
- **Toast notifications** for user feedback on actions
- **Loading states** and error handling throughout the application

# External Dependencies

## Database
- Currently using **in-memory storage** (Map-based implementation)
- **Drizzle ORM** configured but not actively used (schema defined for future database integration)
- **@neondatabase/serverless** included for potential Neon PostgreSQL integration

## UI and Styling
- **Tailwind CSS** for utility-first styling
- **shadcn/ui** component system with Radix UI primitives
- **Lucide React** for icons
- **Google Fonts** (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)
- **Bootstrap Icons** for additional iconography

## Development Tools
- **Replit integration** with cartographer plugin and runtime error overlay
- **PostCSS** with Autoprefixer for CSS processing
- **ESLint** and **TypeScript** for code quality and type checking

## Session Management
- **express-session** with **memorystore** for session persistence
- **connect-pg-simple** included for potential PostgreSQL session storage

## External Services
- **Unsplash** for sample product images
- **Amazon affiliate links** for different geographic regions (US, UK, Canada)
- **Vercel** platform for deployment and hosting