# Prática 01: Navegação, Sistema de Arquivos, Links e Limpeza

## Atividade 1: Navegação, inspeção e deploy atômico

```bash
ls -la
ls -l backend/
ln -s backend/api current-api
ls -l current-api
```

### `ls` comum x `ls -la`

O `ls` mostra apenas os nomes dos arquivos e pastas não ocultos. O `ls -la` combina duas opções:

- `-l`: formato longo, com tipo, permissões, número de links, dono, grupo, tamanho e data de modificação.
- `-a`: inclui as entradas que começam com ponto, normalmente ocultas.

Na raiz do projeto, a flag `-a` revelou `.` (o próprio diretório), `..` (o diretório pai) e `.git/` (dados do repositório). Arquivos como `backend/.env` e `logs/.gitkeep` também são ocultos, por isso o `ls -l backend/` não mostra o `.env`: falta o `-a`.

### O que o `ln -s` fez

Criou o link simbólico `current-api`, um atalho que armazena o caminho `backend/api`. Nada foi copiado: acessar `current-api/server.js` é o mesmo que acessar `backend/api/server.js`. No `ls -l`, o link aparece assim:

```
lrwxrwxrwx ... current-api -> backend/api
```

O `l` inicial indica que se trata de um link.

### Por que links simbólicos são usados em deploys

Cada versão da aplicação fica em sua própria pasta (por exemplo, `releases/v1` e `releases/v2`), e o servidor sempre aponta para o link `current`. A nova versão é preparada por completo sem afetar a que está no ar. Depois, basta trocar o destino do link. Para reverter, aponta-se o link de volta para a versão anterior.

Para que a troca seja de fato atômica, cria-se um link temporário e ele é renomeado sobre o atual:

```bash
ln -s releases/v2 current.tmp
mv -T current.tmp current
```

A renomeação é uma operação única no sistema de arquivos, então não existe um instante sem o link. Já o `ln -sfn` sozinho remove o link antigo antes de criar o novo.

O link sozinho não garante zero downtime: um processo Node.js já em execução mantém o código antigo em memória e precisa ser recarregado de forma gradual (por exemplo, subindo a nova instância antes de encerrar a antiga).

## Atividade 2: Limpeza de resíduos e governança

### Etapa 1: localizar e remover os arquivos `.tmp`

```bash
find . -type f -name '*.tmp' -not -path './.git/*' -print
find . -type f -name '*.tmp' -not -path './.git/*' -delete
find . -type f -name '*.tmp'
```

Primeiro listei o que seria apagado, sem alterar nada. Conferida a lista (`temp_build.tmp`, `backend/temp_debug.tmp` e `logs/cache_antigo.tmp`), repeti o mesmo filtro com `-delete`. O último comando não retorna nada, confirmando a remoção. A pasta `.git` foi excluída da busca por segurança.

### Etapa 2: criar a configuração ativa

```bash
cp backend/.env ~/app-producao.env.bak
cp config/env.template backend/.env
diff config/env.template backend/.env
```

O pacote base já continha um `backend/.env`, diferente do modelo. Antes de sobrescrever, salvei um backup **fora do repositório**, para que as credenciais não fossem versionadas por engano. O `diff` sem saída confirma que o arquivo ativo é igual ao modelo.

### Etapa 3: configurar o `.gitignore`

```bash
echo '*.tmp' > .gitignore
echo 'logs/*.log' >> .gitignore
echo 'backend/.env' >> .gitignore
cat .gitignore

git check-ignore -v backend/.env logs/access.log logs/error.log teste.tmp
git status --short -uall
```

O primeiro `echo` usa `>` para criar o arquivo e os demais usam `>>` para acrescentar uma regra por linha. O `git check-ignore -v` mostra qual regra ignora cada caminho, e o `git status` confirma que nenhum arquivo sensível ou descartável será incluído. O `logs/.gitkeep` continua versionado e mantém a pasta no repositório.

## Atividade 3: filtros de tempo e tamanho no `find`

### Arquivos modificados nos últimos 7 dias

```bash
find logs/ -type f -mtime -7
```

### `-mtime -7` x `-mtime +7`

O `find` calcula a idade do arquivo em períodos completos de 24 horas, descartando a fração.

- `-mtime -7`: idade menor que 7 períodos, ou seja, modificado há menos de 7 dias (arquivos recentes).
- `-mtime +7`: idade maior que 7 períodos, ou seja, modificado há pelo menos 8 dias (arquivos antigos).
- `-mtime 7`: idade de exatamente 7 períodos. Esses arquivos não aparecem em nenhum dos dois filtros acima.

### Filtrar arquivos maiores que 10 MB

```bash
find logs/ -type f -mtime -7 -size +10M
```

No `find`, `M` equivale a 1.048.576 bytes (MiB), e `+10M` significa maior que 10 MiB: um arquivo com exatamente 10 MiB não é listado.
