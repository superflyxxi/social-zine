ARG NODE_VERSION=missing
FROM node:${NODE_VERSION}-alpine
LABEL 	org.opencontainers.image.authors="SuperFlyXXI <superflyxxi@yahoo.com>" \
	org.opencontainers.image.source="https://github.com/superflyxxi/social-zine" \
	org.opencontainers.image.base.name="node:${NODE_VERSION}-alpine"
ENV NODE_ENV=production
WORKDIR /app
ENTRYPOINT ["npm"]
CMD ["start"]
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=10s --retries=3 --start-period=5s CMD ["curl", "-f", "http://localhost:3000/api-docs/"]
RUN apk add --no-cache curl=8.21.0-r0
COPY package.json package-lock.json /common/
RUN 	cd /common/ && \
	 npm ci --omit=dev
COPY . /common/
