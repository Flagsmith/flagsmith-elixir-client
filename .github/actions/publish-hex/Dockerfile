FROM elixir:1.12-alpine@sha256:56f5042370b38a38ddc989dcd83f83835d8b8f83bf2ed40e8bacc972aa71ef6e

COPY . .

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
