## FestBite

Para rodar a aplicação com `Dockerfile` faça:

```bash
# Para criar a imagem com base no arquivo Dockerfile
docker build -t festbite .
# Para rodar a imagem criada
docker run -p 3000:3000 festbite
```