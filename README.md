# My Daily Tasks - Todo Application

A static Todo Application webpage built with semantic HTML and Tailwind CSS for
DigiSkills 3.0 Batch-05, Full Stack Development with MERN (FSD404),
Hands-on Exercise No. 1.

## Features (design only in this exercise)

- Add-task form with task title, due date, and priority drop-down
- All / Active / Completed filter buttons
- Sample task list with checkbox, priority label, due date, Edit and Delete
- Tailwind CSS utility classes for layout and styling
- Colour-coded Low, Medium, and High priority labels
- Completed tasks shown with a line-through style
- Responsive layout for mobile, tablet, and desktop using Tailwind breakpoints (sm, md)

## Project Structure

```
todo-application/
|-- index.html
|-- css/
|   `-- style.css
|-- src/
|   `-- input.css
|-- tailwind.config.js
`-- README.md
```

## How to Run

Open `index.html` in any web browser. The Tailwind CSS is already compiled
into `css/style.css`. To rebuild it after changing classes, run:

```
npx tailwindcss -i src/input.css -o css/style.css --content index.html
```
