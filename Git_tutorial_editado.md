Iniciar um repertório: Navegue até a pasta do seu projeto no terminal e execute:
git init

*****

Configurar usuário:
git config --global user.name "Seu nome"
git config --global user.email "seu.email@exemplo.com"

Adicionar arquivos:
git add .

*****

Criar o primeiro commit:
git commit -m "Commit Inicial"Criar o primeiro commit:
git commit -m "Commit Inicial"

*****

Conectar repertorio remoto (opcional):
git remote add origin https://github.com/seu-usuario/seu-repositorio.git
git push -u origin main

*****

Branch ( ou ramificação) é uma linha independente de desenvolvimento que permite trabalhar em recursos, correções, ou experimentações sem afetar o código principal.
Principais características de uma branch no Git:
Desenvolvimento de vários recursos.
Isola as mudanças (ramificações) até que estejam prontas para serem incorporadas ao código principal.
Vários devs podem trabalhar simultaneamente no projeto.
A branch principal geralmente é chamada de “master” ou “main”
As alterações quando prontas, podem ser mescladas (merged) à branch principal.
# Criar uma nova branch
git branch nome-da-branch

# Mudar para uma branch
git checkout nome-da-branch
# ou
git switch nome-da-branch

# Criar e mudar para uma nova branch
git checkout -b nome-da-branch

# Listar todas as branches
git branch

# Mesclar uma branch à branch atual
git merge nome-da-branch

*****

Commit

Ele registra as modificações feitas nos arquivos, criando um **ponto na história do projeto** que pode ser recuperado posteriormente.

### **Características de um commit:**

1. **Registro de alterações** – Armazena as mudanças desde o último commit.
2. **Mensagem descritiva** – Deve incluir uma mensagem clara explicando o que foi alterado (ex.: **`git commit -m "Corrige bug no login"`**).
3. **Identificador único** – Cada commit tem um **hash** (ex.: **`a1b2c3d`**), que permite referenciá-lo.
Funções úteis para manusear o commit:
Criar commit:
git commit -m "descrição"
​
Status das alterações:
git status
​
Salvar um arquivo específico no commit:
git add nomedoarquivo.html
​
Visualizar o histórico dos commit:
git log
​
Histórico de commits (lista resumida):
git log --oneline
​
Ver as diferenças entre as alterações:
git diff
​
Remover a última alteração não salva no commit:
git restore
​
Alterar o Último Commit (sem criar um novo):
git commit --amend
​
Desfazer um Commit (Mantendo as Alterações):
git reset --soft HEAD~1
​
Desfazer Commit e Alterações (Cuidado!):
git reset --hard HEAD~1

​
Editar nome do último commit (mais simples):
git commit --amend -m "nova mensagem do commit"
​
Editar a mensagem do commit no editor padrão:
git commit --amend

*****

Enviar Commit Para o Remoto:
Enviar commits para o branch atual no remoto:
git push origin nome-da-branch
​
Enviar e definir o branch remoto como upstream (apenas na primeira vez):
git push -u origin nome-do-branch  
​
Enviar Forçadamente:
git push --force
​
ou
git push --force-winth/lease
​
Verificar Antes de Enviar:
git remote -v           # Lista repositórios remotos  
git status              # Mostra se seu branch está à frente do remoto  
git log --oneline       # Confirma quais commits serão enviados  

*****

Fluxo Completo Típico:
git add .                        # Adiciona alterações  
git commit -m "Mensagem clara"   # Cria o commit  
git pull origin main             # Atualiza local com o remoto (evita conflitos)  
git push origin main             # Envia para o remoto  

*****

1. Erro: "non-fast-forward"
- Significa que o remoto tem commits que você não possui localmente.
- Solução:
git pull origin nome-do-branch   # Puxa as alterações remotas primeiro  
git push origin nome-do-branch   # Tenta novamente  

*****

### Uso do Repositório

O repositório é basicamente a **caixa-forte do seu código** — um lugar onde seu projeto fica guardado, com histórico de alterações, pronto para ser baixado, atualizado e compartilhado.

- **Conectar Repositório remoto:**
git remote add origin https://github.com/seu-usuario/seu-repositorio.git      #Define o repositório
git push -u origin main                                                       #Define a branch usada (main)

*****

Verificar Branch Definida:
Verificar o upstream da branch atual
git branch -vv
​
Ver detalhes do repositório remoto
git remote show origin
​
Comando direto para a upstream atual
git rev-parse --abbrev-ref
​
Remover Branch Definida:
Remover upstream de uma branch específica
git branch --unset-upstream
​
Verificar se foi removido
git branch -vv
​
Caso queira remover o remote completamente
git remote remove origin
​
Mudar o Repositório Remoto:
Verifique o repositório remoto atual
git remote -v
​
Renomeie ou remova o remote atual
Renomear:
git remote rename origin antigo-origin  # Renomeia o atual para "antigo-origin"
​
Remover completamente:
git remote remove origin  # Deleta a referência ao repositório antigo
​
Adicione o novo repositório
git remote add origin https://github.com/usuario/novo-repositorio.git
​
Defina o upstream
git push -u origin main  # Ou outro nome de branch
​
Verifique as alterações
git remote -v