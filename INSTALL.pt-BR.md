# Instalar o ARTEX

> Tradução em português brasileiro de [INSTALL.md](INSTALL.md). A versão em inglês é a referência
> oficial em caso de divergência.

O ARTEX é auto-hospedado. A instalação suportada é com Docker Compose, que sobe o ARTEX e o
PostgreSQL juntos. Você precisa de uma chave de API de LLM para a exploração, mas o console sobe sem
ela e você pode adicioná-la depois na interface.

| Caminho | Precisa de | Use quando |
| --- | --- | --- |
| Script de um clique | Docker com Compose v2, ou Go 1.26 e Node 22 | Você quer que o script escolha entre Docker ou build local |
| Docker Compose | Docker Engine 24+ ou Docker Desktop, Compose v2, buildx | Você quer ver e controlar cada etapa |
| Binário pré-compilado ou build do código-fonte | Go 1.26, Node 22, um PostgreSQL existente, Linux iniciado como root | Você não pode rodar Docker ou quer um único binário |

## Requisitos

- Docker Engine com o plugin Compose v2 e o plugin buildx. O Docker Desktop inclui os dois.
  O build a partir do checkout para em `failed to parse platform` quando o buildx está faltando.
- Podman rootless funciona como engine de contêineres quando o socket da API dele é alcançável como
  socket Unix. O runner sempre conecta em `/var/run/docker.sock` dentro do contêiner dele, e o
  Compose monta o lado do host a partir de `ARTEX_DOCKER_SOCK`; `install.sh` e `update.sh` resolvem
  um socket Podman rootless (`podman info`), validam e escrevem no `.env`. Defina
  `ARTEX_DOCKER_SOCK` você mesmo para qualquer outro caminho de engine. Rede de tarefas, limites de
  cgroup e publicação de portas no Podman rootless ainda não foram verificados (#742), então os
  scripts ainda avisam em vez de alegar suporte completo.
- O PostgreSQL 16 é iniciado pelos arquivos Compose. Um binário local ou um contêiner avulso precisa
  de um banco de dados existente.
- Uma chave de API compatível com Anthropic ou OpenAI para a exploração. Ela pode ser definida no
  `.env` ou depois em **System, LLM**.
- Portas 8787 (console) e 8788 (proxy de gravação) livres no host.

## Opção 1: script de um clique, recomendado

```bash
git clone https://github.com/clauberson/ARTEX.git
cd ARTEX
./install.sh
```

Escolha **1) all-Docker**. O script cria o `.env`, sobe a stack e imprime a URL. Ele também pode
instalar o Docker em distribuições Linux suportadas.

Abra <http://localhost:8787>. Na primeira visita, `/setup` pede o token de configuração de uso único
impresso na inicialização:

```bash
docker compose logs artex | grep "Setup token"
```

## Opção 2: Docker Compose manual

```bash
git clone https://github.com/clauberson/ARTEX.git
cd ARTEX
[ -f .env ] || cp .env.example .env   # defina POSTGRES_PASSWORD e, opcionalmente, uma chave de LLM
# defina também ARTEX_RUNNER_TOKEN: o Compose se recusa a subir enquanto ele estiver vazio
# (openssl rand -hex 32)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
docker compose logs artex | grep "Setup token"
```

`ARTEX_RUNNER_TOKEN` vem vazio no `.env.example` de propósito: é um segredo compartilhado pelo
painel e pelo runner, então cada instalação precisa do seu próprio valor. Cole o que
`openssl rand -hex 32` imprime depois de `ARTEX_RUNNER_TOKEN=` antes do primeiro comando
`docker compose`. No PowerShell, onde `cp` e `openssl` podem faltar, as mesmas duas etapas são:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }   # mantém um .env existente
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
-join ($b | ForEach-Object { $_.ToString('x2') })   # cole a saída depois de ARTEX_RUNNER_TOKEN=
```

Os dois comandos de build são necessários: `artex-worker` e `artex-egress-proxy` são serviços
build-only que o runner instancia por tarefa, e um simples `docker compose up -d --build` os pula
(a primeira tarefa então falha com `No such image: artex-egress-proxy:local`, #900).

Abra <http://localhost:8787>, cole o token de configuração e escolha a senha do console.

Confira a stack:

```bash
docker compose ps
docker compose port artex 8787
curl -sS http://127.0.0.1:8787/api/health
```

`/api/health` responde `{"ok":true}` sem sessão. `docker compose port` deve mostrar
`127.0.0.1:8787`.

### Docker Desktop no Windows e no macOS

O Docker Desktop serve bind mounts do host de um jeito que derrota o autoteste de isolamento do
agente, então o contêiner `artex` pode reiniciar em loop com `self-test failed`. Sobreponha o arquivo
de volumes nomeados:

```bash
# A partir deste checkout — as imagens sandbox build-only precisam de build explícito (#900):
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

Use o mesmo par `-f` nos comandos seguintes (`logs`, `up -d artex`, `down`). No Windows, o
`./install.sh` (Git Bash) sobrepõe o overlay sozinho ao definir `COMPOSE_FILE` no `.env`, que os
comandos `docker compose` seguintes e o `./update.sh` aproveitam. Se `./keys` já guarda as chaves de
uma instalação com bind mount, ele deixa `COMPOSE_FILE` sem definir: semeie os volumes como a seção
do README abaixo descreve e depois defina. Docker Engine dentro do WSL2 com o repositório em
`/mnt/c` tem o mesmo problema: use o overlay ou mova o checkout para o sistema de arquivos nativo do
WSL2. Veja a seção do README
[Docker Desktop on Windows and macOS](README.md#docker-desktop-on-windows-and-macos) para a migração
de um diretório `keys` e `data` existente.

### Acesso a partir de outra máquina

O console escuta em `127.0.0.1` por padrão. Para acessá-lo do Windows quando o ARTEX roda no WSL, de
um servidor remoto ou de outro host, mantenha o bind em loopback e use um túnel:

```bash
ssh -L 8787:127.0.0.1:8787 user@server
```

depois abra <http://localhost:8787> na sua máquina, ou exponha deliberadamente:

```bash
# .env
ARTEX_BIND_ADDR=0.0.0.0
```

```bash
docker compose up -d artex
```

Só exponha atrás de um firewall ou proxy reverso. O token de configuração protege a reivindicação da
primeira execução, não o console depois dela.

## Outros caminhos de instalação

- Binários pré-compilados e arquivos de release: veja as opções 3 e 5 de
  [Installation](README.md#installation).
- Compilar o binário do código-fonte: veja a opção 4 na mesma seção.
- Imagens GHCR pré-compiladas: `0.7.1` e posteriores são publicadas e baixam anonimamente; veja
  [Compose stack from the prebuilt image](README.md#compose-stack-from-the-prebuilt-image).
- Kubernetes: o chart Helm em [`deploy/helm/artex`](deploy/helm/artex/README.md) roda o painel, o
  PostgreSQL e o runner de sandbox com o backend Kubernetes dele: cada tarefa roda nos próprios pods
  e nenhum socket de runtime de contêiner é montado. Precisa de Kubernetes 1.31 ou posterior, um CNI
  que aplique NetworkPolicy e imagens 0.7.2 ou posteriores.

## Solução de problemas

### `required variable ARTEX_RUNNER_TOKEN is missing a value`

O Compose para antes de compilar ou subir qualquer coisa porque o `.env` está faltando ou a linha
`ARTEX_RUNNER_TOKEN=` dele está vazia. O `.env.example` não traz token, e só `install.sh` e
`update.sh` geram um. Rode o Compose a partir do checkout, crie o `.env` se ele não existir e defina
o token como mostrado na [Opção 2](#opção-2-docker-compose-manual), que tem os comandos PowerShell
para Windows. Cole o valor impresso em si: o Compose não executa comando nenhum que encontra no
`.env`, então uma linha como `ARTEX_RUNNER_TOKEN=$(openssl rand -hex 32)` é recusada na inicialização.

Se o `.env` guarda um token e a mensagem continua, o shell tem um `ARTEX_RUNNER_TOKEN` vazio próprio,
e o Compose lê o shell antes do `.env`. Remova com `unset ARTEX_RUNNER_TOKEN`, ou
`Remove-Item Env:ARTEX_RUNNER_TOKEN` no PowerShell.

### `http://localhost:8787` não responde

1. `docker compose ps` precisa mostrar `postgres` e `artex` rodando, não reiniciando.
2. `docker compose port artex 8787` precisa mostrar um mapeamento. Se não imprime nada, você subiu o
   arquivo Compose errado ou um override removeu as portas.
3. `curl -sS http://127.0.0.1:8787/api/health` no host Docker. Se retorna `{"ok":true}`, o ARTEX está
   no ar e o problema é rede ou navegador.
4. Leia o log de inicialização: `docker compose logs --tail=120 artex`. Não compartilhe o token de
   configuração.
5. Se o navegador não está no host Docker, veja
   [Acesso a partir de outra máquina](#acesso-a-partir-de-outra-máquina).

### O contêiner `artex` reinicia em loop

Procure `self-test failed` ou `crash` nos logs. No Docker Desktop, ou com Docker Engine dentro do
WSL2 em `/mnt/c`, use o [overlay Desktop](#docker-desktop-no-windows-e-no-macos). No Linux nativo,
confira se `./data`, `./keys` e `./skills` estão num sistema de arquivos que aplica propriedade
POSIX, não num mount Windows ou 9p.

### SELinux nega acesso a `./data`, `./keys` ou `./skills`

No Fedora, RHEL, Rocky ou Alma com SELinux enforcing, um bind mount precisa de label. Sobreponha o
overlay opt-in, que aplica labels privados `:Z` a `./data` e `./keys` para que só o contêiner ARTEX
leia as chaves, e um label compartilhado `:z` a `./skills`, que os workers de sandbox também leem:

```bash
docker compose -f docker-compose.yml -f docker-compose.selinux.yml up -d
```

Não adicione `:z` a `./data` ou `./keys`: um label compartilhado deixa outros contêineres do host
lerem as chaves de criptografia. Mantenha segredos fora de `./skills` pelo mesmo motivo. O label
compartilhado também deixa processos em outros contêineres escreverem em `./skills` onde as
permissões de arquivo permitirem.

Um arquivo em `./skills` ainda pode acabar com um label que os workers de sandbox não conseguem ler.
Uma skill criada no painel (uma skill nova, ou um arquivo novo numa existente) pode receber o label
privado do contêiner do painel, e um arquivo movido para `./skills` no host mantém o label que tinha
antes (`mv` e `cp -a` mantêm, e copiar por cima de um arquivo existente também; só um arquivo novo
criado ou copiado para lá recebe o label compartilhado). Reiniciar um contêiner não corrige isso de
forma confiável: o Podman pula o relabel de um volume que já relabelou. Relabele a árvore no host
(`-H` segue `./skills` se for um symlink) e confira se os arquivos mostram `container_file_t:s0`:

```bash
sudo chcon -R -H -t container_file_t -l s0 ./skills
ls -RZ ./skills/
```

### `docker buildx version` falha

Instale o plugin buildx:

- Debian/Ubuntu: `sudo apt-get install docker-buildx-plugin`
- Fedora: `sudo dnf install docker-buildx-plugin`
- macOS com Colima: `brew install docker-buildx`

### Um build local para com `agent isolation self-test failed`

Um binário iniciado fora do Docker (`./install.sh` opção 2, `./start.sh`, `./artex`) roda processos
de agente como um executor sem privilégios (uid 10001), e a inicialização é fail-closed quando esse
isolamento não pode ser verificado:

- `the server is not root` ou `the privilege drop is off`: inicie o ARTEX como root, por exemplo
  `sudo ./start.sh`.
- `the probe did not run through the Bash shim: exit status 126 ... Permission denied`: o diretório
  de chaves é o diretório do binário `artex`, que o servidor deixa 0700, então o executor não
  consegue rodar o binário. Builds deste checkout usam por padrão `keys/` ao lado do binário. Com um
  build mais antigo, inicie com `ARTEX_JWT_KEY_DIR="$PWD/keys"`, depois de mover qualquer `jwt.key` e
  `secret.key` existente para `keys/` (sem `secret.key` os segredos guardados não podem ser
  descriptografados), e dê `chmod 755` no diretório do binário uma vez.

### `fork/exec /usr/bin/bash: no such file or directory`

A ferramenta Bash do agente inicia o `bash` antes de rodar seu comando, então seu comando nunca
rodou. Isso é um problema do host ou da imagem, não um erro do comando. Dentro do contêiner ou no
host:

```bash
ls -l /usr/bin/bash /bin/bash /bin/sh
file /usr/bin/bash
ldd /usr/bin/bash
```

Instale o bash se estiver faltando (`apt-get install -y bash` no Debian/Ubuntu, `apk add bash` no
Alpine). Se só existe `/bin/bash`, crie o caminho esperado com `ln -s /bin/bash /usr/bin/bash` como
root, ou use a imagem Docker oficial, que inclui bash. Reinicie o ARTEX depois da correção.

### O canto superior direito diz `dev`

`dev` significa que o build não carregou carimbo de versão, não uma branch diferente. Um checkout
compilado via `install.sh` ou `update.sh` no main atual carimba `ARTEX_VERSION` a partir de
`git describe` e `ARTEX_REVISION` a partir de `git rev-parse HEAD`. Para identificar um build local
mais antigo, rode `git describe --tags --always --dirty` ou `git rev-parse HEAD` no checkout de onde
ele foi compilado. Se o checkout sumiu, o ID da imagem e a data do build são os únicos identificadores
restantes.

### Porta 8787 ou 8788 já está alocada

Pare o processo usando a porta (`ss -ltnp | grep 8787`) ou mude o lado do host do mapeamento em
`docker-compose.yml`. O lado do contêiner continua 8787.

### Perdi o token de configuração

O token é impresso na inicialização. Leia de novo do log atual do contêiner:

```bash
docker compose logs artex | grep -i "setup token"
```

Se a configuração da primeira execução já está completa, use a senha do console. Reiniciar a stack
não reseta uma senha existente.

### A imagem GHCR não baixa

`ghcr.io/baarai/artex:0.7.1` baixa sem credenciais GHCR. Um erro `denied` significa que a tag está
escrita errada ou é anterior à primeira publicação: defina `ARTEX_IMAGE_TAG` para uma tag publicada
(`0.7.1` ou `latest`), ou use o build do checkout na [Opção 2](#opção-2-docker-compose-manual).

## Atualizar e fazer backup

Atualize um build de checkout com `./update.sh`, ou depois de um `git pull` recompile as imagens com
os dois comandos `docker compose … build` da [Opção 2](#opção-2-docker-compose-manual) (o
`--profile build-only` recompila também as imagens de sandbox por tarefa) e rode
`docker compose up -d`. Faça backup do PostgreSQL, `./data` e `./keys`: veja
[Backups](README.md#backups). Um dump do banco sem `keys/secret.key` não restaura os segredos
criptografados.

## Pedir ajuda

Abra uma issue de instalação com seu sistema operacional, setup do Docker, método de instalação,
`docker compose ps`, o erro exato e as últimas 120 linhas de log. Remova antes o token de
configuração, senhas, chaves de API e dados do alvo. O formulário da issue pede esses campos.
