<h1 align="center">Jader Santos</h1>

<p align="center">
  <b>Engenharia e análise de dados · IA aplicada · Desenvolvimento full stack · DevOps</b><br>
  Recife, PE
</p>

<p align="center">
  <a href="https://jadersantos.com.br"><img src="https://img.shields.io/badge/jadersantos.com.br-0a5cff?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Site pessoal"></a>
  <a href="https://www.linkedin.com/in/msantosjader"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:msantos.jader@gmail.com"><img src="https://img.shields.io/badge/Email-111111?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

Crio aplicações completas e automatizo o que ainda é feito à mão: sistemas web, apps e pipelines de dados, do código à infraestrutura. Antes disso, fui auditor independente por mais de 10 anos, especializado em controles internos, processos e auditoria de demonstrações financeiras.

## Agora

- Desenvolvo projetos sob medida pelo **[Linhas e Colunas](https://linhasecolunas.com.br)**.
- Analista de Operações e Dados na **C2P Soluções Financeiras**: automação, conciliação e integração de dados do mercado financeiro.
- Líder de Desenvolvimento no **[Núcleo Open Source](https://github.com/nos-cesar-school)** da CESAR School.
- Estudando Ciência de Dados e IA na **CESAR School** e DevOps na **Aponti (FAP)**.

## Atividade

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=msantosjader&amp;locale=pt_BR&amp;hide_border=true&amp;background=00000000&amp;ring=5B93FF&amp;fire=5B93FF&amp;currStreakLabel=5B93FF&amp;sideLabels=A9B1BD&amp;sideNums=EEF1F5&amp;currStreakNum=EEF1F5&amp;dates=A9B1BD&amp;stroke=30363D">
    <img src="https://streak-stats.demolab.com?user=msantosjader&amp;locale=pt_BR&amp;hide_border=true&amp;background=00000000&amp;ring=0A5CFF&amp;fire=0A5CFF&amp;currStreakLabel=0A5CFF&amp;sideLabels=555B66&amp;sideNums=111111&amp;currStreakNum=111111&amp;dates=555B66&amp;stroke=E3E6EA" alt="Total de contribuições no GitHub e sequência de dias com contribuições, incluindo repositórios privados">
  </picture>
</p>

## Projetos

| Projeto | O que é | Stack |
|---|---|---|
| **[Aedes BI](https://github.com/msantosjader/aedes-bi)** · [no ar](https://aedesbi.linhasecolunas.com.br) | Vigilância do *Aedes aegypti*: app de campo offline, pipeline de dados e painel com mapa. Piloto em validação. | Go, Python, Prefect, PySpark, PostgreSQL/PostGIS, Preact, TypeScript |
| **[Juntos](https://juntos.captha.com.br)** | Fotos e vídeos de eventos enviados pelos convidados por QR Code, com moderação e mural ao vivo. Produto da Captha, desenvolvido pelo Linhas e Colunas. | Django, HTMX, PostgreSQL, Redis, Celery, Cloudflare R2, GitHub Actions |
| **[oci-personal](https://github.com/msantosjader/oci-personal)** | A infraestrutura onde meus projetos rodam: rede privada, três servidores ARM, balanceador de carga, firewall e backup, tudo em Terraform. | Terraform, OCI, cloud-init, Tailscale |
| **[NOS Hub](https://github.com/nos-cesar-school/hub)** | Portal do Núcleo Open Source da CESAR School, com testes de acessibilidade (WCAG 2.2 AA). | Vite, JavaScript, Playwright, axe-core |
| **[rfb-cnpj-etl](https://github.com/msantosjader/rfb-cnpj-etl)** | ETL dos dados abertos de CNPJ da Receita Federal para SQLite ou PostgreSQL. | Python, SQL |

Também construí, para clientes, uma plataforma de ativação de marca para um evento esportivo e um agente de IA que transforma a foto de um cardápio num cardápio pronto para impressão. Os detalhes estão no [meu site](https://jadersantos.com.br/#projetos).

## Infraestrutura

Desenhei e mantenho a nuvem onde rodam meus projetos:

- **Uma única entrada pública:** balanceador de carga aberto só para HTTP e HTTPS. Os servidores ficam numa rede privada, sem IP público.
- **Proxy reverso** com HTTPS automático, limite de requisições, bloqueio por país e login com Google nas ferramentas internas.
- **Portas liberadas sob demanda** entre as máquinas, e administração só pela Tailscale, sem SSH aberto na internet.
- **Banco de dados separado**, com pool de conexões e backup diário.
- **Deploy por CI/CD:** testes, varredura de vulnerabilidades e uma única imagem do staging à produção, sem chave fixa guardada.
- **Infraestrutura como código:** tudo em Terraform, com cada mudança num pull request.

## Tecnologias

**Dados**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)

**Back-end e front-end**<br>
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![HTMX](https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white) ![Preact](https://img.shields.io/badge/Preact-673AB8?style=flat-square&logo=preact&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

**Cloud e DevOps**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Oracle Cloud](https://img.shields.io/badge/OCI-F80000?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Automação e IA**<br>
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

## Certificações

OCI 2025 Generative AI Professional · OCI 2025 Architect Associate · OCI 2025 Observability Professional · AWS Academy Cloud Foundations
