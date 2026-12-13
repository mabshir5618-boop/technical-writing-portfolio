HTML and CSS Website Development Guide

1. Introduction

HTML and CSS are two essential technologies used to create websites.

- HTML (HyperText Markup Language) defines the structure and content of a webpage.
- CSS (Cascading Style Sheets) controls the appearance and layout of a webpage.

Together, they help developers build attractive and organized websites.

2. What Is HTML?

HTML is a markup language used to structure webpage content.

HTML elements can display:

- Headings
- Paragraphs
- Images
- Links
- Lists
- Tables
- Forms

Example of HTML

<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
    <p>This is my first webpage.</p>
</body>
</html>

3. Basic HTML Structure

An HTML document contains several important elements.

Element| Purpose
"<!DOCTYPE html>"| Declares an HTML5 document
"<html>"| Contains the webpage
"<head>"| Contains page information
"<title>"| Sets the browser tab title
"<body>"| Contains visible webpage content

4. Common HTML Elements

Headings

HTML provides six heading levels.

<h1>Main Heading</h1>
<h2>Second Heading</h2>
<h3>Third Heading</h3>

Paragraphs

Use the paragraph element to display text.

<p>This is a paragraph.</p>

Links

Use the anchor element to create links.

<a href="https://www.google.com">Visit Google</a>

Images

Use the image element to display pictures.

<img src="image.jpg" alt="Example picture">

Lists

Unordered list:

<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>

5. What Is CSS?

CSS is a stylesheet language used to control how HTML elements look.

CSS can change:

- Text colours
- Background colours
- Font sizes
- Spacing
- Borders
- Page layouts

Example of CSS

body {
    background-color: lightblue;
    font-family: Arial, sans-serif;
}

h1 {
    color: darkblue;
    text-align: center;
}

6. CSS Selectors

CSS selectors identify the HTML elements to style.

Element Selector

p {
    color: green;
}

Class Selector

.highlight {
    color: red;
}

ID Selector

#heading {
    font-size: 30px;
}

7. CSS Properties

Property| Purpose
"color"| Changes text colour
"background-color"| Changes background colour
"font-size"| Changes text size
"margin"| Adds outside spacing
"padding"| Adds inside spacing
"border"| Adds a border
"text-align"| Aligns text

8. Connecting CSS to HTML

There are three common ways to apply CSS:

1. Inline CSS
2. Internal CSS
3. External CSS

External CSS is commonly used because it keeps styling separate from HTML.

Example:

<link rel="stylesheet" href="style.css">

Place this inside the HTML "<head>" element.

9. Practical Website Example

Create a file named "index.html" and add:

<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Welcome!</h1>
    <p>I am learning HTML and CSS.</p>
</body>
</html>

Create another file named "style.css" and add:

body {
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
    text-align: center;
    padding: 40px;
}

h1 {
    color: green;
}

p {
    color: #333333;
    font-size: 18px;
}

10. Best Practices

1. Use clear and meaningful HTML elements.
2. Indent code properly.
3. Use descriptive class names.
4. Add alternative text to images.
5. Keep HTML and CSS organized.
6. Test webpages in a browser.
7. Make websites responsive for different screen sizes.

11. Conclusion

HTML provides webpage structure, while CSS controls its presentation.

Understanding both technologies is an important first step towards becoming a web developer.

This project demonstrates beginner-level technical writing through explanations, code examples, tables, and practical instructions.

Project: HTML and CSS Website Development Guide

Portfolio: Technical Writing Portfolio
