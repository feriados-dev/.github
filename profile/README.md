<div align="center">

<img src="../assets/logo.svg" alt="feriados.dev" width="360"/>

<br/>

**REST API de feriados brasileiros — nacionais, estaduais e municipais**

[![API Status](https://img.shields.io/website?url=https%3A%2F%2Fapi.feriados.dev%2Fhealth&label=API&style=flat-square&color=16a34a)](https://api.feriados.dev/health)
[![Municípios](https://img.shields.io/badge/munic%C3%ADpios-5.570-16a34a?style=flat-square)](https://feriados.dev)
[![Estados](https://img.shields.io/badge/estados-27-16a34a?style=flat-square)](https://feriados.dev)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-16a34a?style=flat-square)](https://feriados.dev)

</div>

---

## O que é o feriados.dev?

**feriados.dev** é uma API REST gratuita que cobre todos os feriados do Brasil:

- 🇧🇷 **Nacionais** — feriados que valem em todo o território
- 🏛️ **Estaduais** — feriados de cada um dos 26 estados + Distrito Federal
- 🏙️ **Municipais** — feriados das cidades, incluindo todas as capitais
- 📅 **2024, 2025 e 2026** — com feriados móveis calculados (Carnaval, Páscoa, Corpus Christi)

---

## Início rápido

```bash
# Feriados nacionais de 2026
curl "https://api.feriados.dev/api/v1/holidays?year=2026&type=national"

# Feriados de São Paulo em 2026
curl "https://api.feriados.dev/api/v1/holidays?city=SP-sao-paulo&year=2026"

# Próximos feriados de uma cidade
curl "https://api.feriados.dev/api/v1/holidays/next?location=PR-curitiba&limit=5"
```

---

## Endpoints principais

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/api/v1/holidays` | Buscar feriados com filtros |
| `GET` | `/api/v1/holidays/year/:year` | Todos os feriados de um ano |
| `GET` | `/api/v1/holidays/next` | Próximos feriados de uma localidade |
| `GET` | `/api/v1/holidays/range` | Feriados em um período |
| `GET` | `/api/v1/locations/search` | Buscar cidade ou estado |
| `GET` | `/api/v1/locations/states` | Listar todos os estados |
| `GET` | `/api/v1/locations/municipalities` | Listar municípios |

---

## Cobertura

| | Total |
|---|---|
| Municípios | **5.570** |
| Estados com feriados estaduais | **26 + DF** |
| Anos cobertos | **2024 · 2025 · 2026** |
| Tipos de feriado | nacional · estadual · municipal · facultativo |

---

## Exemplos de código

Veja o repositório [`examples`](https://github.com/feriados-dev/examples) com exemplos prontos em:

**cURL · JavaScript · Python · PHP · Go · Ruby · Java · C#**

---

<div align="center">

[📖 Documentação](https://feriados.dev) · [💻 Exemplos de código](https://github.com/feriados-dev/examples) · [🐛 Reportar problema](https://github.com/feriados-dev/examples/issues)

</div>
