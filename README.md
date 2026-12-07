# MeuEvento: ajuda a organizar festas e eventos

Projeto Integrador de Análise e Projeto de Sistemas, 2026.  
IFPR, Centro de Referência Ponta Grossa. Técnico em Informática Integrado ao Ensino Médio.

**Autoria:** Gabriele Bueno Martins  
**Cliente:** Ana, pessoa que precisa organizar uma festa e não sabe por onde começar.

## Apresentação do projeto

O MeuEvento é um sistema para ajudar pessoas que precisam organizar uma festa ou evento, mas não sabem por onde começar ou quais itens precisam ser planejados. O sistema permite organizar informações como data e horário, comidas e bebidas, decoração e atrações, além de acompanhar o que já foi organizado.

## Documento do projeto

As seções marcadas como concluídas possuem conteúdo no repositório. As necessidades e decisões que dependem de confirmação da cliente permanecem identificadas como pendentes nos documentos.

| Seção | Arquivo | Situação |
|---|---|---|
| 3.1 Abordagem de Desenvolvimento | [docs/3.1-abordagem-de-desenvolvimento.md](docs/3.1-abordagem-de-desenvolvimento.md) | ✅ |
| 3.2 Ferramentas e Tecnologias | [docs/3.2-ferramentas-e-tecnologias.md](docs/3.2-ferramentas-e-tecnologias.md) | Não integra a entrega de 2026 |
| 3.3 Arquitetura do Sistema | [docs/3.3-arquitetura-do-sistema.md](docs/3.3-arquitetura-do-sistema.md) | Não integra a entrega de 2026 |
| 4.1 Descrição do Projeto | [docs/4.1-descricao-do-projeto.md](docs/4.1-descricao-do-projeto.md) | ✅ |
| 4.2 Análise do Sistema | [docs/4.2-analise-do-sistema.md](docs/4.2-analise-do-sistema.md) | Não integra a entrega de 2026 |
| 4.2.1 Levantamento de Requisitos | [docs/4.2.1-levantamento-de-requisitos.md](docs/4.2.1-levantamento-de-requisitos.md) | ✅ Conteúdo inicial; validação com a cliente pendente |
| 4.2.2 Modelagem de Casos de Uso | [docs/4.2.2-casos-de-uso.md](docs/4.2.2-casos-de-uso.md) | ✅ |
| 4.2.3 Modelagem de Classes | [docs/4.2.3-classes.md](docs/4.2.3-classes.md) | ✅ |
| 4.2.4 Modelagem de Sequência | [docs/4.2.4-sequencia.md](docs/4.2.4-sequencia.md) | ✅ |
| 4.2.5 Modelagem de Atividade | [docs/4.2.5-atividade.md](docs/4.2.5-atividade.md) | ✅ |
| 4.2.6 Modelagem de Banco de Dados | [docs/4.2.6-banco-de-dados.md](docs/4.2.6-banco-de-dados.md) | ✅ |
| 4.2.7 Design de Interface | [docs/4.2.7-design-de-interface.md](docs/4.2.7-design-de-interface.md) | ⚠️ Protótipo de três telas montado e conectado no Figma; link compartilhável e PNGs no repositório pendentes |

## Tecnologias

> 🔒 Esta parte não faz parte do Projeto Integrador em 2026. Deixe como está.

## Demonstração

**Protótipo de baixa fidelidade — três telas:**

1. [Tela 1 — Definir data e horário](prototipos/tela-1.png)
2. [Tela 2 — Confirmação do registro](prototipos/tela-2.png)
3. [Tela 3 — Organizar o cardápio](prototipos/tela-3.png)

As imagens PNG devem ser exportadas do Figma e adicionadas à pasta `prototipos/` com esses nomes. [Abrir protótipo navegável no Figma](https://www.figma.com/proto/zmzXYwgwFrIEee8k2qD0Hh/Sem-t%C3%ADtulo?node-id=0-1&t=bTpTfAV60723d4AJ-1).

## Pendências de validação com a cliente

O levantamento inicial registra pontos que não devem ser tratados como decisões confirmadas antes de conversar com Ana:

- Confirmar se ela deseja acompanhar os itens já organizados (F2, HU02 e RF05).
- Confirmar se deseja concentrar todas as informações da festa em um único lugar (F3, HU03 e RF06).
- Confirmar a forma de acesso ao sistema e a disponibilidade das informações (RNF02).
- Confirmar a regra de exclusão: se uma festa for excluída, seus itens de organização também devem ser excluídos?
- Confirmar se cada festa terá exatamente um cardápio e no máximo uma decoração.

## Como este repositório funciona

Cada seção do documento mora num arquivo dentro de `docs/`, com o número do modelo do IFPR no nome. Não renomeie esses arquivos.

Os diagramas ficam em `diagramas/`, com arquivo `.drawio` para edição e versão visual `.svg` ou `.png` para exibição. As telas do protótipo ficam em `prototipos/`.

## O exemplo do BiblioTech

A pasta [`exemplo-bibliotech/`](exemplo-bibliotech/) contém seções resolvidas do exemplo utilizado na disciplina. O modelo oficial está no [repositório do professor](https://github.com/Profe-Berssa-IFPR/2026-APS-modelo).

---

**Profe. Berssa** | Dr. João Henrique Berssanette
