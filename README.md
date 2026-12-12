# Centro de Conhecimento SAP Joule

Base de conhecimento navegável para consulta de capacidades, prompts, exemplos de uso e orientações do SAP Joule no contexto do **SAP S/4HANA Cloud Private Edition**.

## Objetivo

Organizar em um único ambiente as capacidades do Joule por área de negócio, permitindo localizar rapidamente cenários de uso, dados de entrada, pré-requisitos, resultados esperados e limitações conhecidas.

## Funcionalidades

- Pesquisa textual de capacidades, prompts e áreas.
- Filtros por área e categoria.
- Cartões de consulta com abertura de detalhes.
- Conteúdo estruturado com objetivo, descrição, dados de entrada, exemplo prático e resultado esperado.
- Referências documentais complementares em PDF.
- Base textual de apoio para consulta e manutenção do catálogo.

## Conteúdo do repositório

| Arquivo | Finalidade |
| --- | --- |
| `index.html` | Aplicação estática e catálogo pesquisável incorporado. |
| `joule_caps.txt` | Base textual de capacidades e prompts. |
| `Joule Assistente.pdf` | Material de referência do projeto Joule. |
| `Playbook_Joule_Por_Area_PreRequisitos_2023_FPS02.pdf` | Playbook de pré-requisitos por área. |
| `Guia_Mestre_Joule_Execucao_Tarefas_S4HANA_PCE_2023_FPS02.pdf` | Guia mestre de execução de tarefas no S/4HANA PCE. |
| `Ativação Joule.pdf` | Material de referência para ativação. |
| `Resumo_Projeto_Joule.pdf` | Resumo do projeto. |

## Executar localmente

O projeto é estático e não requer instalação de dependências Python ou Node.js.

Na pasta do repositório, execute:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000` no navegador.

Também é possível abrir `index.html` diretamente, mas um servidor HTTP local é recomendado para manter um comportamento consistente do navegador.

## Arquitetura e limites

- Interface implementada em HTML, CSS e JavaScript no próprio `index.html`.
- Catálogo incorporado no código-fonte; `joule_caps.txt` é material de apoio e não é carregado como serviço remoto.
- Não há backend, banco de dados, autenticação ou integração executável com uma instância SAP nesta versão.
- O conteúdo orienta a elaboração e consulta de prompts; não executa transações nem realiza alterações no SAP.
- Capacidades e pré-requisitos devem ser confirmados na versão, release, escopo contratado e configuração reais do ambiente SAP.

## Manutenção

Ao incluir ou revisar uma capacidade, atualize o catálogo JavaScript incorporado e mantenha coerentes os campos de área, objetivo, descrição, dados de entrada, exemplo e limitações. Registre alterações relevantes no `CHANGELOG.md`.

## Segurança e propriedade intelectual

Não inclua credenciais SAP, tokens, dados de fornecedores/clientes ou informações pessoais nos exemplos. Os PDFs são mantidos como documentação de referência em repositório privado; respeite as condições de uso e distribuição dos materiais de origem.
