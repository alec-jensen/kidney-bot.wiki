Want to run kidney bot with docker?

- Clone the repo and build the docker container.
```
git clone https://github.com/alec-jensen/kidney-bot && cd kidney-bot && docker build . -t kidneybot:latest
```
- Run with docker compose. 
```
docker compose up -d
```