# Luis Fernando Araujo Martins

**Engenharia de Dados e IA · Suprimentos e Contratos · Gestão de Obsolescência**

São José dos Campos, SP (Brasil)
[LinkedIn](https://www.linkedin.com/in/lfam-luisfernando) · [luis.araujo.martins@gmail.com](mailto:luis.araujo.martins@gmail.com)

---

## Sobre mim

Sou engenheiro aeronáutico de formação e tenho mais de 9 anos de experiência em Suprimentos, Compras e Gestão de Contratos, nos setores aeronáutico, de óleo e gás e automotivo. Na Embraer, trabalhei com compras de pós-venda, gestão de estoques globais de peças de reposição e reparo e gestão de obsolescência de componentes aeronáuticos, com base no padrão SD-22 e na S3000L. Na Transpetro, atuei com Strategic Sourcing, elaboração de RFIs e apresentação de resultados à gerência. Na General Motors, fiz análise financeira de contratos para identificar savings e cost avoidance.

Hoje trabalho na área de Segurança da Informação da Petrobras, onde mapeei do zero o processo de contratação de TI e SI (em BPMN e checklist interativo), levanto com as áreas demandantes os prazos e percentuais de multas contratuais e acompanho os reajustes pelos índices oficiais, como IPCA e IGP-M.

Nos meus projetos de dados, uso machine learning e IA para resolver problemas reais: desenvolvi um modelo de detecção de anomalias em pedidos e apliquei IA generativa para transformar processos de compra em fluxos e checklists. Meu diferencial é conhecer o processo de compra e o contrato por dentro e transformar isso em dado confiável e indicador de decisão.

## Ferramentas e tecnologias

**Ciência de dados, machine learning e IA**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

Machine learning não supervisionado (detecção de anomalias) · Estatística aplicada (testes t e Mann-Whitney U) · Engenharia de features · IA generativa

**Engenharia de dados e business intelligence**
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003B57?style=for-the-badge)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?style=for-the-badge&logo=googledatastudio&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

**DevOps, processos e base industrial**
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![SAP](https://img.shields.io/badge/SAP_MM-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)

Scrum · Lean, PDCA, Kaizen, 5W2H e SIPOC · BPMN · Gestão de obsolescência (DMSMS, SD-22, S3000L) · Gestão de contratos e Strategic Sourcing

## Projetos em destaque

| Projeto | O que resolve | Tecnologias |
| --- | --- | --- |
| [**Detecção de Anomalias em Pedidos de E-commerce**](https://github.com/LuisFernandoLFAM) | Modelo de machine learning não supervisionado que sinaliza pedidos fora do padrão em 90.335 pedidos (4.517 sinalizados). Inclui engenharia de features com janelas de histórico sem vazamento de dados, validação estatística (teste t e Mann-Whitney U) e diagnóstico de viés ao unir bases incompatíveis. Desenvolvido na Squad de Data Quality do Programa de Estágio em Dados e IA (EmpregaDados). | Python, PySpark, scikit-learn (Isolation Forest), Delta Lake, SciPy |
| [**Pipeline de Dados em Tempo Quase Real**](https://github.com/LuisFernandoLFAM) | Ingestão de pedidos em ciclos de 10 minutos com idempotência por checkpoint, contrato de dados na camada Silver, quarentena de registros corrompidos e camada Gold com KPIs de faturamento, ticket médio e custo de frete. Desenvolvido na Squad 2 do mesmo programa. | Databricks, PySpark, ADLS Gen2, SQL Server, Looker Studio |
| [**Índices de Reajuste de Contratos**](https://github.com/LuisFernandoLFAM/indices-reajuste-contratos) | Base de índices (IPCA, IGP-M, INCC-DI, ICTI e outros) com pipeline em camadas e uma calculadora de reajuste, incluindo a fórmula paramétrica usada em editais. Coleta as séries do Banco Central e do Ipeadata. | Databricks, PySpark, Delta Lake, Python, GitHub Pages |
| [**Compras da FAB no PNCP**](https://github.com/LuisFernandoLFAM/compras-fab-pncp) | Pipeline sobre as contratações públicas do Comando da Aeronáutica no Portal Nacional de Contratações Públicas, com 4 camadas, tabelas de indicadores e 11 regras de detecção de dados inconsistentes. | Python, DuckDB, SQL, API REST |
| [**Lakehouse Sísmico**](https://github.com/LuisFernandoLFAM/lakehouse-sismico) | Pipeline de ponta a ponta com arquitetura medalhão (Bronze, Silver e Gold) sobre terremotos de 2025 da USGS e da EMSC, com Job agendado. Já processou 29.323 e 79.516 eventos. | Databricks, PySpark, Auto Loader, Unity Catalog, Delta Lake |
| [**Controle de Férias**](https://github.com/LuisFernandoLFAM/plt-controle-ferias) | Sistema que substitui uma planilha de férias por uma solução de dados, com regras da CLT, histórico de alterações e banco SQLite que roda no navegador. Projeto em construção. | HTML, JavaScript, SQLite (sql.js), Python |

## Atualmente

- Desenvolvendo projetos de dados e IA aplicados a compras públicas e gestão de obsolescência na aviação.
- Estudando certificações em nuvem (Azure e AWS).

## Formação

- Pós-Graduação em Engenharia de Dados e IA, Anhanguera (concluída em 2026)
- MBA em Gestão Estratégica em Compras, UNOPAR (2023)
- MBA em Gestão de Projetos e Metodologias Ágeis, Descomplica (2022)
- Bacharelado em Administração, Centro Educacional São Lucas (2022)
- Bacharelado em Engenharia Aeronáutica, ETEP Faculdades (2017)
- Tecnologia em Manutenção de Aeronaves, FATEC (2012)
- Gestão de Tecnologias Emergentes, Unifesp (certificado)

## Estatísticas do GitHub

![Estatísticas do GitHub](https://github-readme-stats.vercel.app/api?username=LuisFernandoLFAM&show_icons=true&theme=default&hide_border=true)

![Linguagens mais usadas](https://github-readme-stats.vercel.app/api/top-langs/?username=LuisFernandoLFAM&layout=compact&theme=default&hide_border=true)

## Vamos conversar

Estou aberto a oportunidades em **Engenharia de Dados (Júnior ou Pleno), Análise de Dados e BI, Analytics Engineer** e em posições de **Suprimentos e Contratos**, remotas ou híbridas.

Também gosto de trocar ideias sobre compras públicas, gestão de obsolescência, dados, engenharia aeronáutica e manutenção aeronáutica. Se fizer sentido para você, me chame no LinkedIn.
