# mPerms - site (editor, verbose e tree viewer)

## Hospedar (VPS Linux com Docker)
1. Aponte o DNS do seu dominio (registro A) para o IP da VPS.
2. Instale o Docker:  `curl -fsSL https://get.docker.com | sh`
3. Envie esta pasta para a VPS e, dentro dela:  `docker compose up -d --build`
4. Teste em `http://IP-DA-VPS:8080`
5. HTTPS com Caddy:  `apt install caddy`, depois coloque em `/etc/caddy/Caddyfile`:

       seudominio.com {
           reverse_proxy 127.0.0.1:8080
       }

   e rode `systemctl reload caddy`.
6. Em `plugins/mPerms/config.yml`, troque `http://localhost:8080` por `https://seudominio.com`
   e reinicie o servidor.

No `docker-compose.yml`, use `"127.0.0.1:8080:80"` em `ports` depois que o HTTPS funcionar.

## Rodar no seu PC (Node 22)
`npm ci` e depois `npm run serve`. O salvamento do editor precisa do Docker Compose.
