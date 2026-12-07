---
layout: post
title: "Building a CRUD API with Node.js, Express, and MongoDB"
date: 2026-12-07 12:00:00 -0600
categories: api node express
---

![Building a CRUD API with Node.js, Express and MongoDB]({{ "/assets/images/crud-api-header.png" | relative_url }})

Almost every web app you use is a thin layer over four simple actions: **Create, Read, Update, and Delete**. This week I built a small REST API that does exactly that for a list of students, using Node.js, Express, and MongoDB (through Mongoose). Here's how it's put together and what I learned along the way.

## The Stack

- **Express** handles routing and HTTP requests/responses.
- **MongoDB** stores the data as JSON-like documents.
- **Mongoose** gives MongoDB a schema, so every record has a predictable shape.
- **dotenv** keeps secrets like the database connection string out of the code.
- **nodemon** restarts the server automatically while developing.

## 1. Connecting to the Database

The server reads its connection string from an environment variable instead of hard-coding it. That `.env` file is listed in `.gitignore` so live credentials never end up on GitHub.

{% highlight javascript %}
require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");

const app = express();
const PORT = process.env.PORT || 6000;

mongoose.connect(process.env.DATABASE_URL);
const db = mongoose.connection;
db.on("error", (error) => console.error(error));
db.once("open", () => console.log("Database Connection Established"));

app.use(express.json());
app.use("/students", require("./routes/students"));

app.listen(PORT, () => console.log(`Server running on ${PORT}`));
{% endhighlight %}

`express.json()` is easy to forget, but without it `req.body` is `undefined` and every POST/PATCH silently fails.

## 2. Defining a Model

The Mongoose schema describes what a student looks like. Marking fields as `required` means the database rejects bad data before it's saved.

{% highlight javascript %}
const studentSchema = new mongoose.Schema({
  name:       { type: String, required: true },
  class:      { type: String, required: true },
  created_at: { type: Date, default: Date.now },
});

module.exports = mongoose.model("Student", studentSchema);
{% endhighlight %}

## 3. Mapping CRUD to HTTP

REST APIs pair each CRUD action with an HTTP method. All of my routes live under one resource, `/students`:

| Action | Method   | Route           | Success code |
|--------|----------|-----------------|--------------|
| Create | `POST`   | `/students`     | `201`        |
| Read   | `GET`    | `/students`     | `200`        |
| Read   | `GET`    | `/students/:id` | `200`        |
| Update | `PATCH`  | `/students/:id` | `200`        |
| Delete | `DELETE` | `/students/:id` | `200`        |

## 4. Reusing Logic with Middleware

Three of the routes (get one, update, delete) need to look up a student by ID first. Instead of copying that code three times, I wrote a small middleware function that finds the record, returns a `404` if it doesn't exist, and attaches it to `res` for the next handler:

{% highlight javascript %}
const getStudent = async (req, res, next) => {
  try {
    const student = await Student.findById(req.params.id);
    if (!student) {
      return res.status(404).json({ message: "Student not found" });
    }
    res.student = student;
    next();
  } catch (error) {
    return res.status(500).json({ message: error.message });
  }
};

router.get("/:id", getStudent, (req, res) => res.json(res.student));
{% endhighlight %}

The update route then only changes the fields that were actually sent, which is what makes `PATCH` different from `PUT`:

{% highlight javascript %}
router.patch("/:id", getStudent, async (req, res) => {
  if (req.body.name != null) res.student.name = req.body.name;
  if (req.body.class != null) res.student.class = req.body.class;
  try {
    res.json(await res.student.save());
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});
{% endhighlight %}

## 5. Testing Without a Frontend

Before building any UI, I tested every endpoint with a `.rest` file and the VS Code REST Client extension. It keeps example requests right next to the code and makes it quick to re-run them:

{% highlight http %}
POST http://localhost:6000/students
Content-Type: application/json

{
  "name": "Freddie Mercury",
  "class": "QUEEN"
}
{% endhighlight %}

## Lessons Learned

1. **Status codes matter.** Returning `201` for a create, `400` for bad input, and `404` for a missing record makes the API much easier to consume from React later.
2. **Typos hide in error paths.** A misspelled `res.ststus` or `error.messag` won't show up until something actually fails, so it's worth testing the unhappy paths too.
3. **Keep secrets out of Git.** A `.env` file plus `.gitignore` (along with `node_modules`) should be the first thing set up in any new project.
4. **Middleware keeps routes small.** Pulling the "find by ID" logic into one function removed a lot of duplication.

Next up is wiring this API into a React interface and deploying both so the data can be managed from the browser.
