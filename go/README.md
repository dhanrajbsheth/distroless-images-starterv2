# Go distroless image

Recommended for statically linked Go applications.

## Notes

- Uses `CGO_ENABLED=0`
- Runs as non-root
- Final runtime image contains only the built binary
- Switch to `gcr.io/distroless/cc-debian12:nonroot` if CGO or native libraries are required
