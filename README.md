# Daily Task Tracker
### Phantoms AI – "Who Controls Whom: You or AI?"

## 1. Project Overview
Daily Task Tracker is a simple web application designed to help users organize their daily tasks and track their progress.

The project was built with AI assistance, then tested and examined to understand how its code works and how to improve it manually.

## 2. Problem Statement
Some people struggle with organizing their daily routines, remembering tasks, and deciding what to do first.

This application provides a simple way to list tasks and track completed work.

## 3. Features
- Add new tasks.
- Mark tasks as completed.
- Delete tasks.
- Display total tasks.
- Display completed tasks.
- Display remaining tasks.
- Press Enter to add a task.

## 4. Technologies Used
- HTML
- CSS
- JavaScript

No backend or database is required.

## 5. How to Run
1. Download or clone the repository.
2. Open the project folder.
3. Open `index.html` in your browser.
4. Start adding your tasks.

## 6. Testing and Failure Cases

| Test Case | Expected Result | Result |
|---|---|---|
| Empty input | Show an error message | Passed |
| Spaces-only input | Prevent adding an empty task | Passed |
| Script-like input | Display it as text without executing it | Passed |

## 7. Manual Improvement
The original application required clicking the Add button to add a task.

I manually added Enter-key support using an `onkeydown` event.

This allows users to press Enter to add a task, making the application easier to use.

## 8. User Feedback
The application was tested by the same person who described the original organization problem.

The participant successfully used all the main features without assistance.

Their feedback:
- They would use the application because it helps organize their day.
- They suggested improving the visual appearance.

## 9. Conclusion
This project helped me explore the difference between generating code with AI and understanding, testing, and improving that code myself.

It also showed the importance of testing an application with a real user.

---

**Project:** Daily Task Tracker  
**Course/Team:** Phantoms AI