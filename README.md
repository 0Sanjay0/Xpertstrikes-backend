# XpertStrikes – Backend

## Overview

This repository contains the backend service for the XpertStrikes business website.

The backend provides REST APIs that support the frontend application and handles communication with the MongoDB Atlas database.

## Key Features

- REST API development using Express.js
- MongoDB Atlas database integration
- Backend support for website functionality
- API-based communication with the frontend
- Organized backend architecture using routes, controllers, models, and configuration modules

## Technology Stack

### Backend

- Node.js
- Express.js
- REST APIs

### Database

- MongoDB Atlas
- Mongoose

### Deployment

- Render

## API

The backend provides a small set of REST APIs supporting the core functionality of the XpertStrikes website.

The APIs are consumed by the React.js frontend.

## Project Structure

```text
xpertstrikes-backend/
├── config/
├── controllers/
├── models/
├── routes/
├── .gitignore
├── package-lock.json
├── package.json
├── server.js
└── README.md
```

## Frontend

This backend is used by the XpertStrikes frontend application.

[View Frontend Repository](https://github.com/0Sanjay0/Xpertstrikes-frontend)

## Getting Started

### Prerequisites

Make sure the following are installed:

- Node.js
- npm
- MongoDB Atlas account

### Clone the Repository

```bash
git clone https://github.com/0Sanjay0/Xpertstrikes-backend
cd xpertstrikes-backend
```

### Install Dependencies

```bash
npm install
```

### Run Locally

Start the development server:

```bash
npm run dev
```

## Deployment

The backend is deployed using Render.

## Live API

[View Deployed Backend](YOUR_RENDER_URL)

## Project Status

The backend was developed as part of the XpertStrikes business website project and is deployed as a supporting API service for the frontend application.
