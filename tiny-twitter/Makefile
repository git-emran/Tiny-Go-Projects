DATABASE_URL ?= postgres://twitter:twitter@localhost:5432/twitter?sslmode=disable&connect_timeout=5
export DATABASE_URL

.PHONY: up down run test

# start Postgres and wait until it is healthy
up:
	docker compose up -d --wait

# stop postgres (the data stays in its volume)
down:
	docker compose down


# build the api into bin and run it
run:
	go build -o bin/api ./cmd/api
	./bin/api

test:
	go test -race ./...
