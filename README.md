# HTML Foundations – Code Review & Debugging

## 📌 Assessment Overview

This project is part of the **HTML Foundations – Code Review & Debugging** practical assessment.

The purpose of this assessment is to identify deliberate errors in an HTML document, explain why they are incorrect, understand their impact, and implement the correct HTML5 solution.

---

## 🎯 Objectives

The assessment demonstrates the following skills:

- Creating valid HTML5 documents
- Using semantic HTML elements correctly
- Maintaining a proper heading hierarchy
- Applying accessibility best practices
- Making web pages responsive
- Securing external links
- Understanding block and inline elements
- Debugging and validating HTML code

---

## 🔍 Errors Identified

The original HTML document contained **8 deliberate errors**:

### 1. Missing `<!DOCTYPE html>`

The HTML5 doctype declaration was missing.

**Impact:**  
The browser may enter quirks mode and the document may not follow HTML5 standards consistently.

**Correction:**

```html
<!DOCTYPE html>