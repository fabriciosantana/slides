---
marp: true
theme: idp
paginate: true
html: true
footer: <span>Mestrado Profissional em Administração Pública</span><span>Técnicas de avaliação de sistemas RAG</span><span>02 dez. 2026</span><span>Fabricio Fernandes Santana</span>
---

<!-- 0:30 | capa -->
<!-- _class: title -->
<!-- _paginate: false -->

## idp | Universidade

<!-- # Mestrado Profissional em Administração Pública: Ciência de Dados e Inteligência Artificial -->

# Técnicas de avaliação de sistemas RAG: aplicação empírica a discursos parlamentares do Senado Federal

<div class="center objectives">

**Objetivo da apresentação**

Apresentação de pesquisa para banca de qualificação do Mestrado Profissional em Administração Pública com ênfase em Ciência de Dados e Inteligência.

</div>

<div class="contact" style="font-size: 14px; line-height: 1.45;">
<b>Aluno:</b>Fabricio Fernandes Santana<br>
<b>Orientador:</b> Prof. Dr. Marcelo Rodrigo Machado Pita<br><br>
<b>Banca:</b><br>
Drª Roberta Moreira Wichmann (IDP)<br>
Dr. João Alberto de Oliveira Lima (Senado Federa | Prodasen)<br><br>
02 de dezembro de 2026
</div>

---

<!-- 1:10 -->
<!-- _class: compact -->

# Contextualização temática

## No Senado Federal são proferidos milhares de discursos

<div class="columns small">

<div>

- Grande volume de dados textuais
- Transparência não garante acesso
- Necessidade de recuperar informação
- Limitação na recuperação tradicional
- Contexto público exige verificabilidade
- IA generativa apresenta riscos
- RAG oferece mitigação via pipeline
- Métodos para avaliação de RAG

> Ausência de um protocolo de avaliação de sistema RAG no contexto público

</div>

<div>

<img src="../images/chatbot-rag/pronunciamentos-por-ano.png">

<div class="small">

(BLANCO, 2025).

</div>

</div>

---

<!-- _class: compact -->

# Problemática

> O problema de pesquisa decorre da lacuna quanto a um protocolo organizado para avaliar sistemas RAG em domínios institucionais específicos, como os discursos parlamentares

- **Discursos parlamentares**: alto volume e extensos (~15.000 entre 2019-2023)
- **Recuperação da Informação**: necessidade de conhecimento especializado
- **Alucinação**: resposta fluente de IA generativa pode estar apoiada em evidências frágeis ou extrapolar o contexto recuperado.
- **RAG**: envolve recuperação, geração das respostas, verificabilidade das fontes, fidelidade ao contexto, julgamento humano e avaliação automatizada.
- **Avaliação no contexto público**: necessidade de critérios explícitos para avaliar respostas generativas.

---

<!-- 1:00 -->
<!-- _class: compact -->

# Problema e Pergunta de pesquisa

<div class="columns">

<div>

<img class="figure" src="../images/mcdia-qualificacao/rag-pipeline.png" alt="Fluxo RAG e suas camadas de avaliação" style="max-height: 700px; margin-top: 0;">

</div>

<div>

<div class="callout tiny">

**Problema de pesquisa**

Falta organizar e aplicar, em um caso legislativo, técnicas que examinem em conjunto a recuperação documental, a geração de respostas e a verificabilidade das fontes.

</div>

<div class="callout tiny">

**Pergunta**

Como técnicas de avaliação de sistemas RAG podem ser organizadas e aplicadas à análise da recuperação documental, da geração de respostas e da verificabilidade das fontes em um sistema voltado à consulta de discursos da 56ª Legislatura do Senado Federal?

</div>

</div>


---

<!-- 1:20 -->
<!-- _class: compact -->

# Hipóteses de trabalho

<div class="columns small" style="--columns: 3;">

<div class="callout">

**H1: Evidência e verificabilidade**

A pertinência das evidências recuperadas é condição necessária, mas não suficiente, para a verificabilidade das respostas. <br><br><br><br><br><br><br>

</div>

<div class="callout">

**H2: Complexidade**

O desempenho do sistema tende a ser inferior em perguntas que exigem integração de múltiplas evidências, raciocínio em etapas ou  reconhecimento de informação ausente, em comparação com perguntas factuais simples, delimitadas por autor e apoiadas em evidência documental direta.

</div>

<div class="callout">

**H3: Julgamento automatizado**

A avaliação baseada no paradigma LLM-as-a-judge apresentará concordância parcial com a avaliação humana, mas será insuficiente como  critério único de qualidade.<br><br><br><br><br><br>

</div>

</div>

---

<!-- 1:00 -->
<!-- _class: compact -->

# Objetivos

<div class="callout small">

**Objetivo geral**

Organizar técnicas de avaliação de sistemas RAG em um protocolo articulado e aplicá-lo a um caso empírico de consulta a discursos da 56ª Legislatura do Senado Federal, com foco na recuperação documental, na geração de respostas e na verificabilidade das fontes.

</div>

<div class="callout tiny">

**Objetivos específicos**

1. **Sistematizar a literatura sobre técnicas de avaliação de RAG**, incluindo métricas de recuperação, avaliação de geração, benchmarks, rubricas, avaliação humana e avaliações baseadas no paradigma LLM-as-a-judge;
2. **Selecionar técnicas de avaliação de RAG** a serem aplicadas ao caso empírico, contemplando recuperação documental, geração de respostas e verificabilidade das fontes;
3. **Caracterizar o acervo de discursos parlamentares** da 56ª Legislatura do Senado Federal como caso empírico da pesquisa;
4. **Construir uma bateria de perguntas de teste**, com categorias, respostas esperadas e evidências documentais de referência;
5. **Aplicar ao caso empírico o protocolo de avaliação** organizado a partir das técnicas selecionadas;
6. **Analisar a complementaridade e os limites das técnicas avaliativas** quando aplicadas a um acervo legislativo real, com foco na recuperação documental, na geração de respostas e na verificabilidade das fontes.

</div>

<div class="source">Desenho: pesquisa aplicada, exploratória e descritiva, multimétodos; estudo de caso e aplicação de protocolo em diálogo com Design Science Research.</div>

---

# Justificativa da pesquisa

> Necessidade de avaliar, com critérios explícitos, sistemas generativos aplicados a acervos documentais de interesse público 

<div class="source">Fonte: WESTMINSTER FOUNDATION FOR DEMOCRACY, 2023; INTER-PARLIAMENTARY UNION, 2024; ALMEIDA; SANTOS JÚNIOR, 2025</div>

---

# Referencial Teórico

<!-- _class: compact -->

<div class="columns small" style="--columns: 3;">

<div class="callout">

**1. IA generativa, RAG e recuperação de informação**

- LLMs e transformers
- Geração textual ancorada em documentos
- Pipeline RAG: chunks, metadados, embeddings, busca e prompt

</div>

<div class="callout">

**2. Informação legislativa, transparência e acervos parlamentares**

- Discursos como memória institucional
- Acesso formal e acesso substantivo
- Autoria, temporalidade e metadados

</div>

<div class="callout">

**3. Avaliação de sistemas RAG em domínios institucionais**

- Recuperação, geração das respostas e verificabilidade
- Avaliação humana e LLM como juiz
- Prestação de contas

</div>

</div>

---

<!-- _class: compact -->

# Referencial Teórico

## IA generativa, RAG e recuperação da informação

- **Potencial dos grandes modelos de linguagem (LLMs)**
  (BROWN et al., 2020; ZHAO et al., 2023; MINAEE et al., 2024)
- **LLMs apresenta limitações e riscos; e não são mecanismos de recuperação**
  (JI et al., 2023; ANH-HOANG et al., 2025; DAHL et al., 2024)
- **RAG mitiga riscos ao aproximar recuperação e geração**
  (LEWIS et al., 2020; GAO et al., 2023)
- **Configurações do _pipeline_ RAG influencia a qualidade da resposta**
  (GUPTA et al., 2024; NIE et al., 2024)
- **RAG não garante qualidade, necessidade de avaliação**
  (LIANG et al., 2023; SAAD-FALCON et al., 2024; ES et al., 2023; PIPITONE)

---

<!-- _class: compact -->

# Referencial Teórico

## Informação legislativa, transparência e acervos parlamentares

- **Transparência não garante acesso substantivo à informação**
  (BANDEIRA; BERNARDES, 2016)
- **Dificuldade de explorar por mecanismos convencionais de busca**
  (BANDEIRA; BERNARDES, 2016; GEUNIS, 2023)
- **Pronunciamentos em plenário formam um corpus extenso, dinâmico [...]**
  (BLANCO, 2025, 2026)
- **Discursos são fontes relevantes para reconstruir posicionamentos [...]**
  (SKUBIC; FIER, 2024).
- **Na administração pública há exigência de atender requisitos específicos**
  (ALMEIDA; SANTOS JÚNIOR, 2025; WESTMINSTER FOUNDATION FOR DEMOCRACY, 2023; INTER-PARLIAMENTARY UNION, 2024)

---

<!-- _class: compact -->

# Referencial Teórico

## Avaliação de sistemas RAG em domínios institucionais

- **Avaliar RAG é um problema multidimensional: RAGAS, ARES e LegalBench-RAG**
  (ES et al., 2023; SAAD-FALCON et al., 2024; PIPITONE; HOUIR ALAMI, 2024)
- **Várias dimensões de avaliação e técnicas diversas propostas**
  (SAAD-FALCON et al., 2024; ES et al., 2023; PIPITONE; HOUIR ALAMI, 2024)
- **Possibilidade de usar LLM como juiz (_LLM-as-a-judge_)**
  (LIU, Y. et al., 2023; LIU, S. et al., 2025)
- **Necessidade de avaliar com diferentes categorias de perguntas**
  (ZHU et al., 2025)
- **Contexto público exige avaliação sistemática e humana**
  (INTER-PARLIAMENTARY UNION, 2024; WESTMINSTER FOUNDATION FOR DEMOCRACY, 2023)

---

<!-- 1:00 -->
<!-- _class: compact -->

# Referencial Teórico

## Quadro comparativo de estudos relacionados

<img class="figure" src="../images/mcdia-qualificacao/comparativo.png" alt="Quadro comparativo de estudos relacionados" style="max-height: 500px; margin-top: 0;">

---

<!-- _class: compact -->

# Lacuna de pesquisa

> Escassez de estudos empíricos que combinem, no mesmo desenho de pesquisa e no contexto brasileiro, um acervo parlamentar real, um pipeline RAG reprodutível, avaliação formal da recuperação documental, avaliação das respostas geradas e análise da verificabilidade das fontes

---

<!-- _class: compact -->

# Procedimentos metodológicos

- **Natureza e abordagem da pesquisa**
  - **Natureza**: aplicada, exploratória e descritiva
  - **Método de abordagem**: hipotético-dedutiva, com componente indutivo
  - **Abordagem**: multimétodos com estratégias quantitativas e qualitativas
  - **Delineamento**: pesquisa bibliográfica, pesquisa documental, estudo de caso aplicado e aplicação controlada do protocolo avaliativo
  - **Enquadramento**: _Design Science Research_

---

<!-- 1:00 -->

# Caso empírico: o corpus

<div class="columns" style="--columns: 4;">

<div class="callout">

**15.729**

Registros de discursos da 56ª Legislatura.

</div>

<div class="callout">

**15.039**

Com texto integral (95,61%).

</div>

<div class="callout">

**687**

Com resumo como substituto (4,37%).

</div>

<div class="callout">

**3**

Sem texto ou resumo utilizável (0,02%).

</div>

</div>

<div class="small">

15.726 registros (99,98%) têm algum conteúdo utilizável. O corpus compreende pronunciamentos do Senado Federal entre 2019 e 2023.

</div>

<div class="source">Fonte: caracterização documental apresentada na dissertação.</div>

---

<!-- 1:00 -->
<!-- _class: compact -->

# Bateria de perguntas

<div class="columns">

<div>

## Material de trabalho

- 200 perguntas distribuídas em 16 categorias.
- Piloto estratificado com 32 perguntas: duas por categoria.
- Categorias cobrem autoria, comparação, citações, consultas multifocais, evidência negativa, síntese e outros desafios.

</div>

<div class="callout">

**Estado da curadoria**

A classificação distingue perguntas respondíveis, parcialmente respondíveis e não respondíveis. As fontes indicativas ainda precisam ser validadas como evidências de referência.

</div>

</div>

<blockquote>O conjunto amplia a cobertura de tipos de consulta, mas não é uma amostra probabilística de perguntas reais.</blockquote>

---

<!-- 1:00 -->
<!-- _class: compact -->

# Sistema estudado

<div class="columns" style="--columns: 3;">

<div class="callout">

**Preparação e avaliação**

Scripts Python para preparar documentos e registrar as avaliações.

</div>

<div class="callout">

**Interface e orquestração**

Open WebUI recebe a pergunta e coordena o fluxo RAG.

</div>

<div class="callout">

**Armazenamento vetorial**

ChromaDB mantém os trechos indexados para recuperação.

</div>

</div>

<div class="callout">

**Fluxo observado**

Pergunta → recuperação de trechos → contexto encaminhado ao modelo → resposta, fontes e metadados registrados para inspeção.

</div>

<div class="source">Arquitetura descrita no capítulo do artefato e caso empírico.</div>

---

<!-- 1:20 -->
<!-- _class: compact -->

# Protocolo de avaliação

<div class="columns">

<div class="callout">

**Recuperação documental**

- Comparação planejada: BM25, busca vetorial e híbrida.
- Mesmas perguntas, evidências de referência e condições.
- Recall@1/5/10, MRR e nDCG; Precision@k e Hit@k conforme os julgamentos disponíveis.

</div>

<div class="callout">

**Geração e verificabilidade**

- Rubrica (0–2): correção factual; aderência ao contexto; suporte e precisão das citações; completude proporcional; reconhecimento de insuficiência.
- Avaliação humana independente e juiz automatizado auxiliar.
- Análise de concordâncias, divergências, autoria e casos críticos.

</div>

</div>

<div class="source">O protocolo mantém as camadas avaliativas separadas e as relaciona por evidências rastreáveis.</div>

---

<!-- 1:20 -->
<!-- _class: compact -->

# Resultado preliminar de viabilidade

<div class="columns" style="align-items: center;">

<div>

<div class="callout">

**32 de 32 perguntas**

Foram processadas sem erro na execução integral do piloto.

</div>

<div class="callout">

**9,094 / 10**

Média atribuída pelo juiz automatizado, com rubrica exploratória.

</div>

</div>

<div class="callout">

**28 de 32 itens**

O registro sinalizou alto risco de mistura de autores nos trechos recuperados. É um alerta para inspeção, não confirmação de erro em todas as respostas.

</div>

</div>

<div class="source">Configuração registrada: text-embedding-3-small e gpt-5-nano; o mesmo gpt-5-nano atuou como gerador e juiz.</div>

---

<!-- 1:10 -->
<!-- _class: compact -->

# Alcance e limites dos resultados

<div class="columns" style="--columns: 3;">

<div class="callout">

**A nota não mede recuperação**

Foi produzida por uma rubrica exploratória e não constitui avaliação humana independente.

</div>

<div class="callout">

**Reprodução limitada**

Dois enunciados diferem da bateria atualmente preservada; temperatura, top-p e limite de tokens não estão registrados.

</div>

<div class="callout">

**Experimento principal pendente**

Não há conjunto de referência validado, comparação controlada entre recuperadores nem avaliação humana independente. H1–H3 continuam em aberto.

</div>

</div>

<blockquote>A execução demonstra viabilidade do fluxo, mas não permite concluir sobre desempenho ou qualidade geral das respostas.</blockquote>

---

<!-- 1:00 -->
<!-- _class: compact -->

# Próximas etapas

1. Revisar a bateria, confirmar respondibilidade e validar documentos e trechos de referência.
2. Fixar segmentação e configurações do sistema; registrar modelos e parâmetros.
3. Comparar BM25, recuperação vetorial e híbrida sob condições equivalentes.
4. Aplicar a rubrica principal e obter julgamentos humanos independentes.
5. Analisar métricas, categorias, divergências e casos críticos; então avaliar H1–H3.

<div class="callout">

**Critério transversal**

Preservar a rastreabilidade entre pergunta, evidência recuperada, resposta e julgamento.

</div>

---

<!-- 0:50 -->
<!-- _class: compact -->

# Contribuição esperada e discussão

<div class="columns">

<div class="callout">

**Contribuição esperada**

Protocolo que articula recuperação, geração, verificabilidade das fontes, avaliação humana, julgamento automatizado e análise qualitativa em um caso legislativo brasileiro.

</div>

<div class="callout">

**Questões para a banca**

- A operacionalização das hipóteses responde à pergunta de pesquisa?
- O conjunto de referência proposto sustenta a comparação dos recuperadores?
- A rubrica contempla as dimensões relevantes para este caso?

</div>

</div>

---

<!-- Referências para consulta; fora do tempo de exposição. -->
<!-- _class: compact -->

# Referências essenciais

<div class="tiny">

- BANDEIRA, C. L.; BERNARDES, C. B. Information vs Engagement in Parliamentary Websites. *Revista de Sociologia e Política*, 2016.
- ES, S. et al. Ragas: Automated Evaluation of Retrieval Augmented Generation. 2023.
- HEVNER, A. R. et al. Design Science in Information Systems Research. *MIS Quarterly*, 2004.
- LEWIS, P. et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *NeurIPS*, 2020.
- MANNING, C. D.; RAGHAVAN, P.; SCHÜTZE, H. *Introduction to Information Retrieval*. 2008.
- SAAD-FALCON, J. et al. ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems. *NAACL*, 2024.
- NIU, C. et al. RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models. *ACL*, 2024.

</div>
