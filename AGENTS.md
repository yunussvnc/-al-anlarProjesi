# AGENTS.md

## Cursor Cloud specific instructions

### Stack

Java 8 Swing desktop app with MySQL database `demo` (user `root`, empty password).

### MySQL (Docker)

```bash
sudo docker run -d --name calisanlar_mysql \
  -e MYSQL_ALLOW_EMPTY_PASSWORD=yes \
  -e MYSQL_DATABASE=demo \
  -p 3306:3306 mysql:5.7
```

Initialize schema (first run):

```sql
CREATE TABLE adminler (id INT AUTO_INCREMENT PRIMARY KEY, username VARCHAR(50), password VARCHAR(50));
CREATE TABLE calisanlar (id INT AUTO_INCREMENT PRIMARY KEY, ad VARCHAR(50), soyad VARCHAR(50), departman VARCHAR(50), maas VARCHAR(50));
INSERT INTO adminler (username, password) VALUES ('admin', 'admin');
```

### JDBC driver

`nbproject/project.properties` references a Windows path for the MySQL connector. On Linux, download the JAR into `ÇalışanlarProjesi/lib/`:

```bash
curl -fsSL -o ÇalışanlarProjesi/lib/mysql-connector-java-5.0.8-bin.jar \
  https://repo1.maven.org/maven2/mysql/mysql-connector-java/5.0.8/mysql-connector-java-5.0.8.jar
```

### Build / run

```bash
cd ÇalışanlarProjesi
javac -encoding UTF-8 -source 1.8 -target 1.8 \
  -cp "lib/mysql-connector-java-5.0.8-bin.jar:build/classes" \
  -d build/classes src/*.java
java -cp "lib/mysql-connector-java-5.0.8-bin.jar:build/classes" GirisEkrani
```

Requires a display for the Swing GUI. Default login after seeding: `admin` / `admin`.

### Lint / test

No lint or automated tests are configured.
