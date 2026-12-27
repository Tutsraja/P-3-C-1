Here is a ready-to-use `README.md` for your **Interactive Blog Post with Comments** built with HTML5, CSS3, and JavaScript. You can copy and paste this directly into your GitHub repository.

```markdown
# Interactive Blog Post with Comments

A lightweight **Interactive Blog Post** web page built with **HTML5**, **CSS3**, and **vanilla JavaScript**. It displays a blog article with a title, author, and body content, paired with a dynamic comment section where users can submit and view comments immediately in the browser.

---

## Features

- **Blog Post Layout**: Semantic structure featuring a header, article section (title, author, and post content), and footer.
- **Dynamic Comment Submission**: Users can enter their name and comment in the form and append it directly to the comment list (`#commentList`) using DOM manipulation.
- **Form Validation & Reset**: Uses HTML5 `required` attributes and JavaScript empty-string checks, then automatically clears input fields after submission.
- **Clean Styling**: Styled with custom CSS featuring card-like comment items, rounded inputs, and hover states on the submit button.
- **Zero-Build Setup**: Pure front-end project with no external libraries or build tools required.

---

## Tech Stack

- **HTML5** – Semantic structure (`<header>`, `<main>`, `<article>`, `<section>`, `<footer>`)
- **CSS3** – Layout, spacing, borders, and hover styling (`styles.css`)
- **JavaScript (ES6/DOM)** – Dynamic comment creation and form handling (`script.js`)

---

## Project Structure

```text
interactive-blog-post/
├── index.html   # Main HTML page and comment form
├── styles.css   # Page and comment section styling
├── script.js    # JavaScript logic for adding comments
└── README.md    # Project documentation

```

---

## How It Works

1. The user fills out the **Name** (`#name`) and **Comment** (`#comment`) fields inside `#commentForm`.
2. Submitting triggers `addComment()` in `script.js`.
3. If both fields are non-empty, a new `<li>` element containing the author's name and comment is appended to `#commentList`.
4. The form fields are cleared and default form submission is prevented so the page does not reload.

---

## Getting Started

1. **Clone the repository**
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>

```


2. **Ensure consistent filenames**
* Make sure your CSS and JS filenames match the references in `index.html` (`styles.css` and `script.js` in lowercase, especially on Linux/GitHub Pages).


3. **Open in browser**
* Double-click `index.html`, or
* Use the **Live Server** extension in VS Code to preview changes live.



---

## Note on Current Implementation

* **CSS Reset**: Change the `- {` selector at the top of `styles.css` to `* {` so the universal reset applies properly.
* **Persistence**: Comments are stored in memory in the DOM and will reset when the page is refreshed. You can extend this with `localStorage` to persist comments across reloads.
* **Footer Link Style**: In `styles.css`, the `a, footer` rule applies a dark background to links; if you add links inside the blog body later, consider scoping it to `footer, footer a`.

---

## License

This project is open for educational and personal use.

© 2024 [Tuts Raja](https://www.tutsraja.com/) My Blog

```

*(Remember to replace `<your-username>` and `<your-repo-name>` with your actual GitHub repository details.)*

<FollowUp label="Want me to update your JavaScript so comments stay saved using localStorage and prevent page reloads properly?" query="Update my Interactive Blog Post HTML, CSS, and JavaScript to fix the CSS reset, use addEventListener for form submission, and persist comments using localStorage."/>

```
