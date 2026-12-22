# Build stage
FROM golang:1.26.12-alpine AS builder

# Install build dependencies
RUN apk add --no-cache git

WORKDIR /build

# Copy internal modules first
COPY internal/httpclient internal/httpclient
COPY internal/telemetry internal/telemetry

# Copy service files
COPY aex-contract-engine aex-contract-engine

# Build the binary
WORKDIR /build/aex-contract-engine
RUN go mod download && \
    CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o aex-contract-engine ./src

# Runtime stage
FROM alpine:latest

RUN apk --no-cache upgrade && apk --no-cache add ca-certificates

WORKDIR /app

# Copy binary from builder
COPY --from=builder /build/aex-contract-engine/aex-contract-engine .

# Create non-root user
RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

CMD ["./aex-contract-engine"]


