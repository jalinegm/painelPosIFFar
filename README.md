# Panorama dos Cursos de Pós-Graduação – IFFar

Este repositório contém o **Panorama dos Cursos de Pós-Graduação**, uma solução de Business Intelligence (BI) desenvolvida para a gestão, monitoramento e análise estratégica de indicadores acadêmicos vinculados à pós-graduação *lato sensu* no âmbito do Instituto Federal Farroupilha (IFFar).

O painel foi desenvolvido em Power BI, utilizando as linguagens DAX e M, seguindo boas práticas de versionamento por meio do Power BI Project (PBIP). Isso garante a organização, rastreabilidade do código-fonte e a evolução contínua do projeto.

---

## 🎯 Objetivo

Disponibilizar um painel interativo e dinâmico que permita:

- Consolidar e automatizar o processamento de dados acadêmicos curados pela Coordenação de Pós-Graduação;
- Monitorar o fluxo acadêmico através de indicadores de desempenho (KPIs);
- Acompanhar a evolução cronológica das matrículas através de séries históricas;
- Identificar a capilaridade e a demanda regional dos cursos através de espacialização geográfica;
- Atuar como ferramenta de suporte à tomada de decisão para otimização do planejamento educacional e transparência na gestão pública.

---

## 🔍 Módulos e Funcionalidades

A interface de visualização é estruturada em módulos interdependentes. Ao acessar o painel, a pessoa usuária tem à disposição:

- **Painel de Indicadores de Demanda:** Calcula e exibe em tempo real o quantitativo de inscritos, vagas ofertadas e a relação candidato/vaga (concorrência).
- **Monitoramento de Fluxo Acadêmico:** Utiliza medidores de desempenho para rastrear as taxas percentuais de ocupação de vagas (ingressantes) e a taxa de diplomação (concluintes).
- **Análise de Série Histórica:** Permite a visualização da evolução de matrículas desde 2010 até projeções futuras, por meio de gráficos de linha interativos.
- **Espacialização Geográfica:** Integra dados acadêmicos a uma interface de mapas para visualização da distribuição de demanda e polos.
- **Motor de Filtragem Multidimensional:** Possibilita o cruzamento ágil de variáveis por meio de Parâmetros de Campo, permitindo filtrar por:
  - Campus
  - Modalidade de ensino (EaD/Presencial)
  - Políticas de cotas
  - Status do curso (Ativo/Inativo)
  - Ano de Ingresso

---

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop** (Interface e visualização de dados)
- **Power BI Project (PBIP)** (Estruturação de arquivos para versionamento)
- **Git / GitHub** (Controle de versão)
- **Planilhas Eletrônicas em Nuvem** (Fonte de dados curada)
- **Linguagens:**
  - DAX (Data Analysis Expressions) para cálculos de medidas e KPIs
  - Power Query (M) para ETL (Extração, Transformação e Carga) dos dados

---

## 📍 Disponibilização Institucional

O painel garante a rastreabilidade e a transparência da gestão acadêmica e está disponível publicamente para a comunidade.

[ACESSE O PAINEL DE PÓS-GRADUAÇÃO](https://www.iffarroupilha.edu.br/p%C3%B3s-gradua%C3%A7%C3%A3o/p%C3%B3s-gradua%C3%A7%C3%A3o-apresenta%C3%A7%C3%A3o) para explorar os dados e indicadores.

---

## 📄 Licença

Este projeto é um software proprietário de **uso não comercial**.

✔ Uso institucional, acadêmico e educacional permitido  
❌ Uso comercial, venda ou sublicenciamento **não permitido**

Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.