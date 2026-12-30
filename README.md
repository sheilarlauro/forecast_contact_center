# forecast_contact_center
Forecast e necessidade por intervalo de um contact center com SQL e Python (dados simulados)

## Sobre os dados

Dados **simulados**, gerados com apoio de IA a partir de premissas de negócio que defini para um contact center de telefonia móvel pós-paga. Não representam nenhuma empresa ou cliente real.

| Arquivo (pasta `bases/`) | Conteúdo |
| --- | --- |
| `base_intradiario_24meses_2025_2026.csv` | Visão diária, jan/2025 a dez/2026 (730 dias) |
| `base_intrahora_24meses_2025_2026.csv` | Intervalos de 30 minutos (35.040 linhas) |
| `eventos_atipicos_2025.csv` | Três dias com eventos atípicos em 2025 |

## Status do projeto

- [x] Carga e tratamento dos dados em SQL
- [x] Análise exploratória e gráficos
- [x] Previsão de referência, WAPE e viés
- [x] Modelo com calendário (WAPE de 5,5% no teste)
- [x] Previsão intrahora
- [x] Necessidade por intervalo com Erlang C

O código está em `notebooks/01_carga_e_sql.ipynb`.
