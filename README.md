# 📖 Manual de Comandos Unix/Linux - 42 Luanda

## 📋 Visão Geral

Este manual serve como referência rápida para comandos Unix/Linux essenciais utilizados nos exercícios da 42 Luanda. Consulte este documento sempre que precisar relembrar a sintaxe ou funcionalidade de qualquer comando.

---

## 🗂️ Índice

- [📁 Navegação e Listagem](#-navegação-e-listagem)
- [📄 Manipulação de Arquivos](#-manipulação-de-arquivos)
- [📂 Manipulação de Diretórios](#-manipulação-de-diretórios)
- [🔐 Permissões e Propriedade](#-permissões-e-propriedade)
- [🔍 Busca e Localização](#-busca-e-localização)
- [📝 Visualização e Edição](#-visualização-e-edição)
- [🔗 Links e Redirecionamento](#-links-e-redirecionamento)
- [⚙️ Processos e Sistema](#️-processos-e-sistema)
- [🧪 Testes e Condicionais](#-testes-e-condicionais)
- [📊 Análise de Texto](#-análise-de-texto)
- [🌐 Rede e Conectividade](#-rede-e-conectividade)
- [📦 Compressão e Arquivos](#-compressão-e-arquivos)

---

## 📁 Navegação e Listagem

### `pwd` - Print Working Directory
Mostra o diretório atual (caminho absoluto)

```bash
pwd
# Saída: /home/usuario/projeto
```

**Opções:**
- Sem opções (comando simples)

**Uso nos exercícios 42:**
- Verificar localização atual antes de criar estruturas
- Confirmar que está no diretório correto

---

### `cd` - Change Directory
Navega entre diretórios

```bash
cd /caminho/absoluto      # Ir para caminho absoluto
cd caminho/relativo       # Ir para caminho relativo
cd ..                     # Subir um nível
cd ~                      # Ir para home do usuário
cd -                      # Voltar ao diretório anterior
cd                        # Ir para home (equivalente a cd ~)
```

**Atalhos úteis:**
- `cd ~` ou `cd` → Home do usuário
- `cd ..` → Diretório pai
- `cd -` → Diretório anterior
- `cd /` → Raiz do sistema

---

### `ls` - List Directory Contents
Lista conteúdo de diretórios

```bash
ls                        # Listar arquivos básico
ls -l                     # Listagem detalhada (long format)
ls -la                    # Incluir arquivos ocultos + detalhes
ls -lh                    # Tamanhos em formato legível (human-readable)
ls -lt                    # Ordenar por data de modificação
ls -lS                    # Ordenar por tamanho
ls -R                     # Recursivo (subdiretórios)
ls *.txt                  # Listar apenas arquivos .txt
```

**Opções mais importantes:**
- `-l` → Formato longo (permissões, proprietário, tamanho, data)
- `-a` → Mostrar arquivos ocultos (começados com .)
- `-h` → Tamanhos legíveis (KB, MB, GB)
- `-t` → Ordenar por tempo de modificação
- `-S` → Ordenar por tamanho
- `-R` → Recursivo

**Interpretação do `ls -la`:**
```bash
-rw-r--r-- 1 user group 1024 Sep 24 10:30 arquivo.txt
│          │ │    │     │    │              └─ Nome
│          │ │    │     │    └─ Data/hora modificação
│          │ │    │     └─ Tamanho em bytes
│          │ │    └─ Grupo proprietário
│          │ └─ Usuário proprietário  
│          └─ Número de hard links
└─ Permissões (tipo + rwx*3)
```

---

## 📄 Manipulação de Arquivos

### `touch` - Criar/Atualizar Arquivos
Cria arquivos vazios ou atualiza timestamp

```bash
touch arquivo.txt         # Criar arquivo vazio
touch arquivo1 arquivo2   # Criar múltiplos arquivos
touch -t 202409241030 arquivo  # Definir timestamp específico
```

**Uso nos exercícios 42:**
- Exercício 01: `touch z` (criar arquivo Z)
- Criar arquivos para testes

---

### `cp` - Copy Files
Copia arquivos e diretórios

```bash
cp origem destino         # Copiar arquivo
cp arquivo1 arquivo2 dir/ # Copiar múltiplos para diretório
cp -r diretorio/ destino/ # Copiar diretório recursivamente
cp -i origem destino      # Modo interativo (confirmar sobrescrita)
cp -u origem destino      # Copiar apenas se mais recente
```

**Opções importantes:**
- `-r` ou `-R` → Recursivo (para diretórios)
- `-i` → Interativo (confirmar sobrescrita)
- `-u` → Update (apenas se origem for mais recente)
- `-v` → Verbose (mostrar o que está sendo copiado)

---

### `mv` - Move/Rename Files
Move ou renomeia arquivos e diretórios

```bash
mv origem destino         # Mover/renomear arquivo
mv arquivo1 arquivo2 dir/ # Mover múltiplos para diretório
mv -i origem destino      # Modo interativo
mv diretorio/ novo_nome/  # Renomear diretório
```

**Opções:**
- `-i` → Interativo (confirmar sobrescrita)
- `-u` → Update (apenas se mais recente)
- `-v` → Verbose

---

### `rm` - Remove Files
Remove arquivos e diretórios

```bash
rm arquivo               # Remover arquivo
rm arquivo1 arquivo2     # Remover múltiplos arquivos
rm -r diretorio/         # Remover diretório recursivamente
rm -i arquivo            # Modo interativo
rm -f arquivo            # Forçar remoção (sem confirmação)
rm -rf diretorio/        # Remover recursivo + forçado (CUIDADO!)
```

**⚠️ AVISO:** `rm -rf` é IRREVERSÍVEL!

**Opções:**
- `-r` ou `-R` → Recursivo (para diretórios)
- `-i` → Interativo (confirmar cada remoção)
- `-f` → Force (forçar, sem confirmação)
- `-v` → Verbose

---

## 📂 Manipulação de Diretórios

### `mkdir` - Make Directory
Cria diretórios

```bash
mkdir diretorio          # Criar diretório
mkdir dir1 dir2 dir3     # Criar múltiplos diretórios
mkdir -p caminho/longo/aninhado  # Criar path completo
mkdir -m 755 diretorio   # Criar com permissões específicas
```

**Opções:**
- `-p` → Criar diretórios pais se não existirem
- `-m` → Definir permissões no momento da criação
- `-v` → Verbose

**Uso nos exercícios 42:**
- Exercício 05: `mkdir "ex$arg"` (build.sh)
- Criar estrutura `~/missao_42/cellXX/exXX/`

---

### `rmdir` - Remove Directory
Remove diretórios vazios

```bash
rmdir diretorio          # Remover diretório vazio
rmdir dir1 dir2          # Remover múltiplos diretórios vazios
rmdir -p caminho/vazio/  # Remover hierarquia se todos vazios
```

**Nota:** Só funciona com diretórios vazios. Para diretórios com conteúdo, use `rm -r`

---

## 🔐 Permissões e Propriedade

### `chmod` - Change Mode (Permissões)
Altera permissões de arquivos e diretórios

```bash
# Modo numérico (recomendado para 42)
chmod 755 arquivo        # rwxr-xr-x
chmod 644 arquivo        # rw-r--r--
chmod 600 arquivo        # rw-------
chmod 777 arquivo        # rwxrwxrwx (EVITAR)

# Modo simbólico
chmod +x arquivo         # Adicionar execução para todos
chmod -w arquivo         # Remover escrita para todos
chmod u+x arquivo        # Adicionar execução para usuário
chmod g-w arquivo        # Remover escrita do grupo
chmod o+r arquivo        # Adicionar leitura para outros
chmod a+x arquivo        # Adicionar execução para all

# Recursivo
chmod -R 755 diretorio/  # Aplicar recursivamente
```

**Valores numéricos comuns:**
- `755` → `-rwxr-xr-x` (scripts executáveis)
- `644` → `-rw-r--r--` (arquivos de dados)
- `600` → `-rw-------` (arquivos privados)
- `777` → `-rwxrwxrwx` (todos podem tudo - EVITAR)

**Símbolos:**
- `u` → user (proprietário)
- `g` → group (grupo)
- `o` → others (outros)
- `a` → all (todos)
- `+` → adicionar permissão
- `-` → remover permissão
- `=` → definir permissão exata

---

### `chown` - Change Owner
Altera proprietário de arquivos

```bash
chown usuario arquivo        # Alterar apenas usuário
chown usuario:grupo arquivo  # Alterar usuário e grupo
chown :grupo arquivo         # Alterar apenas grupo
chown -R usuario:grupo dir/  # Recursivo
```

---

### `chgrp` - Change Group
Altera grupo de arquivos

```bash
chgrp grupo arquivo      # Alterar grupo
chgrp -R grupo dir/      # Recursivo
```

---

## 🔍 Busca e Localização

### `find` - Buscar Arquivos e Diretórios
Busca arquivos e diretórios por vários critérios

```bash
# Busca básica por nome
find . -name "*.txt"         # Arquivos .txt no diretório atual
find /home -name "arquivo"   # Buscar "arquivo" em /home
find . -iname "*.TXT"        # Case-insensitive

# Busca por tipo
find . -type f               # Apenas arquivos regulares
find . -type d               # Apenas diretórios
find . -type l               # Apenas links simbólicos

# Busca por tamanho
find . -size +1M             # Maiores que 1MB
find . -size -100k           # Menores que 100KB
find . -empty                # Arquivos/diretórios vazios

# Busca por tempo
find . -mtime -7             # Modificados nos últimos 7 dias
find . -atime +30            # Acessados há mais de 30 dias

# Busca por permissões
find . -perm 755             # Permissões exatas 755
find . -perm +x              # Arquivos executáveis
find . -perm -644            # Pelo menos permissões 644

# Executar comandos nos resultados
find . -name "*.sh" -exec chmod +x {} \;    # Tornar scripts executáveis
find . -type f -exec ls -la {} \;           # ls detalhado em cada arquivo
find . -name "*.tmp" -delete                # Deletar arquivos .tmp

# Busca avançada com combinações
find . -name "*.sh" -type f -executable     # Scripts executáveis
find . -name "*" -type f ! -name "*.txt"    # Todos exceto .txt
```

**Operadores lógicos:**
- `-and` ou nada → E lógico
- `-or` → OU lógico
- `!` ou `-not` → NÃO lógico
- `( )` → Agrupamento (escapar: `\( \)`)

**Uso nos exercícios 42:**
- Verificar estrutura de diretórios
- Encontrar todos os scripts para dar permissões
- Localizar arquivos específicos

---

### `locate` - Busca Rápida por Nome
Busca em base de dados indexada

```bash
locate arquivo           # Buscar por nome
locate "*.conf"          # Com wildcards
locate -i arquivo        # Case-insensitive
updatedb                 # Atualizar base de dados (como root)
```

---

### `which` - Localizar Comandos
Mostra caminho completo de comandos executáveis

```bash
which bash               # /bin/bash
which python3            # /usr/bin/python3
which ls                 # /bin/ls
```

---

### `whereis` - Localizar Binários, Source e Manual
Localiza arquivos relacionados a comandos

```bash
whereis bash             # bash: /bin/bash /etc/bash.bashrc /usr/share/man/man1/bash.1.gz
whereis -b bash          # Apenas binário
whereis -m bash          # Apenas manual
```

---

## 📝 Visualização e Edição

### `cat` - Concatenar e Mostrar Arquivos
Exibe conteúdo de arquivos

```bash
cat arquivo              # Mostrar conteúdo
cat arquivo1 arquivo2    # Concatenar múltiplos arquivos
cat > arquivo            # Criar arquivo (digite conteúdo, Ctrl+D para sair)
cat >> arquivo           # Adicionar ao final (append)
```

**Uso nos exercícios 42:**
- Ver conteúdo do arquivo `z`
- Verificar comandos em `midLS`
- Testar scripts durante desenvolvimento

---

### `less` - Visualizador de Texto
Visualiza arquivos grandes com navegação

```bash
less arquivo             # Abrir em visualizador
```

**Navegação no `less`:**
- `Space` → Próxima página
- `b` → Página anterior
- `/palavra` → Buscar "palavra"
- `n` → Próxima ocorrência
- `N` → Ocorrência anterior
- `q` → Sair

---

### `more` - Visualizador Simples
Similar ao `less`, mas mais básico

```bash
more arquivo             # Visualizar arquivo
```

---

### `head` - Primeiras Linhas
Mostra primeiras linhas de arquivo

```bash
head arquivo             # Primeiras 10 linhas
head -n 20 arquivo       # Primeiras 20 linhas
head -c 100 arquivo      # Primeiros 100 caracteres
```

---

### `tail` - Últimas Linhas
Mostra últimas linhas de arquivo

```bash
tail arquivo             # Últimas 10 linhas
tail -n 20 arquivo       # Últimas 20 linhas
tail -f arquivo          # Seguir arquivo em tempo real (log)
tail -F arquivo          # Seguir mesmo se arquivo for recriado
```

---

### `wc` - Word Count
Conta linhas, palavras e caracteres

```bash
wc arquivo               # Linhas, palavras, caracteres
wc -l arquivo            # Apenas linhas
wc -w arquivo            # Apenas palavras
wc -c arquivo            # Apenas caracteres
wc -m arquivo            # Apenas caracteres (multibyte)
```

**Uso nos exercícios 42:**
- Exercício 03: Contar arquivos e diretórios
- Verificar tamanho de outputs

---

## 🧪 Testes e Condicionais

### `test` ou `[` - Testar Condições
Testa condições para uso em scripts

```bash
# Testes de arquivos
test -f arquivo          # Arquivo regular existe?
test -d diretorio        # Diretório existe?
test -e arquivo          # Arquivo/diretório existe?
test -r arquivo          # Arquivo é legível?
test -w arquivo          # Arquivo é gravável?
test -x arquivo          # Arquivo é executável?
test -s arquivo          # Arquivo existe e não está vazio?

# Testes de comparação numérica
test 5 -eq 10            # Igual (false)
test 5 -ne 10            # Diferente (true)
test 5 -lt 10            # Menor que (true)
test 5 -le 10            # Menor ou igual (true)
test 5 -gt 10            # Maior que (false)
test 5 -ge 10            # Maior ou igual (false)

# Testes de string
test "abc" = "abc"       # Strings iguais (true)
test "abc" != "def"      # Strings diferentes (true)
test -z "$variavel"      # String vazia? (zero length)
test -n "$variavel"      # String não-vazia? (non-zero length)

# Sintaxe alternativa com [ ]
[ -f arquivo ]           # Equivalente a: test -f arquivo
[ $# -eq 0 ]             # Equivalente a: test $# -eq 0
```

**Operadores de comparação numérica:**
- `-eq` → Equal (igual)
- `-ne` → Not equal (diferente)
- `-lt` → Less than (menor que)
- `-le` → Less or equal (menor ou igual)
- `-gt` → Greater than (maior que)
- `-ge` → Greater or equal (maior ou igual)

**Uso nos exercícios 42:**
- Exercício 03: `[ $# -eq 0 ]` (testar argumentos)
- Exercício 04: `[ -f "$arg" ]` (testar se arquivo existe)
- Exercício 05: `[ $# -eq 0 ]` (verificar argumentos)

---

## 📊 Análise de Texto

### `grep` - Global Regular Expression Print
Busca padrões em texto

```bash
# Busca básica
grep "palavra" arquivo   # Buscar "palavra" em arquivo
grep "palavra" *.txt     # Buscar em todos .txt
grep -r "palavra" dir/   # Busca recursiva em diretório

# Opções úteis
grep -i "palavra" arquivo     # Case-insensitive
grep -n "palavra" arquivo     # Mostrar número da linha
grep -v "palavra" arquivo     # Inverter (linhas SEM a palavra)
grep -c "palavra" arquivo     # Contar ocorrências
grep -l "palavra" *.txt       # Listar apenas nomes de arquivos
grep -w "palavra" arquivo     # Palavra completa (word boundary)

# Expressões regulares
grep "^palavra" arquivo       # Linha começa com "palavra"
grep "palavra$" arquivo       # Linha termina com "palavra"
grep "[0-9]" arquivo          # Linhas com dígitos
grep "pa[lr]avra" arquivo     # "palavra" ou "paravra"
```

---

### `sed` - Stream Editor
Editor de texto em linha de comando

```bash
# Substituição básica
sed 's/antigo/novo/' arquivo     # Primeira ocorrência por linha
sed 's/antigo/novo/g' arquivo    # Todas as ocorrências
sed 's/antigo/novo/gi' arquivo   # Case-insensitive + global

# Editar arquivo in-place
sed -i 's/antigo/novo/g' arquivo # Modificar arquivo diretamente

# Deletar linhas
sed '3d' arquivo                 # Deletar linha 3
sed '/padrão/d' arquivo          # Deletar linhas com "padrão"

# Imprimir linhas específicas
sed -n '1,5p' arquivo            # Imprimir linhas 1-5
sed -n '/padrão/p' arquivo       # Imprimir linhas com "padrão"
```

---

### `awk` - Processamento de Texto Avançado
Linguagem de programação para processamento de texto

```bash
# Imprimir colunas
awk '{print $1}' arquivo         # Primeira coluna
awk '{print $1, $3}' arquivo     # Colunas 1 e 3
awk '{print NF}' arquivo         # Número de campos por linha
awk '{print NR, $0}' arquivo     # Número da linha + linha completa

# Condições
awk '$3 > 100' arquivo           # Linhas onde coluna 3 > 100
awk '/padrão/ {print $2}' arquivo # Coluna 2 das linhas com "padrão"

# Separador customizado
awk -F: '{print $1}' /etc/passwd # Usar : como separador
```

---

### `sort` - Ordenar Linhas
Ordena linhas de texto

```bash
sort arquivo             # Ordenação alfabética
sort -n arquivo          # Ordenação numérica
sort -r arquivo          # Ordem reversa
sort -u arquivo          # Remover duplicatas (unique)
sort -k2 arquivo         # Ordenar pela coluna 2
sort -t: -k3 arquivo     # Separador : e ordenar por coluna 3
```

---

### `uniq` - Remover/Contar Duplicatas
Remove ou conta linhas duplicadas (arquivo deve estar ordenado)

```bash
uniq arquivo             # Remover duplicatas consecutivas
uniq -c arquivo          # Contar ocorrências
uniq -d arquivo          # Apenas linhas duplicadas
uniq -u arquivo          # Apenas linhas únicas
```

---

### `tr` - Translate Characters
Traduz ou remove caracteres

```bash
tr 'a-z' 'A-Z' < arquivo    # Minúsculas para maiúsculas
tr -d ' ' < arquivo         # Remover espaços
tr '\n' ',' < arquivo       # Substituir quebras por vírgulas
tr -s ' ' < arquivo         # Squeeze espaços repetidos
```

**Uso nos exercícios 42:**
- Exercício 02: `tr '\n' ','` (midLS formatting)

---

## 🔗 Links e Redirecionamento

### Redirecionamento de Input/Output

```bash
# Redirecionamento de output
comando > arquivo        # Redirecionar stdout para arquivo (sobrescrever)
comando >> arquivo       # Redirecionar stdout para arquivo (append)
comando 2> arquivo       # Redirecionar stderr para arquivo
comando &> arquivo       # Redirecionar stdout e stderr para arquivo
comando > /dev/null      # Descartar output

# Redirecionamento de input
comando < arquivo        # Ler input de arquivo

# Pipes
comando1 | comando2      # Output de comando1 como input de comando2
ls | grep ".txt"         # Listar e filtrar por .txt
ps aux | grep "python"   # Processos filtrados por "python"
```

**Uso nos exercícios 42:**
- Exercício 02: `ls | tr '\n' ','` (pipeline)
- Redirecionar erros: `comando 2>/dev/null`

---

### `ln` - Create Links
Cria links simbólicos e hard links

```bash
ln arquivo link_hard     # Hard link
ln -s arquivo link_sim   # Link simbólico
ln -s /caminho/completo/arquivo link  # Link simbólico absoluto
```

---

## ⚙️ Processos e Sistema

### `ps` - Process Status
Lista processos em execução

```bash
ps                       # Processos da sessão atual
ps aux                   # Todos os processos (formato BSD)
ps -ef                   # Todos os processos (formato System V)
ps -u usuario            # Processos de usuário específico
ps --forest              # Árvore de processos
```

---

### `top` - Monitoramento de Processos
Monitor dinâmico de processos

```bash
top                      # Abrir monitor
```

**Navegação no `top`:**
- `q` → Sair
- `k` → Kill processo (digite PID)
- `M` → Ordenar por memória
- `P` → Ordenar por CPU

---

### `htop` - Top Melhorado
Versão melhorada do `top` (se instalado)

```bash
htop                     # Monitor interativo melhorado
```

---

### `kill` - Terminar Processos
Envia sinais para processos

```bash
kill PID                 # Terminar processo (TERM signal)
kill -9 PID              # Forçar término (KILL signal)
kill -HUP PID            # Recarregar configuração (HUP signal)
killall nome_processo    # Matar todos com nome específico
```

---

### `jobs` - Listar Jobs
Lista jobs (processos) da sessão atual

```bash
jobs                     # Listar jobs
jobs -l                  # Com PIDs
fg %1                    # Trazer job 1 para foreground
bg %1                    # Colocar job 1 em background
```

---

### `nohup` - No Hangup
Executar comando ignorando sinais de hangup

```bash
nohup comando &          # Executar em background, ignorar logout
```

---

## 🌐 Rede e Conectividade

### `ping` - Test Network Connectivity
Testa conectividade de rede

```bash
ping google.com          # Ping contínuo
ping -c 4 google.com     # 4 pings apenas
ping -i 2 google.com     # Intervalo de 2 segundos
```

---

### `wget` - Download Files
Baixa arquivos da web

```bash
wget http://exemplo.com/arquivo.tar.gz  # Download simples
wget -O nome_local.tar.gz http://...    # Salvar com nome específico
wget -c http://...                      # Continuar download interrompido
wget -r http://site.com/                # Download recursivo
```

---

### `curl` - Transfer Data
Transfere dados de/para servidores

```bash
curl http://exemplo.com/api             # GET request
curl -o arquivo.json http://api.com     # Salvar response
curl -X POST http://api.com/data        # POST request
curl -H "Content-Type: application/json" http://...  # Com headers
```

---

## 📦 Compressão e Arquivos

### `tar` - Tape Archive
Cria e extrai arquivos tar

```bash
# Criar arquivos
tar -cf arquivo.tar dir/            # Criar tar
tar -czf arquivo.tar.gz dir/        # Criar tar.gz (gzip)
tar -cjf arquivo.tar.bz2 dir/       # Criar tar.bz2 (bzip2)

# Extrair arquivos
tar -xf arquivo.tar                 # Extrair tar
tar -xzf arquivo.tar.gz             # Extrair tar.gz
tar -xjf arquivo.tar.bz2            # Extrair tar.bz2

# Listar conteúdo
tar -tf arquivo.tar                 # Listar conteúdo
tar -tvf arquivo.tar                # Listar detalhado

# Opções úteis
tar -xf arquivo.tar -C /destino/    # Extrair para diretório específico
tar -czf backup.tar.gz --exclude="*.log" dir/  # Excluir arquivos
```

**Mnemônicos para tar:**
- `c` → Create (criar)
- `x` → eXtract (extrair)
- `t` → lisT (listar)
- `f` → File (arquivo)
- `z` → gZip
- `j` → bZip2
- `v` → Verbose

---

### `gzip` / `gunzip` - Compressão Gzip
Comprime e descomprime arquivos

```bash
gzip arquivo             # Comprime (cria arquivo.gz)
gunzip arquivo.gz        # Descomprime
gzip -d arquivo.gz       # Descomprime (equivalente a gunzip)
gzip -k arquivo          # Manter arquivo original
```

---

### `zip` / `unzip` - Arquivos ZIP
Cria e extrai arquivos ZIP

```bash
zip arquivo.zip file1 file2         # Criar ZIP
zip -r pasta.zip diretorio/         # ZIP recursivo
unzip arquivo.zip                   # Extrair ZIP
unzip arquivo.zip -d /destino/      # Extrair para diretório específico
unzip -l arquivo.zip                # Listar conteúdo
```

---

## 🛠️ Utilitários do Sistema

### `date` - Data e Hora
Mostra ou define data/hora do sistema

```bash
date                     # Data/hora atual
date "+%Y-%m-%d"         # Formato personalizado: 2025-09-24
date "+%H:%M:%S"         # Apenas hora: 15:30:45
date -d "yesterday"      # Data de ontem
date -d "+1 week"        # Daqui a uma semana
```

---

### `cal` - Calendar
Mostra calendário

```bash
cal                      # Mês atual
cal 2025                 # Ano completo
cal 9 2025               # Setembro de 2025
```

---

### `history` - Histórico de Comandos
Mostra histórico de comandos

```bash
history                  # Mostrar histórico
history | grep "find"    # Buscar no histórico
!123                     # Executar comando número 123
!!                       # Executar último comando
!find                    # Executar último comando que começou com "find"
```

---

### `alias` - Aliases de Comandos
Cria atalhos para comandos

```bash
alias ll='ls -la'        # Criar alias
alias grep='grep --color=auto'  # Colorir grep
alias ..='cd ..'         # Subir diretório
unalias ll               # Remover alias
alias                    # Listar todos os aliases
```

---

### `which` / `type` - Localizar Comandos
Mostra localização ou tipo de comando

```bash
which python3            # /usr/bin/python3
type ls                  # ls is aliased to `ls --color=auto'
type -a python           # Todas as localizações
```

---

## 🔧 Variáveis e Ambiente

### `env` - Environment Variables
Mostra ou modifica variáveis de ambiente

```bash
env                      # Listar todas as variáveis
env | grep PATH          # Buscar variável específica
env VAR=valor comando    # Executar com variável temporária
```

---

### `export` - Exportar Variáveis
Define variáveis de ambiente

```bash
export VAR="valor"       # Definir variável
export PATH="$PATH:/novo/caminho"  # Adicionar ao PATH
export -p                # Listar variáveis exportadas
```

---

### `echo` - Exibir Texto
Imprime texto na tela

```bash
echo "Hello World"       # Texto simples
echo $HOME               # Valor de variável
echo -n "Sem quebra"     # Sem quebra de linha final
echo -e "Com\ttab"       # Interpretar escape sequences
```

**Uso nos exercícios 42:**
- Exercício 05: `echo "No arguments supplied"`
- Debug de scripts: `echo "Debug: $variavel"`

---

## 📋 Referência Rápida - Exercícios 42

### **Exercício 01 - Z**
```bash
mkdir -p ~/missao_42/cell00/ex01   # Criar estrutura
cd ~/missao_42/cell00/ex01         # Navegar para pasta
touch z                           # Criar arquivo
echo "Z" > z                      # Adicionar conteúdo
cat z                             # Verificar conteúdo
chmod 644 z                       # Permissões corretas
```

### **Exercício 02 - midLS**
```bash
mkdir -p ~/missao_42/cell00/ex02   # Criar estrutura
cd ~/missao_42/cell00/ex02         # Navegar para pasta
echo 'ls | tr "\n" ","' > midLS   # Criar comando
cat midLS                         # Verificar conteúdo
bash midLS                        # Testar execução
chmod 644 midLS                   # Permissões corretas
```

### **Exercício 03 - count_files.sh**
```bash
mkdir -p ~/missao_42/cell00/ex03   # Criar estrutura
cd ~/missao_42/cell00/ex03         # Navegar para pasta
# (criar script count_files.sh com código do exercício)
chmod +x count_files.sh           # Permissões de execução
./count_files.sh                  # Testar execução
```

### **Exercício 04 - argv.sh**
```bash
mkdir -p ~/missao_42/cell00/ex04   # Criar estrutura
cd ~/missao_42/cell00/ex04         # Navegar para pasta
# (criar script argv.sh com código do exercício)
chmod +x argv.sh                  # Permissões de execução
./argv.sh arg1 arg2               # Testar com argumentos
```

### **Exercício 05 - build.sh**
```bash
mkdir -p ~/missao_42/cell00/ex05   # Criar estrutura
cd ~/missao_42/cell00/ex05         # Navegar para pasta
# (criar script build.sh com código do exercício)
chmod +x build.sh                 # Permissões de execução
./build.sh 00 01 02               # Testar com argumentos
```

### **Comandos de Verificação Essenciais**
```bash
# Verificar estrutura completa
find ~/missao_42 -type d | sort

# Verificar permissões de todos os arquivos
find ~/missao_42 -exec ls -la {} \;

# Verificar apenas scripts executáveis (cell00)
find ~/missao_42/cell00 -name "*.sh" -exec ls -la {} \;

# Testar execução de todos os scripts shell
find ~/missao_42/cell00 -name "*.sh" -exec echo "Testing: {}" \; -exec {} \;

# Verificar estrutura específica do Shell Track (cell00)
ls -la ~/missao_42/cell00/
ls -la ~/missao_42/cell00/ex*/
```

---

## 📚 Fontes Recomendadas

### Documentação Local
```bash
man bash          # Manual do Bash
man find          # Manual do Find
man chmod         # Manual de Permissões
man test          # Manual de Testes
man ls            # Manual do ls
man grep          # Manual do grep
man awk           # Manual do awk
man sed           # Manual do sed
```

### Recursos Online
- **Stack Overflow** - Soluções para problemas específicos
- **Bash Manual (GNU)** - Documentação completa do Bash
- **Linux Documentation Project** - Guias e HOWTOs
- **42 Intranet** - Recursos oficiais da 42 (quando disponível)
- **ExplainShell.com** - Explicação interativa de comandos
- **TLDR Pages** - Exemplos práticos de comandos

### Comandos de Ajuda Rápida
```bash
comando --help           # Ajuda rápida da maioria dos comandos
info comando             # Documentação info (alternativa ao man)
whatis comando           # Descrição breve do comando
apropos palavra-chave    # Buscar comandos relacionados
```

---

## 📞 Informações do Documento

**Criado por**: Gaspar Gulungo  
**Email**: gasparfranciscogulungo@gmail.com  
**GitHub**: @gasparfranciscogulungo  
**Instituição**: 42 Luanda - Discovery Web Programming  
**Versão**: 1.0  
**Data**: Setembro 2025

---

**🎯 Este manual é seu companheiro constante na jornada 42 - consulte sempre que precisar!** 📖✨
