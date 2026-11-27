# Documentos (PDF/DOCX)

```mermaid
flowchart TD
    A[Documento novo<br/>PDF ou DOCX] --> B{Tem texto<br/>selecionável?}
    B -- Sim --> C[Extrai texto<br/>pdfplumber / python-docx]
    B -- Não, é escaneado --> D[OCR<br/>Tesseract]
    C --> E[Regras de extração<br/>nº do processo, valores, datas]
    D --> E
    E --> F[(silver.documentos)]
    F --> G[Ligação com processos e acordos]
```

!!! note "Privacidade"
    Todo o processamento roda dentro da infraestrutura do escritório, em São Paulo. **Nenhum documento é enviado a serviços externos de IA.**

## Tipos de documento priorizados

| Tipo | Informação extraída | Uso |
|---|---|---|
| Termo de acordo | Valor, parcelas, datas | Conferir acordos com o sistema |
| Contrato de cessão | Carteira, credor, data | Origem da carteira |
