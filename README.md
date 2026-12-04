# Leonardo Damaceno

**Desenvolvedor Python · Backend, APIs & Engenharia de Dados**  
Graduando em **Big Data e Inteligência Analítica na PUCPR**, focado na construção de APIs REST, pipelines de ingestão/processamento de dados e modelagem em bancos relacionais e geoespaciais.

Busco oportunidade de **estágio ou posição júnior** em desenvolvimento backend, engenharia de dados, APIs ou automação.

- **Formação:** Big Data e Inteligência Analítica — PUCPR
- **Foco técnico:** Python, FastAPI, PostgreSQL/PostGIS, SQL, pipelines de dados e Docker
- **Contato:** [LinkedIn](https://www.linkedin.com/in/leonardo-damaceno-63699b398/) · [GitHub](https://github.com/yanpefnsc)

---

## Projetos em Destaque

### 1. [SPRain](https://github.com/yanpefnsc/sprain) · *Projeto colaborativo*
Plataforma B2B de inteligência climática e resiliência logística para análise de risco pluviométrico, restrições físicas de veículos pesados e cálculo de rotas alternativas sobre malha **PostGIS/pgRouting**.

- **Stack comprovada:** Python, FastAPI, Pydantic v2, PostgreSQL, PostGIS, pgRouting, `asyncpg`, Docker Compose, pytest, GitHub Actions
- **Minhas contribuições:** arquitetura do backend FastAPI (`api/app/`), modelagem e scripts SQL/PostGIS (`db/ci/`), motor de roteamento resiliente e cache por tenant, workers de telemetria climática (Open-Meteo/CGE), integração de tarifas ARTESP e dossiê de backtest, importação de manifesto CSV, webhooks assinados via HMAC-SHA256 com criptografia Fernet e suítes de testes/CI.
- **Equipe:** desenvolvido em colaboração com [Hyak00](https://github.com/Hyak00) (observabilidade, cotas/planos, backup PostGIS, homologação) e [SrPoggers](https://github.com/YoshiroD) (painel web operacional, restrições DER e testes E2E).

### 2. [Flood Fusion SP](https://github.com/yanpefnsc/flood-fusion-sp) · *Projeto colaborativo*
Pipeline ponta a ponta de coleta, extração de entidades, normalização temporal e fusão espaço-temporal que cruza notícias e boletins oficiais do CGE/SAISP para mapear vias intransitáveis em Itaquera (São Paulo).

- **Stack comprovada:** Python, Pydantic v2, Requests, BeautifulSoup4/`lxml`, GeoPandas, OSMnx, Shapely, pytest, GitHub Actions
- **Minhas contribuições:** coletor G1 com deduplicação por hash SHA-256 e modelos Pydantic (`src/scraper/`), geocodificação de logradouros na malha OpenStreetMap e fusão espaço-temporal com buffer de 300 m em SIRGAS 2000 / UTM 23S (`src/spatial/`), correções no parser CGE e normalização temporal, orquestração CLI (`main.py`) e testes unitários.
- **Equipe:** desenvolvido em colaboração com [Hyak00](https://github.com/Hyak00) (download SAISP/CGE, NER e normalizador temporal inicial) e [SrPoggers](https://github.com/YoshiroD) (painel web Leaflet e servidor HTTP local).

### 3. [Orbital Climate Simulator](https://github.com/yanpefnsc/orbital-climate-simulator) · *Projeto individual*
Simulador conceitual e painel interativo em Python para explorar trade-offs operacionais de uma frota simulada de drones atmosféricos, com persistência relacional em SQLite, visualização Matplotlib e exportação de telemetria.

- **Stack comprovada:** Python, Streamlit, SQLite (`sqlite3`), NumPy, pandas, Matplotlib, pytest, GitHub Actions

---

## Competências Técnicas Evidenciadas

| Área | Evidência nos repositórios |
| --- | --- |
| **Python & Qualidade** | Programação orientada a objetos, tipagem, `asyncio`, CLI com `argparse`, testes automatizados (`pytest`, `unittest`) e CI |
| **APIs & Segurança** | FastAPI, Pydantic v2, `pydantic-settings`, RBAC, rate limiting, webhooks HMAC-SHA256, criptografia Fernet e proteção anti-SSRF |
| **Dados & Bancos** | PostgreSQL, PostGIS, pgRouting, SQLite, SQL (`asyncpg`, `psycopg2`), pandas, NumPy, GeoPandas, OSMnx, Shapely |
| **Infraestrutura & Fluxo** | Docker, Docker Compose multi-serviço, Git (branches, PRs e revisão de código), Linux e GitHub Actions |
