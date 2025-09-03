# Vena Pictures Dashboard

## Overview

Vena Pictures is a comprehensive business management system designed specifically for wedding photography vendors. The application provides a complete suite of tools for managing clients, projects, freelancers, finances, bookings, and more. It features both an internal dashboard for business operations and public-facing forms for client interactions.

The system is built as a React-based single-page application with TypeScript, currently using mock data and local storage but designed to integrate with Supabase as the backend database and authentication provider.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18.2.0 with TypeScript
- **Styling**: TailwindCSS with custom theme variables and utility classes
- **State Management**: React hooks and local state with custom `usePersistentState` hook for data persistence
- **Component Structure**: Modular component-based architecture with reusable UI components (Modal, StatCard, PageHeader, etc.)
- **Routing**: Hash-based routing system for different views and public pages
- **Build Tool**: Vite for development and bundling

### Authentication System
- **Current**: Mock authentication with predefined users stored in constants
- **Target**: Supabase Auth integration with `signInWithPassword` and session management
- **User Roles**: Admin and Member roles with granular permission system
- **Session Management**: Authentication state managed through custom `useAuth` hook

### Data Management
- **Current State**: Mock data stored in constants with localStorage persistence
- **Data Models**: Comprehensive TypeScript interfaces for all business entities (Client, Project, TeamMember, Transaction, etc.)
- **State Persistence**: Custom `usePersistentState` hook for localStorage integration
- **Target**: Migration to Supabase database with real-time subscriptions

### Core Business Modules
- **Client Management**: Complete client lifecycle from leads to project completion
- **Project Management**: Kanban-style project tracking with status management and team assignments
- **Financial Management**: Multi-pocket financial system, transaction tracking, and payment management
- **Team Management**: Freelancer management with payment tracking and performance notes
- **Asset Management**: Equipment and resource tracking with status monitoring
- **Booking System**: Public booking forms and lead conversion system

### Public Interface System
- **Public Pages**: Booking forms, package displays, feedback collection, and revision submission
- **Template System**: Configurable public page templates with theme support
- **Portal Access**: Separate client and freelancer portals with unique access IDs
- **File Upload**: Base64 file handling (target: Supabase Storage integration)

### UI/UX Design System
- **Theme System**: CSS custom properties for consistent theming with light/dark mode support
- **Responsive Design**: Mobile-first approach with touch-optimized interactions
- **Component Library**: Reusable components with consistent styling and behavior
- **Typography**: Manrope font family with defined weight scales
- **Animation System**: Custom animations for enhanced user experience

### Data Visualization
- **Charts**: Custom DonutChart and InteractiveCashflowChart components
- **Statistics**: Real-time calculation of business metrics and KPIs
- **Calendar Views**: Multi-view calendar system for project scheduling and social media planning
- **Export Functionality**: CSV export capabilities for financial and client data

## External Dependencies

### Core Libraries
- **React & React-DOM**: Frontend framework (v18.2.0)
- **TypeScript**: Type safety and development tooling
- **@vitejs/plugin-react**: Vite React plugin for development
- **Vite**: Build tool and development server

### Target Integrations
- **Supabase**: Database, authentication, and file storage
  - `@supabase/supabase-js`: Client library for Supabase integration
  - Environment variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`
- **Google Gemini AI**: Content generation for social media planning
  - `@google/genai`: AI content generation library
  - Environment variable: `VITE_GEMINI_API_KEY`

### Styling and UI
- **TailwindCSS**: Utility-first CSS framework (loaded via CDN)
- **Google Fonts**: Manrope font family for typography
- **Lucide React Icons**: Icon system (imported via constants)

### Development Tools
- **@types/node**: Node.js type definitions for development
- **Path Resolution**: Custom path aliases configured for cleaner imports

### Browser APIs
- **LocalStorage**: Current data persistence mechanism
- **File API**: File upload and base64 conversion utilities
- **Canvas API**: Digital signature capture functionality
- **Notification API**: Browser notification system for real-time updates