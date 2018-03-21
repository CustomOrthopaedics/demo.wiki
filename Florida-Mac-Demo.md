## Initial Setup

Make sure Docker is running, by starting the app if necessary. 

If necessary, sign into docker with "cosadmin" (Look up password in lastpass)

Verify that docker is running. 

To get everything installed, enter this in a terminal:

```
mkdir ~/temp
cd ~/temp
curl http://customorthopaedics.com/files/install-bronc-demo.py >install-bronc-demo.py
python3 install-bronc-demo.py
```

## Database Setup

To get the sample database set up, after Postgres is running, enter this in a new terminal window:

```
docker run -it -e "DB_HOST=docker.for.mac.localhost" customorthopaedics/bronc-api:demo make setup_demo_db
```

## API Server

To start the API server (bronc-api), enter this in the terminal window:

```
docker run -it -p 8000:8000 -e "DB_HOST=docker.for.mac.localhost" customorthopaedics/bronc-api:demo make demo_run
```

Verify by browsing to 

- http://localhost:8000

You should see:

```
{"message":"Welcome to our bronchial API"}
```
_Leave the terminal window alone with the server running in it._

## Web Server

To start the web server (guts-web), in a _another_ terminal window

```
docker run -it -p 8080:8080 customorthopaedics/guts-web:demo npm run prod
```
Verify by browsing to 

- http://localhost:8080

You should see the Bronchial login screen.

_Leave the terminal window alone with the server running in it._

## Starting the Demo

Start Chrome

Browse to:

- http://localhost:8080

Login as:

- testing@example.com
- password = "testing"


