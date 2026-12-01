## 📚 Como incluir documentos para análise do chatbot

Os documentos usados pelo chatbot devem ficar dentro da pasta:

```text
projeto_pauta/chatbot/documentos/
```

É possível criar subpastas para organizar os procedimentos. O sistema também procura os arquivos dentro das subpastas.

### Formatos aceitos

- `.txt`
- `.md`
- `.pdf`
- `.jpg`
- `.jpeg`
- `.png`
- `.webp`

Arquivos em outros formatos não serão incluídos na análise. Em especial, arquivos `.doc` e `.docx` não são suportados pelas funções atuais de indexação.

### 1. Copiar os documentos

Copie os documentos para a pasta acima ou para uma subpasta dela. Por exemplo:

```text
projeto_pauta/chatbot/documentos/procedimentos/
├── comarcas.md
├── recebimento-de-presos.pdf
└── fotos/
    └── procedimento.jpg
```

Para arquivos `.txt` e `.md`, use preferencialmente a codificação UTF-8.

### 2. Iniciar ou confirmar os serviços necessários

Execute o projeto com o Ollama ativo em `http://localhost:11434`.

Os modelos usados nas configurações atuais são:

- `llama3.1`, para gerar as respostas
- `nomic-embed-text:latest`, para criar os embeddings dos documentos

Caso ainda não tenham sido instalados, execute:

```bash
ollama pull llama3.1
ollama pull nomic-embed-text:latest
```

Para documentos em formato de imagem, o OCR utiliza o Tesseract com idioma português. Instale o pacote e o idioma português no sistema antes da indexação.

No Debian ou Ubuntu, por exemplo:

```bash
sudo apt install tesseract-ocr tesseract-ocr-por
```

PDFs digitalizados podem não ter texto extraível. Nesse caso, transforme as páginas em imagens suportadas ou configure um fluxo de OCR antes da indexação.

### 3. Gerar ou atualizar o índice

No diretório `projeto_pauta`, execute:

```bash
python manage.py indexar_chatbot
```

A execução retorna a quantidade de trechos indexados e cria ou atualiza o arquivo:

```text
projeto_pauta/chatbot/indices/procedimentos.json
```

Repita esse comando sempre que:

- adicionar um novo documento;
- remover ou alterar um documento já incluído;
- substituir o conteúdo de um PDF, imagem, `.txt` ou `.md`.

O índice é reconstruído completamente em cada execução.

### 4. Verificar a inclusão

Após a indexação, abra o chatbot da unidade e faça uma pergunta relacionada ao conteúdo do documento.

O sistema responde somente com base nos trechos encontrados no índice. Se o documento não tiver sido indexado ou o texto não tiver sido extraído, o chatbot informará que não encontrou o procedimento cadastrado.

### Recomendações para melhores resultados

- Prefira documentos com texto claro e pesquisável.
- Separe assuntos diferentes em arquivos ou seções distintas.
- Evite arquivos escaneados sem qualidade suficiente para OCR.
- Use nomes de arquivos objetivos.
- Não coloque dados pessoais, credenciais ou informações sensíveis desnecessárias nos documentos.
- Após cada alteração, execute novamente `python manage.py indexar_chatbot`.