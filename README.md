# To-Do List Application

A simple and elegant to-do list application with local storage functionality. Built with vanilla HTML, CSS, and JavaScript—no dependencies required!

## Features

✅ **Add Tasks** - Create new to-do items with a single click  
✅ **Mark Complete** - Check off tasks as you complete them  
✅ **Delete Tasks** - Remove individual tasks  
✅ **Filter Tasks** - View all, active, or completed tasks  
✅ **Local Storage** - All tasks are automatically saved to your browser's local storage  
✅ **Task Counter** - See how many active tasks you have  
✅ **Clear Completed** - Bulk delete all completed tasks  
✅ **Responsive Design** - Works on desktop, tablet, and mobile devices  
✅ **Persistent Data** - Tasks remain even after closing the browser  

## Getting Started

### Option 1: Open Directly in Browser
1. Simply open `index.html` in your web browser
2. Start adding tasks!

### Option 2: Use a Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js with http-server
npx http-server
```

Then navigate to `http://localhost:8000` in your browser.

## How to Use

1. **Add a Task:**
   - Type your task in the input field
   - Click "Add Task" or press Enter
   
2. **Mark as Complete:**
   - Click the checkbox next to a task to mark it as complete
   - Completed tasks will appear strikethrough
   
3. **Delete a Task:**
   - Click the "Delete" button next to any task
   
4. **Filter Tasks:**
   - Click "All" to see all tasks
   - Click "Active" to see incomplete tasks
   - Click "Completed" to see finished tasks
   
5. **Clear Completed:**
   - Click "Clear Completed" to remove all finished tasks at once

## Project Structure

```
todo-app/
├── index.html      # HTML markup
├── styles.css      # Styling and responsive design
├── script.js       # JavaScript logic and local storage
└── README.md       # This file
```

## Technical Details

### Local Storage
- Tasks are automatically saved to browser's `localStorage` under the key `todoList`
- Data persists across browser sessions
- Each task includes:
  - Unique ID (timestamp)
  - Task text
  - Completion status
  - Creation timestamp

### Security
- HTML escaping prevents XSS attacks
- Input validation for empty tasks
- Confirmation dialogs for bulk delete operations

### Browser Compatibility
- Works in all modern browsers (Chrome, Firefox, Safari, Edge)
- Requires JavaScript enabled
- Uses modern ES6 JavaScript features

## Customization

### Change Storage Key
Edit `script.js` and modify the `storageKey` variable:
```javascript
this.storageKey = 'myCustomKey';
```

### Change Colors
Edit `styles.css` and modify the color variables:
```css
--primary-color: #667eea;
--accent-color: #764ba2;
```

### Add More Features
Ideas to extend the app:
- Due dates for tasks
- Priority levels
- Task categories/tags
- Search/filter by text
- Dark mode toggle
- Export/import tasks
- Recurring tasks

## Troubleshooting

**Tasks not saving?**
- Check if localStorage is enabled in your browser
- Check browser console for errors (F12)
- Try clearing browser cache and reloading

**Styling looks broken?**
- Ensure you're opening `index.html` and not just viewing the file
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)

## License

MIT License - Feel free to use, modify, and distribute this project!

## Contributing

Found a bug or want to add a feature? Feel free to create an issue or submit a pull request!

## Author

Created as a simple project starter for learning vanilla JavaScript and local storage.
