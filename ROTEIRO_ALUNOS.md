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
3. **Identificar** duas funções de transferência do processo — uma em relação à variável manipulada (**CV × MV**) e outra em relação à variável de perturbação (**CV × DV**);
4. **Validar** os modelos obtidos contra o balanço de massa, explicando o erro residual.

**Tempo previsto:** 40 a 60 min. **Equipes:** até 3 alunos. **Entrega:** relatório curto (item 10).

---

# 2. O processo e as variáveis

O CSTR-77 é um reator contínuo agitado com controle de **nível** e de **temperatura**.
Nesta atividade trabalhamos **apenas com o nível**, porque ele tem uma dinâmica limpa e fácil de interpretar fisicamente.

| Sigla | Variável | Tag no CSV | Faixa | Papel |
|-------|----------|-----------|-------|-------|
| **CV** | Nível do reator | `nivel_pct` | 0 – 100 % | variável controlada |
| **MV** | Abertura da válvula de **entrada** (alimentação) | `u_entrada` | 0 – 1 | variável manipulada pelo controlador de nível |
| **DV** | Abertura da válvula de **saída** (descarga) | `u_saida` | 0 – 1 | perturbação de carga (quem abre é o operador da área vizinha) |

> **Atenção às unidades:** as válvulas do simulador aparecem em **%** (0–100) — como *slider* no modo jogo e como **campo numérico** no modo ensaio —, mas o CSV grava a fração (**0–1**). O app de identificação usa a fração. Não misture as duas escalas nos cálculos.

O que você vai obter, no fim, são duas funções de transferência:

$$G_{MV}(s) = \frac{H(s)}{U_{ent}(s)} \qquad\text{e}\qquad G_{DV}(s) = \frac{H(s)}{U_{saida}(s)}$$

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

**Não existe constante de tempo nem ganho estático.** Um tanque não tem "auto-regulação": se você deixar a válvula de entrada 1 % mais aberta que a de saída, o nível sobe *para sempre* (até transbordar). Guarde essa conclusão — ela vai explicar os resultados e as questões do item 10.

**Unidade do ganho:** o app chama de $K_i$ o ganho do integrador, em **unidades de y por (s · unidade de u)**. Como aqui $u$ entra em fração, o valor esperado é $K_i = 0{,}200\ \%/(\text{s}\cdot\text{u})$. Se você preferir expressar por *porcentagem de válvula*, divida por 100: $0{,}002\ \%/(\%\cdot\text{s})$ — é o mesmo número físico, só a escala muda.

## 3.3 Consequências para o controle (discussão do item 10)

- Um integrador tem $90°$ de atraso de fase em **todas** as frequências → o controle puramente proporcional nunca elimina o *offset*;
- Colocar ação integral ($K_i > 0$) num processo que **já** integra costuma gerar oscilação e *windup*;
- O sinal de $G_{DV}$ é **negativo**: abrir a saída derruba o nível. Controlador que não respeita o sinal do ganho desestabiliza a malha.

---

# 4. Antes de começar — checklist

- [ ] Simulador aberto: <https://cstr77-simulador.onrender.com/>
- [ ] App de identificação aberto: `identificacao.py` (Streamlit)
- [ ] Planilha ou editor de texto para anotar os resultados
- [ ] Uma pasta para guardar os dois arquivos CSV

**Regras do ensaio** (valem nota):

1. Trabalhe **sempre em MANUAL**. Em AUTO o PID mexe na válvula de entrada e destrói o seu degrau.
2. Não mexa na válvula de saída durante o ensaio da entrada (e vice-versa) — um degrau por vez.
3. Não mexa no aquecedor durante o ensaio do nível.
4. Cada ensaio usa **um arquivo CSV próprio**. Não junte dois degraus no mesmo arquivo.

---

# 5. Preparação: modo ensaio

No painel lateral **🎛️ Controle do Operador**, marque a caixa:

> 🧪 **Modo ensaio (identificação)**

Ao marcar, o simulador:

- reinicia a planta no **ponto de operação** — nível **65,00 %**, temperatura **110,0 °C**, válvulas em **55 %** e aquecedor **travado em 47,67 %** (é o valor que zera `dT/dt` nesse ponto);
- **desliga os eventos aleatórios** e o **fim de jogo** (nada de "alguém abriu a válvula" no meio do seu degrau).

Confirme no painel de status: `Nível 65.0 %`, `Temp 110.0 °C`, `Modo MANUAL`. Se não estiver assim, desmarque e marque a caixa novamente.

> No modo ensaio o **aquecedor deixa de ser um controle**: aparece como indicador **`Aquecedor (r) — travado 47.67 %`** e não pode ser alterado. É isso que mantém a temperatura em 110,0 °C durante todo o ensaio — se a temperatura variasse, o balanço de massa do nível continuaria válido, mas a bancada deixaria de ser isotérmica e o ensaio perderia a referência.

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

# 8. Identificação no app

Repita os passos abaixo **para cada um dos dois CSVs**.

1. Na barra lateral, em **1 · Dados**, escolha **"Enviar CSV do simulador"** e carregue o arquivo.
2. Em **Coluna de ENTRADA (u)** selecione `u_entrada` (ensaio MV) ou `u_saida` (ensaio DV).
3. Em **Coluna de SAÍDA (y)** selecione `nivel_pct`.
4. Em **2 · Janela do degrau**, confira se o marcador **"Início do degrau (amostra)"** caiu no *joelho* da rampa (é o instante em que $u$ muda de patamar). Para o ensaio de 900 s, ele deve ficar perto da amostra 30 ($t \approx 300$ s). Se estiver deslocado, ajuste o slider.
5. Em **3 · Estrutura**, escolha **"Integrativo"**. Marque **Com tempo morto (θ)**; a varredura inclui $\theta = 0$, que é o esperado aqui.
6. Em **4 · Parâmetros**, o app **sorteia** os valores iniciais — eles **não** são a resposta. Ajuste $K_i$ (e $\theta$, se quiser) até o painel de métricas parar de melhorar. Use as pistas do app para saber em que direção mexer.
7. Anote: **$K_i$**, **FIT (%)**, **R²**, **RMSE** e **$\theta$**.

> **Meta:** FIT ≥ 99 %. Se você chegou a 100 %, ótimo — significa que o tanque é de fato um integrador puro nas condições do ensaio. **FIT baixo não é "modelo ruim": é sintoma de ensaio mal feito.** Veja o item 11.

---

# 9. Resultados — tabela para o relatório

| | **CV × MV** (entrada) | **CV × DV** (saída) |
|---|---|---|
| Arquivo CSV | `ensaio_MV.csv` | `ensaio_DV.csv` |
| Run ID (semente) do simulador | ______________ | ______________ |
| $\Delta u$ aplicado | 0,15 | 0,15 |
| $\Delta y$ observado (%) | | |
| $K_i$ identificado (unid. y/(s·unid. u)) | | |
| $K_i$ teórico do balanço (§3.1) | +0,200 | −0,200 |
| Erro relativo $= |K_i^{id} - K_i^{teo}|/|K_i^{teo}|$ | | |
| FIT (%) | | |
| R² | | |
| RMSE | | |
| $\theta$ (s) | | |
| $G(s)$ final | $G_{MV}(s) = \dfrac{\rule{0pt}{1.6em}\phantom{0.200}}{s}$ | $G_{DV}(s) = \dfrac{\rule{0pt}{1.6em}\phantom{-0.200}}{s}$ |

**Run ID:** o simulador mostra a semente na barra lateral (rodapé de *Controle do Operador*) e também no **🏁 Gerar relatório (qualidade + título)**. Ela é sorteada por sessão — é o que permite ao professor conferir que os dados são seus.

---

# 10. Questões de análise

Responda em 5 a 10 linhas cada.

1. **Por que o nível é um integrador e a temperatura não?** Compare as duas equações de balanço (massa × energia) e explique o papel do termo de auto-regulação.
2. **O que significa, fisicamente, $K_i = 0{,}2\ \%/\text{s}$?** Traduza em "quantos % de nível por minuto, com a válvula 100 % aberta".
3. **Por que o FIT é praticamente 100 %?** O que teria de existir no processo real para o modelo precisar de $\tau$ e $\theta$? (Pense na válvula, no sensor e na agitação.)
4. **O ganho da saída é negativo. Desenhe** (à mão) o diagrama de blocos do controle de nível com $G_{MV}$ e $G_{DV}$, indicando onde a perturbação entra.
5. **Você usou $K_i > 0$ no controlador?** Com um integrador puro na planta, o que a ação integral adiciona ao sistema em malha fechada? Justifique com o critério de estabilidade que você preferir.
6. **Por que o nível não voltou a 65 % quando você devolveu a válvula a 55 %?** Relacione com a ausência de realimentação durante o ensaio.
7. **Acoplamento:** a temperatura caiu ~2,3 °C no ensaio MV. Discuta o que aconteceria na planta real se o controle de nível fosse muito mais rápido que o de temperatura.

---

# 11. Erros comuns e como diagnosticar

| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| FIT ≈ 40–60 %, curva do modelo "atrasada" | janela do degrau deslocada | ajuste **Início do degrau** no joelho da rampa |
| Nível sai em linha reta desde $t=0$ | faltou a linha de base | refaça com 300 s antes do degrau |
| Dois patamares irregulares no gráfico de $u$ | dois degraus no mesmo CSV | um ensaio por arquivo |
| Nível em 0 % ou 100 % (saturado) | degrau grande demais | mantenha $\Delta u = 0{,}15$ e volte ao ponto de operação |
| Nível oscila sozinho no ensaio | você estava em **AUTO** | volte a **MANUAL** e reinicie |
| $K_i$ com sinal invertido | coluna de entrada errada | MV → `u_entrada`; DV → `u_saida` |
| CSV com valores "estranhos" no meio | você ensaiou no **modo jogo** | marque **🧪 Modo ensaio** |

---

# 12. Parte C (opcional, +1,0 ponto) — usar a FT para projetar o controlador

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

# 13. Entrega e rubrica

**Formato:** PDF ou DOCX, até 5 páginas, contendo:

1. Tabela do item 9 preenchida;
2. **Dois gráficos** por ensaio: $u(t)$ e $y(t)$ (use o gráfico do próprio app ou o CSV);
3. Os dois `G(s)` finais, escritos na forma $\frac{K_i}{s}$;
4. Respostas do item 10;
5. Run ID (semente) de cada ensaio.

| Critério | Peso |
|----------|------|
| Ensaio bem executado (linha de base, $\Delta u$ único, sem saturação) | 2,0 |
| Arquivos CSV anexados ou Run ID coerente | 1,0 |
| $K_i$ dentro de ±5 % do teórico, com sinal correto | 2,5 |
| FIT ≥ 99 % e discussão do erro residual | 1,5 |
| Análise física (integrador, acoplamento, ausência de retorno) | 2,0 |
| Qualidade do texto e dos gráficos (eixos, unidades) | 1,0 |
| **Total** | **10,0** |

---

# Anexo — Ensaio no modo jogo (opcional, para quem quiser ir além)

Refaça o ensaio MV **sem** marcar o modo ensaio. Você vai ver, no meio do degrau, um evento como *"Alguém abriu a válvula de saída (+30 % de vazão)"*. Repita a identificação e compare o FIT com o do ensaio limpo. Conclusão esperada: **planejamento experimental é metade do trabalho de identificação** — dado contaminado produz modelo enviesado, por melhor que seja o algoritmo de ajuste.
