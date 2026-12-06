# Slides com Marp

## Estrutura

- `themes/idp.css`: tema Marp com paleta, capa, barra superior, rodapé e logo.
- `themes/unb.css`: tema Marp com cores e assinatura visual institucional da UnB.
- `assets/IDP.png`: logo usado pelo tema.
- `subjects/`: disciplinas, aulas e materiais de apoio.
- `subjects/poo/poo.md`: arquivo principal da disciplina POO.
- `subjects/poo/lectures/01-introduction.md`: aula de exemplo.
- `.marprc.yml`: registra o tema local para o Marp CLI.

```text
.
├── assets/
│   └── IDP.png
├── themes/
│   └── idp.css
├── subjects/
│   └── poo/
│       ├── code/
│       │   └── OlaMundo.java
│       ├── images/
│       │   ├── 01-alice.jpeg
│       │   └── 01-cartoon.png
│       ├── lectures/
│       │   └── 01-introduction.md
│       ├── references/
│       │   └── referencias.bib
│       └── poo.md
└── dist/
    ├── assets/
    ├── images/
    ├── scripts/
    ├── poo/
    │   ├── 01-introduction.html
    │   └── 01-introduction.pdf
    ├── chatbot-rag/
    └── career/
```

## Como usar

No front matter do arquivo Markdown:

```yaml
---
marp: true
theme: idp
paginate: true
html: true
footer: <span>Curso</span><span>Aula</span><span>Professor</span>
---
```

Para a capa, use a classe local no primeiro slide:

```markdown
<!-- _class: title -->
<!-- _paginate: false -->

## Nome da Disciplina

# Titulo da Aula

<div class="objectives">

**Objetivos da aula**

- Objetivo 1
- Objetivo 2

</div>

<div class="contact">
Prof. Nome<br>
email@dominio.com<br>
linkedin.com/in/seu-perfil
</div>
```

## Renderizacao

Com Node.js e npm instalados:

```bash
npm install
npm run build
```

O build padrão gera os arquivos HTML e não requer navegador. Para gerar também
os arquivos PDF, instale Chrome, Edge ou Firefox e execute:

```bash
npm run build:all
```

Para uma aula isolada:

```bash
npm run html:poo:01
npm run pdf:poo:01
```

Ao servir a raiz do projeto localmente na porta 3000, a aula introdutória de
POO ficará disponível em:

```text
http://localhost:3000/dist/poo/01-introduction.html
http://localhost:3000/dist/poo/01-introduction.pdf
```

No GitHub Pages, os mesmos arquivos serão publicados em:

```text
https://fabriciosantana.github.io/slides/poo/01-introduction.html
https://fabriciosantana.github.io/slides/poo/01-introduction.pdf
```

Para gerar PDF, o Marp CLI precisa encontrar Chrome, Edge ou Firefox instalado
no ambiente.

O script de HTML tambem copia os assets necessarios para `dist/assets/` e
`dist/images/`, de modo que imagens e logo funcionem ao abrir o arquivo gerado.

Tambem e possivel usar a extensao Marp for VS Code apontando para
`themes/idp.css` como tema local.

## Apresentação para qualificação

A apresentação atual da dissertação está em `subjects/mcdia-qualificacao/qualificacao.md` e segue o tema IDP de `themes/idp.css`.

O HTML é gerado como `dist/mcdia-qualificacao/index.html`, permitindo acessar a apresentação pela URL do diretório.

Para gerar o HTML e o PDF, respectivamente:

```bash
npm run html:mcdia-qualificacao
npm run pdf:mcdia-qualificacao
```

A geração de PDF requer Chrome, Edge ou Firefox. O PDF é gravado em `dist/mcdia-qualificacao/qualificacao.pdf`.

## Apresentação Legal-QAFD-RAG

A apresentação de quatro slides para a exposição oral de cinco minutos está em `subjects/legal-qafd-rag/legal-qafd-rag.md` e usa o tema UnB (`themes/unb.css`). Para gerar os arquivos:

```bash
npm run html:legal-qafd-rag
npm run pdf:legal-qafd-rag
```

Os resultados são gravados em `dist/legal-qafd-rag/`.

## Tema UnB

O tema reutilizável está em `themes/unb.css` e usa a assinatura oficial horizontal armazenada em `assets/unb/`. Ele aplica o Azul UnB e o Verde UnB, com fundo branco para preservar a leitura e a assinatura institucional. Usa UnB Office ou UnB Pro quando instaladas e recorre a Arial como alternativa.

Para utilizá-lo, defina `theme: unb` no front matter. `subjects/unb-template/` contém um exemplo de capa, conteúdo e síntese. Gere a prévia HTML com:

```bash
npm run html:unb-template
```

A marca e as referências de cor foram obtidas no [portal de identidade visual da UnB](https://marca.unb.br/). A origem do arquivo da assinatura está documentada em `assets/unb/README.md`.
