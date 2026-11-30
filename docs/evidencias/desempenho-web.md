# Desempenho da web: medição e redução de requisições (WEB-07)

**Card:** [labcontrol-web#7](https://github.com/labControl4-0/labcontrol-web/issues/7)
**Data das medições:** 30/11/2026
**Ambiente:** máquina local, web em build de produção (Docker, porta 3000), API .NET, PostgreSQL e Mosquitto em Docker, Chrome 1536×600
**Dados:** sintéticos, criados pelo script do cenário (sem valores privados)

## 1. Objetivo

O card pede:
1. comparar metas aprovadas com medidas;
2. encerrar atualizações e conexões ao sair da tela;
3. sinalizar métricas antigas.

Para isso, a web foi medida antes e depois das mudanças, no mesmo cenário, com um script que qualquer pessoa da equipe pode repetir.

## 2. Cenário

A planta **Metalworks Plant (synthetic)** foi criada pelo script `labcontrol-web/scripts/perf/seed-load-plant.mjs`:

- 5 setores (Machining, Welding em L, Assembly, Paint & Finishing, Utilities) e **20 máquinas** com modelos reais de mercado;
- **7 dias de leituras por hora** para cada máquina (3.382 mensagens), publicadas no **MQTT**, o mesmo caminho dos sensores. Assim a ingestão e as regras de alerta do backend rodam de verdade;
- **14 alertas**: 12 ocorrências no estilo do que os operadores registram no app (6 abertas) e 2 alertas de telemetria gerados pelo próprio backend (compressor a 84,6 °C e prensa a 6,3 mm/s).

A quantidade de máquinas importa porque a API só lista eventos **por máquina**. Uma tela que mostra os alertas da planta faz uma requisição para cada máquina.

## 3. Metas

| Meta | Valor | Origem |
|---|---|---|
| Tempo de resposta da API | p95 < 300 ms | [Plano de governança de TI](../plano-governanca-ti.md), tabela de SLA ("Meta; não medida") |
| Alerta novo aparecer na web | < 60 s | Derivada da meta de reconhecimento de falha (MTTA) < 2 min, de [validacao.md](../negocio/validacao.md) |
| Requisições por tela aberta | ≤ 4 por minuto, independentemente do número de máquinas | Proposta deste card |
| Carregamento da tela | < 2,5 s | Referência de mercado (Core Web Vitals, LCP "bom") |
| Atualização ao sair da tela ou com a aba escondida | 0 requisições | Critério 2 do card |
| Dado antigo | Aviso quando a tela passar de 2× o intervalo sem atualizar, ou quando a última leitura passar de 15 min | Critério 3 do card |

## 4. Como foi medido

Script `labcontrol-web/scripts/perf/measure-web.mjs` (instruções em `scripts/perf/README.md`). Para cada tela:

- **carregamento:** tempo até o conteúdo principal aparecer, LCP, e requisições e KB baixados na abertura;
- **regime:** requisições e KB por minuto com a tela aberta, numa janela de 5 minutos. O relógio simulado do Playwright avança os temporizadores da página, mas toda requisição vai para a API real e é contada;
- **aba escondida e saída da tela:** requisições periódicas durante 3 minutos nas duas situações;
- **alerta até a tela** (relógio real): publica no MQTT uma leitura acima do limite e cronometra até o alerta aparecer na central;
- **latência da API:** p50 e p95 de todas as respostas observadas.

## 5. Resultados

### Requisições e dados por minuto (tela aberta, 20 máquinas)

| Tela | Antes | Depois | Meta (≤ 4/min) |
|---|---|---|---|
| Dashboard | 2 req/min · 5,9 KB/min | 2 req/min · 5,9 KB/min | ✅ |
| Central de alertas | **40 req/min** · 6,8 KB/min | **4 req/min** · 1,5 KB/min | ❌ → ✅ |
| Editor da planta | **40 req/min** · 6,8 KB/min | **2 req/min** · 0,7 KB/min | ❌ → ✅ |
| Detalhe da máquina | 4 req/min · **95,3 KB/min** | 3,2 req/min · **24,3 KB/min** | ✅ (dados −75%) |

### Carregamento

| Tela | Antes: pronto / LCP / requisições | Depois: pronto / LCP / requisições | Meta (< 2,5 s) |
|---|---|---|---|
| Dashboard | 623 ms / 516 ms / 4 | 568 ms / 488 ms / 4 | ✅ |
| Central de alertas | 476 ms / 496 ms / 22 | 495 ms / 356 ms / 23 | ✅ |
| Editor da planta | 456 ms / 524 ms / 23 | 383 ms / 464 ms / **4** | ✅ |
| Detalhe da máquina | 532 ms / 472 ms / 6 | 452 ms / 420 ms / 6 | ✅ |

### Demais metas

| Meta | Antes | Depois | Situação |
|---|---|---|---|
| API p95 < 300 ms | p50 20 ms · p95 44 ms (626 respostas) | p50 12 ms · p95 46 ms (220 respostas) | ✅ |
| Alerta na web < 60 s | 30,0 s · 30,0 s · 30,0 s | **15,2 s · 14,9 s · 15,0 s** | ✅ e 2× mais rápido |
| 0 requisições com a aba escondida | 0 em todas as telas | 0 em todas as telas | ✅ |
| 0 requisições depois de sair da tela | 0 em todas as telas | 0 em todas as telas | ✅ |

Dados brutos: `labcontrol-web/scripts/perf/results/before.json` e `after.json`.

## 6. O que mudou e por quê

| Problema medido | Causa | Mudança |
|---|---|---|
| Editor com 40 req/min | O sino buscava os eventos de cada máquina a cada 30 s só para mostrar um número | O sino lê o total de alertas abertos do **resumo da planta** (`/api/dashboard/plants/{id}/summary`, uma agregação que o backend já tinha): 1 requisição |
| Central com 40 req/min | A lista inteira (1 requisição por máquina) era rebuscada a cada 30 s | A central consulta o **resumo a cada 15 s** e só rebusca a lista quando o total do resumo é diferente do número de alertas abertos na lista (alerta novo ou resolvido em outro lugar, como a telemetria ou o mobile). Resolver na própria tela ajusta o resumo em cache, sem rebuscar |
| Alerta levava 30 s | Era o intervalo de atualização da lista | O resumo, mais barato, é consultado a cada 15 s |
| Detalhe com 95 KB/min | A API não tem rota de "última leitura": devolve todo o histórico da máquina (~100 KB por semana), e a tela baixava tudo a cada minuto | O histórico passa a ser atualizado a cada 5 min e fica em cache nesse intervalo; os alertas da máquina continuam a cada 30 s (1 requisição pequena) |
| Mesmas listas baixadas a cada troca de tela | Sem validade de cache | Dados com menos de 30 s são reaproveitados entre telas (`staleTime`) |

**Atualizações ao sair da tela (critério 2):** o React Query já encerrava as consultas periódicas ao sair da tela e as pausava com a aba escondida. A medição comprova isso com 0 requisições nas duas situações, antes e depois.

**Dados antigos (critério 3):**
- **Tela parada:** quando uma tela passa de 2× o seu intervalo sem atualizar, ou a última atualização falha, aparece "Showing data from 14:32… these numbers may be out of date", com "Try again". Antes, uma falha de atualização no dashboard **apagava os números** e mostrava só o erro; agora os números ficam, com o aviso.
- **Leitura antiga:** no detalhe da máquina, cada métrica cuja última leitura passou de 15 min ganha o selo âmbar "No new reading for 1 h".
- **Tendência antiga:** no dashboard, quando o último ponto do gráfico fica mais de 2 intervalos atrás, aparece "No new telemetry since…".

## 7. Limitações

- Máquina local, um usuário e dados sintéticos: os números comparam versões da web, mas **não são teste de carga de produção**.
- A latência da API foi vista pelo navegador na mesma máquina, sem tempo de rede.
- Se, entre duas consultas do resumo, um alerta for resolvido e outro aberto, o total fica igual e a lista só se atualiza no próximo foco da janela, no botão de atualizar ou na próxima mudança. Uma rota de eventos por planta, ou um campo de "última alteração" no resumo, eliminaria esse caso.

## 8. Recomendações para o backend

1. `GET /api/machine-events/plant/{plantId}`, com paginação: a central passaria de N requisições para 1.
2. Rota de última leitura por máquina, ou paginação e filtro de período em `GET /api/machine-metrics/machine/{id}`: o detalhe deixaria de baixar ~100 KB para mostrar 4 números.
3. Um campo de última alteração dos eventos no resumo da planta, para detectar qualquer mudança com uma requisição.

## 9. Conclusão

Todas as metas foram atingidas no cenário de 20 máquinas:
- a central caiu de 40 para 4 requisições por minuto e o editor de 40 para 2, sem depender mais do número de máquinas;
- o detalhe da máquina baixa 75% menos dados;
- o alerta aparece em ~15 s, metade do tempo anterior;
- as atualizações param ao sair da tela e com a aba escondida;
- dados antigos são sinalizados nas três telas de monitoramento.
