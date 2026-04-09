# Guia de Exportação para PDF

Este guia descreve como converter os documentos Markdown de especificação e slides para PDF usando ferramentas comuns de linha de comando.

Pré-requisitos
- Pandoc instalado (https://pandoc.org/)
- Um motor de TeX (por exemplo, TeX Live) para renderizar o PDF
- Opcional: fonte monoespaçada para o console (pode ser definida no CSS/tema, se aplicável)

Passos
- Convertendo a Especificação do Cliente (markdown para PDF):
  1) Navegue até a pasta docs
  2) Executar: pandoc client-specification.md -s -o client-specification.pdf
  3) Verifique o PDF gerado em docs/client-specification.pdf

- Convertendo o Deck de Slides para PDF:
  1) Navegue até a pasta docs
  2) Executar: pandoc slides-client-presentation.md -s -o slides-client-presentation.pdf
  3) Verifique o PDF gerado em docs/slides-client-presentation.pdf

Notas
- Pandoc fornece várias opções de formatação (toc, cover, templates). Adapte conforme necessidade de branding.
- Se preferir, exporte primeiro para HTML e use uma impressora virtual para gerar o PDF.
