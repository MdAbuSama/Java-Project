# Sainik Database — Army Personnel Management (Java Swing)

A desktop Java Swing application for managing army personnel information, built as a NetBeans/Ant project. The app provides registration and administration panels, user login, application/request submission, search, PDF export, and image handling. The repository contains a NetBeans project named `Sainik database` and a MySQL-backed data store (JDBC).

## Features

- ✅ Personnel registration with image upload (ID, name, contact, rank, unit, etc.)
- ✅ Admin panel: view details, update, delete, search and print/export individual records (PDF via iText)
- ✅ User login and password handling
- ✅ Submit requests and applications (leave, messages) from user side
- ✅ Request/approve workflow with date tracking
- ✅ Simple reporting / PDF export for individual records

## Technologies Used

- Java SE (desktop)
- Swing (javax.swing) for UI
- JDBC (MySQL) for persistence
- iText (PDF generation) used in `Adminser` for printing/exporting info
- Ant / NetBeans project files included (`build.xml`, `nbproject/`)

## Quick overview / contract

- Inputs: user/admin interactions via Swing UI, images selected from disk
- Outputs: MySQL rows in database (`info`, `request`, `approve`, `id`), saved images paths, exported PDFs
- Success: record create/update/read/delete work and GUI windows open without exceptions when DB is configured
- Error modes: missing DB or wrong credentials will show SQLException dialogs

## Prerequisites

- Java JDK 8 or later installed and on PATH
- MySQL server (or compatible) and `mysql` client access
- Recommended: NetBeans IDE (project is a NetBeans project)

## Installation / Setup

1. Clone the repository:

```powershell
git clone https://github.com/MdAbuSama/Java-Project.git
cd "Java-Project\Sainik database"
```

2. Database setup

Create a MySQL database named `sainik_data` and run the SQL below to create the minimal tables used by the app. Adjust types and constraints as needed for your environment.

```sql
CREATE DATABASE IF NOT EXISTS sainik_data;
USE sainik_data;

-- main personnel info table (used by Registration, Adminser, Login_page, etc.)
CREATE TABLE IF NOT EXISTS `info` (
	`id` VARCHAR(50) PRIMARY KEY,
	`img` TEXT,
	`name` VARCHAR(255),
	`father` VARCHAR(255),
	`mother` VARCHAR(255),
	`phn` VARCHAR(50),
	`home` VARCHAR(255),
	`gender` VARCHAR(20),
	`email` VARCHAR(255),
	`national` VARCHAR(100),
	`address` TEXT,
	`dob` VARCHAR(50),
	`blood` VARCHAR(10),
	`core` VARCHAR(100),
	`rank` VARCHAR(100),
	`region` VARCHAR(255),
	`unit` VARCHAR(255),
	`join` VARCHAR(50),
	`password` VARCHAR(255),
	`apli_id` INT DEFAULT NULL
);

-- request messages from users
CREATE TABLE IF NOT EXISTS `request` (
	`id` VARCHAR(50),
	`Name` VARCHAR(255),
	`rank` VARCHAR(100),
	`unit` VARCHAR(255),
	`msg` TEXT,
	`date` VARCHAR(50)
);

-- approve / application table for leave/permissions
CREATE TABLE IF NOT EXISTS `approve` (
	`application` INT AUTO_INCREMENT PRIMARY KEY,
	`id` VARCHAR(50),
	`Name` VARCHAR(255),
	`rank` VARCHAR(100),
	`from` VARCHAR(50),
	`to` VARCHAR(50),
	`reason` TEXT,
	`date` VARCHAR(50)
);

-- simple table used to store the current user id pointer in code
CREATE TABLE IF NOT EXISTS `id` (
	`num` INT PRIMARY KEY,
	`idp` VARCHAR(100)
);
-- insert initial row used by the application (num = 0)
INSERT INTO `id` (`num`, `idp`) VALUES (0, 'SNK-')
	ON DUPLICATE KEY UPDATE idp=VALUES(idp);
```

3. Configure DB connection (if needed)

The application currently connects using the following JDBC URL and credentials (hard-coded in source):

- URL: jdbc:mysql://localhost:3306/sainik_data
- user: root
- password: (empty string)

If your MySQL credentials differ, update the connection strings in the Java sources before building (search for DriverManager.getConnection lines). Recommended files to check: `Registration.java`, `Login_page.java`, `Adminser.java`, `Request.java`, `appli.java`, etc.

## Build & Run

Option A — Open in NetBeans (recommended)

1. Open NetBeans
2. Choose File > Open Project and select the `Sainik database` folder in the repository
3. Build and run from the IDE (Run > Run Project). You can run classes such as `Login_page` (user) or `Admin_login_page` (admin).

Option B — Use Ant (project contains `build.xml`)

From PowerShell in the `Sainik database` folder:

```powershell
# build using ant (NetBeans-generated build file)
ant -f build.xml
# or simply
ant
```

If a jar is produced, run it with:

```powershell
java -jar dist\YourProjectJarName.jar
```

Option C — Compile & run manually

From the `src` directory you can compile Java files (example uses default package — adjust for your environment):

```powershell
# compile all .java files into bin (create bin first)
mkdir bin; javac -d bin src\*.java
# run a main class (example: Login_page)
java -cp bin Login_page
```

Note: The code uses resources (images) loaded via getResource; running from IDE preserves resource paths more easily than CLI runs unless you preserve the working directory structure.

## Project structure (top-level)

```
Sainik database/
├─ build.xml                # Ant build file (NetBeans)
├─ nbproject/               # NetBeans project metadata
├─ src/                     # Java sources (many JFrame classes)
├─ lib/                     # libraries (iText, others if any)
└─ build/                   # compiled output / jars (if built)
```

Notable source files:

- `Registration.java` — registration UI and insertion into `info` table
- `Login_page.java` — user login UI and password validation
- `Admin_page.java` — admin dashboard
- `Adminser.java` — detailed search/edit/print (PDF) for records
- `Request.java` / `reque.java` — view and manage user requests
- `appli.java` / `apli_aprove.java` — user applications/leave workflow

## Screenshots

![1](./SS/Picture1.png)
![2](./SS/Picture2.png)
![3](./SS/Picture3.png)
![4](./SS/Picture4.png)
![5](./SS/Picture6.png)
![6](./SS/Picture8.png)
![7](./SS/Picture10.png)
![8](./SS/Picture11.png)
![9](./SS/Picture12.png)

## Future Enhancements

- [ ] Move DB connection settings to an external config file
- [ ] Add proper password hashing and authentication hardening
- [ ] Provide an installer or portable executable jar
- [ ] Improve input validation and error handling
- [ ] Add unit tests and CI build

## Notes & caveats

- This is a desktop Swing application (not web). For first-time setup the easiest path is opening the NetBeans project and running from the IDE.
- The code contains hard-coded DB credentials and expects a MySQL server on `localhost` with an empty `root` password — change before production use.
- Paths to images are stored as strings in the DB. Ensure file paths are valid on the machine running the app.

## Author

**Md Abu Sama** — original author of the repository

GitHub: https://github.com/MdAbuSama

---

If you want, I can also:

- Add a SQL file `db/setup.sql` to the repo containing the statements above
- Pull connection strings out to a small `config.properties` and update the code to read it

Tell me which of those you'd like and I'll implement it next.

---

⭐ If this README helped, consider starring the project.
