# FlashPeek 🎯

A child-friendly flashcard memory training game built with the MERN stack (MongoDB, Express, React, Node.js). FlashPeek challenges users to observe an image for 15 seconds, then answer related questions to test and improve their cognitive memory skills.

## 🎮 Features

- **Interactive Memory Game**: View images for 15 seconds and answer questions based on what you saw
- **Admin Panel**: Easy content management for creating and managing flashcards
- **Deck System**: Organize flashcards into different decks (miscellaneous, children, etc.)
- **Beautiful UI**: Modern, responsive design with smooth animations
- **Score Tracking**: Earn points for correct answers

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **MongoDB** - Either:
  - MongoDB Atlas (cloud database) - [Sign up free](https://www.mongodb.com/cloud/atlas)
  - MongoDB Community Edition (local installation)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd FlashPeek-A-MERN-Based-Cognitive-Memory-Training-System
```

### 2. Backend Setup

Navigate to the backend directory and install dependencies:

```bash
cd backend
npm install
```

#### Environment Variables

Create a `.env` file in the `backend` directory:

```bash
touch .env
```

Add the following environment variables to `.env`:

```env
MONGO_URI=your_mongodb_connection_string
PORT=6000
```

**Getting your MongoDB connection string:**

- **MongoDB Atlas**: 
  1. Sign up at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
  2. Create a free cluster
  3. Click "Connect" → "Connect your application"
  4. Copy the connection string (replace `<password>` with your database password)
  5. Example: `mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/flashpeek?retryWrites=true&w=majority`

- **Local MongoDB**: 
  - `mongodb://localhost:27017/flashpeek`

#### Start the Backend Server

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
npm start
```

The backend server will run on `http://localhost:6000` (or the PORT specified in `.env`).

### 3. Frontend Setup

Open a new terminal, navigate to the frontend directory, and install dependencies:

```bash
cd frontend
npm install
```

#### Start the Frontend Development Server

```bash
npm start
```

The frontend will automatically open in your browser at `http://localhost:3000`.

### 4. Verify Installation

- Backend API: Visit `http://localhost:6000` - You should see "FlashPeek API running"
- Frontend App: Visit `http://localhost:3000` - You should see the FlashPeek homepage

## 📁 Project Structure

```
FlashPeek-A-MERN-Based-Cognitive-Memory-Training-System/
├── backend/
│   ├── models/
│   │   └── Question.js          # MongoDB schema for flashcards
│   ├── routes/
│   │   └── questions.js         # API routes for questions
│   ├── server.js                # Express server setup
│   ├── package.json
│   └── .env                     # Environment variables (create this)
│
├── frontend/
│   ├── public/
│   │   ├── images/              # Static images
│   │   └── index.html
│   ├── src/
│   │   ├── api/
│   │   │   └── questions.js     # API client functions
│   │   ├── components/
│   │   │   └── Header.jsx       # Navigation header
│   │   ├── pages/
│   │   │   ├── HomePage.jsx     # Landing page
│   │   │   ├── PlayPage.jsx     # Game page
│   │   │   └── AdminPage.jsx    # Admin panel
│   │   ├── ui/                  # Reusable UI components
│   │   ├── App.js               # Main app component
│   │   └── index.js             # Entry point
│   └── package.json
│
└── README.md
```

## 🔌 API Endpoints

### Questions

- `GET /api/questions` - Get all questions (optional query: `?deck=children`)
- `GET /api/questions/decks` - Get all available decks
- `POST /api/questions` - Create a new flashcard
- `DELETE /api/questions/:id` - Delete a flashcard

### Example Request

```bash
# Get all questions
curl http://localhost:6000/api/questions

# Get questions from a specific deck
curl http://localhost:6000/api/questions?deck=children

# Create a new question
curl -X POST http://localhost:6000/api/questions \
  -H "Content-Type: application/json" \
  -d '{
    "deck": "children",
    "imageUrl": "https://example.com/image.jpg",
    "questions": [{
      "question": "What color is the car?",
      "options": ["Red", "Blue", "Green", "Yellow"],
      "correctAnswer": 0
    }]
  }'
```

## 🎯 How to Play

1. **Start Game**: Click "Start Playing" from the homepage
2. **Observe**: Study the image for 15 seconds
3. **Answer**: Answer multiple-choice questions based on the image
4. **Score**: Earn points for correct answers!

## 🛠️ Available Scripts

### Backend

- `npm start` - Start the production server
- `npm run dev` - Start the development server with auto-reload

### Frontend

- `npm start` - Start the development server
- `npm run build` - Build for production
- `npm test` - Run tests

## 🐛 Troubleshooting

### Backend won't start

- Check that MongoDB is running (if using local MongoDB)
- Verify `.env` file exists and contains correct `MONGO_URI`
- Ensure port 6000 (or your specified PORT) is not already in use

### Frontend can't connect to backend

- Ensure backend server is running
- Check that the proxy in `frontend/package.json` matches your backend PORT
- Verify CORS is enabled in the backend (it should be by default)

### MongoDB connection errors

- Verify your MongoDB connection string is correct
- For MongoDB Atlas: Ensure your IP is whitelisted in Network Access
- Check that your MongoDB credentials are correct

## 📝 Adding Your First Flashcard

1. Navigate to `/admin` in your browser
2. Fill in the form:
   - **Deck**: Select a deck (e.g., "children", "miscellaneous")
   - **Image URL**: Enter a URL to an image
   - **Question**: Enter your question
   - **Options**: Add 4 answer options
   - **Correct Answer**: Select which option is correct (0-3)
3. Click "Add Question"
4. Start playing to see your new flashcard!

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 🎓 Technologies Used

- **Frontend**: React, React Router, Tailwind CSS, Framer Motion, Lucide Icons
- **Backend**: Node.js, Express, MongoDB, Mongoose
- **Development**: Nodemon, React Scripts

## 📧 Support

If you encounter any issues or have questions, please open an issue on the repository.

---

**Happy Memory Training! 🧠✨**
