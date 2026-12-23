![University Research Opportunity Portal • Python, Flask, MySQL and JavaScript](assets/cover.svg)

**Find a research project by the skills you already have.** Search for Python, narrow the results to open positions and check the faculty member, deadline and number of places before choosing a project.

[Walkthrough](#walkthrough) · [Run locally](#run-locally) · [API reference](#api-reference) · [Postman collection](postman/university%20research%20opurtunity.postman_collection.json)

## Walkthrough

| Task | Try it in the portal |
| --- | --- |
| Discover | Search by title, description, research area, faculty member, department or required skills. |
| Narrow the list | Filter by **Open** or **Closed**. The browser filters the records it has already loaded. |
| Publish | Enter the project details, skills, available positions and deadline. |
| Maintain | Edit a listing, close it when positions fill or delete a disposable test entry. |

![Publishing an opportunity through the Flask API to the opportunities table](assets/flow.svg)

The [page template](templates/index.html) and [JavaScript](static/script.js) handle the interface. [Flask](app.py) validates incoming fields before writing to the [MySQL table](schema.sql). Each record has a numeric ID and creation timestamp.

## Run locally

Install Python 3 and MySQL Server. From a macOS or Linux terminal, run

```bash
git clone https://github.com/ik8800181-star/university-research-opportunity-portal.git
cd university-research-opportunity-portal
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mysql -u root -p < schema.sql
```

Create a local `.env` file in the project root. Replace the example credentials with a local account that can access `research_portal`. Use the port your server listens on. Flask defaults to 3307 in this project. For a server on 3306, use

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=your_local_user
DB_PASSWORD=your_local_password
DB_NAME=research_portal
```

Start the server with `python app.py` and open [the portal](http://127.0.0.1:5000/). A fresh schema has no listings. Try the example below to add one.

## API reference

The API base URL for local development is `http://127.0.0.1:5000`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/opportunities` | Retrieve all opportunities |
| GET | `/api/opportunities/<id>` | Retrieve one opportunity by ID |
| POST | `/api/opportunities` | Create an opportunity |
| PUT | `/api/opportunities/<id>` | Update an opportunity |
| DELETE | `/api/opportunities/<id>` | Delete an opportunity |

For POST and PUT requests, send JSON with the required opportunity fields, including `title`, `description`, `research_area`, `faculty_name`, `department`, `required_skills`, `positions`, and `deadline`. The `status` field can be `Open` or `Closed`.

### Create a sample listing

```bash
curl -X POST http://127.0.0.1:5000/api/opportunities \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Campus bus arrival prediction",
    "description": "Compare arrival estimates against recorded travel times.",
    "research_area": "Machine learning",
    "faculty_name": "Demo Supervisor",
    "department": "Computer Science",
    "required_skills": "Python, pandas",
    "positions": 2,
    "deadline": "2030-06-30",
    "status": "Open"
  }'
```

Refresh the page and search for **pandas**. Change the listing to **Closed** and check that it disappears from the open results.

## Testing with Postman

1. Start MySQL and run the Flask application.
2. Import the [Postman collection](postman/university%20research%20opurtunity.postman_collection.json) from the `postman/` directory.
3. Send a POST request to create a test opportunity and note its returned ID.
4. Use GET to retrieve all opportunities and the new record by ID.
5. Use PUT to update the test record.
6. Use DELETE to delete the test record.
7. Use GET on the deleted ID to verify that the API returns `404 Not Found`.

Use a disposable test opportunity for deletion so that important records are not removed accidentally. Ensure all requests that use an ID point to an opportunity that exists.

## Security Notes

- Do not upload `.env` or passwords to GitHub.
- Use a dedicated database account and a strong password for non-local deployments.
- This project is intended for local development and educational use unless further deployment and security configuration is added.
