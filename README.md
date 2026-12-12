# Centro de Conhecimento SAP Joule

**Classificação:** material interno de referência · **Branch principal:** `main`

## Visão geral

Base de conhecimento navegável para consulta de capacidades, prompts, exemplos de uso e orientações do SAP Joule no contexto do SAP S/4HANA Cloud Private Edition.

## Funcionalidades

- Pesquisa textual de capacidades, prompts e áreas.
- Filtros por área e categoria.
- Cartões de consulta e abertura de detalhes.
- Conteúdo organizado por objetivo, descrição, dados de entrada, exemplo prático e resultado esperado.
- Materiais documentais complementares e base textual de apoio.

## Tecnologias e arquitetura

Aplicação estática em HTML, CSS e JavaScript, com catálogo incorporado no `index.html`. Não há backend, banco de dados, autenticação ou integração executável com uma instância SAP nesta versão.

## Requisitos e execução

Não requer instalação de dependências Python ou Node.js. Na pasta do repositório, execute:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`. Um servidor HTTP local é recomendado para comportamento consistente do navegador.

## Configuração

O catálogo é mantido no código-fonte. Ao revisar uma capacidade, preserve os campos de área, objetivo, descrição, dados de entrada, exemplo e limitações.

## Dados, segurança e propriedade intelectual

O repositório é privado. Não inclua credenciais SAP, tokens, dados de clientes/fornecedores ou informações pessoais nos exemplos. Os materiais PDF e a base textual são documentação de referência; respeite as condições de uso e distribuição das fontes originais. O conteúdo orienta consulta e elaboração de prompts, mas não executa transações nem altera dados no SAP. Confirme capacidades e pré-requisitos na versão e no escopo efetivos do ambiente.

## Testes e documentação

Consulte `PROJECT_CONTEXT.md`, `CHANGELOG.md` e `docs/ASSETS_EXTERNOS.md`, quando aplicável.

## Estrutura principal

- `index.html`: aplicação estática e catálogo pesquisável.
- `joule_caps.txt`: base textual de apoio.
- PDFs de referência: documentação complementar do projeto.
