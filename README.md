# Docker-Day-5
Continuation of all you need to know about docker
# Docker Day 5: Python + MySQL with Docker Compose

**Author:** Fahma Farah

Yesterday I used ready-made images. Today I built **my own image** for a Python app and connected it to a MySQL database using Docker Compose.

```
Browser ──▶ Python container (my code) ──▶ MySQL container (stores data)
```

## Task 1: Research

### What is Flask?

Flask is a small Python tool for building web apps. It listens for requests from a browser and sends back a page.

### What is `requirements.txt`?

It is a shopping list of the Python libraries my app needs. Docker reads it with `pip install -r requirements.txt` and installs everything on the list, so the app gets the same libraries every time, on every machine.

### What is a Dockerfile?

A text file of instructions Docker follows, top to bottom, to build an image. It is the recipe for my own image.

### What is the difference between `image:` and `build:`?

| Key | What it does |
|---|---|
| `image: httpd:2.4` | Uses an image that already exists and downloads it |
| `build: .` | Builds a new image from the Dockerfile in this folder |

With `image:` I use someone else's finished image. With `build:` I make my own.

## Task 2: Create My Workspace

```bash
mkdir Day5 && cd Day5
```

My finished project:

```
Day5
├── app.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

<img width="1920" height="1008" alt="Screenshot 2026-12-02 234542" src="https://github.com/user-attachments/assets/76a42017-aa2f-4b48-a440-f707fa21ab72" />


## Task 3: Python Dependencies

`requirements.txt`:

```
Flask
mysql-connector-python
```

| Library | What it does |
|---|---|
| `Flask` | Builds the web application |
| `mysql-connector-python` | Lets my Python code talk to MySQL |

## Task 4: The Python Application

`app.py`:

```python
import os
from flask import Flask
import mysql.connector

app = Flask(__name__)


@app.route("/")
def home():
    try:
        conn = mysql.connector.connect(
            host=os.environ.get("DB_HOST"),
            user=os.environ.get("DB_USER"),
            password=os.environ.get("DB_PASSWORD"),
            database=os.environ.get("DB_NAME"),
        )
        cursor = conn.cursor()
        cursor.execute("SELECT VERSION(), DATABASE(), NOW()")
        version, db_name, now = cursor.fetchone()
        cursor.close()
        conn.close()
        return f"""
        <h1>🐍 Python + Docker + MySQL</h1>
        <h2>Connected to MySQL successfully!</h2>
        <p>MySQL version: {version}</p>
        <p>Database: {db_name}</p>
        <p>Server time: {now}</p>
        <p>Built by Fahma</p>
        """
    except Exception as e:
        return f"<h1>Could not connect</h1><p>{e}</p>", 500


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

| Code | What it does |
|---|---|
| `@app.route("/")` | Says "when someone visits the homepage, run the function below it" |
| `os.environ.get(...)` | Reads an environment variable, so settings come from outside my code |
| `mysql.connector.connect(...)` | Opens a connection to MySQL using the host, user, password, and database |
| `cursor.execute(...)` | Sends a SQL query to the database. `fetchone()` reads the answer |
| `app.run(...)` | Starts the Flask web server. `host="0.0.0.0"` makes it listen to outside traffic, so my browser can reach it |

## Task 5: My Custom Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

| Instruction | What it does |
|---|---|
| `FROM` | Picks the base image to build on (an official Python image) |
| `WORKDIR` | Sets the folder inside the image where the next commands run |
| `COPY` | Copies a file from my computer into the image |
| `RUN` | Runs a command **while building** the image (here, installing packages) |
| `EXPOSE` | **Documents** which port the app uses. It does not open the port, `ports:` does that |
| `CMD` | The command that runs when the **container starts** |

**Why copy `requirements.txt` before `app.py`?** Docker remembers each step (layer). The packages only reinstall when `requirements.txt` changes, so rebuilding after a code edit is fast.

<img width="1920" height="1008" alt="Screenshot 2026-12-02 234542" src="https://github.com/user-attachments/assets/368a6c2f-e6fc-4125-bc90-c2aaf2fd94b6" />


## Task 6: My Compose File

```yaml
services:
  app:
    build: .
    ports:
      - "5000:5000"
    environment:
      DB_HOST: database
      DB_USER: root
      DB_PASSWORD: rootpassword
      DB_NAME: mydb
    depends_on:
      database:
        condition: service_healthy

  database:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: mydb
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-prootpassword"]
      interval: 5s
      timeout: 5s
      retries: 20

volumes:
  db-data:
```

| Part | What it does |
|---|---|
| `build: .` | Builds my app image from the Dockerfile in this folder |
| `ports: "5000:5000"` | Opens my port 5000 to the app's port 5000 |
| `environment:` | Passes the database settings into the container |
| `depends_on` | Starts the app only after the database is ready |
| `healthcheck` | Checks that MySQL really answers, because the container starting does not mean MySQL is ready |
| `volumes: db-data:/var/lib/mysql` | Keeps the database files in a named volume |



## Task 7: Environment Variables

My app needs to know where the database is, and which user, password, and database name to use.

| Question | My answer |
|---|---|
| Where does Python get these values? | From environment variables, read with `os.environ.get` |
| Where are they defined? | In the `environment:` section of the `app` service in `docker-compose.yml` |
| Why is `database` the hostname? | It is the name of the MySQL service in my Compose file. Docker's built-in DNS turns it into the container's address |
| Why no IP address? | IPs change every time a container restarts, but a service name stays the same |

## Task 8: A Permanent Home for My Database

| | `./:/app` | `db-data:/var/lib/mysql` |
|---|---|---|
| Type | Bind mount (a folder from my computer) | Named volume (managed by Docker) |
| Starts with | A path (`./`) | A name (`db-data`) |
| Good for | Editing code live | Data that must survive, like a database |

- **What is a named volume?** A storage space that Docker creates and manages, with a name I choose.
- **Where does MySQL store its data?** In `/var/lib/mysql` inside the container.
- **Why is it useful for databases?** The data lives in the volume, not inside the container, so it survives when the container is deleted.
- **What happens when the container is removed?** The volume and the data stay. Only `docker compose down -v` deletes the volume.

## Task 9: Build and Start Everything

| Question | My prediction |
|---|---|
| How many containers? | 2 |
| Which image does Docker build? | My Python app image |
| Which image does Docker download? | `mysql:8`, plus the `python:3.12-slim` base image for my build |
| Which network? | `day5_default` |
| Which volume? | `day5_db-data` |

```bash
docker compose up -d --build
```

`--build` tells Compose to build my image before starting.

<img width="1920" height="1008" alt="Screenshot 2026-12-02 234659" src="https://github.com/user-attachments/assets/5134725b-455f-4a2d-b321-165ae1653931" />


## Task 10: Verify My Application

I opened **http://localhost:5000** and saw:

```
🐍 Python + Docker + MySQL
Connected to MySQL successfully!
```

```bash
docker compose ps
```
<img width="1920" height="1008" alt="Screenshot 2026-12-02 234724" src="https://github.com/user-attachments/assets/19183baa-c0ee-4e21-aa9d-c6bbcda1550a" />


## Task 11: Container-to-Container Communication

```bash
docker network ls
docker network inspect day5_default
docker compose exec app python -c "import socket; print(socket.gethostbyname('database'))"
```

| Question | My answer |
|---|---|
| What network are they using? | The automatic one, `day5_default` |
| What is the MySQL service name? | `database` |
| How does Python find MySQL? | Docker's built-in DNS turns the service name into the container's IP |
| Why use `database` instead of an IP? | The IP can change on every restart, but the service name never does |

The last command made the Python container look up the name `database`, and it printed MySQL's IP address. That proves the name was translated by Docker.


## Task 12: Clean Up

```bash
docker compose stop
docker compose down
docker compose ps -a
docker volume ls
```

| Command | What it does |
|---|---|
| `docker compose stop` | Stops the containers but keeps them (and the network) |
| `docker compose down` | Stops and removes the containers and the network. The volume stays |
| `docker compose down -v` | Also deletes the named volumes, so the data is gone |

After `down`, `db-data` was still in `docker volume ls`. That is the volume protecting my database.


## Troubleshooting Log

| Problem | Cause | Fix |
|---|---|---|
| Page says "Could not connect" | MySQL still starting up | Wait 20 seconds, refresh, check `docker compose logs database` |
| `port is already allocated` | Another program uses 5000 | Change to `"5001:5000"` and visit `localhost:5001` |
| YAML error | Tabs or wrong indentation | Use spaces and match the indentation exactly |
| Edited `app.py`, nothing changed | The code is copied in at build time | Run `docker compose up -d --build` again |

## Reflection

### What did I learn?

A real app is several containers working together: my own Python app image and a MySQL database. They found each other by service name, and the database kept its data in a named volume, so it is safe even if the container is deleted.

## Summary

Today I built a Python Flask app and packaged it in my own image using a Dockerfile (`FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`). With Docker Compose I ran it alongside a MySQL container using one command, `docker compose up -d --build`. `build:` made my own image, while `image:` downloaded MySQL. The app read its database settings from environment variables, and it reached MySQL with the hostname `database`, the service name, because Compose creates a private network with built-in DNS. A named volume, `db-data`, keeps the database files outside the container, so they survive `docker compose down`. Only `down -v` deletes them.
