# Análise Estrutural da Rede Viária de Itajá/RN

**Disciplina:** DCA3702 — Estrutura de Dados II
**Trabalho Prático — Unidade 2**
**Tema:** Hubs e Core Decomposition em Redes Urbanas Reais

---

## Região Analisada

**Itajá, Rio Grande do Norte, Brazil** — município pequeno do Vale do Açu (~3.700 hab.).
Porte compacto: processamento eficiente e visualizações claras sem perder riqueza estrutural.
A análise usa a rede **`drive`** (infraestrutura viária para veículos), extraída do OpenStreetMap.

## Vídeo de Apresentação

- **Loom:** _[https://www.loom.com/share/e100c1eded1749629b6ff6e77e2bd751](https://www.loom.com/share/e100c1eded1749629b6ff6e77e2bd751)_

## Objetivos

Identificar os elementos estruturais mais importantes da malha viária: hubs por grau,
pontes por betweenness e o miolo denso da rede via k-core decomposition.

## Metodologia

1. **Construção do grafo (OSMnx):** rede `drive` de Itajá; nós = interseções,
   arestas = segmentos de rua; convertida para não-direcionada e simplificada
   (remoção de self-loops e nós isolados). Atributos geográficos (`x`/`y`) preservados.
2. **Métricas (NetworkX):** grau e distribuição de grau, hubs (top por grau),
   betweenness, closeness, core number e análise de k-core / main core.
3. **Exportação para Gephi:** grafo simples com métricas anexadas como atributos,
   sanitizado para GraphML (`outputs/gephi/rede_urbana_itaja.graphml`).
4. **Visualização complementar (GeoPandas + Folium):** seção pós-conclusão com
   mapas geográficos da rede drive coloridos por betweenness e k-core, incluindo
   mapa interativo HTML.

## Métricas Calculadas

Grau · distribuição de grau · hubs (top 10 por grau) · betweenness centrality ·
closeness centrality · core number · k-core / main core.

## Visualizações

- **Mapa interativo de hubs:** `outputs/figures/top_hubs_drive.html` (Folium —
  top 10 hubs por grau, com popup de `node_id`/grau).
- **GeoPandas:** `outputs/figures/betweenness_map.png`, `kcore_map.png`,
  mapa interativo `mapa_drive_betweenness.html`.
- **Gephi (obrigatórias):** Geo Layout e ForceAtlas2, com tamanho ∝ grau,
  cor ∝ core number e destaque de betweenness; filtros de top 10% por grau e
  k-core ≥ k. Passo a passo em [`docs/gephi_guide.md`](docs/gephi_guide.md).
  Capturas de tela em `outputs/figures/`.

## Questões Analíticas

As 7 questões obrigatórias são respondidas diretamente no `notebook.ipynb`
(seções **Q1** a **Q7**), com código de suporte e interpretação crítica.

## Como Executar

Gerenciado com [uv](https://docs.astral.sh/uv/):

```bash
uv sync                                  # cria o ambiente a partir de pyproject.toml/uv.lock
uv run jupyter notebook notebook.ipynb   # executar todas as células
```

O notebook é autocontido e gera as métricas, figuras e o `.graphml` em `outputs/`.

## Estrutura do Repositório

```
.
├── notebook.ipynb        # Análise completa (drive) + seção GeoPandas/Folium
├── pyproject.toml        # Dependências (uv)
├── uv.lock
└── outputs/
    ├── figures/          # Figuras Python + capturas do Gephi
    ├── gephi/            # rede_urbana_itaja.graphml
    └── analysis/         # tabelas/resultados auxiliares
```

## Tecnologias

Python 3.12+ · OSMnx · NetworkX · Matplotlib · Pandas/NumPy · SciPy ·
GeoPandas · Folium · Gephi

## Referências

- Boeing, G. (2017). OSMnx: New methods for acquiring, constructing, analyzing,
  and visualizing complex street networks. _Computers, Environment and Urban Systems_, 65, 126-139.
- Hagberg, A., Swart, P., & S Chult, D. (2008). Exploring network structure,
  dynamics, and function using NetworkX. _Proc. 7th Python in Science Conf._, 11-15.
