FROM golang:1.24

EXPOSE 8080

WORKDIR /usr/src/app

COPY . .
RUN go test ./... && go build -o server .

CMD ["./server"]
