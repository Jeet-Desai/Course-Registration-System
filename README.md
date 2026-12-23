# Course Registration System

Spring Boot application backed by PostgreSQL.

## Configuration

Credentials are read from environment variables. The application will not start without the three `DB_` variables. Without the two `MAIL_` variables it starts, but it cannot send email.

| Variable | Value |
| --- | --- |
| `DB_URL` | JDBC URL, for example `jdbc:postgresql://localhost:5432/course_registration` |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `MAIL_USERNAME` | Gmail address that sends the emails |
| `MAIL_PASSWORD` | Gmail app password for that address |

Copy `.env.example` to `.env` and fill in the values, without quotes. `.env` is ignored by Git; never commit it. Spring Boot does not read `.env` by itself, so load it as shown below.

## Run locally

You need JDK 21 or later and an existing PostgreSQL database.

Windows (PowerShell):

```powershell
Get-Content .env | Where-Object { $_ -match '^\w+=' } | ForEach-Object { $name, $value = $_ -split '=', 2; Set-Item "env:$name" $value }
.\mvnw.cmd spring-boot:run
```

Linux or macOS:

```bash
while IFS='=' read -r name value; do [ -n "$name" ] && export "$name=$value"; done < .env
sh ./mvnw spring-boot:run
```

The application listens on port 8080. The tests start the full application, so they need the same variables and a reachable database.

## Run with Docker

```bash
docker build -t course-registration-system .
docker run --env-file .env -p 8080:8080 course-registration-system
```

Inside the container, `localhost` is the container itself. To reach a database on your own machine with Docker Desktop, use `host.docker.internal` in `DB_URL`.

## Deploy

Set the same five variables in the hosting service's environment settings before deploying.
