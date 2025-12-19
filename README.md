
# PennyFlow – Expense tracker

_Tracks expenses and income and gives a balance using HTML,CSS,Javascript._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project is a fully responsive Expense Tracker web application that helps users monitor their income and expenses in real time. It dynamically calculates total income, total expenses, and the remaining balance based on user input, providing a clear financial overview at a glance.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Managing personal finances can be difficult without a simple, visual way to track income and expenses. Many users lose track of spending because data is not stored persistently or calculations are done manually.
This project addresses that problem by offering a lightweight, browser-based solution that automatically handles calculations and retains data even after a page reload.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

This project does not use an external dataset.
Instead, it uses user-generated data, where each transaction is stored as an object containing:
- Description
- Amount (positive for income, negative for expense)
- Unique transaction ID
   sAll transaction data is stored in the browser’s localStorage, acting as a client-side dataset.

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- HTML – Structure and layout of the application
- CSS – Responsive styling and UI design
- JavaScript – Application logic, state management, DOM manipulation
- Browser localStorage – Client-side data persistence
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
Penny_Flow/
│
├── index.html
├── README.md
├── salary.png
├── script_updated.js
└── style.css

```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- User input is validated before being processed
- Transaction amounts are converted to numbers for accurate calculations
- Transactions are stored in a structured array of objects
- Data is formatted using locale-based currency formatting for clarity

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

- Clone or download the project files
- Open the index.html file in any modern web browser
- Add income or expense transactions using the form
- View real-time updates to balance, income, and expenses
- Refresh the page — data remains intact due to localStorage

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Category-based expenses
- Monthly filtering
- Charts for expense visualization
- Exporting data to CSV or PDF

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Amrapali Bala**  
📧 Email: amrapalibala51@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/amrapali-bala-546b78252/)  