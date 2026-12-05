# Playbook de Landing Page — Processo do Figma ao deploy

<!-- doc-version: 1.0 -->

**Versão:** 1.0
**Data:** 05 de dezembro de 2026 — extraído da engenharia reversa da primeira landing page
feita do zero com Figma + Spec Kit + Next.js (projeto de estudo, versão 1, de 29/11 a
05/12/2026). Cerca de 22 horas de trabalho, das quais só 1h30 foram de código: o resto foi
gasto em idas e vindas no Figma e em documentos que repetiam uns aos outros (cerca de 2.900
linhas para uma página só). Este playbook guarda o que evita isso.

> **Este arquivo não pertence a nenhum projeto específico.** Vale para toda landing page
> (recipe `landing` deste pacote), em qualquer stack. A tradução técnica para Next.js fica
> em `stack-nextjs-playbook.md`; o processo de git/CI fica em `engenharia-playbook.md`.

> **Referenciado por (rastreabilidade reversa):**
>
> | Projeto | Documento do cliente | `doc-version` registrado | Versão deste playbook | Âncora(s) referenciada(s) |
> | --- | --- | --- | --- | --- |

---

## 1. Uma fonte por informação <!-- anchor: uma-fonte-por-informacao -->

Cada informação mora em um lugar só. Os outros documentos **apontam** para ela ("ver PRD
§3.2"), nunca copiam.

| Informação | Fonte única |
| --- | --- |
| Visual, ordem das seções, itens do menu | Figma |
| Escopo e o que fica fora de cada fase | PRD |
| Textos da página | Copy aprovada, que vira `content/` uma vez; depois disso, o painel é a fonte |
| Regras técnicas do projeto | Tech Spec, dentro do repositório |
| Regras de todo cliente | Este pacote (playbooks), citado com a versão |

**Incidente de referência:** no projeto de estudo, o menu estava em 5 lugares (aba de
layout, Seed, Tech Spec, research e contrato da página). O Seed ficou com 4 itens quando o
Figma já tinha 6, e o conteúdo nasceu errado.

## 2. Documentos do cliente: 3, não 11 <!-- anchor: documentos-do-cliente -->

No documento que o cliente lê e aprova (Google Doc ou equivalente):

1. **Briefing**
2. **Copy**, já com o conteúdo das listas (produtos, depoimentos, dúvidas, números)
3. **PRD**, com uma tabela curta de seções (que aponta para o Figma) e o checklist de
   finalização no fim

No repositório, uma versão só: `docs/tech-spec.md`, a constitution e `content/`.

Descartados numa landing page de uma página só: Discovery e MVP (o PRD substitui), aba de
Visual e de Layout (o Figma é a fonte), checklist da constitution (ela sai do modelo da §6)
e Seed separado (junta-se à Copy).

## 3. Figma pronto para código <!-- anchor: figma-pronto-para-codigo -->

O Figma só passa para o código quando cumpre esta lista:

| # | Regra | Por quê (incidente do projeto de estudo) |
| --- | --- | --- |
| 1 | Seções e itens do menu definidos **antes** de desenhar | O menu teve 3 voltas, porque faltava o tablet e depois faltavam itens |
| 2 | Desktop 1920, tablet 768, mobile 390 e menu aberto desenhados juntos | O menu mobile ficou para o fim |
| 3 | O que é de fase futura fica com prefixo na camada (`[F2] Setas do catálogo`) ou numa página separada | Itens de fases 2 e 3 foram filtrados à mão, e a regra de "não incluir" foi repetida em 6 documentos |
| 4 | Uma foto por retângulo, como preenchimento, com nome final (`img/catalogo/lavanda`) | 8 fotos numa imagem só (4×2), e a exportação veio sem nome nem ordem |
| 5 | Tamanhos de texto como estilos de texto (tamanho, entrelinha e espaçamento entre letras) | 11 tamanhos foram recriados à mão no código |
| 6 | Contraste conferido e área de toque de 44px ou mais | Letra dourada sobre fundo dourado e botões pequenos só foram achados no código |
| 7 | Arredondamentos só dentro dos tokens | Um raio de 14px fora do padrão |
| 8 | Vetores sem uso apagados | 4 vetores exportados e nunca usados |

## 4. Dia 0 <!-- anchor: dia-zero -->

Antes da primeira linha de código, criar juntos:

- o repositório no GitHub (privado);
- o projeto na Vercel ligado a ele, com as variáveis de ambiente do Preview (por exemplo o
  número do WhatsApp);
- a pasta local.

**Incidente de referência:** a Vercel ficou para a tarefa 36 de 82. A pré-visualização,
que era meta da primeira fase, ficou parada esperando, e o resto da página foi feito sem ela.

## 5. Spec Kit leve <!-- anchor: spec-kit-leve -->

| Artefato | Regra |
| --- | --- |
| Constitution | Sai do modelo `constitution-landing-whatsapp-template.md`, numa rodada só |
| Spec | Só casos de teste, perguntas de esclarecimento e o que o PRD não cobre. O resto vira referência ("ver PRD §3.1") |
| Plano | Um arquivo só, com as decisões novas e os contratos em seções. Sem quickstart à parte: os testes de navegador cobrem a parte automática |
| Tarefas | De 15 a 25, por entrega ("seção Catálogo com teste"), não uma por arquivo |
| Sessões | Uma sessão só, aberta na pasta do projeto, depois que os documentos fecham |

**Incidente de referência:** spec e plano somaram cerca de 960 linhas, metade repetindo o
PRD e a Tech Spec. Foram 82 tarefas; as marcações de paralelismo nunca foram usadas.

## 6. Modelo de constitution <!-- anchor: constitution-modelo -->

Landing page que converte por conversa (WhatsApp, agenda, e-mail) parte de
`constitution-landing-whatsapp-template.md`. O projeto troca só os marcadores
`[ENTRE COLCHETES]` e o registro de decisões. Se um princípio novo surgir em dois projetos
seguidos, ele sobe para o modelo.

**Incidente de referência:** a constitution do projeto de estudo foi gerada 3 vezes
(1.0.0, 1.1.0 e 1.1.1) até cobrir o que a checklist pedia.

## 7. Conferência por comando <!-- anchor: conferencia-por-comando -->

- `npm run shots`: fotos da página inteira nas 3 larguras, para comparar com o Figma ao fim
  de cada seção. O script rola a página e espera só as imagens visíveis.
- Conteúdo validado no build: campo faltando ou com nome errado é erro, nunca texto vazio.
- Nenhum texto escrito direto no componente: rótulos como "Menu" e "Passo" também vêm de
  `content/`.
- Um servidor do Figma só ligado na sessão (dois causam o erro "nothing selected").

## Como usar este arquivo

No PRD ou na Tech Spec do projeto, cite este playbook pela versão e pelas âncoras usadas,
na tabela "Referenciado por" acima. Se um projeto descobrir um problema novo que valeria
para toda landing page, adicione aqui com o incidente de referência.
