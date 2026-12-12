# PROJECT_CONTEXT — Centro de Conhecimento SAP Joule

## Baseline recebida

- Fonte: pasta `facchini-sap-joule` em PROJETOS DIGITAIS.
- Aplicação: `index.html`.
- Catálogo incorporado: array JavaScript `baseDeConhecimentoJoule`.
- Materiais complementares: PDFs de orientação e pré-requisitos.
- Repositório: `pedrodenadai29/sap-joule`.

## Finalidade

Organizar capacidades do SAP Joule para SAP S/4HANA Cloud Private Edition, com pesquisa e filtros para facilitar a consulta de cenários, prompts, áreas, dados de entrada, exemplos e resultados esperados.

## Arquitetura

Aplicação frontend estática:
- `index.html`: HTML, estilos, lógica de pesquisa/filtros, modal de detalhes e catálogo JavaScript.
- `joule_caps.txt`: exportação textual de apoio, mantida como referência na pasta de origem.
- PDFs: documentação complementar do projeto Joule.

Não foram identificados backend, banco de dados, autenticação ou cliente de integração SAP executável.

## Limites funcionais

A aplicação é um catálogo de conhecimento. Ela não executa prompts no Joule, não chama APIs SAP e não cria/edita objetos no S/4HANA. A disponibilidade de uma capacidade depende da release, do escopo, da licença, dos serviços habilitados e da configuração do ambiente SAP.

## Segurança e manutenção

Não incluir credenciais, tokens, dados pessoais ou dados de negócio nos exemplos. Revisar e atualizar referências SAP antes de tratar qualquer exemplo como instrução operacional vigente.
