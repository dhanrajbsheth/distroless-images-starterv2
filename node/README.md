# Node.js distroless image

Recommended for production Node.js services with built assets.

## Notes

- Build in the full Node image
- Remove dev dependencies before final stage
- Final command must use JSON exec form because distroless images do not include a shell
