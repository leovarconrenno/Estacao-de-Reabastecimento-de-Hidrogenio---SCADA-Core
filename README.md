[JOAO PEDRO](mailto:d2022005016@unifei.edu.br) &bull;
[MARCELO CANDELARIA](mailto:d2023010164@unifei.edu.br) &bull;
[LUCA AUGUSTO](mailto:d2024004671@unifei.edu.br) &bull;
[LEO VARGAS](mailto:d2024006120@unifei.edu.br)

# <img src="assets/images/hydrogen.gif" height="32px" />  Estação de Reabastecimento de Hidrogênio <img src="assets/images/hydrogen.gif" height="32px" />

[SITE](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/) &bull;
[SLIDE I](assets/slide/Estacao_H2_SCADA_Core.pdf) &bull;
[SLIDE II](assets/slide/Etapa02_Grafos_SCADA_H2.pdf) &bull;
[SLIDE III](assets/slide/Etapa03_Arvores_SCADA_H2.pdf) &bull;
[SIMULADOR RELAÇÕES (ETAPA 04)](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/etapa-04-relacoes/)

## INTRODUÇÂO

Este projeto consiste no desenvolvimento de um sistema **SCADA** ([Supervisory Control and Data Acquisition](https://en.wikipedia.org/wiki/SCADA)) para supervisão e controle de uma planta industrial. O sistema será responsável por centralizar as informações provenientes dos dispositivos de campo, monitorar as principais variáveis do processo, controlar equipamentos e válvulas e fornecer ao operador uma visão integrada do estado da planta.

Como aplicação para o sistema, foi definida uma estação de reabastecimento de hidrogênio ([H₂](https://pt.wikipedia.org/wiki/Hidrog%C3%A9nio)) destinada ao abastecimento de veículos movidos a célula de combustível. A planta envolve etapas de armazenamento, condicionamento, pressurização e transferência de hidrogênio, além de diferentes equipamentos, sensores e dispositivos voltados à segurança da operação.

O **SCADA** será desenvolvido para simular e supervisionar o ciclo operacional da estação, desde a preparação para o abastecimento até sua finalização. Durante a simulação, o sistema deverá representar o estado dos equipamentos e das principais variáveis do processo, permitindo acompanhar a sequência de operação e a atuação dos dispositivos de controle. O sistema também deverá tratar situações anormais por meio de alarmes, intertravamentos e procedimentos de segurança, reproduzindo no ambiente de supervisão as diferentes condições que podem ocorrer durante a operação da planta.

## ETAPA 03 — ESTRUTURAS EM ÁRVORE NO SCADA-CORE

* 📄 **Apresentação em PDF (Slide III):** [Etapa03_Arvores_SCADA_H2.pdf](assets/slide/Etapa03_Arvores_SCADA_H2.pdf)
* 🎞️ **Apresentação Interativa (Reveal.js):** [Etapa03_Arvores_SCADA_H2.html](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/assets/slide/Etapa03_Arvores_SCADA_H2.html)
* 📡 **Sala Interativa ao Vivo (WebRTC):** [Etapa03_Sala_WebRTC.html](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/assets/slide/Etapa03_Sala_WebRTC.html)

### Tópicos da Etapa 03
1. **Topologia Mínima e Redes Industriais:** Otimização de leitos de tubulação/cabos via **Kruskal e Prim (MST 66 m)** e resiliência Ethernet L2 com **RSTP (IEEE 802.1w)**.
2. **Compressão, Segurança e Historiadores:** Telemetria *lossless* com **Árvore de Huffman (-76,3% de banda)**, intertravamento SIS **BDT O(1)**, indexação temporal **AVL O(log N)** e detecção de anomalias 4D por **KD-Tree**.
3. **Verificação Formal e Controle Reativo:** Prova formal com **Redes de Petri / Karp-Miller ($\omega$)**, planejamento seguro SAE J2601 via **Kinodynamic RRT** e orquestração por **Behavior Trees**.
4. **Diagnóstico Automático e Integração:** Classificação auditável (**ID3, C4.5 e CART**) e simulador integrado **`SCADACoreModulo3`**.

## ETAPA 04 — SIMULADOR GRÁFICO DE RELAÇÕES DA PLANTA (MÓDULO 4)

* 🔗 **Simulador Interativo (GitHub Pages):** [etapa-04-relacoes/index.html](https://leovarconrenno.github.io/Estacao-de-Reabastecimento-de-Hidrogenio---SCADA-Core/etapa-04-relacoes/)

### Como o Simulador Funciona

O simulador modela a **Estação de Reabastecimento de Hidrogênio (SCADA Core)** como uma relação binária $R \subseteq V \times V$ sobre um dígrafo interativo:
* **Vértices ($V$):** representam máquinas, tanques, válvulas, sensores e estados da planta (ex.: `SUP-100`, `TK-101/102/103`, `XV-104`, `HEX-201`, `DISP-300`, `VEIC-300`).
* **Arestas direcionadas ($R$):** representam tubulações de hidrogênio, fluxos de processo, intertravamentos ou precedências operacionais entre dois elementos $(u, v)$.

#### 1. Modos de Operação e Edição Dinâmica
* **5 Cenários Prontos (Menu Superior):** permite alternar entre *1. Topologia P&ID Real (Tubulações H₂)*, *2. Ordem Parcial (Precedência & Intertravamento)*, *3. Ordem Total (Sequência SAE J2601)*, *4. Relação Simétrica (Equalização Bidirecional)* e *5. Planta Limpa (Construir do Zero)*.
* **Barra de Ferramentas do Grafo:**
  * **Selecionar / Mover:** arraste qualquer vértice livremente e clique em nós ou arestas para abrir seus detalhes no **Inspetor**.
  * **Inserir Vértice no Clique:** clique diretamente na área do grafo para criar um novo equipamento/estado naquela posição.
  * **Conectar Aresta:** clique no vértice de origem $u$ e depois no destino $v$ para criar a ligação $u \rightarrow v$.
  * **Excluir:** remove qualquer vértice ou aresta clicada (também via tecla `Delete`).
* **Painel Esquerdo (Formulários e Atalhos):**
  * **Novo Vértice:** cadastro por Tag/ID, Setor/Tipo e Descrição, além de botões de atalho com tags reais da HRS (`+XV-101`, `+XV-201`, `+M-201`, `+XV-301`, `+BV-301`, `+COM-301`, `+PSV-101`, `+ESD-01`).
  * **Nova Aresta:** seleção de origem e destino, rótulo da tubulação/transição, opção **Criar par bidirecional ($u \rightarrow v$ e $v \rightarrow u$)** e botão **`↻ Auto-laço (u→u)`**.
* **Persistência e Extras:** o estado é salvo automaticamente no navegador (`localStorage`), com opções de **Ajustar Zoom**, exportar em **JSON**, **Resetar** o cenário e abrir o **🎮 Mini-Jogo Retro** da planta.

#### 2. Verificação Matemática e Classificação em Tempo Real (Painel Direito)
A cada vértice ou aresta adicionada/removida, o motor de análise recalcula instantaneamente:
1. **Reflexiva** — verifica se todo vértice possui auto-laço $(x, x) \in R$.
2. **Simétrica** — verifica se toda ligação $(x, y) \in R$ possui o retorno $(y, x) \in R$.
3. **Antissimétrica** — verifica se, para $x \neq y$, nunca existem $(x, y)$ e $(y, x)$ ao mesmo tempo.
4. **Transitiva** — verifica se $(x, y) \in R$ e $(y, z) \in R$ implicam $(x, z) \in R$.

Quando uma propriedade falha, o simulador lista exatamente **quais pares faltam ou violam** a regra e oferece botões de **fecho automático** (*Completar* reflexividade e *Fecho* simétrico/transitivo). Com base nessas 4 propriedades, classifica automaticamente:
* **Ordem Parcial:** quando a relação é **Reflexiva + Antissimétrica + Transitiva**.
* **Ordem Total:** quando é **Ordem Parcial** e todos os pares distintos $(u, v)$ são comparáveis ($(u, v) \in R$ ou $(v, u) \in R$).
* **Relação de Equivalência (Bônus):** quando é **Reflexiva + Simétrica + Transitiva**.

Além disso, a aba **Matriz / Pares** exibe a matriz de adjacência interativa (onde cada célula alterna $(u, v)$ com um clique) e o conjunto explícito de pares ordenados de $R$.

<sub>Last updated by Github Actions on 01 Sep, 2026.</sub>
