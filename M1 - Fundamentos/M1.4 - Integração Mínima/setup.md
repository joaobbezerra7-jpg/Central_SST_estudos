Requisitos:

Ferramenta	Versão instalada	Esperada (ADR-0013)	OK?
.NET SDK	10.0.404	10.x	✅
Node.js	24.18.0	22.x+	✅
Angular CLI	22.3.0	20.x+	✅
Python	3.12.10	3.12.x	✅
MySQL	8.4.13	8.4.x	✅
Git	2.54.0	2.40+	✅

Comandos de verificação:
.NET SDK: dotnet --version
Node.js: node --version
Angular CLI: ng --version
python: py -V:3.12 --version
git: git --version
MySQL: mysql --version

Como rodar:
.NET SDK: dotnet run
Node.js: node arquivo.js
Angular CLI: ng serve
python: py run
git: não precisa rodar,ele já usa
MySQL: mysql -u root -p

Como testar integração:
Angular fez o contrato GET /api/health para o C#que reponde 200 ok com o json {"status": "ok"} e o angular exibe ele