apt install docker.io
docker search mysql
docker run --name test-mysql -p 3308:3306  -e MYSQL_ROOT_PASSWORD=123456 -d mysql
docker exec -it test-mysql mysql -uroot -p123456
history