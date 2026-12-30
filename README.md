# forecast_contact_center
Forecast e necessidade por intervalo de um contact center com SQL e Python (dados simulados)

## Sobre os dados

Dados **simulados**, gerados com apoio de IA a partir de premissas de negócio que defini para um contact center de telefonia móvel pós-paga. Não representam nenhuma empresa ou cliente real.

| Arquivo (pasta `bases/`) | Conteúdo |
| --- | --- |
| `base_intradiario_24meses_2025_2026.csv` | Visão diária, jan/2025 a dez/2026 (730 dias) |
| `base_intrahora_24meses_2025_2026.csv` | Intervalos de 30 minutos (35.040 linhas) |
| `eventos_atipicos_2025.csv` | Três dias com eventos atípicos em 2025 |

## Premissas

- Meta: nível de serviço mensal de 80% em até 20 segundos
- Faturamento: por chamada
- Praça São Paulo, escala 5x2, jornada de 7h12 (36h semanais), conforme Portaria MTE 2.141/2026, mediante convenção ou acordo coletivo (premissa do projeto)
- Base de cálculo: 3º dia de maior movimento (DMM)
- Perdas de 22,8%: almoço e pausas NR-17 (16,3%), treinamento (3%), feedback/monitoria (1,5%) e pausa particular (2%)

## Resultados de janeiro/2027

| Indicador | Resultado |
| --- | --- |
| Chamadas previstas no mês | 297.642 |
| Base de cálculo (3º DMM) | 12.752 chamadas |
| Horário de maior movimento | 10h |
| Agentes no pico | 114 |
| Agentes previstos no pico, com as perdas | 148 |
| Nível de serviço calculado para o dia base | 82,6% |

Para ter 114 agentes atendendo às 10h, é preciso prever 148.

## Limitações

- O cálculo por intervalo foi feito para o dia útil; sábados, domingos e feriado não foram calculados
- Não há escala, HC total, absenteísmo nem turnover
- O Erlang C não considera o abandono de chamadas
- O nível de serviço foi calculado para o dia base, não para o mês completo
- Dias acima da base, como 11/01, exigem ação específica

## Status do projeto

- [x] Carga e tratamento dos dados em SQL
- [x] Análise exploratória e gráficos
- [x] Previsão de referência, WAPE e viés
- [x] Modelo com calendário (WAPE de 5,5% no teste)
- [x] Previsão intrahora
- [x] Necessidade por intervalo com Erlang C

O código está em `notebooks/01_carga_e_sql.ipynb`.
