# TuDu

TuDu is a personal task planner with a German-language interface. Give a task two dates: **when you want to work on it** and **when it is due**. Both appear in the calendar, so you can see Thursday’s workload even when every deadline falls on Friday.

![TuDu task lists showing university and personal tasks in the German interface](docs/screenshots/task-lists.png)

## One task, two dates

Imagine a seminar presentation due on Friday. Create a task called **Prepare seminar slides**, add it to a **University** group, and set its planned date to Thursday and its deadline to Friday.

| View | What you see |
| --- | --- |
| Task list | The slides alongside your other tasks, with their group, priority and completion status. |
| Calendar | A **Geplant** entry on Thursday and a **Frist** entry on Friday, both for the same task. |
| Statistics | Counts for planned, completed and overdue tasks, with a breakdown by group. |

![December calendar with planned work and deadlines, including seminar slides scheduled for Thursday](docs/screenshots/calendar.png)

*Both screenshots use fictional tasks in the German interface.*

## Run locally

You’ll need Node.js and npm. The React frontend and Express API run in separate terminals. SQLite runs inside the backend, so there is no database service to start.

Clone the repository:

```sh
git clone https://github.com/Abdullahkoukash/TuDu.git
cd TuDu
```

**Terminal 1 · API** — from the repository root:

```sh
cd backend
npm ci
npm start
```

Open [localhost:3001](http://localhost:3001) to check that the API is listening. Start it from the `backend` directory so SQLite resolves `./todo.db` there.

**Terminal 2 · Web app** — from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

Open the local address printed by Vite, usually [localhost:5173](http://localhost:5173). Use a local test account to create your first task.

## Inside the project

- [React pages](frontend/src/pages) implement the task editor, list, calendar and statistics.
- [API client](frontend/src/services/api.js) connects the browser to the Express server on port 3001.
- [Express routes](backend/routes) handle accounts, groups and tasks. [SQLite setup](backend/config/db.js) defines their storage.

**Deployment note.** This checkout is intended for local demos. The authentication code contains a hardcoded JWT signing key, and the repository tracks a database and an environment file. Before hosting it for other users, move signing secrets out of the source, rotate any exposed credentials and start with a clean database.
