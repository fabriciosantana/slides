---
marp: true
theme: unb
paginate: true
html: true
---

<!-- capa -->
<!-- _class: title -->
<!-- _paginate: false -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

## Programa de Pós-Graduação em Informática - PPGI

<div class="subtitle">

**Legal-QAFD-RAG: Recuperação jurídica com contexto temporal e normativo**

</div>

<div class="title-meta">
Disciplina: Redes Neurais e Aprendizado Profundo<br>
Aluno: Fabricio Fernandes Santana<br>
Professor: Dibio Leandro Borges<br>
2026/2
</div>

---

<!-- 0:20 | contexto -->
<!-- _class: compact -->
<!-- _paginate: false -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Contexto

<div class="columns small" style="--columns: 3;">

<div class="callout">

**Grandes modelos de linguagem** (LLMs)

- podem gerar informações incorretas e refletir conhecimento desatualizado

</div>

<div class="callout">

**Geração aumentada por recuperação** (RAG)

- recupera trechos de um corpus externo e fornece como contexto ao modelo

</div>

<div class="callout">

**Abordagens RAG baseadas em grafos** (GraphRAG):

- organiza um grafo que permite explorar conexões entre evidências

</div>

</div>

<br>

**Paper apresentado no ICLR 2026**

<div class="callout">

- **_Query-Aware Flow Diffusion For Graph-Based RAG With Retrieval Guarantees_**: QAFD-RAG

busca melhorar a recuperação, especialmente em perguntas multi-hop, ao utilizar a consulta para adaptar os pesos das arestas e orientar a difusão de fluxo em direção a subgrafos mais relevantes
</div>

<div class="source">GAO et al., 2024; LEWIS et al., 2020; TANG; YANG, 2024; XIANG et al., 2026 (<b>ICLR 2026</b>); ZHOU et al., 2026 (<b>ICLR 2026</b>).</div>

---

<!-- 1:20 | motivação, lacuna e proposta -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Problema e proposta

<div class="callout">

**Domínio jurídico**

- pertinência temática das evidências não assegura sua aplicabilidade à data consultada
- vigência de normas e relações hieráquicas entre normas devem ser considerados
- QAFD-RAG não considera essas dimensões na ponderação e difusão de fluxo do grafo

</div>

<br>

<div class="callout">

**Proposta: Legal-QAFD-RAG**

- integrar informações temporais e relações normativas aos pesos das que orientam a difusão
- <b>hipótese:</b> melhorar _recall_ e acurárica dos trechos recuperados frente ao QAFD-RAG sem ponderação jurídica


</div>

</div>

<div class="source">Base: Zhou et al. (ICLR 2026); Yao et al. (AACL-IJCNLP 2026).</div>

---

<!-- 1:30 | dados e comparação -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Experimento

<div class="columns small" style="--columns: 3;">

<div class="callout">

**Corpus e grafo**

- 29 unidades dispositivo-versão
- 30 fragmentos
- 251 nós e 845 arestas

</div>

<div class="callout">

**Perguntas**

- 24 no total
- 8 de desenvolvimento e 16 de teste
- 14/16 de teste multi-hop

</div>

<div class="callout">

**Escopo da avaliação**

- recuperação e montagem do contexto
- sem geração final de respostas.

</div>

</div>

<br>

<div class="columns small" style="--columns: 2;">

<div>

**Método**
- V: Busca vetorial
- Q: QAFD-RAG sem ponderação jurídica
- QF: Filtragem temporal antes da difusão
- LTH: Ponderação temporal e hierárquica proposta

</div>

<div>

**Métricas**
- **_recall_**: mede quanto do suporte esperado aparece entre os cinco primeiros resultados
- **acurácia de versão**: mede o quanto a recuperação acerta a versão do dispositivo normativo
- **contaminação temporal**: mede a proporção dos dispositivos-versão recuperados que são incompatíveis


</div>

</div>

---

<!-- 1:50 | resultados e conclusão -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Resultados e conslusão

<img class="figure" src="images/metricas-teste.png" alt="Recall@5, acurácia de versão@5 e contaminação temporal para V, Q, QF e LTH" style="max-height: 310px; margin: 0 auto 12px;">

**Conclusão:** No corpus avaliado, o Legal-QAFD-RAG melhorou Recall@5 e acurácia de versão@5 em relação a Q, mas não superou QF; os ganhos concentraram-se em uma consulta, e a não convergência da difusão e a ausência de avaliação de respostas geradas limitam as conclusões à recuperação.

---

<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Principais referências

<div class="small">

- ZHOU, Z. et al. Query-aware flow diffusion for graph-based RAG with retrieval guarantees. In: VONDRICK, C. et al. (Ed.). International Conference on Learning Representations. [s.n.], 2026. v. 2026, p. 53808–53845. Disponível em: <https://proceedings.iclr.cc/paper_files/paper/2026/file/584f32ccf76d73b85fa2053e795df697-Paper-Conference.pdf>.
- XIANG, Z. et al. When to use graphs in RAG: A comprehensive analysis for graph retrieval-augmented generation. In: VONDRICK, C. et al. (Ed.). International Conference on Learning Representations. [s.n.], 2026. v. 2026, p. 66145–66178. Disponível em: <https://proceedings.iclr.cc/paper_files/paper/2026/file/6c9e01d6cefbbf4cdd265032550e767f-Paper-Conference.pdf>.
- YAO, Y. et al. When the correct law still fails: A diagnostic benchmark for law-in-force retrieval in versioned legal RAG. In: ZHANG, Y. et al. (Ed.). Proceedings of the 15th International Joint Conference on Natural Language Processing and the 5th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics (Volume 1: Long Papers). Hengqin, China: Association for Computational Linguistics, 2026. p. 879–893. Disponível em: <https://aclanthology.org/2026.aacl-long.42/>. Acesso em: 5 dez. 2026.
- TANG, Y.; YANG, Y. MultiHop-RAG: Benchmarking retrieval-augmented generation for multi-hop queries. In: Conference on Language Modeling. [s.n.], 2024. Disponível em: <https://proceedings.colm.cc/paper_files/paper/2024/hash/906419cd502575b617cc489a1a696a67-Abstract-Conference.html>. Acesso em: 6 dez. 2026.

</div>
