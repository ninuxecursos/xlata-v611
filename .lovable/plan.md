## Objetivo

Transformar o atual fluxo "Imprimir Tabela" em "Gerar Tabela" com escolha entre dois formatos:
1. **Imprimir tabela térmica** (fluxo atual, 50/80mm) — sem mudanças.
2. **Gerar PDF profissional A4** — novo, com layout corporativo, header/footer, dados da empresa, créditos XLATA, e botão de compartilhar via WhatsApp.

## Mudanças

### 1. Renomear botão (`src/pages/Index.tsx` e `src/components/MobilePDVLayout.tsx`)
- Trocar texto `"Imprimir Tabela"` → `"Gerar Tabela"` (manter ícone `Printer` ou trocar para `FileText`).
- O `onClick` passa a abrir o novo modal de seleção de formato (em vez do `PrintConfirmationModal` direto).

### 2. Novo componente `GenerateTableChoiceModal.tsx`
Modal compacto seguindo o design system (dark, tech green, rounded-xl) com 2 cards de opção:
- **Card 1 — "Imprimir Tabela Térmica"**: ícone `Printer`, descrição curta ("Para impressoras térmicas 50/80mm"). Ao clicar → abre o `MaterialsPrintModal` atual (fluxo já existente).
- **Card 2 — "Gerar PDF Profissional"**: ícone `FileText`, descrição ("PDF A4 para envio digital / WhatsApp"). Ao clicar → abre o novo `MaterialsPdfModal`.

### 3. Novo componente `MaterialsPdfModal.tsx`
Carrega materiais + `system_settings` (igual ao `MaterialsPrintModal`) e gera um PDF A4 visualmente profissional usando `jspdf` (já instalado) + `html2canvas` (renderização HTML→PDF para fidelidade visual).

**Layout do PDF (A4 retrato):**

```text
┌─────────────────────────────────────────────────┐
│  [LOGO]   NOME DA EMPRESA                       │ ← Header verde escuro
│           WhatsApp 1 · WhatsApp 2               │
│           Endereço completo                     │
├─────────────────────────────────────────────────┤
│         TABELA DE PREÇOS — COMPRA / VENDA       │
│         Gerada em 15/05/2026 às 14:32           │
├─────────────────────────────────────────────────┤
│  MATERIAL              UNIDADE     PREÇO/KG     │
│  ─────────────────────────────────────────────  │
│  Alumínio              kg          R$ 8,50  ▲   │ (zebra rows)
│  Cobre                 kg          R$ 32,00 ▼   │
│  ...                                            │
├─────────────────────────────────────────────────┤
│  Total de materiais: 24                         │
├─────────────────────────────────────────────────┤
│  Documento gerado por XLATA · xlata.site        │ ← Footer
│  Página 1 de N                                  │
└─────────────────────────────────────────────────┘
```

**Detalhes visuais:**
- Header com fundo verde escuro (`#0b1220` + accent `#22c55e`), logo à esquerda, dados à direita.
- Título da tabela centralizado com data/hora de geração.
- Tabela com linhas zebradas, cabeçalho destacado, indicador ▲▼ colorido (vermelho/verde) para variação de preço.
- Footer fixo em todas as páginas com créditos "Powered by XLATA — xlata.site" e numeração.
- Quebra de página automática quando ultrapassar a altura útil.

**Após geração**, o modal mostra preview + 3 ações:
- **Baixar PDF** (`pdf.save("tabela-precos-{data}.pdf")`).
- **Compartilhar via WhatsApp** — usa `navigator.share({ files: [pdfFile] })` quando suportado (mobile/PWA); fallback abre `https://wa.me/?text=...` com link do PDF baixado + instrução para anexar manualmente.
- **Fechar**.

### 4. Wire-up em `src/pages/Index.tsx`
- Adicionar state `showGenerateTableModal` e `showMaterialsPdfModal`.
- Substituir o `setShowPrintConfirmModal(true)` no `onClick` do botão por `setShowGenerateTableModal(true)`.
- Renderizar `<GenerateTableChoiceModal />` que dispara `setShowMaterialsPrintModal` (opção 1) ou `setShowMaterialsPdfModal` (opção 2).
- Manter `MaterialsPrintModal` e `PrintConfirmationModal` intactos.

## Detalhes técnicos

- **Bibliotecas**: `jspdf` (já presente). Adicionar `html2canvas` se ainda não estiver — verifico no momento da implementação.
- **Logo**: lida da `system_settings.logo` (URL pública). Carregada como Image antes do render para garantir que apareça no PDF.
- **WhatsApp share**:
  - Mobile com Web Share API Level 2: compartilha o arquivo PDF nativamente (escolher WhatsApp).
  - Desktop/sem suporte: abre `wa.me` com mensagem pré-preenchida e instrui usuário a anexar o PDF baixado.
- **Nome do arquivo**: `tabela-precos-{compra|venda}-{YYYY-MM-DD-HHmm}.pdf`.
- **Sem alterações de backend** ou banco de dados.

## Arquivos afetados
- `src/pages/Index.tsx` — rename + novo state/modal
- `src/components/MobilePDVLayout.tsx` — rename label
- `src/components/GenerateTableChoiceModal.tsx` — **novo**
- `src/components/MaterialsPdfModal.tsx` — **novo**
- `package.json` — possivelmente adicionar `html2canvas`

Nenhum impacto no fluxo de impressão térmica existente.