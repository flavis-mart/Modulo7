# Estudo de Caso: documentação do sistema de inventário com MkDocs

## Contexto

A empresa fictícia **EstoqueRápido Ltda.** possui um sistema interno de
gerenciamento de inventário desenvolvido em Python com Flask. O sistema
conta com uma API REST consumida por três equipes diferentes: logística,
compras e TI. Antes da adoção do MkDocs, a documentação era mantida em
arquivos Word compartilhados por e-mail, o que causava frequentes
divergências entre versões.

## Problema identificado

- Documentação desatualizada: a API evoluía, mas os arquivos Word não
  eram atualizados com a mesma frequência
- Sem padronização: cada equipe documentava à sua maneira
- Onboarding lento: novos desenvolvedores demoravam em média duas semanas
  para entender os endpoints disponíveis
- Sem histórico de alterações: impossível saber quem alterou o quê

## Solução adotada

A equipe de TI decidiu adotar o **MkDocs** com o tema **Material** para
centralizar toda a documentação em um site estático versionado pelo Git.
Para a documentação da API, foi integrado o **Swagger UI** via especificação
**OpenAPI 3.0**, permitindo que qualquer membro consumisse e testasse os
endpoints diretamente pelo navegador.

### Ferramentas utilizadas

| Ferramenta      | Finalidade                                      |
|-----------------|-------------------------------------------------|
| MkDocs          | Geração e publicação do site de documentação    |
| Material Theme  | Visual moderno e navegação responsiva           |
| Swagger UI      | Interface interativa para a API                 |
| OpenAPI 3.0     | Especificação padronizada dos endpoints         |
| GitHub          | Controle de versão e revisão via pull requests  |
| GitHub Actions  | Deploy automático no GitHub Pages               |

## Como foi implementado

### Estrutura de pastas
sistema-inventario/
mkdocs.yml
docs/
index.md
instalacao.md
configuracao.md
api/
openapi.yaml
swagger-ui/
index.html
swagger-ui-bundle.js
swagger-ui-standalone-preset.js
swagger-ui.css
tutoriais/
uso-basico.md

### Divisão de responsabilidades

Cada membro da equipe ficou responsável por uma seção, usando branches
separadas no Git. As contribuições eram revisadas via pull request por
outro membro antes de serem integradas à branch principal.

| Membro   | Responsabilidade                          |
|----------|-------------------------------------------|
| Membro 1 | Setup do ambiente e guia de instalação    |
| Membro 2 | Documentação dos endpoints da API         |
| Membro 3 | Tutoriais para usuários finais            |
| Membro 4 | Revisão geral e manutenção do conteúdo    |

### Automação do deploy

Um workflow do GitHub Actions foi configurado para publicar automaticamente
a documentação no GitHub Pages a cada merge na branch `main`, garantindo
que a versão online estivesse sempre atualizada.

```yaml
name: Deploy MkDocs
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: pip install mkdocs mkdocs-material
      - run: mkdocs gh-deploy --force
```

## Resultados obtidos

- O tempo de onboarding de novos desenvolvedores reduziu de duas semanas
  para três dias
- A documentação passou a ser atualizada junto com o código, no mesmo
  commit ou pull request
- As equipes de logística e compras passaram a consultar a doc de forma
  autônoma, sem precisar acionar o time de TI para dúvidas básicas
- O histórico de alterações no Git tornou possível rastrear quando e por
  que cada endpoint foi modificado

## Conclusão

A adoção do MkDocs integrado ao Swagger demonstrou que documentação bem
estruturada e automatizada reduz fricção na comunicação entre equipes e
melhora a qualidade geral do desenvolvimento. A baixa curva de aprendizado
do MkDocs permitiu que membros sem experiência em ferramentas de doc
contribuíssem rapidamente com conteúdo relevante.