HTML Foundations — Code Review & Debugging

Part 1: Code Review and Error Identification

Error 1 — Missing <!DOCTYPE html>

Problem: The document does not begin with the HTML5 doctype declaration.

Why it is incorrect: The doctype tells the browser that the document should be interpreted as HTML5.

Impact: Without it, browsers may enter quirks mode, which can cause inconsistent rendering and HTML validation issues.

Correct implementation:

<!DOCTYPE html>

Error 2 — Missing viewport meta tag

Problem: The <head> does not contain a viewport meta tag.

Why it is incorrect: The viewport tag tells browsers, especially mobile browsers, how to control the page's dimensions and scaling.

Impact: The page may not display correctly on mobile devices and may appear zoomed out or have poor responsive behavior.

Correct implementation:

<meta name="viewport" content="width=device-width, initial-scale=1.0">

Error 3 — <div> used instead of <nav>

Problem: A generic <div> is used to contain the main navigation links.

Why it is incorrect: <nav> is the semantic HTML element intended for navigation links.

Impact: A <nav> element improves document structure and allows screen readers and other assistive technologies to identify the navigation region more easily. Using <div> is less semantic.

Correct implementation:

<nav>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
</nav>

Error 4 — Heading hierarchy skips <h2>

Problem: The page uses <h1>John Doe</h1> followed by <h3>About Me</h3>.

Why it is incorrect: Heading levels should normally follow a logical hierarchy. An <h3> should be a subsection of an <h2>.

Impact: Skipping the <h2> makes the document structure less logical for users and assistive technologies and can negatively affect accessibility and content organization.

Correct implementation:

<h1>John Doe</h1>
<h2>About Me</h2>

Error 5 — <img> is missing an alt attribute

Problem: The image has no alternative text.

Why it is incorrect: Images should have an alt attribute that describes their purpose or content when appropriate.

Impact: Screen-reader users cannot understand the purpose of the image. This is an accessibility issue.

Correct implementation:

<img src="profile.jpg" alt="Profile picture of John Doe">

Error 6 — <span> used as a block container

Problem: A <span> is being used to contain two paragraph elements.

Why it is incorrect: <span> is a generic inline element and is not intended to be used as a general block-level container.

Impact: This creates invalid/incorrect HTML structure and can cause unexpected layout or rendering behavior.

Correct implementation:

<div>
    <p>I am learning web development.</p>
    <p>I enjoy building websites.</p>
</div>

Error 7 — target="_blank" without rel="noopener"

Problem: The external GitHub link opens in a new tab using target="_blank" but does not include a safe rel value.

Why it is incorrect: A newly opened page can potentially receive access to the originating window through window.opener in relevant browser contexts.

Impact: This is a security concern, especially when linking to external websites.

Correct implementation:

<a
    href="https://github.com/johndoe"
    target="_blank"
    rel="noopener noreferrer">
    GitHub Profile
</a>

Error 8 — Closing tag mismatch in the footer

Problem: The code contains <p>Copyright 2026</footer>.

Why it is incorrect: The <p> element must be closed with </p>, and the <footer> element must then be closed with </footer>.

Impact: The HTML structure is invalid and browsers may repair the markup unpredictably.

Correct implementation:

<footer>
    <p>Copyright 2026</p>
</footer>

Part 2: Corrected HTML

The complete corrected HTML document is provided in index.html.

Validation and Quality Checklist

HTML5 doctype included.

Character encoding included.

Responsive viewport meta tag included.

Semantic <nav> element used.

Logical heading hierarchy used.

Image has descriptive alternative text.

<div> is used as the generic block container instead of <span>.

External link uses target="_blank" with rel="noopener noreferrer".

Footer tags are correctly closed.

Document structure follows HTML5 standards.

Conclusion

The original document contained eight deliberate errors involving HTML validity, semantics, accessibility, responsiveness, and external-link security. After correcting these issues, the document follows HTML5 standards, uses semantic elements appropriately, provides accessible image text and heading structure, supports responsive display, and securely handles the external link.