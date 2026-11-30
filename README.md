# repo_DAW_Josep
Repositorio para la asignatura de DAW de 2DAW.

# 1. Construir la imagen (en la carpeta del Dockerfile)
docker build -t nombre:1.0 .

# 2. Arrancar un contenedor
docker run -d --name web -p 8080:80 nombre:1.0

# 3. Ver contenedores
docker ps          # en marcha
docker ps -a       # todos

# 4. Entrar dentro
docker exec -it web bash

# 5. Parar y borrar
docker stop web
docker rm web

# 6. Publicar en GHCR
docker tag nombre:1.0 ghcr.io/josepbv/nombre:1.0
docker login ghcr.io -u josepbv
docker push ghcr.io/josepbv/nombre:1.0
# y en GitHub → Packages → hacerla pública
