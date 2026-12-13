🔄 REVISÃO RÁPIDA — LESSON 5
Antes de começar, responda sem consultar:

O que é o .gitignore e para que serve?
-> Arquivo que serve como "aviso" pro git sobre quais tipos de arquivos devem ser ignorados

Por que o .env deve estar no .gitignore?
-> Pois esses dados podem ir pro repositório,podendo vazar

O que acontece se um arquivo já foi commitado e depois é adicionado ao .gitignore?
-> Ele continua rastreável,pois o gitignore apenas considera os arquivos não comitados


Exercício 3 — Perguntas
O que é uma branch e por que ela existe?
Existe para desenvolver funcionalidades,ideias e outras coisas sem comprometer a versão estável do projeto

Qual a diferença entre fast-forward e merge commit?
Fast-Foward: Main não alterada, nenhum commit é criado, Main avança o ponteiro para a branch
Merge commit: Main alterada, novo commit é criado,que represneta a junção dos históricos,esse commit terá dois pais

O que acontece com os arquivos da branch quando você volta para a main?
Eles estão na branch,mas não são visiveis na main ainda (só dps do merge)

O que é um conflito e como resolvê-lo?
Abrir o editor,escolher  aversão ou unir as duas, remover os marcadores, concluir merge. Depois git add e git commit