# 004 · Processamento de documentos local

**Status:** Aceita · **Data:** 12/2026

## Contexto
O escritório tem muitos PDFs e DOCX (termos de acordo, contratos de cessão) com dados sigilosos. Os dados devem permanecer no Brasil e não podem ser enviados a serviços de IA sem autorização por escrito.

## Decisão
OCR e extração com ferramentas **open source** (pdfplumber, python-docx, Tesseract) rodando na VM do escritório, em São Paulo.

## Alternativas consideradas
| Alternativa | Por que não |
|---|---|
| Document AI (Google) ou outros serviços de IA em nuvem | Processamento por IA de terceiros, exige autorização expressa; nem sempre disponível na região São Paulo |

## Consequências
- Nenhum documento sai da infraestrutura do escritório
- Extração por regras (regex) exige ajuste por tipo de documento
- Reavaliar se a diretoria autorizar formalmente o uso de IA
