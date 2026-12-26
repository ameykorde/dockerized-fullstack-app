# How to Run This Project Locally

This is a notes app with three parts. All three must be running.

| Part     | What it does              | Address                     |
|----------|---------------------------|-----------------------------|
| MongoDB  | Stores the notes          | `mongodb://localhost:27017` |
| Backend  | Reads and saves the notes | http://localhost:8080       |
| Frontend | The page you see          | http://localhost:5173       |

## What you need

- Node.js
- MongoDB (`mongod`), and `mongosh` if you want to look at the data

## First time only

Install the packages (this needs internet). Run from the project folder:

```bash
cd backend
npm install
cd ../frontend
npm install
```

Check that `frontend/.env` has this line:

```
VITE_API_BASE_URL=http://localhost:8080/api
```

## Start the project

Start the parts in this order. Open each terminal in the project folder.

**1. Start MongoDB**

```bash
sudo systemctl start mongod
```

**2. Start the backend (terminal 1)**

```bash
cd backend
PORT=8080 node index.js
```

Wait until you see `MongoDB connected`. Keep this terminal open.

**3. Start the frontend (terminal 2)**

```bash
cd frontend
npm run dev
```

Keep this terminal open too.

**4. Open the app:** http://localhost:5173

## Stop the project

Press `Ctrl + C` in both terminals, then stop MongoDB:

```bash
sudo systemctl stop mongod
```

Your notes stay saved.

## mongod vs mongosh

- **`mongod`** is the database server. It runs in the background and stores the notes. The app needs it.
- **`mongosh`** is a tool for typing queries to that server. The app does not need it.

Closing `mongosh` does not affect the app. Stopping `mongod` means notes cannot load or save.

## See what is in the database

```bash
mongosh mongodb://localhost:27017/notesapp
```

Then type:

```js
db.notes.find()
```

Type `exit` to leave.

## If something goes wrong

| Problem | Fix |
|---|---|
| `MongoDB connection failed` | MongoDB is not running. Do step 1 again. |
| The page opens but notes do not load | Check that http://localhost:8080/health shows `{"status":"ok"}`. If not, do step 2 again. |
| `EADDRINUSE` (port already in use) | The backend is already running in another terminal. Stop it with `Ctrl + C`. |
| `npm run dev` fails in the backend | Use `PORT=8080 node index.js` instead. |
| Frontend opens on a port other than 5173 | Another copy is running. Stop it and start again, because the backend only accepts port 5173. |
