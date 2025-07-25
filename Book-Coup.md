Welcome to the official Wiki for **Book Coup**, your go-to resource for understanding our modern and user-friendly **Library Management System**\!

**Book Coup** isn't just code; it's a meticulously designed platform built with **Next.js** to streamline how books are tracked and borrowed. Here, you'll find in-depth information about its core principles, how it's designed, and practical guides on how to use it, whether you're managing the library or simply looking for your next great read.

-----

## 🚀 The Vision Behind Book Coup

At its core, Book Coup aims to provide an intuitive and efficient digital solution for libraries. Our design centers on **role-based access**, ensuring that both library administrators and students have a tailored experience that meets their specific needs.

  * **For Admins**: We've designed a powerful backend that allows for efficient management of library resources, from adding new books to meticulously tracking every borrowed item. The goal is to simplify complex administrative tasks.
  * **For Users (Students)**: The system is built for ease of use, enabling quick book discovery and a straightforward borrowing process. Our principle here is to make library access as frictionless as possible.

-----

## ✨ Core Principles & Design Choices

### Smart Book ID Generation: A Foundation of Organization

A fundamental design choice in Book Coup is its **Smart Book ID Generation**. Each book receives a unique, self-descriptive ID:

`[TH][FEB][02][2022][FIC][00001]`

This isn't just a random string; it's a carefully structured identifier that conveys crucial information at a glance:

  * `TH`: The first two letters of the book's title – a quick identifier.
  * `FEB`: The month the book was published – useful for categorization and age tracking.
  * `02`: The day the book was added to the system – providing an audit trail.
  * `2022`: The year of publication – key for collection management.
  * `FIC`: The book's category (e.g., Fiction, Non-Fiction) – simplifying searches and filtering.
  * `00001`: A unique sequence number – ensuring no two books are identical.

This design ensures data consistency and makes tracking incredibly efficient.

### Robust User Roles & Permissions

Our system's architecture is built around clear user roles, ensuring secure and appropriate access to features:

| Role      | Permissions                                  | Design Philosophy                                                                     |
| :-------- | :------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Admin** | Add/archive books, track borrowed books      | Full control over library inventory and borrower data for comprehensive management.   |
| **User** | Search and borrow books                      | Streamlined access to the catalog and borrowing process, adhering to library rules.   |

### Strict Borrowing Constraints: Promoting Fairness and Accountability

To maintain the integrity and availability of library resources, Book Coup incorporates strict, yet fair, borrowing constraints:

  * **Max 2 books per student**: This limit is designed to ensure equitable access for all students.
  * **7-day borrowing duration**: A standard period that balances user convenience with timely returns.
  * **₱10/day late fee**: A built-in mechanism to encourage prompt returns and support library resources.
  * **Archived books not borrowable**: Ensures that only relevant and available books are offered.
  * **Books cannot be deleted for audit integrity**: A critical design decision to maintain a complete historical record of the library's collection, crucial for auditing and historical analysis.

-----

## 🖥️ How to Use Book Coup: A Feature Walkthrough

Let's explore the key interfaces and functionalities for both administrators and general users.

### Admin Dashboard: Managing Your Library

The Admin Dashboard is your central hub for library operations:

  * **Add Book Page**: This intuitive interface allows administrators to quickly add new books, capturing all necessary details including title, publication date, category, and generating the unique Book ID.
  * **Book Table**: A comprehensive view of all books in the system. Admins can sort, filter, and manage books (e.g., mark as archived) directly from here. Columns include **Book ID, Title, Publication Date, Category, and Action** options.
  * **Borrowers Table**: Track all borrowing activities at a glance. This table provides essential information about borrowers and their current loans, with columns like **\#, Full Name, Sex, Age, Address, Contact, and Book ID**.

### User View: Discovering and Borrowing Books

The User View is designed for students to easily navigate the library:

  * **Library Page**: Browse the entire collection, filter books by category, and use the search function to find specific titles.
  * **Borrow Book Page**: A straightforward form for submitting borrowing requests. The system automatically checks against borrowing limits and availability.
  * **Borrowed Books**: A personal dashboard for users to view the books they currently have checked out, including due dates.

-----

## 🛠️ Tech Stack: The Engine Behind Book Coup

Book Coup leverages modern and robust technologies for a scalable and efficient system:

  * **Framework**: [[Next.js](https://nextjs.org/)](https://nextjs.org/) - Chosen for its server-side rendering capabilities, performance, and developer experience.
  * **Languages**: HTML, CSS, JavaScript - The foundational web technologies.
  * **Styling**: Tailwind CSS (optional future enhancement) - Planned for utility-first CSS for rapid UI development.
  * **Version Control**: Git & GitHub - Essential for collaborative development and maintaining a clear history of changes.

-----

## 📦 Getting Started: Running Book Coup Locally

For developers or those who want to explore Book Coup firsthand, here's how to get it running on your local machine:

1.  **Clone the repository**: Get the project files onto your computer.
    ```bash
    git clone https://github.com/nekolaiv/book-coup.git
    ```
2.  **Navigate into the directory**:
    ```bash
    cd book-coup
    ```
3.  **Install dependencies**: Download all necessary project libraries.
    ```bash
    npm install
    ```
4.  **Run the development server**: Start the application.
    ```bash
    npm run dev
    ```
5.  Open your web browser and go to [[http://localhost:3000](https://www.google.com/search?q=http://localhost:3000)](https://www.google.com/search?q=http://localhost:3000) to view the application in action.

-----

## 🤝 Contributing to Book Coup

We wholeheartedly welcome contributions\! If you're interested in helping us enhance Book Coup, please follow our contribution guidelines:

1.  **Fork** the repository.
2.  **Create your feature branch**: Ensure your changes are isolated.
    ```bash
    git checkout -b feature/YourFeatureName
    ```
3.  **Make your changes & commit**: Write clear, descriptive commit messages.
    ```bash
    git commit -m "Add: Your feature"
    ```
4.  **Push to your branch** on GitHub:
    ```bash
    git push origin feature/YourFeatureName
    ```
5.  **Submit a Pull Request**: Detail your changes and their purpose.

Please align your contributions with our code style and the overall goals of the project.

-----

## 📄 License

This project is open-source and released under the **MIT License**. For full details, see the [[LICENSE](https://www.google.com/search?q=LICENSE)](https://www.google.com/search?q=LICENSE) file in the repository.

-----

*Disclaimer: Book Coup is an educational and practical system inspired by traditional library management solutions.*