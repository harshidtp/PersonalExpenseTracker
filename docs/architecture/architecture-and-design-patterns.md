# Architecture & Design Patterns

## Overview

This project follows a clean, scalable architecture suitable for a full-stack web application with AI and voice features.

---

## High-Level Architecture

Frontend (React)
→ REST API
→ Backend (Node.js + Express)
→ Service Layer (Business Logic & AI)
→ Database

---

## Backend Architecture

### Pattern Used

- MVC (Model-View-Controller)
- Service Layer Pattern

### Responsibilities

- Controllers: Handle HTTP requests and responses
- Services: Business logic, AI categorization, voice parsing
- Models: Database schemas
- Middlewares: Authentication, validation

---

## Frontend Architecture

### Pattern Used

- Component-Based Architecture
- Container / Presentation Pattern

### Structure

- Pages: Screens (Dashboard, Expenses)
- Components: Reusable UI
- Services: API communication
- Context: Global state management

---

## AI & Voice Design Pattern

### Strategy Pattern

Different AI strategies can be swapped without affecting the core system:

- Rule-based categorization
- Voice NLP parsing
- Future ML models

---

## Benefits

- Scalable
- Testable
- Easy to maintain
- Industry-standard
