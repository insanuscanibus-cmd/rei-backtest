# INSTRUÇÕES PARA REPRODUZIR AS ESTRATÉGIAS CAMPEÃS L7 (MOTOR CORRIGIDO + SELEÇÃO HONESTA)

> Documento para implementação direta em bot de alertas. Fonte autoritativa dos parâmetros: `T_campeoes_L7.json` (mesma pasta). Diferenças vs L6: engine corrigido (ver seção 1) e seleção feita 100% no treino IS 2020-2024 — o OOS 2025+ é holdout puro, reportado e nunca usado para escolher campeãs.

## 1. O QUE MUDOU VS L6 (correções da auditoria externa)

1. **tstop FINAL**: a saída por tempo é decidida APÓS contar a vela que fechou e o sinal NÃO pode cancelá-la. tstop=1 → entra na abertura, completa 1 vela, sai na abertura seguinte. Sinal contrário ainda troca a direção.
2. **Seleção honesta**: scan/beam/polish/champs ordenam e filtram apenas por métricas do IS (cal_is, eq_is, mdd_is, ntr_is, nliq_is, B&H do IS). O OOS 2025+ não participa da escolha.
3. **WR/PF líquidos**: o PnL por trade inclui comissão de entrada + saída + funding (antes a comissão de entrada ficava de fora e trades perdedores apareciam como vencedores).
4. **Fronteira IS/OOS** no fechamento da última vela IS: a primeira vela OOS entra integralmente no OOS (igual ao benchmark).
5. **Quantis de vol ROLANTES causais** (janela 180 dias, rebatidos 1x/dia): eliminam o vazamento dos primeiros ~172 dias e a calibração defasada de 2020. Bandas válidas só após ~181 dias de histórico.
6. **Funding em gaps**: eventos que caem em buracos de vela são mapeados para a vela SEGUINTE (antes somavam na vela anterior, já fechada); nenhum evento é perdido; o gate usa a última TAXA INDIVIDUAL (não a soma).
7. **Rótulos das bandas corrigidos**: vol1 = ATR% ≤ q25; vol2 = ≤ q50; vol3 = q25–q75; vol4 = ≥ q50; vol5 = ≥ q90.
8. **Platô de parâmetros**: campeãs preferidas têm mediana de cal_is dos vizinhos imediatos de grade ≥ 45% do próprio valor (evita picos isolados).

## 2. FRAMEWORK GERAL (válido para todos os ativos)

1. **Timeframe**: velas de 15m (perpétuo Binance, UTC).
2. **Ciclo**: a cada fechamento CONFIRMADO, recalcule indicadores e estado do sinal; muda de estado só após persistir `conf` velas (CONF).
3. **Execução**: ordem na ABERTURA da vela seguinte à decisão. Nunca execute no fechamento da vela do sinal.
4. **Custos do backtest**: 0,06% por lado sobre o nocional alavancado + funding real nos eventos (8h).
5. **Sem lookahead**: só informação disponível no fechamento da vela corrente (ATR/EMA/quantis calculados com dados até ela; alavancagem e stops usam o ATR% da vela ANTERIOR).

### 2.1 CONF (debounce) — pseudocódigo CORRIGIDO

```
# CONF(k) — CORRIGIDO (auditoria L6: init cand=0, run=0; 1 incremento/vela)
run = 0
cand = 0
estado = 0
para cada vela i (do início):
    se sinal[i] == cand:
        run += 1
    senão:
        cand = sinal[i]
        run = 1
    se run >= k:
        estado = cand
    saida[i] = estado
# k=1 → identidade. Exemplo ([1,1,0,0,-1,-1], k=2) → [0,1,1,0,0,-1]
```

### 2.2 Banda de volatilidade (quantis ROLANTES causais)
Mantenha uma janela dos últimos **17.280 valores de ATR%96** (180 dias). **1x por dia** (a cada 96 velas), recalcule os quantis q10/q25/q50/q75/q90 dessa janela e use-os até o próximo rebate. Bandas só ficam válidas depois de 180 dias de histórico (antes disso: não opera com vol≠0). A janela inclui a vela corrente (fechada) — nunca o futuro.

| vol | Operar quando |
|---|---|
| 0 | sempre (sem filtro) |
| 1 | ATR%96 ≤ q25 |
| 2 | ATR%96 ≤ q50 |
| 3 | q25 ≤ ATR%96 ≤ q75 |
| 4 | ATR%96 ≥ q50 |
| 5 | ATR%96 ≥ q90 |

Se a posição está aberta e o ATR%96 sai da banda → fechar na abertura seguinte.

### 2.3 Vol-target (alavancagem dinâmica)
`lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada))`, decidida NA ENTRADA. `atrp_ref` por ativo está na seção 3 (mediana do ATR% do treino 2020-2024). Em produção, recalcular ~1x/trimestre com a mediana dos últimos 2 anos.

### 2.4 Gates (checados no fechamento da vela do sinal)
- **gate EMA**: só long se fechamento > EMA indicada; long aberto é fechado quando cair abaixo.
- **portão de funding (fg)**: não abre nem mantém long se a última TAXA de funding individual conhecida (ffill) > fg; não abre nem mantém short se < −fg.
- **janela (win)**: hora UTC da ABERTURA da vela do sinal deve estar na janela.

### 2.5 Ciclo completo — pseudocódigo
```
a cada FECHAMENTO de vela de 15m (UTC, vela confirmada):
    atualizar OHLCV, ATR96, ATR%96, EMA(gate), quantis rolantes (1x/dia),
    última taxa de funding individual (ffill)
    sinal_raw = estado atual da estratégia
    aplicar CONF(conf)  → estado
    se posição != 0:
        bars_in += 1                       # vela COMPLETA em posição
        atualizar trailing com o maior fechamento e ATR96 da vela fechada
    # ---- decisão para a ABERTURA da vela seguinte ----
    se posição == 0:
        entrar = (estado != 0) E ATR%96 na banda E hora na janela E
                 funding_ok E gate_ok E quantis prontos (>181 dias)
        pendente = estado se entrar, senão 0
    senão:
        tstop_acionado = (tstop > 0 E bars_in >= tstop)   # DECISÃO FINAL
        se tstop_acionado:
            pendente = 0 se estado == posição, senão estado
        senão se estado != posição:
            pendente = estado
        senão se ATR%96 fora da banda OU gate contra OU funding contra:
            pendente = 0
        senão:
            pendente = posição
    emitir alerta de ORDEM para a abertura seguinte se pendente != posição
na ABERTURA da vela seguinte:
    executar pendente (fechar/abrir/inverter) com comissão 0,06%/lado
    na entrada: lev = vol-target com ATR%96 da vela ANTERIOR;
                stop/TP = N × ATR96 da vela anterior;
                bars_in = 0
durante a vela (intrabar, ordem no bot):
    liquidação > stop > take-profit (pior caso primeiro; gap → abertura)
    funding do evento da vela descontado se posição aberta
```

## 3. ESPECIFICAÇÃO POR ATIVO

Incluídas APENAS estratégias que superam o Buy & Hold (spot e perp) no período completo 2020-2026 — requisito do usuário. O OOS 2025+ é holdout puro: valores reportados, nunca usados na seleção.

### BTC

- B&H spot **x10,5** · B&H perp **x4,8** · B&H spot OOS x0,89 · B&H perp OOS x0,83 · atrp_ref = 0,00396

#### BTC — classe GERAL (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 4): #1 peso 3: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 0.5 | #2 peso 1: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 1.5 | #3 peso 2: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5 | #4 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #5 peso 1: Keltner(384, 2.5x ATR): rompimento de banda, saida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x61,4 · MDD -84,6% · cal_is 4,54 · IS 2020-2024 x176,3 · **OOS 2025+ (holdout) x0,35** · pós-2026/02 x0,96 · platô de parâmetros 0,79 · pior mês -44,8% · MDD intrabar -84,9%
- **Retornos por ano**: 2020: +349% · 2021: +134% · 2022: -20% · 2023: +412% · 2024: +302% · 2025: -65% · 2026: -1%
- **Robustez (bateria)**: custo 2x/side x7.8 · atraso 1 vela x61.7 · atraso 2 velas x51.7 · funding ×1,5 (custo+gate) x45.9 · atrp_ref ±20% x31.6–x96.9
- **Ensemble**: membros k=2,3,4,6,9 · pesos w=3,1,2,2,1 · limiar th=4 (definição dos membros em `BTC_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=2,75 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 2,36x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 6,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### BTC — classe DD<=40% (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 4): #1 peso 3: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 0.5 | #2 peso 1: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 1.5 | #3 peso 2: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5 | #4 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #5 peso 1: Keltner(384, 2.5x ATR): rompimento de banda, saida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x35,0 · MDD -80,4% · cal_is 3,83 · IS 2020-2024 x87,8 · **OOS 2025+ (holdout) x0,40** · pós-2026/02 x0,98 · platô de parâmetros 0,92 · pior mês -43,3% · MDD intrabar -80,8%
- **Retornos por ano**: 2020: +319% · 2021: +84% · 2022: -22% · 2023: +305% · 2024: +255% · 2025: -61% · 2026: +2%
- **Robustez (bateria)**: custo 2x/side x5.2 · atraso 1 vela x41.6 · atraso 2 velas x41.9 · funding ×1,5 (custo+gate) x31.4 · atrp_ref ±20% x19.4–x56.3
- **Ensemble**: membros k=2,3,4,6,9 · pesos w=3,1,2,2,1 · limiar th=4 (definição dos membros em `BTC_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=2,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 2,17x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 6,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0020 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### BTC — classe DD<=35% (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 4): #1 peso 3: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 0.5 | #2 peso 1: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 1.5 | #3 peso 2: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5 | #4 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #5 peso 1: Keltner(384, 2.5x ATR): rompimento de banda, saida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x24,6 · MDD -75,1% · cal_is 3,74 · IS 2020-2024 x54,1 · **OOS 2025+ (holdout) x0,45** · pós-2026/02 x0,99 · platô de parâmetros 0,86 · pior mês -38,6% · MDD intrabar -75,5%
- **Retornos por ano**: 2020: +201% · 2021: +83% · 2022: -15% · 2023: +272% · 2024: +205% · 2025: -55% · 2026: +2%
- **Robustez (bateria)**: —
- **Ensemble**: membros k=2,3,4,6,9 · pesos w=3,1,2,2,1 · limiar th=4 (definição dos membros em `BTC_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=2,00 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,79x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 6,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### BTC — classe DD<=30% (família KELTNER, CONF(2))

- **Sinal**: Keltner(384, 2.5x ATR): rompimento de banda, saida na media
- **Resultados (custos 0,06%/lado + funding real)**: equity x17,2 · MDD -41,0% · cal_is 2,84 · IS 2020-2024 x16,2 · **OOS 2025+ (holdout) x1,07** · pós-2026/02 x1,19 · platô de parâmetros 0,96 · pior mês -14,0% · MDD intrabar -41,0%
- **Retornos por ano**: 2020: +267% · 2021: +52% · 2022: -2% · 2023: +104% · 2024: +44% · 2025: -12% · 2026: +22%
- **Robustez (bateria)**: —
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,00 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,31x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: EMA(2880) de 15m (30 dias) · **janela**: 08-16h UTC
- **Stop**: 3,5 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0005 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### SOL

- B&H spot **x41,6** · B&H perp **x41,0** · B&H spot OOS x0,62 · B&H perp OOS x0,63 · atrp_ref = 0,00793

#### SOL — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 4): #1 peso 2: MACD(24,52): cruzamento do zero, so acima da EMA200 | #2 peso 2: Cruzamento de EMAs: EMA rapida 24 x EMA lenta 192 candles de 15m | #3 peso 1: Cruzamento de EMAs: EMA rapida 8 x EMA lenta 192 candles de 15m, so long acima da EMA lenta e com ela subindo | #4 peso 1: Donchian: entra long quando fechamento rompe a maxima de 192 candles (rompimento do fechamento); sai quando rompe a minima de 0 candles (saida no canal oposto) | #5 peso 1: Cruzamento de EMAs: EMA rapida 32 x EMA lenta 384 candles de 15m
- **Resultados (custos 0,06%/lado + funding real)**: equity x457,9 · MDD -60,8% · cal_is 7,00 · IS 2020-2024 x498,6 · **OOS 2025+ (holdout) x0,92** · pós-2026/02 x1,06 · platô de parâmetros 0,45 · pior mês -16,0% · MDD intrabar -60,2%
- **Retornos por ano**: 2020: +0% · 2021: +4292% · 2022: -14% · 2023: +991% · 2024: +21% · 2025: -11% · 2026: +2%
- **Robustez (bateria)**: custo 2x/side x294.3 · atraso 1 vela x366.4 · atraso 2 velas x267.5 · funding ×1,5 (custo+gate) x396.5 · atrp_ref ±20% x457.9–x457.9
- **Ensemble**: membros k=0,1,5,9,13 · pesos w=2,2,1,1,1 · limiar th=4 (definição dos membros em `SOL_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 768 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

**DD<=40%**: candidata honesta NÃO supera o B&H completo — EXCLUÍDA das instruções (requisito "apenas se superar Buy & Hold"). eq x25,5 vs B&H acima.

### ETH

- B&H spot **x19,2** · B&H perp **x7,5** · B&H spot OOS x0,80 · B&H perp OOS x0,75 · atrp_ref = 0,00506

#### ETH — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 2): #1 peso 1: Antena 15m (padroes de K candles): K=3, padrao=1, filtro de momento 1.5 | #2 peso 1: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x321,0 · MDD -67,7% · cal_is 3,84 · IS 2020-2024 x267,3 · **OOS 2025+ (holdout) x1,20** · pós-2026/02 x1,41 · platô de parâmetros 0,59 · pior mês -39,1% · MDD intrabar -68,5%
- **Retornos por ano**: 2020: +629% · 2021: +292% · 2022: -19% · 2023: +258% · 2024: +225% · 2025: -15% · 2026: +40%
- **Robustez (bateria)**: custo 2x/side x283.8 · atraso 1 vela x305.7 · atraso 2 velas x285.2 · funding ×1,5 (custo+gate) x207.9 · atrp_ref ±20% x163.6–x551.3
- **Ensemble**: membros k=1,9 · pesos w=1,1 · limiar th=2 (definição dos membros em `ETH_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,74x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### BNB

- B&H spot **x32,6** · B&H perp **x33,6** · B&H spot OOS x1,10 · B&H perp OOS x1,10 · atrp_ref = 0,00480

#### BNB — classe GERAL (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 1: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 0.5 | #2 peso 1: Antena 15m (padroes de K candles): K=3, padrao=3, filtro de momento 1.5 | #3 peso 1: Cruzamento de EMAs: EMA rapida 32 x EMA lenta 384 candles de 15m, so long acima da EMA lenta e com ela subindo | #4 peso 2: Cruzamento de EMAs: EMA rapida 32 x EMA lenta 384 candles de 15m, so long com EMA lenta subindo (vs 32 candles atras)
- **Resultados (custos 0,06%/lado + funding real)**: equity x659,9 · MDD -57,6% · cal_is 4,42 · IS 2020-2024 x339,3 · **OOS 2025+ (holdout) x1,94** · pós-2026/02 x1,55 · platô de parâmetros 0,55 · pior mês -29,7% · MDD intrabar -56,6%
- **Retornos por ano**: 2020: +234% · 2021: +972% · 2022: +55% · 2023: +106% · 2024: +197% · 2025: +16% · 2026: +66%
- **Robustez (bateria)**: custo 2x/side x283.9 · atraso 1 vela x601.0 · atraso 2 velas x517.2 · funding ×1,5 (custo+gate) x618.7 · atrp_ref ±20% x430.7–x862.1
- **Ensemble**: membros k=0,1,2,3 · pesos w=1,1,1,2 · limiar th=3 (definição dos membros em `BNB_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,91x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### XRP

- B&H spot **x6,7** · B&H perp **x2,5** · B&H spot OOS x0,71 · B&H perp OOS x0,69 · atrp_ref = 0,00557

#### XRP — classe GERAL (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 0.5 | #2 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #3 peso 2: Bandas de Bollinger(20, 2.5x desvio): reversao a mediasaida na banda oposta | #4 peso 1: MACD(12,26): cruzamento do zero, so acima da EMA200 | #5 peso 1: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x645,9 · MDD -65,6% · cal_is 7,33 · IS 2020-2024 x635,2 · **OOS 2025+ (holdout) x1,02** · pós-2026/02 x0,89 · platô de parâmetros 0,55 · pior mês -38,9% · MDD intrabar -65,5%
- **Retornos por ano**: 2020: +199% · 2021: +517% · 2022: +36% · 2023: +156% · 2024: +889% · 2025: +40% · 2026: -27%
- **Robustez (bateria)**: custo 2x/side x375.5 · atraso 1 vela x662.7 · atraso 2 velas x560.1 · funding ×1,5 (custo+gate) x558.0 · atrp_ref ±20% x299.3–x617.6
- **Ensemble**: membros k=0,1,3,4,9 · pesos w=2,2,2,1,1 · limiar th=3 (definição dos membros em `XRP_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,35x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XRP — classe DD<=40% (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 0.5 | #2 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #3 peso 2: Bandas de Bollinger(20, 2.5x desvio): reversao a mediasaida na banda oposta | #4 peso 1: MACD(12,26): cruzamento do zero, so acima da EMA200 | #5 peso 1: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x645,9 · MDD -65,6% · cal_is 7,33 · IS 2020-2024 x635,2 · **OOS 2025+ (holdout) x1,02** · pós-2026/02 x0,89 · platô de parâmetros 0,55 · pior mês -38,9% · MDD intrabar -65,5%
- **Retornos por ano**: 2020: +199% · 2021: +517% · 2022: +36% · 2023: +156% · 2024: +889% · 2025: +40% · 2026: -27%
- **Robustez (bateria)**: custo 2x/side x375.5 · atraso 1 vela x662.7 · atraso 2 velas x560.1 · funding ×1,5 (custo+gate) x558.0 · atrp_ref ±20% x299.3–x617.6
- **Ensemble**: membros k=0,1,3,4,9 · pesos w=2,2,2,1,1 · limiar th=3 (definição dos membros em `XRP_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,35x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XRP — classe DD<=35% (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 0.5 | #2 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #3 peso 2: Bandas de Bollinger(20, 2.5x desvio): reversao a mediasaida na banda oposta | #4 peso 1: MACD(12,26): cruzamento do zero, so acima da EMA200 | #5 peso 1: Antena 15m (padroes de K candles): K=6, padrao=5, filtro de momento 1.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x141,5 · MDD -65,6% · cal_is 4,92 · IS 2020-2024 x139,1 · **OOS 2025+ (holdout) x1,02** · pós-2026/02 x0,89 · platô de parâmetros 0,51 · pior mês -38,9% · MDD intrabar -65,5%
- **Retornos por ano**: 2020: +82% · 2021: +125% · 2022: +36% · 2023: +156% · 2024: +879% · 2025: +40% · 2026: -27%
- **Robustez (bateria)**: —
- **Ensemble**: membros k=0,1,3,4,9 · pesos w=2,2,2,1,1 · limiar th=3 (definição dos membros em `XRP_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,37x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### DOGE

- B&H spot **x27,1** · B&H perp **x12,5** · B&H spot OOS x0,30 · B&H perp OOS x0,28 · atrp_ref = 0,00648

#### DOGE — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 1.5 | #2 peso 1: Bandas de Bollinger(20, 1.5x desvio): reversao a mediasaida na banda oposta | #3 peso 2: Bandas de Bollinger(20, 2.5x desvio): reversao a mediasaida na banda oposta | #4 peso 1: Donchian: entra long quando fechamento rompe a maxima de 192 candles (rompimento do fechamento); sai quando rompe a minima de 0 candles (saida no canal oposto) | #5 peso 1: RSI(6): compra abaixo de 25, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x176,3 · MDD -73,0% · cal_is 5,03 · IS 2020-2024 x301,3 · **OOS 2025+ (holdout) x0,59** · pós-2026/02 x0,61 · platô de parâmetros 0,73 · pior mês -21,2% · MDD intrabar -72,9%
- **Retornos por ano**: 2020: +0% · 2021: +2613% · 2022: +56% · 2023: +109% · 2024: +239% · 2025: -9% · 2026: -35%
- **Robustez (bateria)**: custo 2x/side x71.1 · atraso 1 vela x132.8 · atraso 2 velas x98.7 · funding ×1,5 (custo+gate) x158.3 · atrp_ref ±20% x99.7–x288.1
- **Ensemble**: membros k=0,3,4,5,9 · pesos w=2,1,2,1,1 · limiar th=3 (definição dos membros em `DOGE_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,07x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### ADA

- B&H spot **x4,1** · B&H perp **x1,7** · B&H spot OOS x0,29 · B&H perp OOS x0,28 · atrp_ref = 0,00635

#### ADA — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 1: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 1.5 | #2 peso 1: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>-0.5 | #3 peso 2: Bandas de Bollinger(48, 2.5x desvio): reversao a mediasaida na media | #4 peso 2: RSI(14): compra abaixo de 35, vende acima de 55, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x103,9 · MDD -75,4% · cal_is 3,09 · IS 2020-2024 x106,2 · **OOS 2025+ (holdout) x0,98** · pós-2026/02 x0,82 · platô de parâmetros 0,67 · pior mês -58,1% · MDD intrabar -75,5%
- **Retornos por ano**: 2020: +74% · 2021: +845% · 2022: -14% · 2023: +597% · 2024: +9% · 2025: +22% · 2026: -20%
- **Robustez (bateria)**: custo 2x/side x56.7 · atraso 1 vela x92.5 · atraso 2 velas x74.8 · funding ×1,5 (custo+gate) x88.8 · atrp_ref ±20% x53.0–x85.5
- **Ensemble**: membros k=2,3,5,9 · pesos w=1,1,2,2 · limiar th=3 (definição dos membros em `ADA_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,40x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ADA — classe DD<=40% (família RSI)

- **Sinal**: RSI(34): compra abaixo de 35, vende acima de 55
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,6 · MDD -62,5% · cal_is 2,58 · IS 2020-2024 x15,4 · **OOS 2025+ (holdout) x0,56** · pós-2026/02 x0,80 · platô de parâmetros 0,90 · pior mês -29,7% · MDD intrabar -78,9%
- **Retornos por ano**: 2020: +15% · 2021: +255% · 2022: -9% · 2023: +110% · 2024: +95% · 2025: -10% · 2026: -38%
- **Robustez (bateria)**: custo 2x/side x3.2 · atraso 1 vela x5.0 · atraso 2 velas x3.8 · funding ×1,5 (custo+gate) x8.5 · atrp_ref ±20% x7.6–x10.4
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,11x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 5,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ADA — classe DD<=35% (família RSI)

- **Sinal**: RSI(34): compra abaixo de 35, vende acima de 55
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,6 · MDD -62,5% · cal_is 2,58 · IS 2020-2024 x15,4 · **OOS 2025+ (holdout) x0,56** · pós-2026/02 x0,80 · platô de parâmetros 0,90 · pior mês -29,7% · MDD intrabar -78,9%
- **Retornos por ano**: 2020: +15% · 2021: +255% · 2022: -9% · 2023: +110% · 2024: +95% · 2025: -10% · 2026: -38%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,11x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 5,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ADA — classe DD<=30% (família RSI)

- **Sinal**: RSI(34): compra abaixo de 35, vende acima de 55
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,6 · MDD -62,5% · cal_is 2,58 · IS 2020-2024 x15,4 · **OOS 2025+ (holdout) x0,56** · pós-2026/02 x0,80 · platô de parâmetros 0,90 · pior mês -29,7% · MDD intrabar -78,9%
- **Retornos por ano**: 2020: +15% · 2021: +255% · 2022: -9% · 2023: +110% · 2024: +95% · 2025: -10% · 2026: -38%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,11x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 5,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### TRX

- B&H spot **x20,5** · B&H perp **x16,7** · B&H spot OOS x1,32 · B&H perp OOS x1,43 · atrp_ref = 0,00411

#### TRX — classe GERAL (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 0.5 | #2 peso 2: Antena 15m (padroes de K candles): K=3, padrao=5, filtro de momento 1.5 | #3 peso 2: Antena 15m (padroes de K candles): K=6, padrao=0, filtro de momento 1.5 | #4 peso 1: Donchian: entra long quando fechamento rompe a maxima de 192 candles (rompimento do fechamento); sai quando rompe a minima de 0 candles (saida no canal oposto) | #5 peso 1: Antena 15m (padroes de K candles): K=6, padrao=3, filtro de momento 1.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x259,4 · MDD -73,9% · cal_is 5,39 · IS 2020-2024 x498,4 · **OOS 2025+ (holdout) x0,52** · pós-2026/02 x0,76 · platô de parâmetros 0,55 · pior mês -29,1% · MDD intrabar -73,1%
- **Retornos por ano**: 2020: +206% · 2021: +367% · 2022: +27% · 2023: +283% · 2024: +607% · 2025: -35% · 2026: -20%
- **Robustez (bateria)**: custo 2x/side x95.8 · atraso 1 vela x215.0 · atraso 2 velas x170.4 · funding ×1,5 (custo+gate) x221.5 · atrp_ref ±20% x123.2–x395.4
- **Ensemble**: membros k=0,1,2,3,4 · pesos w=2,2,2,1,1 · limiar th=3 (definição dos membros em `TRX_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,99x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### XLM

- B&H spot **x3,7** · B&H perp **x1,5** · B&H spot OOS x0,68 · B&H perp OOS x0,70 · atrp_ref = 0,00570

#### XLM — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 2): #1 peso 1: Antena 15m (padroes de K candles): K=12, padrao=0, filtro de momento 0.5 | #2 peso 2: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 1.5 | #3 peso 2: Bandas de Bollinger(48, 2.5x desvio): reversao a mediasaida na media | #4 peso 2: RSI(34): compra abaixo de 35, vende acima de 55 | #5 peso 2: Cruzamento de EMAs: EMA rapida 8 x EMA lenta 384 candles de 15m, so long acima da EMA lenta e com ela subindo
- **Resultados (custos 0,06%/lado + funding real)**: equity x58,1 · MDD -70,7% · cal_is 2,79 · IS 2020-2024 x108,6 · **OOS 2025+ (holdout) x0,54** · pós-2026/02 x0,83 · platô de parâmetros 0,59 · pior mês -30,3% · MDD intrabar -72,2%
- **Retornos por ano**: 2020: +155% · 2021: +471% · 2022: +13% · 2023: -14% · 2024: +664% · 2025: -15% · 2026: -36%
- **Robustez (bateria)**: custo 2x/side x8.6 · atraso 1 vela x34.0 · atraso 2 velas x14.0 · funding ×1,5 (custo+gate) x49.1 · atrp_ref ±20% x58.1–x58.1
- **Ensemble**: membros k=1,4,5,6,9 · pesos w=1,2,2,2,2 · limiar th=2 (definição dos membros em `XLM_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XLM — classe DD<=40% (família ZMR, CONF(2))

- **Sinal**: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>-0.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x15,0 · MDD -37,5% · cal_is 1,64 · IS 2020-2024 x10,6 · **OOS 2025+ (holdout) x1,41** · pós-2026/02 x0,87 · platô de parâmetros 0,82 · pior mês -15,5% · MDD intrabar -57,0%
- **Retornos por ano**: 2020: +17% · 2021: +395% · 2022: +32% · 2023: +10% · 2024: +26% · 2025: +77% · 2026: -20%
- **Robustez (bateria)**: custo 2x/side x8.5 · atraso 1 vela x10.3 · atraso 2 velas x5.7 · funding ×1,5 (custo+gate) x15.0 · atrp_ref ±20% x15.0–x15.0
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XLM — classe DD<=35% (família BB)

- **Sinal**: Bandas de Bollinger(48, 2.5x desvio): reversao a mediasaida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x3,9 · MDD -48,2% · cal_is 1,49 · IS 2020-2024 x5,7 · **OOS 2025+ (holdout) x0,69** · pós-2026/02 x0,98 · platô de parâmetros 0,85 · pior mês -32,9% · MDD intrabar -69,0%
- **Retornos por ano**: 2020: +42% · 2021: +89% · 2022: -0% · 2023: +96% · 2024: +9% · 2025: -32% · 2026: +1%
- **Robustez (bateria)**: —
- **Ensemble**: membros k=2.5 · pesos w=None · limiar th=— (definição dos membros em `XLM_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,17x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XLM — classe DD<=30% (família BB)

- **Sinal**: Bandas de Bollinger(48, 2.5x desvio): reversao a mediasaida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x3,9 · MDD -48,2% · cal_is 1,49 · IS 2020-2024 x5,7 · **OOS 2025+ (holdout) x0,69** · pós-2026/02 x0,98 · platô de parâmetros 0,85 · pior mês -32,9% · MDD intrabar -69,0%
- **Retornos por ano**: 2020: +42% · 2021: +89% · 2022: -0% · 2023: +96% · 2024: +9% · 2025: -32% · 2026: +1%
- **Robustez (bateria)**: —
- **Ensemble**: membros k=2.5 · pesos w=None · limiar th=— (definição dos membros em `XLM_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,17x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### VET

- B&H spot **x1,3** · B&H perp **x0,5** · B&H spot OOS x0,21 · B&H perp OOS x0,19 · atrp_ref = 0,00734

#### VET — classe GERAL (família ENS2, CONF(2))

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 2: Antena 15m (padroes de K candles): K=6, padrao=1, filtro de momento 0.5 | #2 peso 2: RSI(6): compra abaixo de 35, vende acima de 65, so acima da EMA200 | #3 peso 2: RSI(6): compra abaixo de 25, vende acima de 65, so acima da EMA200 | #4 peso 2: Bandas de Bollinger(96, 2.5x desvio): reversao a mediasaida na banda oposta | #5 peso 1: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>-0.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x94,5 · MDD -82,8% · cal_is 3,52 · IS 2020-2024 x225,2 · **OOS 2025+ (holdout) x0,42** · pós-2026/02 x0,93 · platô de parâmetros 0,51 · pior mês -62,4% · MDD intrabar -82,4%
- **Retornos por ano**: 2020: +110% · 2021: +448% · 2022: -2% · 2023: +526% · 2024: +221% · 2025: -55% · 2026: -8%
- **Robustez (bateria)**: custo 2x/side x47.2 · atraso 1 vela x79.1 · atraso 2 velas x70.7 · funding ×1,5 (custo+gate) x72.1 · atrp_ref ±20% x84.8–x175.1
- **Ensemble**: membros k=0,1,3,6,9 · pesos w=2,2,2,2,1 · limiar th=3 (definição dos membros em `VET_L7_sk.json`)
- **CONF**: 2 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,43x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### VET — classe DD<=40% (família ZMR)

- **Sinal**: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>0
- **Resultados (custos 0,06%/lado + funding real)**: equity x9,9 · MDD -45,7% · cal_is 1,67 · IS 2020-2024 x10,9 · **OOS 2025+ (holdout) x0,91** · pós-2026/02 x0,92 · platô de parâmetros 0,83 · pior mês -18,6% · MDD intrabar -68,0%
- **Retornos por ano**: 2020: +54% · 2021: +205% · 2022: -2% · 2023: +73% · 2024: +37% · 2025: +25% · 2026: -27%
- **Robustez (bateria)**: custo 2x/side x3.4 · atraso 1 vela x5.2 · atraso 2 velas x4.4 · funding ×1,5 (custo+gate) x9.7 · atrp_ref ±20% x9.3–x4.0
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,19x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 2,5 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### ZEC

- B&H spot **x19,9** · B&H perp **x9,9** · B&H spot OOS x25,57 · B&H perp OOS x31,16 · atrp_ref = 0,00718

#### ZEC — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 2): #1 peso 2: Bandas de Bollinger(20, 1.5x desvio): reversao a mediasaida na banda oposta | #2 peso 2: Antena 15m (padroes de K candles): K=3, padrao=1, filtro de momento 1.5 | #3 peso 2: RSI(6): compra abaixo de 35, vende acima de 65 | #4 peso 2: RSI(14): compra abaixo de 35, vende acima de 65 | #5 peso 2: RSI(14): compra abaixo de 35, vende acima de 65, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x140,2 · MDD -69,4% · cal_is 3,70 · IS 2020-2024 x111,3 · **OOS 2025+ (holdout) x1,26** · pós-2026/02 x1,12 · platô de parâmetros 0,86 · pior mês -22,9% · MDD intrabar -69,4%
- **Retornos por ano**: 2020: +87% · 2021: +216% · 2022: +22% · 2023: +474% · 2024: +165% · 2025: +17% · 2026: +7%
- **Robustez (bateria)**: custo 2x/side x12.0 · atraso 1 vela x61.9 · atraso 2 velas x21.5 · funding ×1,5 (custo+gate) x125.6 · atrp_ref ±20% x74.5–x244.9
- **Ensemble**: membros k=1,2,4,7,9 · pesos w=2,2,2,2,2 · limiar th=2 (definição dos membros em `ZEC_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,15x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### XMR

- B&H spot **x6,4** · B&H perp **x2,7** · B&H spot OOS x2,82 · B&H perp OOS x2,07 · atrp_ref = 0,00563

#### XMR — classe GERAL (família ZMR)

- **Sinal**: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>-0.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x25,9 · MDD -78,9% · cal_is 2,05 · IS 2020-2024 x47,1 · **OOS 2025+ (holdout) x0,55** · pós-2026/02 x1,64 · platô de parâmetros 0,93 · pior mês -51,3% · MDD intrabar -79,3%
- **Retornos por ano**: 2020: +42% · 2021: +177% · 2022: -46% · 2023: +250% · 2024: +536% · 2025: -31% · 2026: -20%
- **Robustez (bateria)**: custo 2x/side x3.0 · atraso 1 vela x7.8 · atraso 2 velas x8.8 · funding ×1,5 (custo+gate) x27.9 · atrp_ref ±20% x18.7–x29.2
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: vol-target levm=2,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,99x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### XMR — classe DD<=40% (família ZMR)

- **Sinal**: Reversao a media (z-score): janela 192 candles, z=3.0, saida quando z>-0.5
- **Resultados (custos 0,06%/lado + funding real)**: equity x12,6 · MDD -56,7% · cal_is 1,98 · IS 2020-2024 x15,3 · **OOS 2025+ (holdout) x0,82** · pós-2026/02 x1,41 · platô de parâmetros 0,88 · pior mês -34,2% · MDD intrabar -57,1%
- **Retornos por ano**: 2020: +29% · 2021: +119% · 2022: -28% · 2023: +124% · 2024: +236% · 2025: -12% · 2026: -7%
- **Robustez (bateria)**: custo 2x/side x3.4 · atraso 1 vela x5.9 · atraso 2 velas x6.1 · funding ×1,5 (custo+gate) x13.2 · atrp_ref ±20% x9.4–x16.1
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,21x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 4,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

**DD<=35%**: candidata honesta NÃO supera o B&H completo — EXCLUÍDA das instruções (requisito "apenas se superar Buy & Hold"). eq x5,2 vs B&H acima.

**DD<=30%**: candidata honesta NÃO supera o B&H completo — EXCLUÍDA das instruções (requisito "apenas se superar Buy & Hold"). eq x5,2 vs B&H acima.

### LINK

- B&H spot **x5,9** · B&H perp **x2,4** · B&H spot OOS x0,72 · B&H perp OOS x0,66 · atrp_ref = 0,00728

#### LINK — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 2): #1 peso 2: MACD(12,26): cruzamento do zero, so acima da EMA200 | #2 peso 1: RSI(6): compra abaixo de 25, vende acima de 65 | #3 peso 1: RSI(6): compra abaixo de 25, vende acima de 65 | #4 peso 2: Keltner(192, 2.5x ATR): rompimento de banda, saida na banda oposta | #5 peso 1: Keltner(384, 2.5x ATR): rompimento de banda, saida na media
- **Resultados (custos 0,06%/lado + funding real)**: equity x18,4 · MDD -78,6% · cal_is 2,29 · IS 2020-2024 x50,1 · **OOS 2025+ (holdout) x0,37** · pós-2026/02 x0,93 · platô de parâmetros 0,58 · pior mês -22,2% · MDD intrabar -78,3%
- **Retornos por ano**: 2020: +807% · 2021: +169% · 2022: -13% · 2023: +43% · 2024: +65% · 2025: -58% · 2026: -13%
- **Robustez (bateria)**: custo 2x/side x9.9 · atraso 1 vela x11.7 · atraso 2 velas x7.8 · funding ×1,5 (custo+gate) x13.2 · atrp_ref ±20% x18.4–x18.4
- **Ensemble**: membros k=0,2,4,8,9 · pesos w=2,1,1,2,1 · limiar th=2 (definição dos membros em `LINK_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: desligado · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### LTC

- B&H spot **x1,1** · B&H perp **x0,4** · B&H spot OOS x0,65 · B&H perp OOS x0,60 · atrp_ref = 0,00589

#### LTC — classe GERAL (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x17,2 · MDD -91,2% · cal_is 2,68 · IS 2020-2024 x80,5 · **OOS 2025+ (holdout) x0,21** · pós-2026/02 x1,05 · platô de parâmetros 0,88 · pior mês -73,9% · MDD intrabar -119,5%
- **Retornos por ano**: 2020: +322% · 2021: +235% · 2022: +9% · 2023: +72% · 2024: +200% · 2025: -80% · 2026: +7%
- **Robustez (bateria)**: custo 2x/side x0.4 · atraso 1 vela x1.2 · atraso 2 velas x0.2 · funding ×1,5 (custo+gate) x15.9 · atrp_ref ±20% x10.5–x24.1
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: vol-target levm=3,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 2,65x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### LTC — classe DD<=40% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x5,3 · MDD -81,4% · cal_is 2,03 · IS 2020-2024 x18,9 · **OOS 2025+ (holdout) x0,28** · pós-2026/02 x1,09 · platô de parâmetros 0,87 · pior mês -67,6% · MDD intrabar -100,8%
- **Retornos por ano**: 2020: +170% · 2021: +94% · 2022: -13% · 2023: +96% · 2024: +113% · 2025: -72% · 2026: -0%
- **Robustez (bateria)**: custo 2x/side x1.3 · atraso 1 vela x2.0 · atraso 2 velas x1.0 · funding ×1,5 (custo+gate) x4.9 · atrp_ref ±20% x3.3–x8.2
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=2,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 2,05x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### LTC — classe DD<=35% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 65, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x5,9 · MDD -57,2% · cal_is 1,93 · IS 2020-2024 x8,9 · **OOS 2025+ (holdout) x0,66** · pós-2026/02 x1,21 · platô de parâmetros 0,91 · pior mês -36,4% · MDD intrabar -71,0%
- **Retornos por ano**: 2020: +93% · 2021: +79% · 2022: +15% · 2023: +22% · 2024: +84% · 2025: -45% · 2026: +20%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,24x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### LTC — classe DD<=30% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 65, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x5,9 · MDD -57,2% · cal_is 1,93 · IS 2020-2024 x8,9 · **OOS 2025+ (holdout) x0,66** · pós-2026/02 x1,21 · platô de parâmetros 0,91 · pior mês -36,4% · MDD intrabar -71,0%
- **Retornos por ano**: 2020: +93% · 2021: +79% · 2022: +15% · 2023: +22% · 2024: +84% · 2025: -45% · 2026: +20%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,24x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 384 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### DASH

- B&H spot **x0,5** · B&H perp **x0,3** · B&H spot OOS x1,60 · B&H perp OOS x1,99 · atrp_ref = 0,00644

#### DASH — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 1: Bandas de Bollinger(20, 1.5x desvio): reversao a mediasaida na banda oposta | #2 peso 3: RSI(6): compra abaixo de 25, vende acima de 65 | #3 peso 2: RSI(14): compra abaixo de 35, vende acima de 55, so acima da EMA200 | #4 peso 1: Bandas de Bollinger(20, 2.5x desvio): reversao a mediasaida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x22,1 · MDD -70,1% · cal_is 2,21 · IS 2020-2024 x39,4 · **OOS 2025+ (holdout) x0,56** · pós-2026/02 x1,00 · platô de parâmetros 0,78 · pior mês -34,5% · MDD intrabar -70,0%
- **Retornos por ano**: 2020: +11% · 2021: +165% · 2022: +49% · 2023: +314% · 2024: +119% · 2025: -29% · 2026: -21%
- **Robustez (bateria)**: custo 2x/side x3.4 · atraso 1 vela x11.6 · atraso 2 velas x5.6 · funding ×1,5 (custo+gate) x19.7 · atrp_ref ±20% x14.1–x21.9
- **Ensemble**: membros k=2,3,4,8 · pesos w=1,3,2,1 · limiar th=3 (definição dos membros em `DASH_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,20x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DASH — classe DD<=40% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x9,5 · MDD -33,1% · cal_is 1,52 · IS 2020-2024 x7,3 · **OOS 2025+ (holdout) x1,31** · pós-2026/02 x1,07 · platô de parâmetros 0,99 · pior mês -18,8% · MDD intrabar -33,6%
- **Retornos por ano**: 2020: +70% · 2021: +11% · 2022: +46% · 2023: +98% · 2024: +32% · 2025: +4% · 2026: +25%
- **Robustez (bateria)**: custo 2x/side x0.7 · atraso 1 vela x3.8 · atraso 2 velas x2.5 · funding ×1,5 (custo+gate) x9.3 · atrp_ref ±20% x9.5–x9.5
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 3,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DASH — classe DD<=35% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x9,5 · MDD -33,1% · cal_is 1,52 · IS 2020-2024 x7,3 · **OOS 2025+ (holdout) x1,31** · pós-2026/02 x1,07 · platô de parâmetros 0,99 · pior mês -18,8% · MDD intrabar -33,6%
- **Retornos por ano**: 2020: +70% · 2021: +11% · 2022: +46% · 2023: +98% · 2024: +32% · 2025: +4% · 2026: +25%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 3,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DASH — classe DD<=30% (família RSI)

- **Sinal**: RSI(14): compra abaixo de 35, vende acima de 55, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x4,5 · MDD -37,6% · cal_is 1,37 · IS 2020-2024 x4,7 · **OOS 2025+ (holdout) x0,95** · pós-2026/02 x0,95 · platô de parâmetros 0,93 · pior mês -19,7% · MDD intrabar -40,7%
- **Retornos por ano**: 2020: +23% · 2021: +2% · 2022: +17% · 2023: +77% · 2024: +81% · 2025: +2% · 2026: -7%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: LONG e SHORT
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,10x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### DOT

- B&H spot **x0,2** · B&H perp **x0,1** · B&H spot OOS x0,18 · B&H perp OOS x0,19 · atrp_ref = 0,00675

#### DOT — classe GERAL (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x14,5 · MDD -96,6% · cal_is 4,05 · IS 2020-2024 x171,9 · **OOS 2025+ (holdout) x0,08** · pós-2026/02 x0,98 · platô de parâmetros 0,88 · pior mês -70,2% · MDD intrabar -129,6%
- **Retornos por ano**: 2020: +0% · 2021: +475% · 2022: +92% · 2023: +501% · 2024: +154% · 2025: -92% · 2026: +5%
- **Robustez (bateria)**: custo 2x/side x0.3 · atraso 1 vela x4.1 · atraso 2 velas x2.7 · funding ×1,5 (custo+gate) x11.6 · atrp_ref ±20% x9.9–x6.1
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=2,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 2,14x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DOT — classe DD<=40% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,7 · MDD -72,2% · cal_is 3,67 · IS 2020-2024 x21,0 · **OOS 2025+ (holdout) x0,42** · pós-2026/02 x0,99 · platô de parâmetros 0,88 · pior mês -34,4% · MDD intrabar -86,6%
- **Retornos por ano**: 2020: +0% · 2021: +235% · 2022: +66% · 2023: +119% · 2024: +72% · 2025: -60% · 2026: +4%
- **Robustez (bateria)**: custo 2x/side x1.4 · atraso 1 vela x5.4 · atraso 2 velas x3.8 · funding ×1,5 (custo+gate) x7.6 · atrp_ref ±20% x8.7–x8.7
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DOT — classe DD<=35% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,7 · MDD -72,2% · cal_is 3,67 · IS 2020-2024 x21,0 · **OOS 2025+ (holdout) x0,42** · pós-2026/02 x0,99 · platô de parâmetros 0,88 · pior mês -34,4% · MDD intrabar -86,6%
- **Retornos por ano**: 2020: +0% · 2021: +235% · 2022: +66% · 2023: +119% · 2024: +72% · 2025: -60% · 2026: +4%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### DOT — classe DD<=30% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 25, vende acima de 65
- **Resultados (custos 0,06%/lado + funding real)**: equity x8,7 · MDD -72,2% · cal_is 3,67 · IS 2020-2024 x21,0 · **OOS 2025+ (holdout) x0,42** · pós-2026/02 x0,99 · platô de parâmetros 0,88 · pior mês -34,4% · MDD intrabar -86,6%
- **Retornos por ano**: 2020: +0% · 2021: +235% · 2022: +66% · 2023: +119% · 2024: +72% · 2025: -60% · 2026: +4%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0010 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

### ETC

- B&H spot **x1,0** · B&H perp **x0,5** · B&H spot OOS x0,35 · B&H perp OOS x0,33 · atrp_ref = 0,00646

#### ETC — classe GERAL (família ENS2)

- **Sinal**: Ensemble ENS2 da Sk L7 (voto ponderado de sinais, limiar 3): #1 peso 1: RSI(6): compra abaixo de 35, vende acima de 55, so acima da EMA200 | #2 peso 1: RSI(6): compra abaixo de 35, vende acima de 65, so acima da EMA200 | #3 peso 1: RSI(14): compra abaixo de 25, vende acima de 65 | #4 peso 1: RSI(6): compra abaixo de 25, vende acima de 55 | #5 peso 1: Bandas de Bollinger(20, 1.5x desvio): reversao a mediasaida na banda oposta
- **Resultados (custos 0,06%/lado + funding real)**: equity x10,9 · MDD -89,9% · cal_is 2,72 · IS 2020-2024 x45,8 · **OOS 2025+ (holdout) x0,24** · pós-2026/02 x1,04 · platô de parâmetros 0,62 · pior mês -55,8% · MDD intrabar -99,1%
- **Retornos por ano**: 2020: +30% · 2021: +158% · 2022: +77% · 2023: +393% · 2024: +57% · 2025: -77% · 2026: +3%
- **Robustez (bateria)**: custo 2x/side x2.3 · atraso 1 vela x6.5 · atraso 2 velas x3.4 · funding ×1,5 (custo+gate) x9.6 · atrp_ref ±20% x6.2–x12.1
- **Ensemble**: membros k=1,2,3,4,6 · pesos w=1,1,1,1,1 · limiar th=3 (definição dos membros em `ETC_L7_sk.json`)
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: vol-target levm=1,50 · lev = min(3,5; max(0,5; levm × atrp_ref / ATR%96 da vela ANTERIOR à entrada)) · média histórica 1,25x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 0 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ETC — classe DD<=40% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 55, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x3,3 · MDD -66,4% · cal_is 2,29 · IS 2020-2024 x7,2 · **OOS 2025+ (holdout) x0,46** · pós-2026/02 x0,98 · platô de parâmetros 0,87 · pior mês -28,7% · MDD intrabar -75,0%
- **Retornos por ano**: 2020: +26% · 2021: +145% · 2022: +37% · 2023: +21% · 2024: +41% · 2025: -53% · 2026: -2%
- **Robustez (bateria)**: custo 2x/side x0.5 · atraso 1 vela x3.5 · atraso 2 velas x2.2 · funding ×1,5 (custo+gate) x3.1 · atrp_ref ±20% x3.3–x3.3
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ETC — classe DD<=35% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 55, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x3,3 · MDD -66,4% · cal_is 2,29 · IS 2020-2024 x7,2 · **OOS 2025+ (holdout) x0,46** · pós-2026/02 x0,98 · platô de parâmetros 0,87 · pior mês -28,7% · MDD intrabar -75,0%
- **Retornos por ano**: 2020: +26% · 2021: +145% · 2022: +37% · 2023: +21% · 2024: +41% · 2025: -53% · 2026: -2%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

#### ETC — classe DD<=30% (família RSI)

- **Sinal**: RSI(6): compra abaixo de 35, vende acima de 55, so acima da EMA200
- **Resultados (custos 0,06%/lado + funding real)**: equity x3,3 · MDD -66,4% · cal_is 2,29 · IS 2020-2024 x7,2 · **OOS 2025+ (holdout) x0,46** · pós-2026/02 x0,98 · platô de parâmetros 0,87 · pior mês -28,7% · MDD intrabar -75,0%
- **Retornos por ano**: 2020: +26% · 2021: +145% · 2022: +37% · 2023: +21% · 2024: +41% · 2025: -53% · 2026: -2%
- **Robustez (bateria)**: —
- **CONF**: 1 vela(s) · **direção**: só LONG
- **Alavancagem**: FIXA -1,0x
- **Banda de vol (ATR%96 × quantis ROLANTES 180d)**: só ATR% ≥ q50 (vol alta) · **gate EMA**: desligado · **janela**: sempre
- **Stop**: 0,0 ATR96 · **trailing**: 0,0 ATR96 · **TP**: 0,0 ATR96 · **tstop**: 192 velas COMPLETAS (saída na abertura seguinte; decisão FINAL)
- **Portão funding**: 0,0000 (0 = desligado; usa a ÚLTIMA TAXA individual conhecida)

## 4. INTEGRAÇÃO NO BOT DE ALERTAS (endurecida)

1. **Velas confirmadas**: só decida sobre vela FECHADA (open_time + 15min ≤ agora, UTC). Descarte vela atual em formação.
2. **Timestamps em UTC** em todos os eventos e alertas; o `candle_id` é o open_time da vela do sinal em ms.
3. **Idempotência**: chave de deduplicação = `sym|15m|candle_open_ms|config_hash` (config_hash = hash dos parâmetros da seção 3). Um alerta repetido com a mesma chave nunca gera segunda ordem.
4. **Estado persistente** (salvar a cada vela e restaurar após restart): CONF (`run`, `cand`, `estado`), posição atual, `bars_in`, `ref`/preço de entrada, `lev_pos`, nível de trailing, último rebate de quantis.
5. **Detecção de gap/staleness**: se a próxima vela esperada não chegar em +90s, ou se open_time pular >15min, NÃO operar a decisão pendente; aguardar vela nova e revalidar.
6. **Conteúdo do alerta**: ativo, direção, ação (ENTRADA/SAÍDA/INVERSÃO), alavancagem calculada, stop/TP iniciais em preço, tstop restante, candle do sinal (open_time UTC) e abertura prevista para execução.
7. **Funding**: buscar a última taxa individual a cada 8h; o gate usa o valor com ffill (nunca 0 "desconhecido").

## 5. RISCO DE CARTEIRA (operação multi-ativo)

- Os resultados são POR ATIVO e isolados; carteira real com 17 ativos correlacionados exige: exposição total máxima, limite por ativo, perda diária máxima e kill-switch.
- Classes GERAL têm drawdowns historicamente profundos (muitos > 70%); para capital real prefira as classes DD≤40%/DD≤30% e alavanque menos que o backtest.
- O OOS 2025+ é holdout de UMA avaliação: estratégias com OOS < 1 declinaram no período mais recente — ver seção 3 antes de operar.

## 6. LIMITAÇÕES HONESTAS

- MDD é medido fechamento-a-fechamento; o MDD intrabar conservador está no `L7_campeas_todas.csv` (coluna `mdd_ib`).
- Liquidação é aproximada (distância fixa 0,65/lev do preço de entrada; sem mark price/tiers da Binance).
- Seleção IS + holdout OOS; walk-forward aninhado completo fica para rodada L8 se desejado.
- Resultados passados não garantem resultados futuros; custos reais (spread/slippage) podem exceder 0,06%/lado.