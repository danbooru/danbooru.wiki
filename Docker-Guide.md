# Starting the container

Navigate to the folder where you have cloned the repo.

Start the docker container
```
sudo docker compose up
```

Afterwards, you should have a local instance running at http://localhost:3000

To stop the container, you can run
```
sudo docker compose down
```
You can also safely stop the container with CTRL+C

# Configuration

Open the `docker-compose.yaml` file, and change the settings as needed. They are well documented with comments inside the file