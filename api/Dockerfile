FROM golang:alpine as builder

RUN mkdir /build
ADD . /build/

WORKDIR /build

RUN go build -o main .

# stage 2

FROM alpine

RUN adduser -S -D -H -h /app appuser

RUN mkdir -p /app

COPY --from=builder /build/main /app/main

RUN chown -R appuser /app

USER appuser

WORKDIR /app

EXPOSE 3000

CMD ["./main"]