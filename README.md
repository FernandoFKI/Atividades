# Atividades

Exercícios de Node.js, Express e EJS do curso técnico de Informática para Internet, de abril de 2025. Cada pasta é um mini app independente: um formulário que manda os dados pro servidor, o servidor faz a conta e a página mostra o resultado.

## Exercícios

| Pasta | O que faz |
| --- | --- |
| `atividade pratica/` | recebe três lados e diz se formam um triângulo e de que tipo (equilátero, isósceles ou escaleno) |
| `lista ejs/Ex 1/` | categoria de natação pela idade (Infantil A, Infantil B, Juvenil A, Juvenil B, Sênior) |
| `lista ejs/Ex 2/` | número de 1 a 7 vira o dia da semana |
| `lista ejs/Ex 3/` | reajuste salarial por faixa (15%, 10%, 7,5% ou 5%) com o valor do aumento e o novo salário |
| `lista ejs/ex4/` | o mesmo reajuste, com a resposta numa página separada (`/resultado`) |

## Como rodar

Precisa do Node.js. Dentro da pasta do exercício:

```bash
npm install
node index.js
```

Abre `http://localhost:3000`. Todos usam a porta 3000, então rode um de cada vez.

O `ex4` não roda do jeito que está: os arquivos ficaram com número no nome (`app 4.js`, `index 11.ejs`, `resultado 6.ejs`, `package 6.json`) e as views não estão numa pasta `views/`. Pra rodar, renomeie pra `app.js`, `package.json`, `views/index.ejs` e `views/resultado.ejs`.

## O que eu aprendi

- Montar um servidor com Express e renderizar páginas com EJS
- Ler o formulário com `express.urlencoded` e `req.body`
- Usar `if/else` e arrays pra regra de negócio, e mandar o resultado de volta pra view

## Observações

- As pastas `node_modules` foram enviadas junto nos commits antigos. Elas não precisam ficar no repositório: o `npm install` recria tudo a partir do `package.json`. O `.gitignore` novo evita que voltem.
- Não tem testes automáticos.

## Autor

João Fernando ([@FernandoFKI](https://github.com/FernandoFKI)).
