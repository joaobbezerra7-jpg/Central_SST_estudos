PS C:\Users\joaob\Central_SST - Estudos> cat .git/HEAD
ref: refs/heads/main
PS C:\Users\joaob\Central_SST - Estudos> git log --oneline --graph 
* 57616ea (HEAD -> main, feature/t
* ec1c76f mudanças
* 0fb7ba8 Adicionando algumas respostas
* c8719eb acho que foi
PS C:\Users\joaob\Central_SST - Estudos> git show HEAD~1
commit ec1c76feb8ae0a94fffa6aee991
Author: João <joao.b.bezerra7@aluno.senai.br>
Date:   Sun Dec 13 16:49:19 2026 -0300
PS C:\Users\joaob\Central_SST - Estudos> git branch      
  feature/teste-head
* main
  testeBranchtudos> git switch feature/teste-headhead'
PS C:\Users\joaob\Central_SST - Es
ref: refs/heads/feature/teste-headPS C:\Users\joaob\Central_SST - Estudos> git checkout main
Switched to branch 'main'
PS C:\Users\joaob\Central_SST - Estudos> cat .git/HEAD
ref: refs/heads/main
PS C:\Users\joaob\Central_SST - Es
tudos> 
PS C:\Users\joaob\Central_SST - Estudos> 


PS C:\Users\joaob\Central_SST - Estudos>            

                                         git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        "M4 - Git e \303\201gil/Imers\303\243o - GIT/Aula 2/"

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\joaob\Central_SST - Estudos> 
PS C:\Users\joaob\Central_SST - Estudos> 


PS C:\Users\joaob\Central_SST - Estudos>     

Exercício 3 — Perguntas
O que é o HEAD e por que ele importa?
-> Ele aponta para a branch(ou commit) Atual,de informando onde vc está

Qual a diferença entre branch e tag?
Branch é um ponteiro para os commits de ua determinada funcionalidade
A tag é um ponteiro fixo,não muda que ne uma branch. Serve para fazer lançamentos, ou documentos para clientes finais


O que é um grafo de commits (DAG)?
Representação visual do histórico de commits


O que acontece com o HEAD quando você faz git commit?
Ele avança para o novo commit

Exercício 5 — Uma pergunta
1: Dizer que uma branch é um ponteiro para os commits de uma determidana funcionalidade,ok,mas podemos dizer que seria uma ramificação do projeto?
2: Não entendi bem o que é TAG
3: Entendi a ideia dos grafos,mas quero saber como ver e interpetar os desenhos, nem que seja alg mais rápido

