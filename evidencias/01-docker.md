# Evidência 01 — Docker (Minha Jornada Full Stack)

- Data: 17/12/2026
- Ambiente: WSL2 (Ubuntu) + Docker Desktop (Engine 29.10.1) + Windows

## 1. Preparação, .dockerignore e Dockerfile
- Extração de jornada-fullstack.zip para ~/jornada-fullstack no Ubuntu.
- Ajuste em ~/.docker/config.json (backup em ~/.docker/config.json.bak e {} para evitar erro de credsStore no WSL ao consultar imagens públicas).
- Criação de .dockerignore e Dockerfile multi-stage (node:22-alpine no estágio build e nginx:1.27-alpine no estágio final).

## 2. Build e imagem
- Comandos executados: docker build -t jornada-fullstack:v1 . e docker images jornada-fullstack
- Resultado: build concluído (15/15 FINISHED) e imagem jornada-fullstack:v1 criada (ID 254d6480463c, 73.6MB).

## 3. Execução, logs, HTTP 200 e ciclo de vida
- Comandos executados: docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1, docker ps, docker logs jornada-web, curl -I http://localhost:18081, docker stop jornada-web, docker ps -a, docker start jornada-web e curl -I http://localhost:18081.
- Resultado: container jornada-web em execução em 127.0.0.1:18081->80/tcp, resposta HTTP/1.1 200 OK (nginx/1.27.5), logs com inicialização e requisição HEAD / HTTP/1.1 200, parada com Exited (0) mantendo o container listado em docker ps -a e retorno ao ar após docker start.
- Verificação no navegador em http://localhost:18081: 11 módulos, 372h e busca por React exibindo 2 módulos (anexar print aqui).

## 4. Explicações
- Por que usar Node.js e Nginx em estágios diferentes: o node:22-alpine é usado apenas durante o build para rodar npm ci e npm run build e gerar os arquivos estáticos em /app/dist/, enquanto o nginx:1.27-alpine serve esses arquivos estáticos em produção de forma leve, sem carregar ferramentas de compilação na imagem final.
- Diferença entre imagem e container: a imagem (jornada-fullstack:v1) é o pacote estático/imutável com sistema de arquivos e configuração pronta, e o container (jornada-web) é a instância criada a partir dessa imagem, podendo estar em execução (Up) ou parada (Exited).
