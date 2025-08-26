# 📚 Online Library System

A React-based **Online Library System** built as part of the assignment.

## 🎯 Objective
The objective of this project is to create a simple **Online Library System** where users can:
- Browse books by category
- Search books by title/author
- View book details
- Add new books (with Redux state management)
- Handle invalid routes with a 404 page

---

## 🛠️ Tech Stack
- **React** (Vite)
- **React Router DOM** (for routing)
- **Redux Toolkit** (for state management)
- **TailwindCSS** (for styling)

---

## 📌 Features

### 1. Home Page (15 Marks)
- ✅ Landing page with welcome message and book categories
- ✅ Popular books list with "View Details"
- ✅ Navigation bar: **Home | Browse Books | Add Book**

### 2. Browse Books Page (20 Marks)
- ✅ List of books filtered by category  
- ✅ Dynamic routing (`/books/:category`)  
- ✅ Each book has a "View Details" link  
- ✅ Search functionality (filter by title/author)  

### 3. Book Details Page (15 Marks)
- ✅ Dynamic route for selected book  
- ✅ Shows book title, author, description, and rating  
- ✅ "Back to Browse" link  

### 4. Add Book Page (30 Marks)
- ✅ Form to add a new book  
- ✅ Uses **Redux** to manage books state  
- ✅ After submission, redirects to **Browse Books** with new book visible  
- ✅ Form validation for required fields  

### 5. 404 Page (10 Marks)
- ✅ Custom "Page Not Found" screen  
- ✅ Includes a link back to Home  

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/online-library-system.git
cd online-library-system

2. Install dependencies
npm install


3. Run the development server
npm run dev

🧪 Folder Structure
src/
│── components/     # Reusable components (Navbar, BookCard, etc.)
│── pages/          # Home, Browse, Details, AddBook, NotFound
│── redux/          # Redux store, slices
│── App.jsx         # App routes
│── main.jsx        # Entry point

GitHub Repo https://github.com/
