Weather Assessment v5.66 – Docker image (linux/amd64)

docker load -i weather-assessment.tar.gz
docker run -d --name weather-assessment -p 8080:8080 --restart unless-stopped weather-assessment:latest

Open http://localhost:8080
