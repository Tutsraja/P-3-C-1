# P-3-C-1
1.3. Interactive Blog Post with Comments (3 hours) Create an interactive blog post with comments using HTML5, CSS3, and JavaScript. The blog post should include a title, author, content, and a comment section. Use JavaScript to enable users to submit comments and display them on the page.

Program:-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Blog Post</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>My Blog</h1>
    </header>
    <main>
        <article>
            <h2>Web Technologies</h2>
            <p><strong>Author:</strong> K. Rajashekar</p>
            <p>Welcome to Web Technologies world, We design/create Beautiful and Interactive websites</p>
        </article>
        <section id="comments">
            <h3>Comments</h3>
            <ul id="commentList">
                <!-- Comments will be appended here by JavaScript -->
            </ul>
            <form id="commentForm">
                <label for="name">Name:</label><br>
                <input type="text" id="name" name="name" required><br><br>
                <label for="comment">Comment:</label><br>
                <textarea id="comment" name="comment" rows="4" required></textarea><br><br>
                <button type="submit" onclick="addComment()">Submit Comment</button>
            </form>
        </section>
    </main>
    <footer>
        <p align="center"><a href="https://www.tutsraja.com/">Tuts Raja</a>&copy; 2024 My Blog</p>
    </footer>
    <script src="script.js"></script>	
</body>
</html>

Script.js:-
function addComment() {
    // Get the values from the form
    var name = document.getElementById('name').value;
    var comment = document.getElementById('comment').value;
    if(name!="" && comment!=""){
    // Create a new list item for the comment
    var li = document.createElement('li');
    li.innerHTML = '<strong>' + name + '</strong>: ' + comment;

    // Add the new comment to the list
    var commentList = document.getElementById('commentList');
    commentList.appendChild(li);

    // Clear the form fields
    document.getElementById('name').value = '';
    document.getElementById('comment').value = '';
    }
    // Prevent form submission
    return false;
}

Styles.css:-
/* Basic reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Styling for the header */
header {
    background-color: lightblue;
    padding: 20px;
    text-align: center;
}

/* Styling for the main content area */
main {
    padding: 20px;
    margin: 20px;
    background-color: lightgray;
}

/* Styling for the comments section */
#comments {
    margin-top: 30px;
}

#commentList {
    list-style-type: none;
    margin-bottom: 20px;
}

#commentList li {
    background-color: white;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ddd;
    border-radius: 5px;
}

form {
    margin-top: 20px;
}

label {
    font-weight: bold;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 5px;
    margin-bottom: 20px;
    border: 1px solid #ddd;
    border-radius: 5px;
}

button {
    padding: 10px 20px;
    background-color: lightblue;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: deepskyblue;
}

/* Styling for the footer */
a, footer {
    text-align: center;
    padding: 10px;
    background-color: #333;
    color: white;
    text-decoration: none;
}

