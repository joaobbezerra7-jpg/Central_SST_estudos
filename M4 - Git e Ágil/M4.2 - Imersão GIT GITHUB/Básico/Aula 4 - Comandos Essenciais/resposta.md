2. Exercício 3 — Perguntas


Qual a diferença entre git add e git commit?
-> Git add trasnfere os arquivos de working directory para stage area,ou seja,prepara eles para o próximo commit
-> Git commit trasnfere os arquivos de stage area para git directoryou seja, registra oficalmente as mudanças feitas na branch,com ID,autor,data e mensagem

O que o git status mostra?
Mostra o status de cada arquivo (Untracked,Modified,Added)

O que é um commit atômico e por que ele importa?
-> É um commit que contém uma alteração lógica completa — pode ser um ou vários arquivos, desde que seja uma coisa só. Ex.: 'feat: adiciona endpoint de ocorrências' pode incluir controller, service e DTO. O importante é não misturar coisas diferentes no mesmo commit

Qual a vantagem do Conventional Commits?
Clareza sobre o que é aquele commit



Pergunta:
Como ler os resultados de um git diff?