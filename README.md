# Todo App

A clean, minimal to-do list built with vanilla HTML, CSS, and JavaScript using DOM event delegation.

**Live Demo:** https://mdsaimon0114.github.io/todo-app/ *(available after enabling GitHub Pages)*

## What It Does

- Loads with two starter tasks (`Eat` and `Sleep`)
- Adds new tasks from the text input when clicking **Add Task**
- Removes any task (existing or newly added) by clicking its **X** button

## How It Is Done

- **HTML (`index.html`):** Keeps the structure simple with a heading (`<h1>`), text `<input>`, **Add Task** `<button>`, and an unordered list (`<ul>`) of `<li>` task items containing `<button class="del">X</button>`.
- **CSS (`style.css`):** Uses CSS Grid directly on `body` to place the input and button side-by-side above the task list without extra wrapper elements. Styled in a dark emerald minimal aesthetic (`#06130e` canvas, `#0f231b` task cards, `#10c981` / `#087a50` primary button gradient, subtle hover states, and `Space Grotesk`, `Inter`, and `JetBrains Mono` typography) matching [saimon-cse.web.app](https://saimon-cse.web.app). Stacks the input and button cleanly on screens narrower than `420px`.
- **JavaScript (`script.js`):**
  - Attaches a `click` listener to the **Add Task** button that creates a new `<li>`, sets its text from `inp.value`, appends a `<button class="del">X</button>`, adds the item to `<ul>`, and clears the input field.
  - Uses **event delegation** on `<ul>` instead of binding a listener to each delete button: when a click hits a `BUTTON` (`event.target.nodeName == "BUTTON"`), it removes `event.target.parentElement` (the parent `<li>`).

## Project Structure

```text
todo-app/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run Locally

No build step or dependencies are needed.

1. Clone this repository:
   ```bash
   git clone https://github.com/mdsaimon0114/todo-app.git
   ```
2. Open `index.html` in your browser.

## Built With

- HTML5
- CSS3 (Grid & Flexbox)
- Vanilla JavaScript (DOM Manipulation & Event Delegation)

## Author

**Md. Saimon** — [GitHub](https://github.com/mdsaimon0114) · [Portfolio](https://saimon-cse.web.app)
