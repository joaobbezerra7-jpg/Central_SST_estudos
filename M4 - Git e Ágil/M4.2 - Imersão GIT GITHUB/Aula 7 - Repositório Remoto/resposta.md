Antes de começar, responda sem consultar:

Qual a diferença entre fast-forward e merge commit?
Fast-Foward: Main não alterada,Main muda ponteiro para  abranch
Merge commit: Main alterada,novo commit criado pela junção dos dois históricos,novo commit com dois pais

O que acontece com os arquivos da branch quando você volta para a main?
Estão na branch, não estão visiveis para a Main

É boa prática deletar a branch após o merge? Por quê?
Sim,pois o projeto fica mais limpo, e evia ficar com branches antigas


Exercício 3 — Perguntas
Me responda:

O que é um repositório remoto e por que ele existe?
-> É um repositório git armazenado na nuvem, e serve para permitir a colaboração de outras pessoas no projeto


Qual a diferença entre git push e git pull?
-> Git push adiciona os commits do repositório local,na branch atual, pro repositório remoto (se no repositório remoto já tiver os commis do local,ele vai rejeitar o push e pedir para fazer o pull)
-> Git Pull ele traz as mudanças do repositório remoto para o local e mescla as mudanças (fetch + merge)

O que é origin e por que ele importa?
-> Ele é o apelido padrão para o repositório remoto,improtante para padornizar o nome, sem precisar ir digittar a URL toda vez

O que é origin/main e qual a diferença para main
-> main é a branch local (no seu computador). origin/main é a referência ao commit da branch main no repositório remoto. Eles podem apontar para commits diferentes se você não fez pull ou push recentemente.


Pergunta:
Se eu for acessar qualquer perfil no github, eu poderia copiar a URL do projeto para minha máquina,posso clocnar e trabalhar nele?
Pensei em algo: Eu posso até clocar o projeto, e usra na minha máquina,mas não contribuir com o projeto,pois o(s) dono(s) não vão deixar,mas posso usar livremente apenas em minha máquina