Exercício 3 — Perguntas
O que é o .gitignore e para que serve?
é um arquivo que serve como especificações de quais tipos de arquivos devem ser ignorados nas execuções diárias

Por que não se commita node_modules/?
Pois são dependencias com mlhares de arquivos,podenod causa rlentidão e ser desnecessário

Por que o .env deve estar no .gitignore?

Porque o .env contém variáveis de ambiente e dados sensíveis (senhas, chaves de API). Se for commitado, fica exposto no repositório e pode vazar.


O que acontece se um arquivo já foi commitado e depois é adicionado ao .gitignore?
Ele ainda fica rastreável

Perunta:
Um arquivo gitnore para todo o projeto,ou um gitignore para cada integrande?
E vamo supoar que eu criei o gitigone na main,e precisar fazer merge com uma branc ue já tem,vai dra conflito e preciso resolver?