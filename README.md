# Ford — Página de Lançamentos e Contato

Página web da Ford para apresentação de lançamentos de veículos (Ranger) e formulário de contato com autocomplete de endereço a partir do CEP, em HTML, CSS e JavaScript.

> **Contexto:** Ford Enter
> **Demo / site:** https://erickrochanascimento.github.io/HTMLCSSJS-API/

## Sobre

Este projeto simula uma página web para a Ford, focada em apresentar lançamentos de veículos (Ranger) e um formulário de contato com funcionalidades avançadas.

## Funcionalidades

- Apresentação de lançamentos de veículos (Ranger)
- Formulário de contato com validação e envio
- Autocomplete de endereço a partir do CEP: ao preencher e sair do campo `CEP` (`onblur`), o JavaScript (`js/form.js`) faz uma requisição HTTP para a BrasilAPI, que retorna rua, bairro, cidade e estado e os preenche automaticamente nos campos correspondentes do formulário

## Tecnologias

- HTML5 — estrutura das páginas
- CSS3 — estilização
- JavaScript — lógica de programação, manipulação do DOM e consumo da API
  - `js/form.js`: funções de envio, validação e busca de CEP via Fetch API (BrasilAPI)
- BrasilAPI — fonte de dados de endereço por CEP

## Pré-requisitos

Nenhum — basta abrir no navegador. É necessário acesso à internet para a consulta de CEP na BrasilAPI.

## Como visualizar

```bash
git clone https://github.com/ErickRochaNascimento/HTMLCSSJS-API.git
```

Depois, abra o arquivo `index.html` no navegador. A versão online está disponível em https://erickrochanascimento.github.io/HTMLCSSJS-API/

## Estrutura

```
HTMLCSSJS-API/
├── index.html  # página principal
└── js/
    └── form.js  # envio, validação e busca de CEP via Fetch API (BrasilAPI)
```

## Aprendizados / Contexto acadêmico

Projeto desenvolvido no programa Ford Enter. Foram praticados: estruturação de páginas com HTML, estilização com CSS e consumo de API externa com a Fetch API do JavaScript, incluindo manipulação do DOM e preenchimento automático de formulário.

## Nota sobre versão sem API

Para fins didáticos e demonstração de diferentes estágios de desenvolvimento, este projeto possui um repositório "irmão" que não inclui a integração com a API de CEP: https://github.com/ErickRochaNascimento/JAVASCRIPT-SPRINT5

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
