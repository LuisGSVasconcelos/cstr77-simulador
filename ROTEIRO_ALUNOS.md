---
title: "Roteiro de Laboratório — Identificação das Funções de Transferência do CSTR-77"
subtitle: "CV × MV e CV × DV a partir de dados do simulador"
author: "Prof. Luis Gonzaga Sales Vasconcelos — UAEQ/UFCG"
date: "Disciplina: Controle de Processos"
lang: pt-BR
---

# 1. Objetivo

Ao final desta atividade você deverá ser capaz de:

1. **Projetar** um ensaio de degrau em malha aberta que respeite os limites operacionais da planta;
2. **Exportar** os dados do simulador CSTR-77 e tratá-los como um arquivo de ensaio;
3. **Identificar** três funções de transferência do processo — duas de nível (CV × MV e CV × DV) e uma de **temperatura** (CV × aquecedor);
4. **Validar** os modelos contra os balanços de massa e de energia, explicando o erro residual.

**Tempo previsto:** 90 a 120 min (os três ensaios: 900 s + 900 s de nível e 3 300 s de temperatura). **Equipes:** até 3 alunos. **Entrega:** relatório curto (item 14).

> A FT da temperatura (**experimento 3**, item 8) é a que você vai usar na **próxima atividade**, de sintonia do controlador de temperatura. Guarde o `G_T(s)` — ele é o ponto de partida de lá.

---

# 2. O processo e as variáveis

O CSTR-77 é um reator contínuo agitado com controle de **nível** e de **temperatura**.
Nesta atividade identificamos as duas malhas: o **nível** (integrador puro, item 6 e 7) e a **temperatura** (primeira ordem, item 8).

| Sigla | Variável | Tag no CSV | Faixa | Papel |
|-------|----------|-----------|-------|-------|
| **CV** | Nível do reator | `nivel_pct` | 0 – 100 % | variável controlada (itens 6 e 7) |
| **MV** | Abertura da válvula de **entrada** (alimentação) | `u_entrada` | 0 – 1 | variável manipulada pelo controlador de nível |
| **DV** | Abertura da válvula de **saída** (descarga) | `u_saida` | 0 – 1 | perturbação de carga (quem abre é o operador da área vizinha) |
| **CV** | Temperatura do reator | `temp_C` | °C | variável controlada (item 8) |
| **MV** | Potência do **aquecedor** | `u_aquecedor` | −1 a 1 (fração) | variável manipulada pelo controlador de temperatura |

> **Atenção às unidades:** válvulas e aquecedor aparecem em **%** na tela (0–100, ou −100 a 100 no caso do aquecedor) — como *slider* no modo jogo e como **campo numérico** no modo ensaio —, mas o CSV grava a **fração** (−1 a 1). O app de identificação usa a fração. Não misture as duas escalas nos cálculos.

O que você vai obter, no fim, são três funções de transferência:

$$G_{MV}(s) = \frac{H(s)}{U_{ent}(s)}, \qquad G_{DV}(s) = \frac{H(s)}{U_{saida}(s)}, \qquad G_{T}(s) = \frac{T(s)}{U_{aq}(s)}$$

---

# 3. Teoria mínima (leia antes de abrir o simulador)

## 3.1 Balanço de massa no tanque

Com densidade constante e mistura perfeita, o volume $V$ obedece

$$\frac{dV}{dt} = q_{in} - q_{out}, \qquad V = A\,h$$

e as vazões são proporcionais à abertura das válvulas:

$$q_{in} = q_{max}\,u_{in}, \qquad q_{out} = q_{max}\,u_{out}.$$

Substituindo e passando o nível para porcentagem ($h_{\%} = 100\,h/h_{max}$, com $V_{max}=10$ L e $q_{max}=0{,}02$ L/s):

$$\boxed{\;\frac{dh_{\%}}{dt} = \frac{q_{max}}{V_{max}}\cdot 100\,\big(u_{in} - u_{out}\big) = 0{,}2\,\big(u_{in} - u_{out}\big)\ \ [\%/\text{s}]\;}$$

## 3.2 Por que isso é um integrador puro

Derivando no tempo e aplicando Laplace com condições iniciais nulas:

$$s\,H(s) = 0{,}2\,\big[U_{in}(s) - U_{out}(s)\big] \;\Longrightarrow\; G_{MV}(s) = \frac{0{,}2}{s}, \qquad G_{DV}(s) = -\frac{0{,}2}{s}.$$

**Não existe constante de tempo nem ganho estático.** Um tanque não tem "auto-regulação": se você deixar a válvula de entrada 1 % mais aberta que a de saída, o nível sobe *para sempre* (até transbordar). Guarde essa conclusão — ela vai explicar os resultados e as questões do item 11.

**Unidade do ganho:** o app chama de $K_i$ o ganho do integrador, em **unidades de y por (s · unidade de u)**. Como aqui $u$ entra em fração, o valor esperado é $K_i = 0{,}200\ \%/(\text{s}\cdot\text{u})$. Se você preferir expressar por *porcentagem de válvula*, divida por 100: $0{,}002\ \%/(\%\cdot\text{s})$ — é o mesmo número físico, só a escala muda.

## 3.3 Consequências para o controle (discussão do item 11)

- Um integrador tem $90°$ de atraso de fase em **todas** as frequências → o controle puramente proporcional nunca elimina o *offset*;
- Colocar ação integral ($K_i > 0$) num processo que **já** integra costuma gerar oscilação e *windup*;
- O sinal de $G_{DV}$ é **negativo**: abrir a saída derruba o nível. Controlador que não respeita o sinal do ganho desestabiliza a malha.

## 3.4 Balanço de energia (a FT da temperatura)

O balanço de energia do reator, com densidade e $c_p$ constantes, é

$$\rho c_p V \frac{dT}{dt} = \rho c_p q\,(T_{in}-T) \;+\; UA\,(T_{cool}-T) \;+\; Q_{max}\,u_{aq} \;+\; (-\Delta H)\,r\,V$$

Os dois primeiros termos são lineares em $T$ (calor sensível da carga e perda para o fluido de resfriamento); o termo da reação é não linear (Arrhenius). Linearizando em torno de 110 °C e lembrando que $r$ também depende de $T$:

$$G_T(s) = \frac{K}{\tau s + 1}e^{-\theta s}, \qquad
K = \frac{Q_{max}}{\rho c_p q + UA - \dfrac{\partial \dot{Q}_{rxn}}{\partial T}}, \qquad
\tau = \frac{\rho c_p V}{\rho c_p q + UA - \dfrac{\partial \dot{Q}_{rxn}}{\partial T}}$$

Note o papel do termo da reação: ele entra **subtraindo** no denominador. Aquecer acelera a conversão, que libera mais calor, que aquece mais — realimentação positiva. O denominador encolhe, e com ele **os dois** parâmetros crescem: o processo fica mais sensível (K maior) e mais lento (τ maior).

> ⚠️ Essa conta acima supõe a concentração **congelada**. Ela superestima: aquecendo, o reagente A é consumido mais rápido e o calor de reação não cresce tanto quanto a fórmula prevê. Com $V=6{,}5$ L e $q=0{,}011$ L/s ela dá ≈290 °C/u e ≈1 400 s, mas o ensaio mede ≈134 °C/u. Use-a como **ordem de grandeza e como limite superior**, não como gabarito.

**Faça esta conta antes do ensaio** — o caso sem reação é a sua referência "de baixo". Desprezando a reação ($r \to 0$), com $V = 6{,}5$ L, $q = 0{,}011$ L/s, $UA = 5$ W/K, $Q_{max} = 2000$ W e $\rho c_p = 1500$ J/(L·K):

$$K_{inerte} = \frac{2000}{16{,}5 + 5} = 93\ \tfrac{^\circ C}{\text{u}}, \qquad
\tau_{inerte} = \frac{\rho c_p V}{16{,}5 + 5} = \frac{9750}{21{,}5} = 454\ \text{s}.$$

Quando você medir, o ganho vai sair **maior** que 93 °C/u (o esperado é ~130–140 °C/u). Não é erro de ensaio: é o calor da reação realimentando o processo. Comparar o medido com os dois extremos — 93 (sem reação) e ~290 (reação com concentração congelada) — vale ponto no relatório.

---

# 4. Antes de começar — checklist

- [ ] Simulador aberto: <https://cstr77-simulador.onrender.com/>
- [ ] App de identificação aberto: `identificacao.py` (Streamlit)
- [ ] Planilha ou editor de texto para anotar os resultados
- [ ] Uma pasta para guardar os **três** arquivos CSV

**Regras do ensaio** (valem nota):

1. Trabalhe **sempre em MANUAL**. Em AUTO o PID mexe nos atuadores e destrói o seu degrau.
2. Um degrau por vez: durante o ensaio da entrada não mexa na saída (e vice-versa).
3. No ensaio de nível o aquecedor fica **travado**; no ensaio de temperatura as válvulas ficam **travadas em 55 %**. Nunca perturbe dois atuadores no mesmo arquivo.
4. Cada ensaio usa **um arquivo CSV próprio**. Não junte dois degraus no mesmo arquivo.
5. No ensaio de temperatura o degrau é de **+10 pontos** no aquecedor (47,67 → 57,67 %). Passo maior leva $T$ acima de 130 °C e dispara o alarme.

---

# 5. Preparação: modo ensaio

No painel lateral **🎛️ Controle do Operador**, marque a caixa:

> 🧪 **Modo ensaio (identificação)**

Ao marcar, o simulador:

- reinicia a planta no **ponto de operação** — nível **65,00 %**, temperatura **110,0 °C**, válvulas em **55 %** e aquecedor em **47,67 %** (é o valor que zera `dT/dt` nesse ponto);
- **desliga os eventos aleatórios** e o **fim de jogo** (nada de "alguém abriu a válvula" no meio do seu degrau);
- libera o seletor **"Ensaio para identificar"** no painel dos atuadores.

Confirme no painel de status: `Nível 65.0 %`, `Temp 110.0 °C`, `Modo MANUAL`. Se não estiver assim, desmarque e marque a caixa novamente.

## 5.1 Escolha do canal (o seletor novo)

No painel **🎚️ Atuadores (manual)** há um seletor com duas opções. Ele existe para garantir que **só um atuador se move** por ensaio — com dois degraus ao mesmo tempo é impossível separar o efeito de cada um.

| Opção | O que você controla | O que fica travado |
|-------|--------------------|--------------------|
| **Nível (válvulas)** | válvula de entrada e de saída (campo numérico) | aquecedor em 47,67 % |
| **Temperatura (aquecedor)** | aquecedor (campo numérico) | válvulas de entrada e de saída em 55 % |

Nos dois casos o atuador em teste aparece como **campo numérico** (e não *slider*): o degrau tem de ser exato, porque é o valor gravado no CSV que dá o ganho. Digite o número e confirme com **Enter**.

> No modo jogo os três voltam a ser *slider* — lá o objetivo é jogar, não identificar.

> **Por que perturbar perto de 65 %?** Toda função de transferência é uma **linearização** em torno de um ponto de operação. O degrau precisa ser pequeno o bastante para que o processo não saia da região onde o modelo linear vale — e grande o bastante para que o degrau seja visível acima do ruído.

---

# 6. Experimento 1 — CV × MV (nível × válvula de entrada)

**Pergunta do ensaio:** quanto o nível responde quando o controlador abre mais a alimentação?

## 6.1 Sequência (cada clique em "Avançar" corresponde a 10 s por tick)

| Passo | Ação no simulador | Tempo acumulado | O que observar |
|-------|-------------------|-----------------|----------------|
| 1 | Modo ensaio marcado | 0 s | nível 65,00 %, T 110,0 °C |
| 2 | Clique **▶️ Avançar 10 ticks** **3 vezes** | 300 s | linha de base: nível constante |
| 3 | Digite **Válvula de entrada (n)** em **55 → 70 %** | 300 s | — |
| 4 | Clique **⏭️ Avançar 30 ticks** **uma vez** | 600 s | nível sobe em rampa |
| 5 | Volte a **Válvula de entrada** para **55 %** | 600 s | — |
| 6 | Clique **⏭️ Avançar 30 ticks** **uma vez** | 900 s | nível estabiliza no novo patamar |
| 7 | Clique **⬇️ Baixar dados (CSV)** e salve como `ensaio_MV.csv` | — | — |

**No passo 3, confirme o valor antes de avançar** — no ensaio as válvulas são **campos numéricos** (não sliders): digite `70`, aperte **Enter** ou clique fora do campo, e confira que o número ficou em **70**. O valor só entra na planta no *rerun*, então avançar antes disso repetiria o degrau anterior.

## 6.2 O que você deve ver

- Nível: **65,00 % → 74,0 %** (Δ ≈ **+9 %**), em rampa praticamente reta durante os 300 s do degrau;
- Temperatura: cai de 110,0 °C para ≈ **105,4 °C** ao final dos 300 s do degrau (mais alimentação fria entrando resfria o reator); quando a válvula volta a 55 %, ela se recupera e termina o ensaio em ≈ **107,7 °C**. Isso **não é erro de medição**: é o acoplamento nível → temperatura, e vale mencionar no relatório;
- Após voltar a válvula para 55 %, o nível fica **parado** no novo valor (74 %) — de novo, o integrador não volta sozinho. Anote isso.

## 6.3 Registro

| Grandeza | Valor medido |
|----------|--------------|
| $u_0$ (antes) | 0,55 |
| $\Delta u$ | 0,15 |
| Nível antes / depois | ____ % / ____ % |
| $\Delta y$ | ______ % |
| Tempo de subida (300 s?) | ______ s |

---

# 7. Experimento 2 — CV × DV (nível × válvula de saída)

**Pergunta do ensaio:** quanto o nível cai quando a área vizinha abre a descarga?

1. Clique em **♻️ Reiniciar simulação (novo cenário)**. O modo ensaio é **mantido** e a planta volta a 65,00 %.
2. **Avançar 10 ticks** 3 vezes (300 s de linha de base).
3. Digite **Válvula de saída (q)** em **55 → 70 %** (campo numérico) e confirme com **Enter**.
4. **⏭️ Avançar 30 ticks** (300 s).
5. Volte a **Válvula de saída** para **55 %**.
6. **⏭️ Avançar 30 ticks** (300 s).
7. **⬇️ Baixar dados (CSV)** → salve como `ensaio_DV.csv`.

**O que você deve ver:** nível **65,00 % → 56,0 %** (Δ ≈ **−9 %**), rampa descendente; temperatura **cai** ligeiramente para ≈ **108,8 °C** ao final do ensaio, porque mais líquido quente sai pela descarga e é reposto por alimentação a 60 °C.

---

# 8. Experimento 3 — CV × temperatura (aquecedor → T)

**Pergunta do ensaio:** quanto a temperatura sobe quando o aquecedor entrega mais potência, e com que rapidez ela responde?

> ⭐ **Este é o ensaio que você vai reaproveitar na próxima atividade.** A $G_T(s)$ que sair daqui é o modelo da planta que você vai usar para **projetar e sintonizar o controlador de temperatura**. Faça com capricho: ganho errado aqui vira oscilação lá.

## 8.1 Sequência

1. Modo ensaio marcado e, no seletor **"Ensaio para identificar"**, escolha **Temperatura (aquecedor)**.
   As válvulas passam a indicadores travados em **55,00 %** e o aquecedor vira campo numérico em **47,67 %**.
2. Clique **⏭️ Avançar 30 ticks (300 s)** uma vez. Confira: aquecedor 47,67 %, $T = 110{,}0$ °C, nível 65,00 %.
3. **Aplique o degrau:** troque o aquecedor para **57.67** e confirme com **Enter**. São +10 pontos percentuais.
4. Clique **⏭️ Avançar 30 ticks (300 s)** dez vezes — 3 000 s (50 min de planta).
5. Confira que a temperatura **parou de subir** (variação menor que 0,05 °C entre dois cliques). Só então clique em **⬇️ Baixar CSV** e salve como `ensaio_T.csv`.

> ⚠️ **Não aumente o degrau.** Com +10 pontos a temperatura chega a ≈123 °C. Com +20 ela passaria de 130 °C, o que dispara o alarme de degradação e contamina o ensaio com a não linearidade da reação.

## 8.2 O que você deve ver

| $t$ (s) | Aquecedor (%) | $T$ (°C) | Nível (%) |
|--------:|--------------:|---------:|----------:|
| 300 (degrau) | 47,67 → **57,67** | 110,0 | 65,00 |
| 400 | 57,67 | 112,0 | 65,00 |
| 600 | 57,67 | 115,4 | 65,00 |
| 900 | 57,67 | 119,2 | 65,00 |
| 1 200 | 57,67 | 121,3 | 65,00 |
| 1 800 | 57,67 | 122,6 | 65,00 |
| 3 300 | 57,67 | **123,0** | 65,00 |

Três coisas para notar:

1. **A resposta é um primeiro ordem clássico**: começa com inclinação máxima e vai "freando" até saturar — não é reta como o nível.
2. **O nível não se mexe** (65,00 % do começo ao fim). Aquecedor e nível são **desacoplados** — é por isso que este ensaio dá uma FT limpa.
3. **A variação total é de +13,0 °C** para +10 pontos de aquecedor. Guarde esse número: o ganho estático é a razão entre os dois.

## 8.3 Registro (preencha antes de fechar o simulador)

| Grandeza | Valor medido |
|----------|--------------|
| $u_{aq}$ antes do degrau | 0,4767 |
| $\Delta u_{aq}$ (fração) | 0,1000 |
| $T$ antes do degrau | 110,0 °C |
| $T$ depois de estabilizar | _____ °C |
| $\Delta T$ | _____ °C |
| $t$ para atingir 63,2 % de $\Delta T$ | _____ s (contado **a partir do degrau**) |

O tempo de 63,2 % é o ponto em que a resposta percorreu $0{,}632 \times \Delta T$ — para $\Delta T = 13{,}0$ °C, isso é $T = 110 + 8{,}2 = 118{,}2$ °C. Localize esse instante no CSV: ele é a sua estimativa de $\tau$.

## 8.4 Antes de ir para o app

- [ ] Arquivo `ensaio_T.csv` salvo (12 colunas, 330 linhas)
- [ ] $T$ estabilizada no fim do arquivo (últimos 20 pontos variando < 0,05 °C)
- [ ] `u_aquecedor` com **um único degrau** (dois valores: 0.47667 e 0.57667)
- [ ] Nível constante em 65,00 % (se variou, você mexeu numa válvula sem querer)

---

# 9. Identificação no app

Repita os passos abaixo **para cada um dos três CSVs**.

1. Na barra lateral, em **1 · Dados**, escolha **"Enviar CSV do simulador"** e carregue o arquivo.
2. As colunas de **ENTRADA (u)** e **SAÍDA (y)** já vêm pré-selecionadas pelo nome. Confira: ensaio MV → `u_entrada` × `nivel_pct`; ensaio DV → `u_saida` × `nivel_pct`; ensaio de temperatura → `u_aquecedor` × `temp_C`.
3. Em **2 · Janela do degrau**, confira se o marcador **"Início do degrau (amostra)"** caiu no *joelho* da rampa (é o instante em que $u$ muda de patamar). Nos ensaios de nível, de 900 s, ele deve ficar perto da amostra 30 ($t \approx 300$ s); no ensaio de temperatura, também na amostra 30. Se estiver deslocado, ajuste o slider.
4. Em **3 · Estrutura**, escolha **"Integrativo"** nos dois ensaios de nível e **"Primeira ordem"** no de temperatura. Marque **Com tempo morto (θ)**; a varredura inclui $\theta = 0$, que é o esperado nos três.
5. Em **4 · Parâmetros**, o app **sorteia** os valores iniciais — eles **não** são a resposta. Ajuste $K_i$ / $K$ / $\tau$ (e $\theta$, se quiser) até o painel de métricas parar de melhorar. Use as pistas do app para saber em que direção mexer.
6. Anote: **$K_i$** (ou **$K$** e **$\tau$**), **FIT (%)**, **R²**, **RMSE** e **$\theta$**.

> **Metas:** FIT ≥ 99 % nos ensaios de nível (o tanque é integrador puro) e FIT ≥ 90 % no de temperatura. **FIT baixo não é "modelo ruim": é sintoma de ensaio mal feito.** Veja o item 12.

---

# 10. Resultados — tabela para o relatório

| | **CV × MV** (entrada) | **CV × DV** (saída) | **CV × T** (aquecedor) |
|---|---|---|
| Arquivo CSV | `ensaio_MV.csv` | `ensaio_DV.csv` | `ensaio_T.csv` |
| Run ID (semente) do simulador | ______________ | ______________ | ______________ |
| $\Delta u$ aplicado | 0,15 | 0,15 | 0,10 |
| $\Delta y$ observado | (%) | (%) | (°C) |
| Parâmetro identificado | $K_i$ | $K_i$ | $K$ e $\tau$ |
| Valor identificado | | | $K$ = ______ °C/u; $\tau$ = ______ s |
| Valor teórico do balanço | +0,200 (§3.1) | −0,200 (§3.1) | $\approx$ 93 °C/u e 454 s sem reação (§3.4) |
| Erro relativo em $K$ | | | |
| FIT (%) | | | |
| R² | | | |
| RMSE | | | |
| $\theta$ (s) | | | |
| $G(s)$ final | $G_{MV}(s) = \dfrac{\rule{0pt}{1.6em}\phantom{0.200}}{s}$ | $G_{DV}(s) = \dfrac{\rule{0pt}{1.6em}\phantom{-0.200}}{s}$ | $G_T(s) = \dfrac{\rule{0pt}{1.6em}\phantom{133.6}}{531\,s + 1}$ |

**Run ID:** o simulador mostra a semente na barra lateral (rodapé de *Controle do Operador*) e também no **🏁 Gerar relatório (qualidade + título)**. Ela é sorteada por sessão — é o que permite ao professor conferir que os dados são seus.

---

# 11. Questões de análise

Responda em 5 a 10 linhas cada.

1. **Por que o nível é um integrador e a temperatura não?** Compare as duas equações de balanço (massa × energia) e explique o papel do termo de auto-regulação.
2. **O que significa, fisicamente, $K_i = 0{,}2\ \%/\text{s}$?** Traduza em "quantos % de nível por minuto, com a válvula 100 % aberta".
3. **Por que o FIT é praticamente 100 %?** O que teria de existir no processo real para o modelo precisar de $\tau$ e $\theta$? (Pense na válvula, no sensor e na agitação.)
4. **O ganho da saída é negativo. Desenhe** (à mão) o diagrama de blocos do controle de nível com $G_{MV}$ e $G_{DV}$, indicando onde a perturbação entra.
5. **Você usou $K_i > 0$ no controlador?** Com um integrador puro na planta, o que a ação integral adiciona ao sistema em malha fechada? Justifique com o critério de estabilidade que você preferir.
6. **Por que o nível não voltou a 65 % quando você devolveu a válvula a 55 %?** Relacione com a ausência de realimentação durante o ensaio.
7. **Acoplamento:** a temperatura caiu ≈4,6 °C nos 300 s do degrau MV (e recuperou quando a válvula voltou a 55 %). Discuta o que aconteceria na planta real se o controle de nível fosse muito mais rápido que o de temperatura.
8. **A temperatura é de primeira ordem — prove pelo balanço.** Partindo de $\rho c_p V\,dT/dt = \dots$, mostre que a resposta ao degrau tem a forma $K(1-e^{-t/\tau})$ e identifique quem é $K$ e quem é $\tau$ na sua equação.
9. **Seu $K$ medido ficou acima dos 93 °C/u do modelo inerte. Explique.** Que termo do balanço de energia é responsável e por que ele **aumenta** o ganho em vez de reduzi-lo?
10. **O tempo de 63,2 % que você mediu bateu com o $\tau$ do app?** Se não, discuta: o `t63` de um traço real é uma estimativa grosseira; o ajuste por mínimos quadrados usa a curva inteira. Qual dos dois você usaria para sintonizar um controlador e por quê?

---

# 12. Erros comuns e como diagnosticar

| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| FIT ≈ 40–60 %, curva do modelo "atrasada" | janela do degrau deslocada | ajuste **Início do degrau** no joelho da rampa |
| Nível sai em linha reta desde $t=0$ | faltou a linha de base | refaça com 300 s antes do degrau |
| Dois patamares irregulares no gráfico de $u$ | dois degraus no mesmo CSV | um ensaio por arquivo |
| Nível em 0 % ou 100 % (saturado) | degrau grande demais | mantenha $\Delta u = 0{,}15$ e volte ao ponto de operação |
| Nível oscila sozinho no ensaio | você estava em **AUTO** | volte a **MANUAL** e reinicie |
| $K_i$ com sinal invertido | coluna de entrada errada | MV → `u_entrada`; DV → `u_saida` |
| FIT ≈ 60–80 % no ensaio de temperatura, modelo "adiantado" | estrutura errada (escolheu *integrativo*) | a temperatura satura: use **Primeira ordem** |
| $T$ passa de 130 °C / alarme dispara | degrau grande demais no aquecedor | volte e refaça com **+10 pontos** |
| Nível varia no ensaio de temperatura | uma válvula foi mexida | as duas ficam travadas em 55 % nesse ensaio |
| $T$ só sobe e não satura | janela curta (parou em 900 s) | o ensaio precisa de **3 000 s** após o degrau |
| CSV com valores "estranhos" no meio | você ensaiou no **modo jogo** | marque **🧪 Modo ensaio** |

---

# 13. Parte C (opcional, +1,0 ponto) — usar a FT para projetar o controlador

Com $G_{MV}(s) = K_i/s$ e um controlador proporcional $K_c$ (erro em %, saída em fração de válvula), a malha fechada fica

$$\frac{H(s)}{H_{sp}(s)} = \frac{1}{\tau_{cl}\,s + 1}, \qquad \tau_{cl} = \frac{1}{K_i K_c}.$$

1. Calcule $K_c$ para $\tau_{cl} = 60$ s com o $K_i$ que **você** identificou. Com o valor teórico ($K_i = 0{,}2$), $K_c = 1/(0{,}2\cdot 60) = 0{,}083$.
2. No simulador, **desmarque** o modo ensaio (a planta volta ao cenário de jogo, com o nível em 65 %), coloque o nível em **AUTO**, zere $K_i$ e $K_d$ do PID de nível e digite seu $K_c$ no campo proporcional.
3. Deixe rodar por 15 ticks. **O nível vai cair e parar abaixo de 65 %** — esse é o *offset*, e ele é previsto pela teoria: no patamar $dh/dt = 0$, logo $K_c\,e_{ss} = u_{out} \Rightarrow e_{ss} = u_{out}/K_c$. Com $u_{out} = 0{,}55$ e $K_c = 0{,}083$, espere **58,4 %** (offset de 6,6 %).
4. Meça $\tau_{cl}$ como o tempo para percorrer **63 % da variação total** (do valor inicial até o patamar final, *não* 63 % do setpoint) e compare com os 60 s previstos. Note que o resultado é quantizado de 10 s em 10 s, porque o simulador integra com `DT = 10 s`.
5. Explique por que, com ação apenas proporcional, o nível **nunca** chega aos 65 % exatos — e por que acrescentar ação integral a um processo que já é integrador tende a oscilar se o ganho integral for grande.

> **Tabela de conferência** (valores medidos no simulador, `DT = 10 s`, válvula de saída em 55 %):
>
> | $K_c$ | $\tau_{cl}$ teórico | $t_{63\%}$ medido | patamar final | offset |
> |------:|--------------------:|------------------:|--------------:|-------:|
> | 0,050 | 100 s | 100 s | 54,0 % | 11,0 % |
> | 0,083 | 60 s | 60 s | 58,4 % | 6,6 % |
> | 0,120 | 41,7 s | 40 s | 60,4 % | 4,6 % |
> | 0,300 | 16,7 s | 20 s | 63,2 % | 1,8 % |
>
> Se os seus números caírem nessas linhas (dentro de ±1 tick), sua $G_{MV}(s)$ está correta. Ganho menor → resposta mais lenta e offset maior: é exatamente a troca que o projetista faz ao escolher $K_c$.

---

# 14. Entrega e rubrica

**Formato:** PDF ou DOCX, até 6 páginas, contendo:

1. Tabela do item 10 preenchida;
2. **Dois gráficos** por ensaio ($u(t)$ e $y(t)$ — use o gráfico do próprio app ou o CSV): 6 no total;
3. As três `G(s)` finais: as duas de nível na forma $\frac{K_i}{s}$ e a de temperatura na forma $\frac{K}{\tau s + 1}$;
4. Respostas do item 11;
5. Run ID (semente) de cada ensaio.

| Critério | Peso |
|----------|------|
| Ensaio bem executado (linha de base, $\Delta u$ único, sem saturação) | 2,0 |
| Arquivos CSV anexados ou Run ID coerente | 1,0 |
| $K_i$ dos dois ensaios de nível dentro de ±5 % do teórico, com sinal correto | 2,0 |
| $G_T(s)$: $K$ e $\tau$ coerentes com o esperado e discussão do efeito da reação | 1,5 |
| FIT ≥ 99 % (nível) e ≥ 90 % (temperatura), com discussão do erro residual | 1,5 |
| Análise física (integrador × auto-regulação, acoplamento, ausência de retorno) | 1,0 |
| Qualidade do texto e dos gráficos (eixos, unidades) | 1,0 |
| **Total** | **10,0** |

> O $G_T(s)$ vale nota dobrada na próxima atividade: ele é o ponto de partida da sintonia do controlador de temperatura. Guarde também o `ensaio_T.csv` — você vai precisar dele.

---

# Anexo — Ensaio no modo jogo (opcional, para quem quiser ir além)

Refaça o ensaio MV **sem** marcar o modo ensaio. Você vai ver, no meio do degrau, um evento como *"Alguém abriu a válvula de saída (+30 % de vazão)"*. Repita a identificação e compare o FIT com o do ensaio limpo. Conclusão esperada: **planejamento experimental é metade do trabalho de identificação** — dado contaminado produz modelo enviesado, por melhor que seja o algoritmo de ajuste.
