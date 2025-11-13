docker compose up -d

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

open localhost 8080
http://localhost:8080/