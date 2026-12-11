# debian-tools

Imagem Docker enxuta para diagnosticar conexões de rede, resolver nomes DNS e acessar servidores MySQL ou MariaDB. A tag `guidi/debian-tools:latest` foi publicada para `linux/amd64` com Debian 13.8 (Trixie). [Docker Hub](https://hub.docker.com/r/guidi/debian-tools/tags)

## Ferramentas incluídas

| Comando | Uso |
| --- | --- |
| `curl` | Fazer requisições HTTP e HTTPS. |
| `ping` | Testar a resposta de um host via ICMP. |
| `ip` | Consultar endereços, interfaces e rotas. |
| `traceroute` | Verificar os saltos até um destino. |
| `dig` | Consultar registros DNS. |
| `mysql` e `mariadb` | Conectar a um servidor com o cliente MariaDB. |

## Uso

Baixe a imagem e execute um comando avulso. O Docker remove o contêiner ao terminar.

```bash
docker pull guidi/debian-tools:latest
docker run --rm guidi/debian-tools:latest curl -I https://deb.debian.org/debian/
docker run --rm guidi/debian-tools:latest dig deb.debian.org
```

Abra um shell interativo com o comando abaixo.

```bash
docker run --rm -it guidi/debian-tools:latest bash
```

Quando você inicia a imagem sem informar um comando, `sleep infinity` mantém o contêiner em execução.

## Build local

Na pasta do projeto, execute o comando abaixo. O build baixa a versão atual de `debian:trixie-slim`, aplica as atualizações disponíveis e instala as ferramentas. A versão de revisão do Debian e as versões dos pacotes podem mudar em novos builds.

```bash
docker build --pull --platform linux/amd64 --provenance=false -t debian-tools:local .
docker run --rm debian-tools:local mysql --version
```
