app source: https://github.com/docker/awesome-compose/tree/master/react-express-mysql

```
docker build --load --target development -t mromanets/react-express-backend:1.0 ./backend
docker build --load --target development -t mromanets/react-express-frontend:1.0 ./frontend

docker login

docker push mromanets/react-express-backend:1.0
docker push mromanets/react-express-frontend:1.0
```

```
Git Bash: echo -n "your_password" | base64
```

```

```
