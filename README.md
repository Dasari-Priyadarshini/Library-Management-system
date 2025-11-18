Objective

Develop a simple Library Management System in Java that can manage books and users, allowing basic operations like issuing and returning books. The project helps build a strong understanding of Object-Oriented Programming (OOP) concepts such as classes, objects, encapsulation, and interaction between classes.

Tools Required

Java (JDK 8 or above)

VS Code / IntelliJ IDEA / Any Java IDE

Terminal / Command Prompt to run the program

Deliverables

A multi-class Java project containing:

Book.java

User.java

Library.java

Main.java (to run the program)

Mini Guide / Hints
1. Create Classes

Book class
Fields: bookId, title, author, isIssued
Methods: getters/setters, issueBook(), returnBook()

User class
Fields: userId, name
Methods: getters/setters

Library class
Fields: ArrayList<Book> books, ArrayList<User> users
Methods:

addBook(Book b)

addUser(User u)

issueBook(int bookId, int userId)

returnBook(int bookId)

showAllBooks()

 2. Implement Issue & Return

When a user wants to issue a book:

Check if the book exists.

Check if it is not already issued.

Mark it as issued.

When returning:

Check book exists.

Mark as not issued.

Outcome

By completing this project, you will gain:

A solid understanding of Object-Oriented Programming

Hands-on experience with multi-class structures

Ability to manage relationships between objects

Improved logic-building and Java coding skills
