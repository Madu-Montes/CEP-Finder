# CEP Finder

Ferramenta fullstack para consultar **CEPs** e **endereços** no Brasil de forma rápida e simples.

## Funcionalidades

- **Buscar por CEP:** informa um CEP e retorna rua, bairro, cidade e UF.
- **Buscar por endereço:** informa UF, cidade e nome da rua e retorna o(s) CEP(s) correspondente(s).

## Arquitetura

Projeto organizado em **monorepo**, separando a API Java da interface web:

```text
CEP Finder/
├── backend/        # API REST em Java + Spring Boot (consumindo a API ViaCEP)
├── frontend/       # Interface estática (HTML, CSS e JavaScript vanilla)
│   ├── css/
│   └── js/
├── .gitignore
├── .gitattributes
└── README.md
```

### Stack & Deploy

- **Backend:** Java + Spring Boot → deploy planejado no **Render** (via Docker)
- **Frontend:** HTML + CSS + JavaScript → deploy planejado no **Netlify**
- **Fonte de dados:** [ViaCEP](https://viacep.com.br/)

## Roadmap

- [x] Estrutura inicial do repositório
- [ ] API Java (Spring Boot) com endpoints de consulta
- [ ] Integração com ViaCEP, validações e CORS
- [ ] Interface web responsiva (HTML + CSS + JS)
- [ ] Containerização (`Dockerfile`) e deploy do backend
- [ ] Deploy do frontend no Netlify
