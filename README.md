# 🌍 Wanderlust – Explore the World

**Wanderlust** is a full-stack web application inspired by travel and accommodation booking platforms. It allows users to explore travel destinations, create and manage property listings, and share their experiences through reviews.

The application provides user authentication, listing management, image uploads, and review functionality.

## ✨ Features

- **User Authentication** – Secure user registration, login, and logout using Passport.js.
- **Explore Listings** – Browse available travel and accommodation listings.
- **Create Listings** – Authenticated users can create new listings with images and details.
- **Manage Listings** – Listing owners can edit and delete their listings.
- **Reviews & Ratings** – Users can add reviews and delete their own reviews.
- **Image Uploads** – Upload and store listing images using Cloudinary.
- **Category-Based Browsing** – Explore listings based on categories.
- **Location-Based Browsing** – View listings through location-based filtering.
- **Session Management** – Persistent sessions using MongoDB.
- **Flash Messages** – Display success and error notifications.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| EJS | Server-side templating |
| Bootstrap / CSS | Frontend styling |
| Passport.js | Authentication |
| Cloudinary | Image storage |
| Multer | File uploads |
| Joi | Server-side validation |
| Express Session | Session management |
| Connect-Mongo | MongoDB session storage |

## 📁 Project Structure

```text
Wanderlust/
│
├── controller/          # Application controllers
├── models/              # Mongoose database models
├── routes/              # Express routes
├── views/               # EJS templates
├── public/              # Static CSS, JS and images
├── Utils/               # Utility functions
├── init/                # Database initialization
│
├── cloudConfig.js       # Cloudinary configuration
├── middleware.js        # Custom middleware
├── schema.js            # Joi validation schemas
├── app.js               # Main application entry point
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/parmodsheoran/wanderlust.git
```

### 2. Navigate to the project directory

```bash
cd wanderlust
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory and add the following variables:

```env
ATLASDB_URL=your_mongodb_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
```

**Note:** 
- Create a MongoDB database and provide its connection string.
- Create a Cloudinary account to obtain your image storage credentials.
- Never share your `.env` file or commit sensitive credentials to GitHub.

### 5. Start the application

```bash
node app.js
```

For development with automatic restarts:

```bash
npx nodemon app.js
```

### 6. Open in your browser

```text
http://localhost:8080
```

## 🔐 Authentication & Authorization

Wanderlust uses Passport.js with a local authentication strategy.

- Users can register and log in.
- Only authenticated users can create listings and reviews.
- Only listing owners can edit or delete their listings.
- Only review authors can delete their reviews.
- Sessions are stored in MongoDB.

## ☁️ Image Uploads

The application integrates Cloudinary for image management.

- Images are uploaded using Multer.
- Cloudinary handles image storage.
- Listing images are stored in the `Wanderlust_DEV` Cloudinary folder.

## 🚀 Future Improvements

- Add interactive maps for listing locations.
- Integrate a booking and reservation system.
- Add advanced search and filtering.
- Implement pagination for listings.
- Add user profile management.
- Improve responsive UI and user experience.

## 👨‍💻 Author

**Parmod Sheoran**

- GitHub: [@parmodsheoran](https://github.com/parmodsheoran)
- Project Repository: [Wanderlust](https://github.com/parmodsheoran/wanderlust)

---

⭐ If you like this project, consider giving it a star on GitHub!

**Happy Exploring! 🌍**
