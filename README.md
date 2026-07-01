# 🏎️ Minimal API de Fórmula 1

Uma **Minimal API** construída em **Node.js** utilizando o framework **Fastify**, criada para fornecer dados sobre **times e pilotos de Fórmula 1**.  
Este projeto foi desenvolvido com foco em simplicidade, performance e boas práticas, servindo como exemplo de criação de APIs modernas e escaláveis.

---

## 🚀 Tecnologias Utilizadas

- [Node.js](https://nodejs.org/) — Ambiente de execução JavaScript
- [Fastify](https://www.npmjs.com/package/fastify) — Framework web rápido e leve
- [@fastify/cors](https://www.npmjs.com/package/@fastify/cors) — Configuração de CORS
- [node-blue-boilerplate](https://github.com/felipeAguiarCode/node-blue-boilerplate) — Estrutura inicial do projeto

---

## 🛠️ Processo de Criação

1. **Boilerplate**  
   O projeto foi iniciado a partir do repositório [node-blue-boilerplate](https://github.com/felipeAguiarCode/node-blue-boilerplate), garantindo uma base organizada e escalável.

2. **Instalação do Fastify**  
   Framework escolhido pela sua performance e simplicidade:  
   ```bash
   npm i fastify
   ```
   
3. **Configuração de CORS**
Para permitir requisições de diferentes origens, foi configurado o CORS:
 ```bash
npm i @fastify/cors
 ```

4. **Dados da Fórmula 1**
Os nomes dos times e pilotos foram preenchidos com auxílio de IA (ChatGPT), garantindo realismo e completude.



📂 Estrutura do Projeto
```
├── src/                # Código da aplicação
│   └── server.ts       # Arquivo principal da API
├── package.json        # Dependências e scripts
├── package-lock.json   # Lockfile do npm
├── tsconfig.json       # Configuração do TypeScript 
├── .gitignore          # Ignora arquivos desnecessários 
├── README.md           # Documentação principal 
└── LICENSE             # Licença 
```



📜 Rotas Disponíveis


🔹 Times

GET /teams  
Retorna todos os times de Fórmula 1 cadastrados.

🔹 Pilotos

GET /drivers  
Retorna todos os pilotos de Fórmula 1 cadastrados.

GET /drivers/:id  
Retorna os detalhes de um piloto específico pelo seu id.

Exemplo: /drivers/1




▶️ Como Executar
1. Clone o repositório:
```
git clone https://github.com/polyanalima/node-formula-1.git
cd minimal-f1-api
```

2. Instale as dependências:
```
npm install
```

3. Inicie o servidor em modo de desenvolvimento:
```
npm run start:dev      
```

4. 🔗 Endpoints disponíveis

Acesse no navegador ou via API client (Thunder Client, Insomnia, Postman, etc.):

```
- http://localhost:3333/teams
- http://localhost:3333/drivers
- http://localhost:3333/drivers/1
```



## ✨ Diferenciais do projeto
- Estrutura minimalista e clara, ideal para estudos e entrevistas técnicas.
- Uso de Fastify para desempenho superior em comparação ao Express.
- Código enxuto e fácil de expandir para novas rotas.
- Documentação simples e objetiva para quem está começando com APIs.

---

## 🔮 Próximos passos
- Adicionar testes automatizados (Jest).
- Criar rotas para temporadas e corridas.
- Implementar autenticação JWT para usuários.
- Publicar a API em um serviço de nuvem (Heroku, Vercel ou Azure).


👨‍💻 Autor


Desenvolvido por [Polyana Lima]
Inspirado pelo repositório https://github.com/digitalinnovationone/node-formula-1
