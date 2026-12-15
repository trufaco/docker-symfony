# docker-symfony
Docker base image for Symfony

## Images

`ghcr.io/trufaco/docker-symfony:{tag}` (AMD64 + ARM64), PHP-FPM + Caddy on Debian trixie:

| Tag   | PHP   | Node.js | Notes |
|-------|-------|---------|-------|
| `8.6` | 8.6.0 | 26 | No `grpc` and no `protobuf`: their releases and default branches do not compile on PHP 8.6 yet (open fixes: protocolbuffers/protobuf#31752, grpc/grpc#43991). `amqp`, `apcu`, `igbinary`, `imagick` and `redis` are built from pinned commits (see `8.6/Dockerfile`). Switch back to the PECL releases when they support 8.6. |
| `8.5` | 8.5.13 | 26 | |

Node.js comes from NodeSource. `ARG NODE_MAJOR` in each Dockerfile pins the major; the patch is the newest release of that major at build time. To move to a new major, change that `ARG` and the table above.

`8.4` is not built in CI.
