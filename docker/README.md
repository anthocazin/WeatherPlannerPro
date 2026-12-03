# Weather Assessment – Docker

The image serves the single-page app with nginx (non-root, port 8080). It is built and published automatically by GitHub Actions (`.github/workflows/docker.yml`) at every new version of `WeatherAssessment.html`:

- `ghcr.io/anthocazin/weatherplannerpro:latest`
- `ghcr.io/anthocazin/weatherplannerpro:<app version>` (e.g. `5.67`)

Platforms: linux/amd64 and linux/arm64.

## Run

```bash
docker run -d --name weather-assessment -p 8080:8080 --restart unless-stopped ghcr.io/anthocazin/weatherplannerpro:latest
```

or, from the repository root:

```bash
docker compose up -d
```

Then open <http://localhost:8080> (or `http://<server>:8080` from another machine).

## Update

```bash
docker compose pull && docker compose up -d
# or
docker pull ghcr.io/anthocazin/weatherplannerpro:latest
docker rm -f weather-assessment
docker run -d --name weather-assessment -p 8080:8080 --restart unless-stopped ghcr.io/anthocazin/weatherplannerpro:latest
```

The app's **⟳ Update app** button tells you when a newer version than the one in the container is published.

## Build locally

```bash
docker build -f docker/Dockerfile -t weather-assessment .
docker run -d -p 8080:8080 weather-assessment
```

## Offline image (no registry access)

```bash
docker pull ghcr.io/anthocazin/weatherplannerpro:latest
docker save ghcr.io/anthocazin/weatherplannerpro:latest -o weather-assessment.tar
# copy the .tar to the target machine, then:
docker load -i weather-assessment.tar
```

## Notes

- Projects are stored in each user's browser (IndexedDB), not in the container: recreating or updating the container loses nothing. Data saved on the GitHub Pages copy is not visible on the Docker copy (different address) – use **💾 Save / 📂 Open** to move a project.
- The browser still needs internet access for the online features: Open-Meteo, Ifremer MARC, buoys (NOAA NDBC / Candhis via GitHub). PDF import (StormGeo, DTN), analyses, α factor, check and report work without internet.
- Health check: `GET /healthz` returns `ok`.
