# Mini WhatsApp: Express & MongoDB Practice

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white)

A mini chat application being built to practice connecting a **Node.js/Express** backend to **MongoDB** using **Mongoose**, with server-side rendering through **EJS**.

> **Status: Work in progress.** Viewing and creating chats is done. The remaining CRUD operations will be added next.

## Features

* **Root Route (`GET /`)**: Sends a simple message to confirm that the server is working.
* **Index Route (`GET /chats`)**: Fetches all chats from the database with `Chat.find()` and displays the sender, message, and receiver (`index.ejs`).
* **New Route (`GET /chats/new`)**: Shows a form to write a new chat (`new.ejs`), opened from the "New Chat" button.
* **Create Route (`POST /chats`)**: Reads the form data from `req.body`, adds the `created_at` time, saves the chat to the database, and redirects to `/chats`.
* **Sample Data (`init.js`)**: Inserts a few initial chats into the database using `insertMany()`.

## Database Schema

Database: `whatsapp`

| Field        | Type     | Rules                   |
|--------------|----------|-------------------------|
| `from`       | `String` | required                |
| `to`         | `String` | required                |
| `msg`        | `String` | maximum 50 characters   |
| `created_at` | `Date`   | required                |

## Project Structure

```text
mini_whatsapp/
├── models/
│   └── chat.js             # Chat schema and model
├── public/
│   └── style.css           # Stylesheet for the chat list
├── views/
│   ├── index.ejs           # Page showing all chats
│   └── new.ejs             # Form for creating a new chat
├── index.js                # Express server, DB connection & routes
├── init.js                 # Script to insert sample chats
└── README.md               # Project documentation
```

## Errors Faced

* **Typing mistake in a field name**: Wrote `form` instead of `from`, so data was not being inserted into the database. Since `from` is a required field, the validation failed. Finding this error took a long time.
* **Takeaway**: Field names must match exactly across the form's `name` attribute, `req.body`, and the schema. Checking the error printed in the terminal by `.catch()` helps locate such mistakes faster.

## Learnings

Building this project so far provided hands-on experience with:

* Connecting an Express application to MongoDB using `mongoose.connect()`.
* Keeping the schema and model in a separate `models` folder and exporting it with `module.exports`.
* Applying schema rules such as `required` and `maxLength`.
* Using `async/await` to fetch data before rendering a page.
* Rendering database records dynamically in EJS using a loop.
* Parsing form data with `express.urlencoded({ extended: true })`.
* Saving a new document with `save()` and redirecting after the request.
* Serving static files from the `public` directory.
* Debugging data insertion problems caused by typing mistakes.

## Upcoming Topics

* Edit & Update route
* Delete (Destroy) route - I'll complete these tomorrow or the day after tomorrow
