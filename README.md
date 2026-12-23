<div align="center">

# ETL Lab — Data Integration and Pipeline Fundamentals

**A zero-dependency Node.js ETL pipeline that extracts API data, transforms it into a clean tabular shape and loads a CSV file.**

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSV](https://img.shields.io/badge/Output-CSV-217346?style=flat-square)

</div>

## Overview

This project demonstrates an **Extract → Transform → Load** workflow using only built-in Node.js modules and the native `fetch()` API. No external frameworks or npm packages are required.

```mermaid
flowchart LR
    A[JSONPlaceholder API<br/>/users and /posts] --> B[Extract<br/>native fetch]
    B --> C[Transform<br/>flatten, clean, join, filter]
    C --> D[Load<br/>format CSV and write file]
    D --> E[output.csv]
```

## Pipeline stages

| Stage | What happens |
| --- | --- |
| **Extract** | Fetches users from `jsonplaceholder.typicode.com/users` and posts from `/posts` using `fetch()`. |
| **Transform** | Flattens nested `address`, `geo` and `company` objects; trims and lowercases text; counts posts per user; converts latitude and longitude to numbers; removes records without `@` in the email. |
| **Load** | Builds CSV rows and writes `output.csv` with `fs.writeFileSync()`. |

## Requirements

- **Node.js 18+** for built-in `fetch()` and modern JavaScript support.

## Run the pipeline

```bash
node etl.js
```

The script prints progress to the terminal and writes the cleaned dataset to `output.csv`.

### Output columns

`output.csv` contains **11 columns**:

`id`, `name`, `username`, `email`, `phone`, `city`, `zipcode`, `lat`, `lng`, `company`, `postCount`

## Project structure

```text
.
├── etl.js                 # Main ETL script
├── output.csv             # Generated CSV output
├── src
│   ├── docs               # Lab requirements and assessment PDF
│   └── img                # Terminal and spreadsheet screenshots
└── README.md
```

## Error handling and challenges

### Challenge A — Fetching additional data
Fetches the `/posts` endpoint, counts posts per `userId`, and adds a `postCount` column to each user row. Each user in the JSONPlaceholder dataset has a `postCount` of 10.

### Challenge B — Error handling
The `main()` function uses a `.catch()` block that prints a friendly error message (`[ERROR] ETL pipeline failed: <message>`) and exits with a non-zero status. If the API is unavailable or returns an error, no CSV is written.

### Challenge C — Conditional filtering
Adds a Southern Hemisphere filter after building the rows: `const southern = rows.filter(r => r.lat < 0);`. Seven users remain: IDs 1, 2, 3, 5, 6, 8 and 10.

## Lab assessment — ITSAR2 LAB 1

**Course:** Data Integration and ETL  
**Year and Section:** BSIT – 3B

**Group Members:**

- Curio, Josh Nathan
- Gilera, Rowena
- Gromea, Nehje John
- Guanzon, Jurriel
- Sildora, Jegrick

<details>
<summary><strong>Task 1 — Data inspection</strong></summary>

1. **Which fields are nested objects?**
   `address` and `company`, with `address.geo` nested inside `address`.
2. **What is `data[0].address.city`?**
   `Gwenborough`.

</details>

<details>
<summary><strong>Task 2 — Data transformation</strong></summary>

1. **What does `.split(' ')[0]` do to the phone number?**
   Keeps the substring before the first space, removing extensions such as `x56442` or trailing text.
2. **Why use `parseFloat()` on `lat` and `lng`?**
   Converts latitude and longitude from strings to numeric values for filtering, sorting or arithmetic.
3. **How many records pass the email filter?**
   All 10 records.

</details>

<details>
<summary><strong>Task 3 — Data loading</strong></summary>

1. **How many columns does the CSV have?**
   11 columns: `id`, `name`, `username`, `email`, `phone`, `city`, `zipcode`, `lat`, `lng`, `company`, `postCount`.
2. **What is the company name of the user with `id = 5`?**
   `Keebler LLC`.
3. **What does `fs.writeFileSync()` do compared with `fs.appendFileSync()`?**
   `writeFileSync()` writes the file and replaces existing content. `appendFileSync()` appends to the end, so repeated runs would accumulate duplicate rows instead of replacing them.

</details>

## Visual evidence

### Terminal output

![Terminal output of the ETL pipeline](src/img/terminal_output.png)

### Output opened in a spreadsheet

![CSV output opened in a spreadsheet](src/img/csv_output.png)

The full lab brief is available at [`src/docs/ITSAR2_LAB_1.pdf`](src/docs/ITSAR2_LAB_1.pdf).

## Author

**Jegrick A. Sildora** — Full Stack Developer

- Portfolio: [jegrick-sildora.netlify.app](https://jegrick-sildora.netlify.app/)
- GitHub: [github.com/jegs-sildora](https://github.com/jegs-sildora)
