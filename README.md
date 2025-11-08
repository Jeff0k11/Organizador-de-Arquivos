# Organizador de Arquivos

Um utilitário em Python que ajuda a organizar automaticamente arquivos em uma pasta selecionada, classificando-os em subpastas com base em suas extensões.

## Funcionalidades

- Interface gráfica para seleção da pasta
- Organização automática de arquivos por tipo
- Criação automática de pastas de destino
- Suporte para diversos tipos de arquivos:
  - Imagens (.png, .jpg, .jpeg)
  - Documentos (.doc, .pdf, .docx, .xlsx, .zip, .rar, .pptx, .blend, .odt)
  - Aplicativos (.exe, .msi)
  - Vídeos (.mp4)

## Como usar

1. Execute o script Python (`main.py`)
2. Uma janela de diálogo será aberta para selecionar a pasta que deseja organizar
3. O programa automaticamente:
   - Identifica todos os arquivos na pasta selecionada
   - Cria subpastas para cada categoria (se ainda não existirem)
   - Move os arquivos para suas respectivas pastas baseado em suas extensões

## Requisitos

- Python 3.x
- tkinter (geralmente já vem instalado com Python)

## Estrutura de pastas criada

O programa organiza os arquivos nas seguintes pastas:

- `imagens/`: Para arquivos de imagem
- `documentos/`: Para documentos e arquivos compactados
- `apps/`: Para arquivos executáveis
- `videos/`: Para arquivos de vídeo

## Extensões suportadas

### Imagens
- .png
- .jpg
- .jpeg

### Documentos
- .doc
- .pdf
- .docx
- .xlsx
- .zip
- .rar
- .pptx
- .blend
- .odt

### Aplicativos
- .exe
- .msi

### Vídeos
- .mp4