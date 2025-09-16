# TP Docker NGINX

Créez un fichier nommé Dockerfile

```bash
nano Dockerfile
```

Copiez collez le contenu ci-dessous dans le fichier Dockerfile

```bash
FROM ubuntu:16.04
RUN apt update \
				&& apt install -yf \
				nginx
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

On enregistre le fichier, puis on build notre Docker

```bash
docker build -t monnginx .
```

Enfin on le lance avec la commande suivante :

```bash
docker run -d -p 8000:80 monnginx
```

Pour tester si cela fonctionne on fait un curl :

```bash
curl localhost:8000
```

Ou bien on va sur [http://localhost:8000](http://localhost:8000/)
