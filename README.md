# Automação dos relatórios de ensaio de transformadores

## Instalação (Windows)
1. Python 3.10+, Tesseract OCR (com idioma `por`) e Poppler.
2. `python -m venv venv && venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. Copie `.env.example` para `.env` e preencha.

## Teste sem SharePoint (comece por aqui, com ~20 PDFs reais)
    python main.py --local .\pdfs_teste
Abra o Excel em `saida\` e confira campo a campo. Ajuste os regex em `extratores\`.

## Execução real
    python main.py

## Agendamento diário às 07:00
    schtasks /Create /SC DAILY /ST 07:00 /TN "Relatorios Transformadores" /TR "C:\caminho\automacao_transformadores\rodar_diario.bat"

## Onde ajustar
- `config.py`: lista `CAMPOS` (os 13 campos reais) e `CAMPOS_OBRIGATORIOS`.
- `extratores/*.py`: regex por campo/layout de fabricante.
- `validador.py`: regras de negócio, divergências e pendências.
- `extratores/datas.py`: hierarquia das datas (`HIERARQUIA`).
