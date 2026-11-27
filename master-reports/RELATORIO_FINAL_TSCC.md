---
title: "Relatório Final de Projeto — TSCC"
subtitle: "Time de Simulação de Comunicação e Co-simulação"
author:
  - "Laiza Edwigens Rocha Silva e Rafael dos Santos Moura"
  - "OpenTES"
date: "2026-10-22"
lang: "pt-BR"
toc: true
toc-title: "Sumário"
numbersections: true
documentclass: article
papersize: a4
fontsize: 10pt
linestretch: 1.5
mainfont: "EB Garamond"
sansfont: "DejaVu Sans"
monofont: "DejaVu Sans Mono"
colorlinks: true
linkcolor: blue
urlcolor: blue
citecolor: blue
geometry:
  - top=2.7cm
  - bottom=2.7cm
  - left=3.0cm
  - right=2.5cm
  - headsep=0.8cm
  - footskip=1.2cm
header-includes:
  - |
    \usepackage{booktabs}
  - |
    \usepackage{longtable}
  - |
    \usepackage{float}
  - |
    \usepackage{graphicx}
  - |
    \usepackage{caption}
  - |
    \usepackage{amsmath}
  - |
    \usepackage{amssymb}
  - |
    \usepackage{fancyhdr}
  - |
    \pagestyle{fancy}
    \fancyhf{}
    \lhead{OpenTES — TSCC}
    \rhead{\nouppercase{\leftmark}}
    \cfoot{\thepage}
pdf-engine: xelatex
---

# Sumário Executivo

O time TSCC desenvolveu, entre fevereiro e outubro de 2026, a plataforma IRIS, um software de co-simulação que acopla agentes PADE, o simulador de rede OMNeT++ e o orquestrador Mosaik, executados em três containers Docker e sincronizados em *lock-step* via ZeroMQ. O objetivo é substituir a hipótese de comunicação ideal entre agentes por uma rede com latência, jitter, roteamento multi-salto, perda, filas finitas e posição geográfica.
O ponto de partida era um bloqueio de infraestrutura onde o container do OMNeT++ não iniciava. Hoje a plataforma suporta topologias escaláveis até centenas de agentes, tecnologias de enlace atribuíveis por enlace ou por agente, telemetria de alta resolução e dashboards automáticos, tudo configurável por uma interface web (streamlit) ou pelo terminal.

# Introdução

## Contextualização

Sistemas ciberfísicos no domínio energético dependem da troca coordenada de informações entre controladores, agentes, sensores e simuladores especializados. Nesses sistemas a comunicação influencia diretamente a validade dos resultados: atrasos, perdas, jitter e saturação de canais podem alterar a dinâmica observada em estratégias distribuídas, como leilões de energia e coordenação de recursos energéticos distribuídos.

No projeto OpenTES, o TSCC é responsável pela simulação de comunicação e co-simulação, uma das quatro frentes do projeto, ao lado de modelagem econômica, rede elétrica e qualidade de energia. O código-fonte está em `grei-ufc/tscc-com-opentes`.

## Motivação

Em simulações de sistemas multiagentes é comum assumir mensagens instantâneas e sem perdas, no entanto, isso impede avaliar a robustez de uma estratégia sob infraestrutura real. A motivação do time foi tornar a rede uma variável experimental em que o pesquisador escolhe topologia, tecnologia de enlace e escala, e observa o efeito sobre o tráfego dos agentes. Há também uma motivação de engenharia: a necessidade de conectar ferramentas heterogêneas de forma reprodutível e operável por terceiros, o que levou à conteinerização e às interfaces de configuração.

## Justificativa

A camada de comunicação é o elo entre os demais times do OpenTES. Decisões tomadas nela condicionam como outros módulos serão acoplados. A revisão bibliográfica da equipe indicou ainda uma lacuna, o trabalho de referência na área, o COSIMA, não detalha a justificativa da estrutura de co-simulação, não compara desempenho entre topologias e não explica a conteinerização.

## Objetivos

### Objetivo geral

Construir e documentar uma plataforma de co-simulação PADE + OMNeT++ + Mosaik que represente, com fidelidade configurável, os efeitos de redes de comunicação heterogêneas sobre sistemas multiagentes em redes elétricas inteligentes.

### Objetivos específicos

1. Integrar PADE, Mosaik e OMNeT++ em containers separados, com sincronismo determinístico.
2. Modelar latência, jitter, perda de pacotes, congestionamento, roteamento multi-salto e efeito de distância, com perfis de tecnologia.
3. Suportar múltiplas topologias com escalabilidade dinâmica.
4. Prover telemetria e dashboards que permitam comparar tecnologias e topologias.
5. Facilitar o uso e a reprodução.
6. Revisar a literatura e produzir um artigo científico.

# Estado da Arte e Revisão Bibliográfica

A revisão concentrou-se na família de trabalhos do COSIMA, que acopla o Mosaik ao OMNeT++ para simular a infraestrutura de comunicação de sistemas de energia. O ponto de partida técnico da equipe foi reproduzir o exemplo do COSIMA em containers. A versão atual não depende do COSIMA, o acoplamento Mosaik–OMNeT++ foi reescrito sobre ZeroMQ, com criação dinâmica de nós a partir de um arquivo NED gerado em tempo de execução.

O artigo *cosima-mango: Investigating Multi-Agent System robustness through integrated communication simulation* foi revisado em detalhe, com foco na comparação entre os frameworks de SMA PADE e Mango. A Tabela 1 resume a comparação feita pela equipe.

| Critério | PADE | Mango |
|---|---|---|
| Foco | Redes elétricas inteligentes | Propósito geral |
| FIPA/AMS | Nativo | Implementação a cargo do usuário |
| Base assíncrona | Twisted | `asyncio` |
| Integração com Mosaik | Driver pronto (API 3.0+) | Orquestrador de tempo e *wrappers* a cargo do usuário |
| Logging | CSV nativo | A cargo do usuário |

Table: Comparação estrutural PADE × Mango (revisão do TSCC, jul./2026).

Em relação à literatura revisada, o diferencial do trabalho do TSCC é: (i) uso de uma versão atualizada do PADE; (ii) conteinerização documentada da co-simulação; (iii) comparação planejada entre topologias e tecnologias de enlace; e (iv) comunicação FIPA-ACL pura entre agentes, com a rede simulada invisível para a aplicação.

# Materiais e Métodos

O desenvolvimento foi incremental, com ciclos semanais de implementação, teste e relato em *short-reports*, em branches de trabalho (`main` e `development`).

## Ambiente e ferramentas

| Componente | Papel | Versão / observação |
|---|---|---|
| PADE | Agentes FIPA-ACL | `pade-agents`; Twisted 24.7.0 |
| Mosaik | Orquestração e tempo simulado | 3.6.0; `mosaik-api-v3` 3.0.14 |
| OMNeT++ | Simulação de rede | Imagem `omnetpp/omnetpp:u22.04-6.0` |
| ZeroMQ | Transporte Mosaik–OMNeT++ | `pyzmq` 27.1.0; `cppzmq` |
| `nlohmann/json` | Serialização no lado C++ | Pacote do Ubuntu 22.04 |
| Docker Compose | Orquestração de 3 containers (`pade`, `omnet_sim`, `mosaik_master`) | Namespace de rede compartilhado (`service:pade`) |
| Streamlit, Plotly, Matplotlib | Interface web, CLI, dashboards e suíte `pytest` | Pré-instalados nos Dockerfiles e validados em Python 3.12 |

Table: Ferramentas e versões utilizadas no repositório.

## Arquitetura

A Figura 1 apresenta a arquitetura. Os agentes PADE enviam mensagens com `send()`. Um interceptador sobrescreve esse método: mensagens da ontologia de simulação (`telemetria_rede` em estrela e malha, `malha_restrita` no anel) são serializadas em JSON (performativa, remetente, destinatários, conteúdo, ontologia, `conversation_id`) e acumuladas no atributo `val_out`, separadas por `|||`. Mensagens de controle do PADE seguem pelo caminho nativo. O Mosaik transfere `val_out` ao nó correspondente do OMNeT++ (`val_in`) e devolve as mensagens entregues ao agente no passo seguinte, com `time_shifted=True`, que quebra o ciclo de causalidade.

\begin{figure}[H]
\centering
\small
\begin{verbatim}
+----------+  val_out  +-----------+   STEP   +-----------+
| pade     |---------->| mosaik    |--------->| omnet_sim |
| agentes  |           | scenario  |   ZMQ    | Mosaik-   |
| FIPA-ACL |<----------| collector |  REQ/REP | Bridge +  |
| Twisted  |  val_in   | plots     |<---------| AgentNode |
+----------+           +-----+-----+          +-----------+
                             |
                   results.csv + dashboards
\end{verbatim}
\caption{Arquitetura da co-simulação: três containers integrados via namespace de rede compartilhado (\texttt{service:pade}), configurados por variáveis de ambiente (\texttt{TOPOLOGY}, \texttt{NUM\_PERIFERICOS}, \texttt{TIPOS\_REDE}, \texttt{RANDOM\_SEED}) definidas pela interface web ou pelo CLI.}
\end{figure}

O `MosaikBridge.cc` mantém um socket ZeroMQ `REP` bloqueante. A cada passo, o `omnet_wrapper.py` envia as entradas, o OMNeT++ avança um tick (`scheduleAt(simTime()+timeResolution)`) e responde com as saídas, o passo atual e a telemetria. Como cada lado espera a resposta do outro, o sincronismo é garantido por construção. Os containers `omnet_sim` e `mosaik_master` compartilham o namespace de rede do container `pade` (`network_mode: "service:pade"`), comunicando-se via loopback (`127.0.0.1`), o que assegura compatibilidade tanto em ambientes Docker locais quanto em ambientes em nuvem como o GitHub Codespaces. O `scenario.py` lê `TOPOLOGY`, `NUM_PERIFERICOS`, `TIPOS_REDE` e `RANDOM_SEED`, sorteia as posições em uma área de 1000 × 1000 m (ou em círculo de raio 350 m no anel, ou ainda segundo a hierarquia nas topologias árvore e híbrida), persiste `posicoes.json`, `links.json` e `config.json`, gera o `DynamicNetwork.ned` e cria as entidades no Mosaik.

## Topologias e perfis de enlace

| Topologia | Agentes | Enlaces | Comportamento dos agentes |
|---|---|---|---|
| Estrela | 1 central + N periféricos | N | Central faz *broadcast*; periféricos respondem ao central |
| Anel | N *peers* (`NUM_PERIFERICOS`) | N (ciclo fechado) | Cada agente envia aos dois vizinhos |
| Árvore radial | Raiz + níveis definidos por `ARVORE_FANOUT` (padrão `3,2,4`: 34 nós) | Um por nó filho | Cada nó troca mensagens com pai e filhos; telemetria multi-salto até a raiz |
| Híbrida em camadas | CCO + `SUBESTACOES` × (1 + `CONCENTRADORES` × (1 + `MEDIDORES_CLUSTER`)) (padrão 3, 3, 5: 58 nós) | Anel de fibra, estrelas celulares e malha parcial RF Mesh | Heartbeat aos vizinhos diretos e telemetria multi-salto até o CCO |

Table: Topologias suportadas pela plataforma.
As topologias árvore e híbrida operam em nível hierárquico, comportamento típico de sistemas de distribuição e medição avançada. Na topologia árvore, a raiz se liga às subestações por fibra óptica, as subestações se ligam aos concentrados por enlace celular, e por fim, os concentradores se ligam aos medidores por PLC. Enquanto na topologia híbrida, o centro de controle se liga às subestações por uma anel de fibra, e cada subestação opera seus concentradores em uma representação estrela, enquanto os medidos de cada concentrador operam em uma representação de malha parcial, calculada por meio da vizinhança, em um raio de 60 metros.

| Perfil | Banda | Atraso | PER (canal) |
|---|---|---|---|
| Cabeada | 1 Gbps | 1 ms fixo | 0 |
| 5G | 500 Mbps | truncnormal(5 ms; 1 ms) | 0,001% |
| Wireless | 300 Mbps | truncnormal(2 ms; 0,5 ms) | 0,1% |
| 4G | 50 Mbps | truncnormal(35 ms; 8 ms) | 0,5% |
| 2G | 250 kbps | exponential(200 ms) | 15% |

Table: Perfis de enlace definidos em `Profiles.ned`. Os tipos são atribuídos ciclicamente aos enlaces ou, na interface, por agente.
| Perfil | Banda | Atraso | PER (canal) | Uso |
|---|---|---|---|---|
| Fibra (`Fibra`) | 1 Gbps | 0,05 ms | 0 | Backbone entre subestações e CCO |
| Celular 5G (`Celular5G`) | 200 Mbps | 10 ms | 0,1% | Backhaul subestação → concentrador |
| Celular 4G (`Celular4G`) | 50 Mbps | 50 ms | 0,5% | Idem |
| Celular 3G (`Celular3G`) | 2 Mbps | 150 ms | 1% | Idem |
| Celular 2G (`Celular2G`) | 100 kbps | 500 ms | 2% | Idem |
| RF Mesh (`RFMesh`) | 150 kbps | 20 ms | 3% | Malha parcial entre medidores (Wi-SUN / IEEE 802.15.4g) |
| PLC (`PLC`) | 100 kbps | 30 ms | 2% | Último trecho concentrador → medidor na árvore |

## Modelo de rede implementado no nó

O módulo `AgentNode.cc` implementa: (i) fila de transmissão por porta, limitada a 5 pacotes, com descarte do excedente; (ii) descarte no receptor tanto por erro de bit nativo do canal, regido pelo PER, quanto por atenuação espacial dependente de distância e tamanho; (iii) atraso adicional por distância e ruído de jitter sobre o atraso-base em canais `cDatarateChannel` e `cDelayChannel`; e (iv) roteamento estático por caminho mínimo, buscando em largura em número de saltos, com encaminhamento multi-salto e contador de pacotes passados `packets_forwarded`; e (v) telemetria por pacote, exportada em strings multiplexadas com `|||`. Em notação simplificada, com $d$ em metros e $S$ em bytes:

$$
P_{\text{drop,dist}} = \min\!\left(0{,}99;\ \frac{d}{100}\,0{,}015\,\max\!\left(1;\frac{S}{15000}\right)\right),
\qquad
L = d_{\text{canal}} + \frac{8S}{R} + 5\times10^{-5}\,d + \eta
$$

em que $R$ é a taxa do canal, $d_{\text{canal}}$ o atraso do perfil NED e $\eta$ um ruído de até 25% do atraso-base (aplicado quando este excede 1,5 ms). As métricas reportadas são latência fim a fim, jitter (diferença absoluta entre latências consecutivas por origem), razão de entrega $\text{PDR}=\text{recebidos}/\text{enviados}$, tamanho de payload e a **entrega por salto** é calculada como $(\text{rec}+\text{fwd})/(\text{rec}+\text{fwd}+\text{drop})$, uma vez que um pacote encaminhado também foi entregue ao nó intermediário, em consequência do contador de pacotes ser cumulativo por nó, e as tabelas se consolidarem no valor final de cada nó.

# Visão geral da plataforma IRIS
\begin{figure}[H]
\centering
\small
\begin{verbatim}
  menu-streamlit.py  /  menu.py
          | variáveis de ambiente (TOPOLOGY, TIPOS_REDE, ...)
          v
  docker compose up --build
          |
   +------+---------------+----------------------+
   v                      v                      v
 pade                 omnet_sim             mosaik_master
 pade_<topologia>.py  AgentNode.cc          scenario.py
 (agentes FIPA-ACL)   MosaikBridge.cc       omnet_wrapper.py
                      Profiles.ned          collector.py
   |                      |                      |
   +---- val_out / val_in via Mosaik <-> ZMQ ----+
                          |
   results.csv  posicoes.json  links.json  config.json
                          |
             plot_results_<topologia>.py
                          |
        grafico_trafego_*.svg  -->  aba Resultados
\end{verbatim}
\caption{Fluxo do software, da configuração do experimento à geração dos gráficos.}
\end{figure}

A plataforma opera em 3 camadas, que trocam dados entre si.
1. **Interface Streamlit:** organizada em duas abas, **configuração** e **resultados**, inicia a co-simulação de maneira dinâmica ao usuário.
2. **Agentes PADE:** trabalha ao espelhar em agentes, para cada topologia dentro da plataforma IRIS, um script para construir a vizinhança.
3. **Rede de comunicação e orquestrador da co-simulação:** OMNeT++ simula a física da rede e o MOsaik trabalha com o tempo simulado e a coleta dos resultados.

## Evolução do desenvolvimento
| Período | Marco principal |
|---|---|
| Fev.–mar. | Containers separados Mosaik e OMNeT++; correção de conflito de portas; co-simulação via ZeroMQ (`results.csv` com `data_out` 0 a 9); medição de latência e teste de escalabilidade |
| Abr. | Contador de passos e `time_resolution`; ciclo de realimentação `time_shifted`; modo híbrido (eventos não persistentes) no PADE; Mosaik 3.6.0; ciclo "ping-pong" bidirecional com latência $10\,\text{ms}+\text{bits}/\text{banda}$ |
| Mai. | Banda configurável, perda e jitter estocásticos; topologia estrela (`pade_star.py`); telemetria multiplexada; protótipo de CLI; estudo de parâmetros 5G e Wi-Fi |
| Mai.–jun. | Migração para FIPA nativo (`send()`/`react()`), com filas anti-sobrescrita; NED elástico; canais `DatarateChannel` heterogêneos; início do artigo |
| Jul. | Revisão bibliográfica; nós independentes com filas e rajadas (*bursts*); roteamento pelo campo `receivers`; 50+ agentes via variável de ambiente; perfis 4G/5G/2G |
| Ago. | Posicionamento geográfico e atraso/descarte por distância; dashboards refatorados; topologias malha e anel; menu e interface Streamlit |
| Set.–out. | Anel escalável; ícones SVG, tecnologia por agente, aba de resultados; consolidação do orquestrador `scenario.py`, rede compartilhada no Docker e suíte de validação automatizada (`pytest`) |
| Out.–nov. | Topologias árvore radial e híbrida em camadas; canais Fibra, Celular 2G a 5G, RF Mesh e PLC; roteamento estático multi-salto e telemetria ao nó central; atribuição de latência pelo último salto e correção dos contadores nos dashboards; propagação própria para meios guiados; saída dos gráficos em SVG, com cinco gráficos individuais do painel geral identificados pela topologia; seletor de tecnologia por agente restaurado na interface web;

Table: Cronologia sintética (detalhes nos *short-reports* semanais).

Dois problemas relevantes foram resolvidos ao longo da construção da plataforma: a **perda de mensagens por concorrência temporal** (resolvida com a fila delimitada por `|||` nos dois lados) e o **gargalo do canal ocupado** em rajadas (resolvido com filas reais `cPacketQueue` no C++ e descoberta automática da identidade do nó via `getName()`).

# Resultados e Discussão
## Contribuição da plataforma IRIS para o projeto OpenTES
- **Rede como variável experimental:** Os demais times do OpenTES (TSRE, TSDQ e TTESO) passam a ter um ambiente em que os algoritmos de mercado transativo podem ser avaliados sob uma perspectiva próxima da realidade, considerando latência, perda e roteamento. 
- **Topologias no domínio elétrico:** A árvore radial e a híbrida em camadas reproduzem a estrutura de subestações, concentradores e medidores, com as tecnologias de comunicação.
- **Escalabilidade/operação dinâmica:** A conteinerização e a interfaces de configuração tornam possível que outros pesquisadores apliquem a plataforma em trabalhos futuros e executem experimentos.

## Validação com experimentos e resultados
No intuito de demonstrar a abrangência e a fidelidade da plataforma IRIS, foram realizados 4 experimentos, com todas as tecnologias de enlace modeladas para a plataforma.
**1 Topologia Estrela** Nó central realizando broad cast para os periféricos;
**2 Topologia Anel Bidirecional** N agentes em um ciclo fechado cada um comunicando-se com seus vizinhos
**3 Topologia Árvore Radial** Hierarquia estrutural, raiz, subestações, concentradores e por fim medidores.
**4 Topologia híbrida** Centro de controle ligado às subestações, as subestações conectadas aos concentradores e estes aos medidores, com conexões híbridas.

As figuras reproduzem então os painéis gerados pela ferramenta ao término de cada co-simulação.

\begin{figure}[H]
\centering
\includegraphics[width=1\linewidth]{figures/tscc/visaogeral-arvore.svg}
\caption{Visão geral da topologia Árvore Radial, 3.202 mensagens injetadas, 2.404 pacotes encaminhados por roteamento, PDR 89.5% e latência média 102.5ms}
\label{fig:topologia-arvore}
\end{figure}

\begin{figure}[H]
\centering
\includegraphics[width=1\linewidth]{figures/tscc/painelgeral-anel.svg}
\caption{Visão geral da topologia Anel, 3.202 mensagens injetadas, 2.404 pacotes encaminhados por roteamento, PDR 89,5% e latência média 102,5ms}
\label{fig:topologia-anel}
\end{figure}

\begin{figure}[H]
\centering
\includegraphics[width=1\linewidth]{figures/tscc/visaogeral-hibrida.svg}
\caption{Visão geral da topologia Híbrida, 3.800 mensagens injetadas, PDR 96.3% e latência média 62.08ms}
\label{fig:topologia-hibrida}
\end{figure}


\begin{figure}[H]
\centering
\includegraphics[width=1\linewidth]{figures/tscc/painelgeral-estrela.svg}
\caption{Visão geral da topologia Híbrida, 17.842 mensagens injetadas, PDR 92.4% e latência média 108.55ms}
\label{fig:topologia-estrela}
\end{figure}

As figuras suportam as prospecções do time de Comunicação e Co-simulação para o projeto OpenTes. Uma vez que, os resultados demonstram a fidelidade dos parâmetros nos perfis de canal definidos no `profiles.ned`, com precisão nos indicadores de rede medidos. Além das perdas intrínsecas ao meio físico, nota-se também o transbordamento de buffer como um mecanismo de descarte independente do PER do canal, a título de exemplificação, na topologia Anel, o enlace cabeado registra PDR de 91.9%, mesmo que possua PER nativo nulo e atraso inferior ao limiar de ativação do jitter, e esse comportamento é explicado pela fila finita implementada, uma vez que quando múltiplos pacotes são injetados em um passo discreto para uma mesma porta de saída, os pacotes excedentes ao limite são descartados na origem, sob a perspectiva de um tráfego bidirecional como na Anel, nós com maior número de vizinhos ativos esgotam a capacidade fa fila, o que evidencia que a plataforma IRIS simula fenômenos de congestionamento local, o que frequentemente é omitido em modelos de comunicação ideal. 
Destarte, a análise comparativa entre as quatro topologias evidencia também o impacto da estrutura da arquitetura sobre o volume de tráfego, a latência e o jitter. A topologia estrela, por sua vez, gera o maior volume absoluto de mensagens e o maior percentil de latência, sendo um reflexo da concentração de tráfego em um nó central, em contrapartida a topologia anel, cuja a comunicação como anteriormente mencionada é direcionada à vizinhança imediata, entrega o melhor PDR global e a menor latência média, o que é justificado pela restrição de conectividade a qual mitiga a sobrecarga por nó. Já as arquiteturas hierárquicas, como a árvore e a híbrida, apresentam latências médias próximas entre si, apesar de divergirem em outras métricas, como P95, devido os distintos graus de heterogeneidade dos dados dos canais em cada nível.
O funcionamento do roteamento multi-salto por busca em largura (BFS), corrobora pelas métricas de encaminhamento observadas nas redes com estruturação hierárquica. Desse modo, a topologia Árvore, entregou ao final dessa co-simulação o registro de 2.404 pacotes encaminhados correspondendo a uma razão de 0.75 encaminhamentos por mensagem injetada, um valor consistente com trajetos de 2 a 3 saltos entre os medidores e o nó raiz, com isso, a mensuração do tráfego de trânsito, que é inexistente em ferramentos com canais de comunicação ideais, fornece subsídios essenciais para o dimensionamento de buffers e largura de banda em infraestruturas de medição reais.

# Conclusão
O presente artigo apresentou a plataforma IRIS, desenvolvida pelo time de comunicação e co-simulação do projeto OpenTes. A plataforma atua como um arcabouço de co-simulação reproduzível e que integra agentes PADE, o simulador de eventos discretos OMNeT++ e o orquestrador Mosaik, conectados por sockets ZeroMQ em trÊs containers Docker. A contribuição técnica central da IRIS é a comunicação real, com o adicional para usabilidade de reprodutibilidade e extensibilidade da plataforma a integração de interface web (Streamlit) e CLI (`menu.py`).
Os quatro estudos de caso experimentais validam o arcabouço em diversos aspectos. Nas topologias planas - Anel e Estrela -, os resultados confirmam a correspondência direta entre os parâmetros dos canais definidos e os indicadores de telemetria como jitter nulo para conexões cabeadas e distribuição truncnormal para wireless, com o diferencial da demonstração de que o buffer overflow pode acontecer ainda em enlaces cabeados, quando o tráfego é bursty, o que em simulação com comunicação ideal torna-se um fenômeno invisível, mas devido ao limite de fila de pacotes na plataforma IRIS é possível a interpretação do fenômeno.
Nas topologias hierárquicas, a validação concentrou-se no roteamento multi-salto via BFS, comprovando que o algoritmo converge corretamento para caminhos mínimos. Essa análise também revelou que o backhaul Celular4G concentra as maiores taxas de descarte, o que é uma implicação direta em um projeto de dimensionamento de redes de comunicação em redes elétricas inteligentes.
Comparado ao COSIMA, a ferramenta estudada na literatura durante a prospecção do trabalho para o OpenTES, a plataforma IRIS oferece quatro principais vantagens: (i) geração automatizada de cinco topologias parametrizáveis contra os cenários estáticos; (ii) conformidade FIPA-ACL via driver sem adaptadores de payload; (iii) conteinerização funcional Docker pronta para execução de qualquer cenário em ambientes de nuvem (iv) suporte a roteamento multi-salto BFS, com telemetria de encaminhamento integrada ao pipeline de coleta e exibição.
A plataforma está disponível em código aberto em https://github.com/grei-ufc/tscc-com-opentes.git, com documentação completa gerada com MkDocs e testes automatizados, visando a adoção e extensão pela comunidade de pesquisa em Sistemas Multiagentes para redes elétricas inteligentes.

Como próximos passos do projeto, destacam-se:

1. **Execução de campanhas experimentais multi-semente** (variando `RANDOM_SEED`) para consolidação estatística dos resultados no artigo científico em elaboração.
2. **Refinamento da resolução temporal (`time_resolution` sub-segundo) e implementação de fragmentação por MTU**, ampliando a sensibilidade da co-simulação a atrasos sub-segundo e payloads extensos.


# Referências

[1] OPENTES. *Repositório geral do projeto* (inclui os *short-reports* semanais do TSCC, 20/02 a 02/10/2026). Disponível em: <https://github.com/grei-ufc/general-opentes>. Acesso em: 22 out. 2026.

[2] GREI-UFC. *tscc-com-opentes: co-simulação PADE + OMNeT++ + Mosaik* (branch `development`). Disponível em: <https://github.com/grei-ufc/tscc-com-opentes>. Acesso em: 22 out. 2026.

[3] MOSAIK. *Mosaik: smart grid co-simulation framework*. Disponível em: <https://mosaik.offis.de>.

[4] OMNeT++. *OMNeT++ Discrete Event Simulator* e *INET Framework*. Disponíveis em: <https://omnetpp.org> e <https://inet.omnetpp.org>.

[5] GREI-UFC. *PADE: Python Agent DEvelopment framework*. Disponível em: <https://github.com/grei-ufc/pade>.

[6] MANGO. *mango: Modular Python Agent Framework*. Disponível em: <https://github.com/OFFIS-DAI/mango>.

[7] FIPA. *FIPA ACL Message Structure Specification*. Foundation for Intelligent Physical Agents. Disponível em: <http://www.fipa.org>.

[8] ZEROMQ. *ZeroMQ: distributed messaging*. Disponível em: <https://zeromq.org>.
