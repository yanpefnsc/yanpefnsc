# Leonardo Damaceno
Estudante de Big Data e Inteligência Analítica na PUCPR | Backend Python, APIs & Dados  
Em busca de **estágio** em Backend Python, APIs, Automação ou Engenharia de Dados  
leonardofonsecadmc@gmail.com · [LinkedIn](https://www.linkedin.com/in/leonardo-damaceno-63699b398/)

---

## Projetos

### [Orbital Climate Simulator](https://github.com/yanpefnsc/orbital-climate-simulator) · `Individual`
Simula a operação de uma frota de drones atmosféricos para medir trade-offs de combustível, área coberta e decaimento ao longo do tempo.

- Modelei a lógica da simulação (`ClimateSimulator` e `Drone`) com perfis regionais e linha do tempo sem mutar o estado da frota.
- Implementei persistência relacional em SQLite (`sqlite3`) com chave estrangeira, além de painel em Streamlit com exportação CSV e executor CLI.
- Adicionei testes unitários com `pytest` e validação contínua no GitHub Actions.

`Stack: Python · Streamlit · SQLite · NumPy · pandas · Matplotlib · pytest · GitHub Actions`

### [SPRain](https://github.com/yanpefnsc/sprain) · `Colaborativo`
Ajuda transportadoras a decidir entre manter a rota ou acionar um desvio seguro durante chuvas fortes, considerando restrições de caminhões, pedágios e risco de alagamento.

- Desenvolvi a base do backend em FastAPI (`api/app/`) e scripts SQL/PostGIS/pgRouting (`db/ci/`) para cálculo de rotas resilientes por empresa.
- Construí pipelines de coleta climática (Open-Meteo/CGE), integração de tarifas ARTESP e importação de manifesto CSV com validação de esquema.
- Implementei webhooks por tenant assinados com HMAC-SHA256 e segredo cifrado em Fernet, além de testes automatizados e setup Docker.

Colaboração com [Hyak00](https://github.com/Hyak00) (observabilidade, cotas, backup PostGIS e homologação) e [SrPoggers](https://github.com/YoshiroD) (painel web operacional, restrições DER e testes E2E).  
`Stack: Python · FastAPI · Pydantic · PostgreSQL · PostGIS · pgRouting · asyncpg · Docker · pytest · GitHub Actions`

### [Flood Fusion SP](https://github.com/yanpefnsc/flood-fusion-sp) · `Colaborativo`
Cruza notícias locais com boletins da Defesa Civil (CGE/SAISP) para gerar um mapa das ruas que ficaram intransitáveis durante chuvas intensas em São Paulo.

- Implementei o coletor RSS do G1 com validação em Pydantic v2 e deduplicação por hash SHA-256 (`src/scraper/`).
- Desenvolvi a geocodificação na malha do OpenStreetMap (`OSMnx`) e a fusão espaço-temporal com buffer de 300 m em SIRGAS 2000 / UTM 23S (`src/spatial/`).
- Estruturei a orquestração do pipeline (`main.py`), correções no parser CGE/normalização temporal e testes unitários em `pytest`.

Colaboração com [Hyak00](https://github.com/Hyak00) (download SAISP/CGE e NER/normalizador inicial) e [SrPoggers](https://github.com/YoshiroD) (painel web Leaflet e servidor local).  
`Stack: Python · Pydantic · Requests · BeautifulSoup4 · GeoPandas · OSMnx · Shapely · pytest`

---

## Competências Técnicas

- **Python & Testes:** orientação a objetos, tipagem, `asyncio`, scripts CLI e testes automatizados com `pytest`
- **Backend & APIs:** FastAPI, Pydantic, autenticação por `X-API-Key` com controle de acesso (RBAC), rate limiting e webhooks assinados
- **Dados & Bancos:** PostgreSQL, PostGIS, pgRouting, SQLite, SQL (`asyncpg`, `psycopg2`), pandas, NumPy e GeoPandas / Shapely
- **Infraestrutura & Fluxo:** Docker, Docker Compose, Git (branches e Pull Requests) e GitHub Actions
