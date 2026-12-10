# Getting Started: A Beginner's Guide

This guide walks you through running the BML Print Queue website **on your own computer**, testing it, and making changes to it. It assumes **no programming experience**. Follow the steps in order and copy commands exactly.

> **Your local copy is a safe sandbox.** Nothing you do here affects the live website or real student data, with one exception: uploading your changes to GitHub's `main` branch (see [Part 7](#part-7-saving-and-sharing-your-changes)).

**Time needed:** about 45–60 minutes the first time, and about 2 minutes every time after that.

---

## Contents

- [Part 1: Install the tools (one time only)](#part-1-install-the-tools-one-time-only)
- [Part 2: Download the website code (one time only)](#part-2-download-the-website-code-one-time-only)
- [Part 3: Set up the database and settings (one time only)](#part-3-set-up-the-database-and-settings-one-time-only)
- [Part 4: Start the website (every time)](#part-4-start-the-website-every-time)
- [Part 5: Test the website](#part-5-test-the-website)
- [Part 6: Making changes](#part-6-making-changes)
- [Part 7: Saving and sharing your changes](#part-7-saving-and-sharing-your-changes)
- [Part 8: Stopping everything](#part-8-stopping-everything)
- [Help! Something went wrong](#help-something-went-wrong)
- [Glossary](#glossary)

---

## Part 1: Install the tools (one time only)

You need five free programs. Install them **in this order**, accepting the default options in each installer unless this guide says otherwise.

| # | Program | What it's for | Download link |
|---|---------|---------------|---------------|
| 1 | **Visual Studio Code** ("VS Code") | A text editor for viewing and changing the website's files. It also has a built-in terminal. | https://code.visualstudio.com/download |
| 2 | **Git** | Downloads the code and tracks changes | Windows: https://git-scm.com/download/win · Mac: https://git-scm.com/download/mac |
| 3 | **Node.js** (choose the **LTS** version) | Runs the website's code | https://nodejs.org/en/download |
| 4 | **Docker Desktop** | Runs the database without a complicated install | https://www.docker.com/products/docker-desktop/ |
| 5 | *(Optional)* **GitHub Desktop** | A point-and-click way to save and upload changes | https://desktop.github.com/ |

**Notes while installing:**

- **Docker Desktop on Windows** may ask to install or enable "WSL 2". Say yes and restart your computer if asked. After restarting, open Docker Desktop once and wait until the bottom-left corner shows **"Engine running"**, which is green. You can skip creating a Docker account.
- **Mac users:** for Docker, pick the download that matches your chip, **Apple Silicon** (M1/M2/M3/M4) or **Intel**. To check, open the Apple menu and choose **About This Mac**.
- **Restart your computer** after installing everything. This makes sure every program can find the others.

<details>
<summary><b>Prefer not to use Docker? Install MySQL directly instead (click to expand)</b></summary>

The website stores its data in a **MySQL** database. Docker is the easiest way to run one, but you can install MySQL directly instead:

- **Windows:** download the **MySQL Installer** from https://dev.mysql.com/downloads/installer/. Choose the larger "mysql-installer-community" file, then click **"No thanks, just start my download"**. In the installer, choose **"Server only"**. When it asks for a **root password**, use `devpassword`, or remember whatever you choose.
- **Mac:** download **MySQL Community Server** from https://dev.mysql.com/downloads/mysql/. Pick the **DMG Archive** that matches your chip. During setup, choose **"Use Legacy Password Encryption"** and set the root password to `devpassword`.
- *(Optional)* **MySQL Workbench**, a program for viewing the database: https://dev.mysql.com/downloads/workbench/

If you go this route, skip **Step 3.1** below. Instead, open MySQL Workbench (or the "MySQL Command Line Client" from your Start menu), log in with your root password, and run:

```sql
CREATE DATABASE bml;
```

You'll still want Docker later if you need to test the production version.

</details>

### Check that everything installed

1. Open **VS Code**.
2. In the top menu, click **Terminal**, then **New Terminal**. A panel with a blinking cursor opens at the bottom. This is the **terminal**, where you type commands.
3. Type each line below and press **Enter** after each one:

   ```
   git --version
   node --version
   npm --version
   docker --version
   ```

Each should print a version number, such as `v20.11.0`. If one says **"not recognized"** or **"command not found"**, reinstall that program and restart your computer.

---

## Part 2: Download the website code (one time only)

1. Open **VS Code**.
2. Press **Ctrl+Shift+P** (Mac: **Cmd+Shift+P**), type `Git: Clone`, and press **Enter**.
3. Paste this address and press **Enter**:

   ```
   https://github.com/elijahdouglass/BML-Print-Queue-Site.git
   ```

   > If the repository is private, VS Code asks you to sign in to GitHub. Your GitHub account must have been given access by the project owner.

4. Choose where to save it, for example your **Desktop**, then click **Select as Repository Destination**.
5. When it asks **"Would you like to open the cloned repository?"**, click **Open**.
6. If VS Code asks **"Do you trust the authors?"**, click **Yes, I trust the authors**.

You should now see the project's files listed on the left side of VS Code.

### Install the website's building blocks

The website relies on a number of free add-on packages. Download them with these commands, pressing **Enter** after each line and waiting for it to finish before typing the next. Open a terminal with **Terminal**, then **New Terminal**.

```
cd src/backend
npm install
cd ../frontend
npm install
cd ../..
```

> **What does `cd` mean?** It means "change directory," like double-clicking into a folder. `cd ..` goes back up one folder.

You'll see a lot of text scroll by. Yellow **"WARN"** messages are normal. Only red **"ERR!"** lines mean something went wrong.

---

## Part 3: Set up the database and settings (one time only)

### Step 3.1: Start a database

Make sure **Docker Desktop is open** and shows "Engine running". Then paste this whole command into the terminal and press Enter.

```powershell
docker run -d --name bml-mysql -e MYSQL_ROOT_PASSWORD=devpassword -e MYSQL_DATABASE=bml -p 3306:3306 mysql:8
```

The first time, this downloads MySQL, which takes a minute or two. When it finishes, you'll see a long string of letters and numbers. That means it worked. In Docker Desktop's **Containers** tab you'll now see **bml-mysql** running.

> This creates a **practice database** that lives only on your computer. Its password is `devpassword`. That's fine because it isn't reachable from the internet.

### Step 3.2: Create the settings files

The website reads its settings from two files named `.env`. These files aren't included in the download because the real ones contain passwords, so you need to create your own.

**File 1: backend settings**

1. In VS Code's file list on the left, expand **src**, then right-click the **backend** folder and choose **New File**.
2. Name it exactly `.env`: a dot, then `env`, with nothing before or after it.
3. Paste this into it and save with **Ctrl+S** (Mac: **Cmd+S**):

   ```dotenv
   DATABASE_URL="mysql://root:devpassword@localhost:3306/bml"
   PORT=3000
   NODE_ENV=development
   ALLOWED_ORIGINS=http://localhost:5173
   MONITOR_PASSWORD=test123
   JWT_SECRET=local-testing-secret
   JWT_EXPIRATION=24h
   RESET_DAY=1
   RESET_TIMEZONE=America/Indiana/Indianapolis
   ```

   `MONITOR_PASSWORD=test123` is the password you'll type to log in as a lab monitor on your computer. You can change it to anything.

**File 2: frontend settings**

1. Right-click the **frontend** folder (inside **src**) and choose **New File**.
2. Name it `.env`.
3. Paste this in and save:

   ```dotenv
   VITE_API_URL=http://localhost:3000
   ```

> **Don't use Notepad for this.** It often secretly names the file `.env.txt`, which won't work. Creating the file inside VS Code avoids that.

### Step 3.3: Create the database tables

This step builds the empty tables, such as "users" and "print jobs", inside your database. In the terminal:

```
cd src/backend
npx prisma migrate deploy
npx prisma generate
cd ../..
```

You should see **"All migrations have been successfully applied"** (or "No pending migrations").

**Setup is done!** You never need to repeat Parts 1–3 on this computer.

---

## Part 4: Start the website (every time)

The website has two halves that each need their own terminal:

- **Backend:** the "brain" that saves data and handles logins
- **Frontend:** the pages you see in your browser

**Before you start:** open **Docker Desktop** and make sure the **bml-mysql** container is running. If it isn't, click the ▶ (play) button next to it.

**Terminal 1: start the backend**

Open a terminal (**Terminal**, then **New Terminal**) and run:

```
cd src/backend
npm run dev
```

Wait until you see **`Server is running on port 3000`**. **Leave this terminal open.**

**Terminal 2: start the frontend**

Click the **+** icon at the top-right of the terminal panel to open a second terminal, then run:

```
cd src/frontend
npm run dev
```

You'll see something like **`Local: http://localhost:5173/`**. **Leave this one open too.**

**Open the website**

In your web browser (Chrome, Edge, Firefox, Safari), go to:

| Page | Address |
|------|---------|
| Print queue (for lab monitors) | http://localhost:5173/ |
| Submit a print request (for students) | http://localhost:5173/request.html |
| User filament usage | http://localhost:5173/users.html |

> "localhost" means "this computer." Only you can see these pages.

---

## Part 5: Test the website

Run through this checklist to make sure everything works. Try it after you make any change, too.

1. **Submit a request.** Go to http://localhost:5173/request.html and fill in the form with made-up information. You'll need a 3D model file ending in `.stl` or `.3mf`; you can download a free test model from https://www.thingiverse.com or https://www.printables.com. Click submit. You should see a success message.
2. **Log in as a lab monitor.** Go to http://localhost:5173/ and use the unlock/login button. Enter the `MONITOR_PASSWORD` from your backend `.env` file (`test123` if you didn't change it).
3. **See the job.** The request you just submitted should appear in the **Pending** list.
4. **Start the job.** Start it and enter a filament usage amount. It should move to **In Progress**.
5. **Finish the job.** Change its status to **Completed**. It should move to **Resolved**.
6. **Check usage.** Go to http://localhost:5173/users.html. Your made-up user should appear with the filament amount you entered.

> **About emails:** when a job is completed, cancelled, or put on hold, the site tries to email the student. Your local setup has no email account configured, so the email silently fails. You'll see an "Error sending email" message in Terminal 1, and **that's expected**. Everything else still works.

**Want to look at the raw data?** Open a third terminal and run:

```
cd src/backend
npx prisma studio
```

A page opens in your browser showing every user and print job in your practice database. You can view, edit, and delete rows there. Press **Ctrl+C** in that terminal to close it.

---

## Part 6: Making changes

While both terminals are running, **the website updates automatically when you save a file.** Edit something, press **Ctrl+S**, and refresh your browser to see the result. If something looks wrong, press **Ctrl+Z** to undo.

### Where things are

All the pages live in the **`src/frontend`** folder:

| What you see | File to edit |
|--------------|--------------|
| The print queue page | `src/frontend/index.html` (layout and text) and `src/frontend/src/main.ts` (behavior) |
| The request form | `src/frontend/request.html` and `src/frontend/src/request.ts` |
| The user usage page | `src/frontend/users.html` and `src/frontend/src/users.ts` |
| The tab icon (favicon) | `src/frontend/public/BML.ico` |
| The emails sent to students | `src/backend/services/email.service.ts` |

**Tip:** to find any piece of text on the site, press **Ctrl+Shift+F** (Mac: **Cmd+Shift+F**) in VS Code and search for it. VS Code shows every file containing that text.

### Example changes you can try

**Change a page heading.**
Open `src/frontend/request.html`, search for `<h1>Submit Print Request</h1>`, and change the words between `<h1>` and `</h1>`. Save, then refresh the browser.

**Add a pickup location.**
In `src/frontend/request.html`, search for `KNOY Mailroom`. You'll find:

```html
<option value="KNOY 155">KNOY 155</option>
<option value="KNOY Mailroom">KNOY Mailroom</option>
```

Copy one line, paste it below, and change both places where the name appears:

```html
<option value="WALC Lobby">WALC Lobby</option>
```

**Change the list of available materials.**
In `src/frontend/request.html`, search for `Available materials:` and edit the text after it.

**Change the site's colors.**
Near the top of each `.html` file, inside the `<style>` section, are lines like:

```css
--purdue-gold: #CFB991;
--purdue-black: #000000;
```

The `#CFB991` part is a color code. Use a color picker such as https://htmlcolorcodes.com/color-picker/ to pick a new one, then paste its code in. Each of the three pages has its own copy of these colors, so change all three to keep them matching.

**Change the wording of an email.**
Open `src/backend/services/email.service.ts` and search for the text you want to change, such as `Your 3D Print Job is Complete`. The backend restarts by itself when you save. You can't see emails locally (see the note in Part 5), so ask someone to check this kind of change on the live site.

### Rules of thumb

- **Change words, not symbols.** Text between tags like `<h1>`…`</h1>`, or inside quotes `"..."`, is usually safe to change. Be careful not to delete `<`, `>`, `"`, `{`, `}`, or `;`. A missing one can break the page.
- **One change at a time.** Make a change, save, check the browser, then do the next one. That way you'll know what caused any problem.
- **Red squiggly underlines** in VS Code mean something is wrong on that line. Hover over the line to see the error.
- **Blank page?** Press **F12** in your browser and click the **Console** tab. Red messages there explain what broke. Undo your last change with **Ctrl+Z**.
- **Ask for help with these:** changes to the database structure (`src/backend/prisma/schema.prisma`), logins/passwords (`auth.controller.ts`), and anything in `Dockerfile`, `docker-compose.yml`, or `.github/`. These can affect the live site or real data in ways that are hard to undo.

---

## Part 7: Saving and sharing your changes

> ⚠️ **Important:** this project is set up so that **anything uploaded ("pushed") to the `main` branch on GitHub goes live on the real website within a few minutes.** Always test your changes locally first (Part 5), and when in doubt, use a separate branch and ask a project maintainer to review it.

### The safe way: a separate branch (recommended)

A **branch** is your own copy of the project where you can save changes without touching the live site.

**Using VS Code:**

1. Click the **branch name** (it says `main`) in the bottom-left corner of VS Code, then choose **+ Create new branch...**. Give it a short name such as `update-pickup-locations` and press Enter.
2. Click the **Source Control** icon on the left sidebar. It looks like a branching line, or press **Ctrl+Shift+G**. You'll see a list of every file you changed. Click a file to see exactly what's different.
3. Type a short description in the **Message** box, for example "Add WALC pickup location", and click **Commit**.
4. Click **Publish Branch**. This uploads your branch to GitHub without changing the live site.
5. On GitHub, open the repository page. A yellow banner offers to **"Compare & pull request"**. Click it and submit. The maintainer can then review your changes and merge them into `main` when they're ready.

**Using GitHub Desktop instead:** go to **File**, then **Add local repository**, and pick the project folder. Use **Current Branch**, then **New Branch**; write a summary; click **Commit**, then **Publish branch**, then **Create Pull Request**.

### Files you should never upload

The two `.env` files you created are ignored by Git automatically, so they won't appear in Source Control. **Never** put real passwords anywhere else in the code.

---

## Part 8: Stopping everything

1. In each terminal running the website, press **Ctrl+C** (on Mac too). If it asks "Terminate batch job (Y/N)?", type `Y` and press Enter.
2. In Docker Desktop, click the ■ (stop) button next to **bml-mysql**. You can also just quit Docker Desktop.

Your practice data is kept. Next time, start from [Part 4](#part-4-start-the-website-every-time).

---

## Help! Something went wrong

| What you see | What to do |
|--------------|------------|
| `'npm' is not recognized` or `command not found: npm` | Node.js isn't installed or your computer hasn't been restarted since. Install it from https://nodejs.org and restart. |
| `docker: error during connect` or `Cannot connect to the Docker daemon` | Docker Desktop isn't running. Open it and wait for "Engine running". |
| `Conflict. The container name "/bml-mysql" is already in use` | You already created the database. Just start it with the ▶ button in Docker Desktop, or run `docker start bml-mysql`. |
| `Can't reach database server at localhost:3306` | The database isn't running. Start **bml-mysql** in Docker Desktop. If you installed MySQL directly, make sure the MySQL service is running. |
| `port is already allocated` / `address already in use` / `EADDRINUSE` | Another copy is already running. Close the other terminals or restart VS Code, then try again. If MySQL is installed directly *and* you try the Docker version, they fight over port 3306, so use only one. |
| `@prisma/client did not initialize yet` | Run `npx prisma generate` inside `src/backend`. |
| `The table ... does not exist` | Repeat [Step 3.3](#step-33-create-the-database-tables). |
| Page loads but shows no jobs and nothing works | The backend (Terminal 1) isn't running, or the frontend `.env` file is missing or misspelled. Check both, then restart Terminal 2. |
| Wrong password when logging in | Use the `MONITOR_PASSWORD` from `src/backend/.env`. If you changed it, stop and restart Terminal 1. |
| Upload is rejected | Only `.stl` and `.3mf` files up to 50 MB are allowed. |
| `cd: no such file or directory` | You're in the wrong folder. Close the terminal, open a new one (it always starts in the project folder), and try again. |
| I broke something and can't figure out what | In **Source Control**, right-click a file and choose **Discard Changes** to put it back to how it was. This permanently throws away your edits to that file. |

Still stuck? Copy the **red error message** from the terminal or browser console and send it to a project maintainer.

---

## Glossary

- **Terminal:** a text window where you type commands. In VS Code: **Terminal**, then **New Terminal**.
- **Frontend:** the part of the site you see in the browser (the pages and buttons).
- **Backend:** the hidden part that saves data, checks passwords, and sends emails.
- **Database / MySQL:** where all the users and print jobs are stored.
- **Docker:** a tool that runs programs (like MySQL) in a neat, self-contained box so you don't have to install them the hard way.
- **localhost:** your own computer. `http://localhost:5173` is a website running only on your machine.
- **`.env` file:** a settings file holding passwords and addresses. Never shared or uploaded.
- **Git / commit / branch / push:** Git tracks changes. A **commit** is a saved snapshot, a **branch** is a separate line of work, and **push** means upload to GitHub.
- **Pull request:** a request asking the maintainer to review your branch and add it to the main project.

---

For technical details (architecture, API, deployment, and the production Docker build), see the main [README](README.md).
