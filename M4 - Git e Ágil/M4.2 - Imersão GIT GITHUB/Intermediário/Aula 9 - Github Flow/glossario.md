Termo: GitHub Flow
Definição curta:  Fluxo de trabalho usando git/github
Onde aparece: Projetos
Como eu explicaria em reunião: é o fluxo do uso degit e github

Termo: Pull Request (PR)
Definição curta: Pedido para fazer merge de 2 branches
Onde aparece: Github
Como eu explicaria em reunião: Um pedido formal de um dev para dar merge em 2 branches, em um PR temos nome,descrção, e podemos ver qais arquivos foram alterados, e o próprio github diz se o merge vai causar conflitos

Termo: Code review
Definição curta: Revisão do código
Onde aparece: PR´s
Como eu explicaria em reunião: 
Uma revisão do código dos integrantes, essa análise é feita nas pull requests

Termo: Merge via PR
Definição curta: Merge feito por uma pull request
Onde aparece: Github
Como eu explicaria em reunião: 
Quando uma PR é autorizada, o merge é feito automaticamente na nuvem, não loclamente,por isos deve atualizar a maquina tbm

Termo: Branch protection
Definição curta: Proteção da branch
Onde aparece: Github
Como eu explicaria em reunião: 
A branch main só deve receber branches revisadas e autorizadas garantindo que ela tenha apenas um versão estável do projeto


Dúvida:
Vamos supor que um dos integrantes tenha 5 branches, então  para cada uma delas ele fará um PR:
PR1: Branch e Main
PR2: Branch e Main
...
Mas por exemplo, vamos dizer que eu aprovei a PR1, a PR2 vai considerar a nova main? se não for, tem o risco de gerar conflitos,ou não pq em geral elas não emxem na main,ou na própria pull request eu posso verificar isso



Exercício 3 — Perguntas
Qual é o fluxo do GitHub Flow (6 passos)?
Git branch -> git commit -> Pull request -> Code review -> merge -> Deletar Branch 
O que é um Pull Request e por que ele existe?
Serve para analisar o código,os arquivos e validar antes de chegar na Main
O que você deve olhar em um code review?
Legibilidade,testes,segurança,se atende os requisitos,se há erros
Por que a main está sempre estável no GitHub Flow?
Pois antes de ir para Main cada branch passa or revisão