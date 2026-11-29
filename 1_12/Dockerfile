FROM ubuntu:24.04

EXPOSE 5001

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl xz-utils
RUN ARCH=$(dpkg --print-architecture) \
    && NODE_ARCH=$([ "$ARCH" = "arm64" ] && echo "arm64" || echo "x64") \
    && curl -fsSL "https://nodejs.org/dist/v16.20.2/node-v16.20.2-linux-${NODE_ARCH}.tar.xz" | tar -xJ -C /usr/local --strip-components=1
RUN npm install -g serve

ENV REACT_APP_BACKEND_URL=http://localhost:8080

COPY . .

RUN npm install && npm run build

CMD ["serve", "-s", "-l", "5001", "build"]
