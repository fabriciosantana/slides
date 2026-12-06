---
marp: true
theme: unb
paginate: true
html: true
footer: <span>Redes Neurais e Aprendizado Profundo</span><span>Legal-QAFD-RAG</span><span>UnB · 2026/2</span><span>Fabricio Fernandes Santana</span>
---

<!-- 0:20 | abertura -->
<!-- _class: title -->
<!-- _paginate: false -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

## Projeto Individual 2 · RNAP · Universidade de Brasília

# Legal-QAFD-RAG

<div class="subtitle">
Recuperação jurídica com contexto temporal e normativo: uma extensão para considerar a data da consulta e relações entre leis e regulamentos.
</div>

<div class="title-meta">
Fabricio Fernandes Santana<br>
Programa de Pós-Graduação em Informática<br>
Dezembro de 2026
</div>

---

<!-- 1:20 | motivação, lacuna e proposta -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Problema e proposta

<div class="columns small" style="--columns: 2;">

<div class="callout">

**QAFD-RAG**

Pondera arestas pela afinidade entre nós e consulta; a difusão percorre o grafo para recuperar evidências que possam sustentar uma resposta.

</div>

<div class="callout">

**Desafio jurídico**

Pertinência temática não basta: a evidência precisa ser aplicável na data consultada e pode depender de dispositivos complementares em normas relacionadas.

</div>

</div>

<div class="callout small">

**Proposta — Legal-QAFD-RAG**

Acrescenta ao roteamento fatores de elegibilidade temporal e vínculos anotados entre leis e regulamentos. A hipótese é melhorar o Recall@5 e a acurácia de versão@5 frente ao QAFD-RAG sem ponderação jurídica.

</div>

<div class="source">Base: Zhou et al. (ICLR 2026); Yao et al. (AACL-IJCNLP 2026).</div>

---

<!-- 1:30 | dados e comparação -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Experimento

<div class="columns small" style="--columns: 3;">

<div class="callout tiny">

**Corpus e grafo**

29 unidades dispositivo-versão<br>
30 fragmentos<br>
251 nós · 845 arestas

</div>

<div class="callout tiny">

**Perguntas**

24 no total<br>
8 desenvolvimento · 16 teste<br>
14/16 de teste multi-hop<br>
5 famílias de teste

</div>

<div class="callout tiny">

**Escopo da avaliação**

Recuperação e montagem do contexto; sem geração final de respostas.

</div>

</div>

| Método | Configuração avaliada |
|:--|:--|
| **V** | Busca vetorial |
| **Q** | QAFD-RAG sem ponderação jurídica |
| **QF** | Filtragem temporal antes da difusão |
| **LTH** | Ponderação temporal e hierárquica proposta |

<div class="source">Métricas principais: Recall@5 e acurácia de versão@5; macro-médias com peso igual entre famílias.</div>

---

<!-- 1:50 | resultados e conclusão -->
<!-- _class: compact -->

<span class="unb-mark" role="img" aria-label="Marca da Universidade de Brasília"></span>

# Resultados e interpretação

<img class="figure" src="../images/legal-qafd-rag/metricas-teste.png" alt="Recall@5, acurácia de versão@5 e contaminação temporal para V, Q, QF e LTH" style="max-height: 310px; margin: 0 auto 12px;">

<div class="columns tiny" style="--columns: 3;">

<div class="callout">

**LTH vs. Q**

+2,50 p.p. em Recall@5<br>+5,00 p.p. em versão@5<br>Contaminação: 15% → 1%

</div>

<div class="callout">

**LTH vs. QF**

QF foi melhor nos dois desfechos principais e teve contaminação nula.

</div>

<div class="callout">

**Limites**

Ganhos principais em uma consulta; difusão não convergiu em 5.000 iterações; hierarquia não foi isolada.

</div>

</div>

**Conclusão:** há sinal de benefício sobre Q neste corpus, mas não evidência de superioridade sobre a filtragem temporal nem de benefício hierárquico isolado.

<div class="source">Resultados descritivos em 16 perguntas de teste; não houve geração de respostas nem inferência de superioridade geral.</div>
