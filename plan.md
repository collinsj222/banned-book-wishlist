# Reading Wishlist — Project Plan

## 1. Problem

This book wishlist contains books I'd like to read or receive as gifts, and lets friends and family browse the list and recommend books for me to read.

## 2. Questions and Answers

**Who is the intended audience, and what should they be able to do?**

My friends and family are the intended audience. They should be able to view the current wishlist and submit book recommendations of their own.

**How should the books be organized?**

Books will be grouped by genre, with genre headings listed alphabetically and book titles listed alphabetically within each genre.

**What happens when a friend submits a book that's already on the wishlist?**

The program will not create a duplicate entry. If a book with the same title is already on the wishlist, the submission will be rejected and the form will reset.

**What happens when a friend submits a new book?**

The program will add the new book to the wishlist, mark it as recommended, and update the displayed list.

**What happens if a friend doesn't know the book's genre?**

The friend can leave the genre field blank. The program will store "unknown" internally and display the book under an "Uncategorized" heading.

**Who can edit or remove books?**

Friends can submit recommendations only. Editing or removing books will be reserved for me as the owner, if those features are added in the future.

## 3. Inputs

Each book will be stored as an object with four properties:

- `title` — the book's title.
- `author` — an array containing one or more author names.
- `genre` — an array containing one or more genres, or "unknown" if no genre is provided.
- `recommended` — a true/false value.

The original 50 books will be randomly selected from a banned-book list. They will start with `recommended: false`.

Friends will enter:

- Book title (required).
- Author (required; one author per submission).
- Genre (optional; up to two genres can be entered).

The program will automatically set `recommended` to true for new recommendations.

The program will check for duplicates using the book title.

## 4. Steps

1. Display the page title, a short introduction, and two navigation links: "Browse Wishlist" and "Recommend a Book."
2. Load the original collection of 50 randomly selected books from the banned-book list.
3. Organize the books by genre, alphabetize the genre headings, and alphabetize the titles within each genre.
4. Display the organized book collection.
5. Allow a visitor to submit a book
