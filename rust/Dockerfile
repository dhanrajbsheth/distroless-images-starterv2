FROM rust:1.87 AS build
WORKDIR /src

COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release

FROM gcr.io/distroless/cc-debian12:nonroot
COPY --from=build /src/target/release/myapp /myapp
USER nonroot:nonroot
ENTRYPOINT ["/myapp"]
