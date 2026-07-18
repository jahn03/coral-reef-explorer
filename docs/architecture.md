# Coral Reef Explorer Architecture

## Project Overview

Coral Reef Explorer is an interactive web application that allows users to explore coral reefs around the world through an interactive map.

The application combines geographic visualization, environmental data, species information, and AI-powered explanations.

---

# Technology Stack

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Leaflet
- Axios

Purpose:
Creates the interactive user interface and map experience.

---

## Backend

- Node.js
- Express
- TypeScript

Purpose:
Provides APIs for retrieving reef information and communicating with external services.

---

## Database

- PostgreSQL
- Prisma ORM

Purpose:
Stores reef information, species, threats, restoration projects, and historical events.

---

# System Architecture

User

↓

React Frontend

↓

Express REST API

↓

PostgreSQL Database

External APIs:

- NOAA Coral Reef Watch
- GBIF Species Data
- Image APIs

---

# Main Features

## Interactive Map

Users can:

- Explore reefs worldwide
- Click reef locations
- View reef information

## Reef Profiles

Each reef displays:

- Location
- Species
- Health status
- Threats
- Bleaching history
- Restoration projects

## AI Assistant

Users can ask questions about:

- Reef health
- Conservation
- Species
- Climate impacts
