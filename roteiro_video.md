# Roteiro do Vídeo — Análise Estrutural da Rede Viária de Itajá/RN

> Ordem das falas alinhada **célula a célula** ao `notebook.ipynb`.

---

## 0. Abertura — (0:00–0:45)

**Tela:** célula 0 (título / "Justificativa da região").

> _"Olá, eu sou o Eugênio. Este é o trabalho da Unidade 2 de Estrutura de Dados
> II: análise estrutural de uma rede viária real, com foco em hubs e core
> decomposition, usando OSMnx, NetworkX e Gephi."_
>
> _"O trabalho foi feito individualmente: coleta dos dados, cálculo das métricas,
> exportação para o Gephi e interpretação dos resultados."_
>
> _"A região escolhida foi Itajá, no Rio Grande do Norte — um município pequeno
> do Vale do Açu. O tamanho reduzido é proposital: permite calcular betweenness
> e closeness exatas, sem aproximação, e gerar visualizações legíveis no Gephi."_

---

## 1. Setup — (0:45–1:15)

**Tela:** células 1–3 (instalação e imports).

> _"Começo pelo setup: instalo as dependências e fixo o diretório de saída na
> raiz do repositório com `Path.cwd()` — assim o notebook roda igual localmente
> e no Google Colab. Aqui também importo OSMnx, NetworkX, pandas, scipy e
> folium, e imprimo as versões para registro."_

---

## 2. Etapa 1 — Construção do grafo — (1:15–3:00)

**Tela:** célula 4 (texto da Etapa 1), célula 5 (download) e célula 6 (plot).

> _"Etapa 1: na célula 5 baixo a malha viária do OpenStreetMap com OSMnx,
> usando `network_type='drive'` — só vias transitáveis por carro."_
>
> _"O OSMnx devolve um multigrafo direcionado com 450 nós e 1121 arestas
> direcionadas. Os atributos geográficos `x` e `y` de cada nó são preservados
> em todo o pipeline, porque o Geo Layout do Gephi vai precisar deles depois."_
>
> _"A célula 6 plota essa rede crua: já dá pra ver o núcleo urbano denso e os
> braços que seguem as rodovias."_

---

## 3. Preparação do grafo — (3:00–4:00)

**Tela:** célula 7 (texto) e célula 8 (conversão / componentes).

> _"Etapa 2 começa com a preparação. Betweenness, closeness e core number não
> suportam multigrafo nem direção. Então faço três passos na célula 8:"_
>
> _"Converto para não-direcionado com `to_undirected`; colapso arestas paralelas
> com `nx.Graph`; e removo o único self-loop, que inflaria o grau e é proibido
> no cálculo de core number."_
>
> _"O resultado é um grafo simples com 450 nós e 589 arestas, e — importante —
> uma única componente conexa: a rede toda está ligada."_

---

## 4. Grau e distribuição — (4:00–5:15)

**Tela:** células 9–10 (grau) e células 11–12 (distribuição).

> _"Célula 10: o grau dos nós. O primeiro achado já é forte — grau médio 2,6,
> mínimo 1, máximo 4 e mediana 3. Quase toda interseção liga 3 ruas: a malha é
> localmente muito homogênea."_
>
> _"Na célula 12, a distribuição de grau, em escala linear e log-log: nada de
> cauda longa, os graus se concentram entre 2 e 4 — coerente com urbanismo em
> quadras retangulares."_

---

## 5. Hubs por grau — (5:15–6:15)

**Tela:** célula 13 (texto) e célula 14 (tabela + mapa Folium dos top 10).

> _"Célula 14: identificação dos 10 hubs por grau. A tabela traz os valores
> exatos, e o mapa interativo Folium destaca cada hub numerado por ranking —
> clicando aparece o id do nó e o grau."_
>
> _"Quase todos os hubs estão concentrados no núcleo urbano: são os cruzamentos
> em cruz, de grau 4, das ruas centrais."_

---

## 6. Betweenness e closeness — (6:15–7:30)

**Tela:** células 15–16 (betweenness) e células 17–18 (closeness).

> _"Célula 16: betweenness — a fração de caminhos mínimos que passa por cada nó.
> Conta outra história: o valor máximo é cerca de 0,235 e cai rápido. Poucos
> nós concentram quase todo o fluxo; são pontes estruturais."_
>
> _"Célula 18: closeness, com `wf_improved=True`. Marca a centralidade
> funcional — os nós dos quais é rápido alcançar o resto da rede."_

---

## 7. Core number e k-core — (7:30–8:45)

**Tela:** células 19–20 (core number) e células 21–22 (k-core / shells).

> _"Célula 20: core number. O máximo é k igual a 2 — o 2-core é o miolo mais
> conectado, com 339 dos 450 nós."_
>
> _"Célula 22: extraio o subgrafo do 2-core e olho a decomposição em shells.
> Os outros 111 nós ficam só no 1-core: são as pontas e becos da periferia. Um
> max-core baixo é típico de cidade pequena, sem hierarquia viária complexa."_
>
> _"A célula 24 consolida tudo numa tabela única — grau, betweenness, closeness,
> core e coordenadas por nó — que alimenta as questões a seguir."_

---

## 8. Questões Q1–Q3 — (8:45–10:30)

**Tela:** células 26–28 (Q1), 29–31 (Q2) e 32–34 (Q3).

> _"Q1, célula 27: a correlação de Spearman entre grau e betweenness é 0,68 —
> moderada a forte. Mas a interseção entre o top-10 por grau e o top-10 por
> betweenness é ZERO: nenhum nó em comum. Os cruzamentos com mais ruas NÃO são
> por onde mais passa o fluxo."_
>
> _"Q2, célula 30: todos os top-10 por grau e por betweenness estão dentro do
> 2-core. Mas isso é condição necessária, não suficiente — o 2-core engloba 75%
> da rede; pertencer a ele só significa estar no esqueleto principal."_
>
> _"Q3, célula 33: filtro nós de grau baixo com betweenness alta. São as pontes
> estruturais — grau 2 ou 3, mas em uma fração desproporcional dos caminhos
> mínimos. O grau, sendo local, não consegue detectá-los."_

---

## 9. Q4 — Geográfica vs estrutural (Gephi) — (10:30–11:30)

**Tela:** célula 35 (texto Q4) + Gephi com Geo Layout e ForceAtlas2 lado a lado.

> _"Q4, célula 35: aqui entra o Gephi. À esquerda, o Geo Layout com as
> coordenadas reais `x`/`y` — reproduz a forma da cidade. À direita, o
> ForceAtlas2, que ignora a geografia e revela a topologia."_
>
> _"Em ambos: tamanho do nó por grau, cor por core number, destaque para os de
> maior betweenness. O ForceAtlas2 deixa claro o padrão núcleo-periferia. A
> geográfica responde *onde*; a estrutural responde *como se relacionam*."_

---

## 10. Q5 e Q6 — Pontos críticos e concentração — (11:30–12:30)

**Tela:** células 36–38 (Q5) e células 39–41 (Q6 / Gini).

> _"Q5, célula 37: os 5 nós de maior betweenness. Geograficamente são os
> cruzamentos da via principal com as saídas para a BR — gargalos naturais:
> qualquer bloqueio neles penaliza boa parte da malha."_
>
> _"Q6, célula 40, os índices de Gini: o Gini do grau é 0,16 — bem distribuído;
> o Gini da betweenness é 0,65 — altamente concentrado. Essa é a mensagem
> central: Itajá é homogênea em conexões locais, mas concentrada em importância
> estrutural."_

---

## 11. Q7, exportação e conclusão — (12:30–13:15)

**Tela:** célula 42 (Q7), células 43–45 (exportação Gephi) e célula 46 (Conclusão).

> _"Q7, célula 42: os números batem com o mapa real — 450 nós, grau máximo 4,
> max-core 2, sem subcentros densos. Os resultados fazem sentido para a região."_
>
> _"Células 43 a 45: anexo as métricas como atributos dos nós, limpo o que o
> GraphML não aceita e exporto o `rede_urbana_itaja.graphml` — o arquivo que
> abri no Gephi."_
>
> _"Conclusão, célula 46: grau e betweenness medem coisas diferentes e em Itajá
> nem se sobrepõem no topo; o k-core captura o miolo central. Recomendação
> prática para a prefeitura: criar redundância viária nos 5 nós da Q5 aumenta
> muito a resiliência da rede."_

---

## 12. Visualização complementar — (13:15–13:45)

**Tela:** células 47–52 (`betweenness_map.png` e mapa Folium da rede drive).

> _"Por fim, a seção complementar, células 47 a 52: reaproveito o grafo e as
> métricas já calculadas — sem novo download nem recomputar betweenness — para
> gerar com GeoPandas e Folium os mapas da rede drive coloridos por betweenness
> e por k-core. No mapa de betweenness o calor se concentra num eixo central: é
> a espinha dorsal da cidade. Obrigado!"_

---

### Checklist antes de gravar

- [ ] Notebook já executado e visível (saídas aparecendo), rolando na ordem das células.
- [ ] Gephi aberto com Geo Layout, ForceAtlas2 e os 2 filtros (top 10% por grau e subgrafo do 2-core).
- [ ] Mapa `outputs/figures/top_hubs_drive.html` aberto no navegador.
- [ ] Cronometrar: alvo 13 min, teto 15 min.
- [ ] Após gravar: colar o link do Loom no `README.md` (seção "Vídeo de Apresentação").
