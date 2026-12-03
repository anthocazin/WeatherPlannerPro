# Weather Assessment – static web app served by nginx (non-root)
# Build:  docker build -f docker/Dockerfile -t weather-assessment .
# Run:    docker run -d --name weather-assessment -p 8080:8080 --restart unless-stopped weather-assessment
#         then open http://localhost:8080
FROM nginxinc/nginx-unprivileged:1.27-alpine

ARG APP_VERSION=dev
LABEL org.opencontainers.image.title="Weather Assessment" \
      org.opencontainers.image.description="Hs/Tp/relative heading analyses, α factor (DNV-ST-N001), forecast import and workability check – single-page web app" \
      org.opencontainers.image.source="https://github.com/anthocazin/weatherplannerpro" \
      org.opencontainers.image.version="${APP_VERSION}"

COPY docker/nginx.conf /etc/nginx/conf.d/default.conf

# Application: one self-contained HTML file + icons/manifest
COPY --chown=101:101 WeatherAssessment.html favicon.svg favicon.ico favicon-96x96.png apple-touch-icon.png \
     web-app-manifest-192x192.png web-app-manifest-512x512.png manifest.json /usr/share/nginx/html/

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/healthz || exit 1
