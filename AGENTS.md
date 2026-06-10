# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

**ÇalışanlarProjesi** is a Turkish Java Swing desktop app for employee (çalışan) management. Flow: login (`GirisEkrani`) → employee CRUD screen (`CalisanEkrani`). Data is stored in MySQL.

### Required services

| Service | Purpose |
|---------|---------|
| **MySQL 8** (`localhost:3306`, DB `demo`, user `root`, empty password) | Backend database (`Database.java`) |
| **Xvfb + window manager** (e.g. Openbox) | Required to render the Swing GUI in headless cloud VMs |

MySQL is **not** started automatically on VM boot. Start it before running the app:

```bash
sudo mkdir -p /var/run/mysqld && sudo chown mysql:mysql /var/run/mysqld
sudo mysqld --user=mysql --daemonize
```

Use `sudo mysql` for admin commands (socket permissions may block unprivileged `mysql` CLI).

### Database bootstrap (not in repo)

The repository does not ship schema or seed SQL. Create tables and a test admin before first run:

```sql
CREATE DATABASE IF NOT EXISTS demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE demo;
CREATE TABLE adminler (id INT AUTO_INCREMENT PRIMARY KEY, username VARCHAR(100), password VARCHAR(100));
CREATE TABLE calisanlar (id INT AUTO_INCREMENT PRIMARY KEY, ad VARCHAR(100), soyad VARCHAR(100), departman VARCHAR(100), maas VARCHAR(50));
INSERT INTO adminler (username, password) VALUES ('admin', 'admin123');
```

MySQL 8 defaults to `caching_sha2_password`; the legacy JDBC driver expects native auth:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';
FLUSH PRIVILEGES;
```

### Build and run

- **Build:** `cd ÇalışanlarProjesi && ant jar` (requires Apache Ant + JDK; targets Java 8, runs on JDK 21).
- **Run (GUI):** needs `DISPLAY` (e.g. `DISPLAY=:99` with Xvfb).

```bash
cd ÇalışanlarProjesi
java -cp "dist/lib/mysql-connector-java-5.0.8-bin.jar:build/classes" GirisEkrani
```

Login: `admin` / `admin123`. To open the employee screen without login: use `CalisanEkrani` as the main class.

**Gotcha:** `ant clean` deletes `dist/`. The MySQL connector JAR is committed under `dist/lib/` — restore it after clean:

```bash
git checkout -- dist/lib/mysql-connector-java-5.0.8-bin.jar
```

`nbproject/project.properties` references a Windows path for the connector; builds still succeed, but runtime classpath must include `dist/lib/mysql-connector-java-5.0.8-bin.jar`.

### Lint / tests

- No ESLint/Checkstyle or CI configured.
- `test.src.dir=test` is configured in NetBeans, but no JUnit tests exist in the repo.
- Smoke-check DB connectivity with `sudo mysql demo -e "SELECT COUNT(*) FROM calisanlar;"`.

### Headless GUI workflow

```bash
Xvfb :99 -screen 0 1280x800x24 &
DISPLAY=:99 openbox &
DISPLAY=:99 java -cp "dist/lib/mysql-connector-java-5.0.8-bin.jar:build/classes" GirisEkrani
```

Use `scrot` or `xdotool` for screenshots/automation.
