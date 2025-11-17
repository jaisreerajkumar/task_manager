# React + Vite
# 📋 Task Management App

A modern, feature-rich task management application built with React, featuring routing, form validation, and advanced table operations. This project demonstrates intermediate-level React concepts including custom hooks, state management, and localStorage persistence.
## ✨ Features

### 🧭 Routing
- **Custom Hash-based Router** implementation
- Multiple pages: Home, Create Task, Edit Task
- Dynamic route parameters for task editing
- Seamless navigation with back buttons

### 📝 Form Management
- **Custom `useForm` Hook** for state management
- Real-time form validation
- Field-level error handling
- Touch tracking for better UX
- Required field validation
- Form reset functionality

### 🗂️ Advanced Table Features
- **Sorting**: Click column headers to sort by Title, Priority, or Due Date
- **Filtering**: Multi-filter support for Priority and Status
- **Search**: Real-time search across task titles and descriptions
- **Pagination**: 5 tasks per page with page navigation
- **Color-coded Priority Badges**: Visual priority indicators
- **Interactive Status Toggle**: Click to cycle through task statuses

### 💾 Data Persistence
- **localStorage Integration**: All tasks persist across sessions
- Automatic save on every change
- Sample tasks included for quick start

### 🎨 Modern UI/UX
- Beautiful gradient background
- Responsive design (mobile-friendly)
- Smooth transitions and hover effects
- Icon-based actions with Lucide React
- Status indicators with visual icons
- Confirmation dialogs for destructive actions

## 🚀 Demo

![Task Manager Demo](demo.gif)

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/task-management-app.git
cd task-management-app
```

2. **Install dependencies**
```bash
npm install
```

3. **Run the development server**
```bash
npm run dev
```

4. **Open your browser**
```
http://localhost:5173
```

## 🛠️ Tech Stack

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library
- **localStorage** - Client-side data persistence

## 📁 Project Structure

```
task-management-app/
├── src/
│   ├── App.jsx           # Main application component
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles with Tailwind
├── public/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

## 🎯 Key Components

### Custom Hooks
- **`useForm`**: Manages form state, validation, and errors

### Routing Components
- **`Router`**: Custom hash-based router
- **`Route`**: Route matching with parameters
- **`Link`**: Navigation component

### Page Components
- **`HomePage`**: Displays task table with filters and pagination
- **`CreateTaskPage`**: Form for creating new tasks
- **`EditTaskPage`**: Form for editing existing tasks

## 📚 Usage

### Creating a Task
1. Click the **"New Task"** button
2. Fill in the task details (Title, Description, Priority, Due Date)
3. Click **"Create Task"**

### Editing a Task
1. Click the **Edit icon** (pencil) on any task
2. Modify the task details
3. Click **"Update Task"**

### Deleting a Task
1. Click the **Delete icon** (trash) on any task
2. Confirm the deletion

### Filtering and Sorting
- Use the **dropdown filters** to filter by Priority or Status
- Click **column headers** to sort the table
- Use the **search bar** to find specific tasks

### Changing Task Status
- Click the **status icon** to cycle through:
  - Pending → In Progress → Completed

## 🔧 Configuration

### Adjust Items Per Page
In `HomePage` component, modify:
```javascript
const itemsPerPage = 5; // Change this number
```

### Customize Priority Colors
In `getPriorityColor` function:
```javascript
const getPriorityColor = (priority) => {
  switch(priority) {
    case 'high': return 'text-red-600 bg-red-50';
    case 'medium': return 'text-yellow-600 bg-yellow-50';
    case 'low': return 'text-green-600 bg-green-50';
  }
};
```

## 🧪 Learning Outcomes

This project demonstrates:
- ✅ React Hooks (useState, useEffect)
- ✅ Custom Hook creation
- ✅ Component composition
- ✅ Form handling and validation
- ✅ Client-side routing
- ✅ localStorage API
- ✅ Array methods (map, filter, sort)
- ✅ Conditional rendering
- ✅ Event handling
- ✅ State management
- ✅ Props drilling
- ✅ Pagination logic
- ✅ Search and filter algorithms

## 🚀 Building for Production

```bash
npm run build
```

The build output will be in the `dist/` folder.

### Preview Production Build
```bash
npm run preview
```

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Known Issues

- None at the moment

## 🔮 Future Enhancements

- [ ] Add task categories/tags
- [ ] Implement drag-and-drop reordering
- [ ] Add task due date reminders
- [ ] Export tasks to CSV/JSON
- [ ] Dark mode toggle
- [ ] Backend integration with REST API
- [ ] User authentication
- [ ] Task sharing and collaboration
- [ ] Calendar view
- [ ] Task attachments

**Your Name**
- GitHub: [@yourusername]https://github.com/jaisreerajkumar/task_manager/
- LinkedIn: [Your Name](https://linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Lucide Icons](https://lucide.dev)

Give a
