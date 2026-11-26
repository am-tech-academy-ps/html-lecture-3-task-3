# 📚 Bookworm Corner

> **HTML Essentials · Lecture 3 · Assignment 3: Model Answer**
>
> An online bookstore page built with semantic HTML only. No CSS file, no `<style>` element.

---

## 👩‍🏫 Author

**Haneen Al-Masri**  
AM Technology Academy

## 📖 About the project

Bookworm Corner is a small online bookstore page that shows three classic books with prices, ratings, a quote and contact details.

The goal is to practice choosing the **best HTML tag for the meaning** of each piece of content.

---

## 📚 The 3 books

### 1. Pride and Prejudice
- **Author:** Jane Austen
- **Why it's in the store:** A clever love story where first impressions turn out to be wrong.

### 2. Frankenstein
- **Author:** Mary Shelley
- **Why it's in the store:** A classic that asks big questions about science and responsibility.

### 3. The Alchemist
- **Author:** Paulo Coelho
- **Why it's in the store:** A short, hopeful story about following your dream.

---

## 🏷️ HTML tags used and where

### 1. Document structure
- `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>`
- **Where:** Whole page.
- **Meaning:** Basic document structure.

### 2. Metadata
- `<meta charset>`, `<meta viewport>`, `<meta description>`, `<title>`
- **Where:** Inside `<head>`.
- **Meaning:** Page settings and tab name.

### 3. Headings
- `<h1>`, `<h2>`, `<h3>`
- **Where:** Store name, section titles, book titles.
- **Meaning:** Heading levels.

### 4. Text and separators
- `<p>`, `<br>`, `<hr>`
- **Where:** Throughout the page.
- **Meaning:** Paragraphs, line breaks, and dividers.

### 5. Images
- `<img>`
- **Where:** Three book covers.
- **Meaning:** Displays images using `src`, `alt`, and `width`.

### 6. Text emphasis and formatting
- `<strong>` — The word "Dream" in the slogan; strongly important.
- `<em>` — The word "every" in the slogan; emphasized voice.
- `<b>` and `<i>` — "Limited" and "fresh"; bold and italic for looks only.
- `<small>` — Delivery note and footnote text; smaller side text.
- `<mark>` — Best Seller label; highlighted text.

### 7. Price changes
- `<del>` and `<ins>`
- **Where:** Old and new prices.
- **Meaning:** Removed and added text.

### 8. Special text elements
- `<abbr title>` — ISBN; displays the full meaning on hover.
- `<sup>` — Footnote marker; superscript.
- `<sub>` — The 2 in H₂O; subscript.
- `<cite>` — Book titles; identifies creative works.
- `<q>` — Short reader review; inline quotation.
- `<blockquote cite>` — Quote from Pride and Prejudice; longer quotation with source information.

### 9. Text direction and contact
- `<bdo dir="rtl">` — "Happy Reading"; changes text direction.
- `<address>` — Contact section; contact information.

### 10. Inline styles
- `style=""` attribute
- **Where:** `<body>` and headings.
- **Meaning:** Background color, text color, and text alignment.

---

## 📁 Project structure

html-lecture-3-bookworm/
│
├── images/
│   ├── pride-and-prejudice.jpg
│   ├── frankenstein.jpg
│   ├── the-alchemist.jpg
│   
│
├── index.html
└── README.md

---

