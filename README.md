# Online Exam Portal

A JSP and MySQL web application for running multiple-choice programming tests. It grades each candidate as soon as they submit, and lets recruiting companies filter candidates by grade or technology.

![Java](https://img.shields.io/badge/Java-JSP-orange)
![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1)

The project was built to practise **JSP, JDBC and MySQL**. It uses plain HTML forms with no CSS, and it is not hosted anywhere.

## Who uses it

| Role | What they can do | Pages |
|---|---|---|
| **Candidate** | Sign up with a technology, log in, take the test, submit their result, see their report card, and leave a review | `user.html`, `signupuser.html`, `loginuser.jsp`, `exam.jsp`, `result.jsp`, `candidate.jsp`, `report.jsp`, `review.jsp` |
| **Company** | Sign up, log in, and filter candidates by grade or by technology | `signupcompany.jsp`, `logincompany.jsp`, `filterbygrade.jsp`, `filterbytechnology.jsp` |
| **Administrator** | Add or remove companies, and read candidate reviews | `admin.html`, `add.jsp`, `delete.jsp`, `feed-back.jsp` |

## How the test works

1. `exam.jsp` loads every question from the `test` table and shows four radio-button options for each.
2. `result.jsp` compares the answers with the `answer` table, in order. Each correct answer is worth 5 points, so 20 questions add up to 100.
3. The score becomes a grade: **A+** (90 or more), **A** (80–89), **B+** (70–79), **C** (60–69) or **D** (below 60).
4. The candidate confirms their name and password, and `candidate.jsp` saves the result to the `candidate` table.

## Project structure

```
html/        # Static entry pages and forms (Index.html is the start page)
src code/    # JSP pages: database logic and responses
```

## Database setup

All pages connect to `jdbc:mysql://127.0.0.1:3306/examportal` as user `root` with password `1234`. Change these settings in each JSP file to match your MySQL setup.

The table layout below is worked out from the queries in the JSP files:

```sql
CREATE DATABASE examportal;
USE examportal;

CREATE TABLE detail        (name VARCHAR(50), password VARCHAR(50), technology VARCHAR(50));   -- candidates
CREATE TABLE companydetail (name VARCHAR(50), password VARCHAR(50), location VARCHAR(100));
CREATE TABLE test          (ques TEXT, op1 VARCHAR(200), op2 VARCHAR(200), op3 VARCHAR(200), op4 VARCHAR(200));
CREATE TABLE answer        (ans VARCHAR(200));   -- one row per question, same order as `test`
CREATE TABLE candidate     (name VARCHAR(50), technology VARCHAR(50), password VARCHAR(50), correct VARCHAR(10), grade VARCHAR(5));
CREATE TABLE review        (review TEXT);
```

Each answer in `answer` must match the text of the correct option exactly, because the app compares the selected option's text.

## Running it

1. Install a servlet container such as **Apache Tomcat**, and add the **MySQL Connector/J** JAR to its `lib/` folder.
2. Create a web app folder in `webapps/`, then copy the files from `html/` and `src code/` into it, all in the same folder.
3. Create the database with the SQL above, and add some questions and answers.
4. Start Tomcat and open `http://localhost:8080/<your-app>/Index.html`.

## Known issues

These are worth fixing before anyone uses the app for real:

- **Missing pages.** `signupuser.html` posts to `signupuser.jsp`, and `Index.html` links to `Company.html`, but neither file is in the repository. Until `signupuser.jsp` exists, add candidates to the `detail` table by hand.
- **The grade logic has a bug.** The `if (p >= 60 && p < 70) ... else grade = "D"` branch runs last, so it overwrites the earlier grades. Every score outside 60–69 ends up as **D**. Using `else if` throughout fixes this.
- **Questions are shown in database order**, not at random.
- **Logins check only the user name.** `loginuser.jsp` and `logincompany.jsp` never check the password.
- **Security:** passwords are stored in plain text, and the database credentials are written into every page.
