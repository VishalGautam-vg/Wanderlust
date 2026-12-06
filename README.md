# Wanderlust – Travel Listing Web Application

Wanderlust is a full-stack travel listing web application where users can explore travel destinations, create their own listings, and share their experiences through reviews.

The project is built using Node.js, Express.js, MongoDB, and EJS, with authentication, image uploads, and interactive maps.

## Features

- **User Authentication:** User registration, login, and logout using Passport.js.
- **Create Listings:** Users can create new travel listings with details and images.
- **Manage Listings:** Edit and delete listings.
- **Reviews & Ratings:** Users can add and delete reviews for listings.
- **Image Uploads:** Upload and manage listing images using Cloudinary.
- **Interactive Maps:** Display listing locations using Mapbox.
- **Session Management:** Maintain user sessions using Express Session and MongoDB.
- **Authorization:** Restrict certain actions to authenticated users and listing owners.

## Tech Stack

| Category           | Technologies                          |
| ------------------ | ------------------------------------- |
| Frontend           | HTML, CSS, JavaScript, Bootstrap, EJS |
| Backend            | Node.js, Express.js                   |
| Database           | MongoDB, Mongoose                     |
| Authentication     | Passport.js, Passport Local Mongoose  |
| Session Management | Express Session, Connect-Mongo        |
| Image Storage      | Cloudinary, Multer                    |
| Maps               | Mapbox                                |
| Version Control    | Git, GitHub                           |

## Project Structure

```text
MajorProject/
│
├── models/          # Database models
├── routes/          # Application routes
├── controllers/     # Request handling logic (if configured)
├── views/           # EJS templates
├── public/          # CSS, JavaScript and static assets
├── utils/           # Utility functions
├── middleware.js    # Custom middleware
├── app.js           # Main application file
├── cloudConfig.js   # Cloudinary configuration
├── schema.js        # Validation schemas
├── package.json
├── package-lock.json
└── .gitignore
```


## Installation and Setup

### Prerequisites

- Node.js
- MongoDB Atlas account
- Cloudinary account
- Mapbox access token

### 1. Clone the repository

```bash
git clone https://github.com/VishalGautam-vg/Wanderlust.git
```

### 2. Navigate to the project

```bash
cd Wanderlust
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_access_token
```

Replace the placeholder values with your credentials.

**Important:** Never upload your `.env` file or expose your API credentials on GitHub.

### 5. Start the application

```bash
node app.js
```

Open your browser:

```text
http://localhost:5000
```


## Learning Outcomes

Through this project, I gained practical experience in:

- Developing RESTful routes using Express.js.
- Performing CRUD operations using MongoDB and Mongoose.
- Implementing authentication and authorization.
- Managing user sessions with MongoDB.
- Handling file uploads using Multer and Cloudinary.
- Integrating Mapbox for location-based functionality.
- Organizing a full-stack application using MVC principles.

## Future Improvements

- Add advanced search and filtering.
- Improve the user interface and responsiveness.
- Add wishlist functionality.
- Implement more advanced location-based features.

## Repository

GitHub: https://github.com/VishalGautam-vg/Wanderlust

---

**Developed as a full-stack web development project.**
