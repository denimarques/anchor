# Modelo de constitution — Landing page que converte por conversa

<!-- doc-version: 1.0 -->

**Versão:** 1.0
**Data:** 05 de dezembro de 2026 — extraído da constitution v1.1.1 do projeto de estudo
(landing page de consultora, conversão no WhatsApp). Ver `landing-playbook.md`, âncora
`constitution-modelo`.

> **Como usar:** copie o bloco abaixo para `.specify/memory/constitution.md` do projeto
> (ou passe este arquivo como fonte para `/speckit-constitution`). Troque só o que está
> `[ENTRE COLCHETES]` e preencha o registro de decisões. Cada regra cita a seção de origem
> do PRD ou da Tech Spec do projeto. Não copie valores concretos (cores, medidas, chaves).

---

```markdown
# Constitution — [CLIENTE] | Landing Page

Derivada de `docs/prd.md` (PRD [VERSÃO], aprovado em [DATA]) e de `docs/tech-spec.md`.
Cada princípio cita a seção de origem. Valores concretos ficam nos documentos citados e
nas variáveis do Figma.

## Princípios

### I. O PRD é o limite do escopo
- O que não está no PRD NÃO DEVE entrar na release. *(PRD, [§])*
- Toda feature DEVE ter objetivo, caso de teste e "fora do escopo". *(PRD, [§])*
- Os códigos RF NÃO DEVEM ser renumerados. *(PRD, [§])*
- Specs, planos e tarefas NÃO DEVEM criar decisão de produto; lacuna volta para o PRD.
- Specs e planos APONTAM para o PRD e a Tech Spec; NÃO DEVEM copiar o texto deles.
  *(anchor, landing-playbook `spec-kit-leve`)*

### II. A conversão é a conversa em [CANAL], nunca a venda
- A página NÃO DEVE mostrar preço, carrinho nem fluxo de compra. *(PRD, [§])*
- Todo botão de contato DEVE abrir [CANAL] com mensagem pronta, montada por uma regra
  única de link; o contato vem de variável de ambiente, nunca do código. *(Tech Spec, [§])*
- Sem formulário, chat no site ou página de obrigado, e sem guardar dados do visitante,
  salvo emenda no PRD. *(PRD, [§])*

### III. O Figma é a fonte do visual e da estrutura
- Nenhuma cor, tipografia, raio ou espaçamento digitado à mão: tudo vem das variáveis e
  estilos do Figma, exportados para variáveis CSS. *(Tech Spec, [§])*
- Ordem das seções e itens do menu vêm do Figma. *(anchor, landing-playbook
  `uma-fonte-por-informacao`)*
- Camadas com prefixo `[F2]`, `[F3]`… NÃO DEVEM entrar na fase atual.
  *(anchor, landing-playbook `figma-pronto-para-codigo`)*
- Fontes servidas pelo próprio site; degradês sobre fotos em CSS. *(Tech Spec, [§])*
- Componente repetido no Figma vira um componente só no código, com o mesmo nome.

### IV. Servidor por padrão, interação só onde existe
- Server Component por padrão; cliente só onde abre, fecha, troca de slide ou guarda
  escolha. *(Tech Spec, [§])*

### V. Um schema de conteúdo, editável sem programar
- As entidades e campos do PRD são a única fonte do schema; os nomes são os mesmos no
  Figma, no código e no painel. *(PRD, [§])*
- Todo texto da página vem de `content/`, validado no build; nenhum texto escrito direto
  no componente. *(anchor, landing-playbook `conferencia-por-comando`)*
- O painel ([PAINEL]) edita conteúdo, nunca layout, cores ou ordem. *(PRD, [§])*
- Conteúdo de exemplo DEVE ser trocado ou sinalizado antes de publicar. *(PRD, [§])*

### VI. Consentimento antes de medir
- Nenhuma ferramenta de medição carrega antes do aceite; a escolha pode ser mudada pelo
  rodapé; política de privacidade linkada. *(PRD, [§]; Tech Spec, [§])*
- Headers de segurança da Tech Spec aplicados. *(anchor, stack-nextjs-playbook, padrão #7)*

### VII. Acessível, responsivo e testado
- WCAG 2.1 AA: teclado, área de toque de 44px, texto alternativo e contraste.
  *(PRD, [§])*
- Carrossel não troca sozinho; respeita movimento reduzido. *(PRD, [§])*
- Teste de navegador nas larguras [390, 768, 1920] e `npm run shots` ao fim de cada
  seção. *(Tech Spec, [§])*

## Restrições
- Stack: [STACK], conforme Tech Spec [§] e anchor `stack-nextjs-playbook` [VERSÃO].
- Deploy de produção e troca de domínio só com confirmação explícita.

## Registro de decisões desta ratificação
| Decisão | Origem |
| --- | --- |
| [DECISÃO] | [PRD/Tech Spec §] |

## Pendências que não bloqueiam
- [ITEM], [origem]

## Governança
- Emenda: PATCH para texto, MINOR para regra nova, MAJOR para remover princípio.
- Princípio novo que se repete em dois projetos sobe para este modelo no anchor.

**Versão**: 1.0.0 | **Ratificada**: [DATA]
```
