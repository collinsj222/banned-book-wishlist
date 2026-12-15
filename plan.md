1. Problem
This book wishlist contains books I'd like to read or receive as gifts, and lets friends and family browse the list and recommend books for me to read.
2. Questions and Answers
Who is the intended audience, and what should they be able to do?
My friends and family are the intended audience. They should be able to view the current wishlist and submit book recommendations of their own.
How should the books be organized?
Books will be grouped by genre, with genre headings listed alphabetically and book titles listed alphabetically within each genre.
What happens when a friend submits a book that's already on the wishlist?
The program will not create a duplicate entry. It will check whether the existing book has been recommended. If it is false, it will change to true. If it is already true, it will remain unchanged.
What happens when a friend submits a new book?
The program will add the new book to the wishlist, mark it as recommended, update the displayed list, and thank the friend for the recommendation.
What happens if a friend doesn't know the book's genre?
The friend can leave the genre field blank. The program will store "Unknown" internally and display the book under an "Uncategorized" heading.
Who can edit or remove books?
Friends can submit recommendations only. Editing or removing books will be reserved for me as the owner, if those features are added in the future.

3. Inputs
Each book will be stored as an object with four properties:
title — the book's title.
author — the author's name.
genre — the book's genre, or "Unknown" if not known.
recommended — a true/false value.
The original 50 books will be randomly selected from a banned-book list. They will start with recommended: false.
Friends will enter:
Book title (required).
Author (required).
Genre (optional).
The program will automatically set recommended to true for new recommendations.
The program will check for duplicates using both the book title and author.
4. Steps
Display the page title, a short introduction, and two navigation links: "Browse Wishlist" and "Recommend a Book."
Load the original collection of 50 randomly selected books from the banned-book list.
Organize the books by genre, alphabetize the genre headings, and alphabetize the titles within each genre.
Display the organized book collection.
Allow a visitor to submit a book recommendation.
Check that the required title and author fields have been completed.
Search the wishlist for a book with both the same title and author.
If the book already exists, check its recommended value. Change it to true if it is false; otherwise, leave it unchanged. Do not add a duplicate.
If the book is new, add it to the collection and set recommended to true.
If a new book has no genre, store "Unknown" and display it under "Uncategorized." If an existing book already has a genre, keep that genre.
Update the displayed wishlist immediately, maintaining alphabetical order, and show the appropriate confirmation message.

5. Outputs
The page will display:
A welcome heading and short introduction describing the wishlist.
A "Browse Wishlist" link.
A "Recommend a Book" link.
The book collection grouped and alphabetized by genre and title.
A recommendation form.
A confirmation message after a recommendation is submitted.
Confirmation messages:
New book: "Thank you for your recommendation!"
Duplicate book: "Thank you! That title is already on the list, but is now marked as recommended!"
6. Test Cases
Test 1 — New book recommendation
Starting situation: The submitted book is not already on the wishlist.
Action: A friend submits the book through the recommendation form.
Expected result: The program adds the book under its genre in alphabetical order, sets recommended to true, updates the wishlist, and thanks the viewer.
Test 2 — Duplicate book not previously recommended
Starting situation: The book is already on the wishlist with recommended: false.
Action: A friend submits the same title and author.
Expected result: The program does not add a duplicate. It changes recommended to true and informs the viewer that the book is already on the list but is now marked as recommended.
Test 3 — New book with unknown genre
Starting situation: A friend wants to recommend a book but doesn't know its genre.
Action: The friend submits the title and author but leaves the genre blank.
Expected result: The program stores "Unknown" as the genre, sets recommended to true, and displays the book under "Uncategorized," in alphabetical order.

Test 4 — Author name missing
Starting situation: A friend wants to recommend a book but doesn't know the author's name.
Action: The friend tries to submit the form without an author.
Expected result: The program will not accept the submission until the author field is completed.
7. Pseudocode
Display the page title, introduction, and navigation links.
Load the array containing 50 book objects.
Organize the books by genre.
Alphabetize the genre headings and book titles within each genre.
Use a loop to go through the books and display each one under the appropriate genre heading.
When a visitor submits the recommendation form, check that the title and author are entered.
Call a function named processRecommendation() to handle the submission.
Inside the function, search the book array for a matching title and author.
If a match is found:
Do not add another book.
Change recommended to true if necessary.
Keep the existing genre.
Display the duplicate-book confirmation.
If no match is found:
Create a new book object.
Set recommended to true.
If the genre is blank, store "Unknown".
Add the new object to the array.
Display the new-book confirmation.
Organize and alphabetize the updated collection.
Update the wishlist on the page without requiring a page reload.
Future Improvements
Display counts of books by genre or recommendation status.
Allow me to remove books.
Allow me to edit book details, including correcting unknown genres. Editing and removal would be available only to me as the owner.
Save recommendations permanently so they appear for everyone who visits the wishlist, across different visits and devices.
