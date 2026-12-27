# 📊 RAIS Rio de Janeiro — Análise do Emprego Formal com Python, BigQuery e Power BI

## 🎯 Sobre o projeto

Este projeto tem como objetivo analisar o mercado de trabalho formal do estado do Rio de Janeiro utilizando dados da **RAIS (Relação Anual de Informações Sociais)**, disponibilizados pelo Ministério do Trabalho e Emprego (MTE).

A proposta é transformar arquivos públicos de grande volume em uma estrutura analítica organizada, permitindo investigar a distribuição dos empregos formais, os salários, o perfil dos trabalhadores, a movimentação do mercado de trabalho e as características dos estabelecimentos.

O projeto utiliza uma arquitetura de processamento e análise de dados combinando Python, Google Colab, Google BigQuery, SQL e Power BI.

**Problema de negócio:**

Onde estão concentrados os empregos formais do Rio de Janeiro? Quais setores apresentam melhores remunerações? Qual é o perfil dos trabalhadores? Quais municípios apresentam especialização econômica e quais setores demonstram oportunidades de crescimento?

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
|---|---|
| Python | Leitura, filtragem e preparação dos arquivos |
| Google Colab | Ambiente de execução do pipeline |
| Pandas | Manipulação e validação dos dados |
| Google BigQuery | Armazenamento, tratamento e modelagem SQL |
| SQL | Transformações, agregações e construção das tabelas |
| Power BI | Modelagem analítica, indicadores e dashboards |
| Git e GitHub | Versionamento e documentação do projeto |

## 🏗️ Arquitetura do projeto

O processamento está dividido em quatro grandes etapas:

**1. Extração e preparação — Python / Google Colab**

- Leitura dos arquivos originais da RAIS (.7z e .COMT).
- Identificação do formato, delimitador e codificação.
- Seleção das colunas necessárias.
- Filtragem dos registros referentes ao estado do Rio de Janeiro.
- Conversão dos dados para Parquet.
- Preparação para carregamento no BigQuery.

**2. Tratamento e modelagem — Google BigQuery / SQL**

- Padronização dos nomes das colunas.
- Tratamento de códigos inválidos e valores não informados.
- Tratamento de salários e variáveis demográficas.
- Construção das tabelas de dimensão e fatos.
- Aplicação de regras de qualidade e auditoria.
- Organização dos dados em modelo estrela.

**3. Exportação dos dados — Python / Google Colab**

- Consulta das tabelas finais.
- Exportação dos dados tratados em CSV.
- Organização dos arquivos em um pacote ZIP para utilização no Power BI.

**4. Visualização e análise — Power BI**

- Importação dos dados tratados.
- Configuração dos relacionamentos.
- Criação de medidas DAX.
- Construção de cinco páginas analíticas.
- Desenvolvimento de indicadores e análises geográficas.

## 🗂️ Modelagem de dados

Foi adotado o modelo dimensional estrela (Star Schema), separando tabelas fato e dimensões.

### Tabelas fato

| Tabela | Descrição |
|---|---|
| fato_vinculos | Perfil dos vínculos ativos em 31/12 |
| fato_movimentacao | Admissões e desligamentos ao longo do ano |
| fato_estabelecimentos | Características dos estabelecimentos e vínculos declarados |

### Tabelas dimensão

- dim_municipio
- dim_setor
- dim_porte
- dim_natureza
- dim_sexo
- dim_faixa_etaria
- dim_raca
- dim_escolaridade
- dim_ocupacao
- dim_mes
- dim_motivo

A modelagem dimensional permite organizar as análises, reduzir redundâncias e facilitar a construção de indicadores no Power BI.

## 📈 Dashboard — 5 páginas analíticas

O relatório foi planejado para responder a diferentes perguntas sobre o mercado de trabalho formal fluminense.

### 1. Visão geral do emprego formal

**Objetivo:** identificar a distribuição territorial dos empregos no estado.

Indicadores:
- Total de empregos formais.
- Quantidade de estabelecimentos.
- Salário médio.
- Participação feminina.

Visualizações:
- Mapa de empregos por município.
- Ranking dos dez municípios com maior quantidade de empregos.
- Distribuição por grandes setores econômicos.

**Insight investigado:** verificar o nível de concentração dos empregos na capital e nos principais municípios do estado.

### 2. Setores econômicos e salários

**Objetivo:** identificar os setores que mais empregam e aqueles que apresentam melhores remunerações.

Indicadores:
- Massa salarial.
- Salário médio.
- Quantidade de empregos por setor.
- Quociente Locacional (QL).

Visualizações:
- Dispersão entre quantidade de empregos e salário médio.
- Matriz de especialização econômica por região e setor.
- Ranking dos setores com maior massa salarial.

**Insight investigado:** identificar setores que combinam elevada participação no emprego com remunerações superiores à média estadual.

### 3. Perfil dos trabalhadores e desigualdade

**Objetivo:** analisar as características demográficas e educacionais dos trabalhadores.

Indicadores:
- Participação feminina.
- Diferença salarial entre homens e mulheres.
- Escolaridade.
- Idade média.

Visualizações:
- Remuneração por escolaridade e sexo.
- Distribuição dos empregos por raça/cor.
- Distribuição por faixa etária.

**Insight investigado:** avaliar diferenças salariais e de participação no mercado formal, considerando escolaridade e características dos trabalhadores.

### 4. Movimentação do mercado de trabalho

**Objetivo:** analisar a dinâmica de admissões e desligamentos.

Indicadores:
- Admissões.
- Desligamentos.
- Saldo de movimentação.
- Rotatividade.

Visualizações:
- Admissões e desligamentos por mês.
- Evolução do saldo acumulado.
- Distribuição dos motivos de desligamento.

**Insight investigado:** identificar períodos de maior contratação, retração do emprego e possíveis padrões de sazonalidade.

### 5. Perfil das empresas e estabelecimentos

**Objetivo:** compreender a estrutura empresarial relacionada ao emprego formal.

Indicadores:
- Quantidade de estabelecimentos.
- Vínculos por estabelecimento.
- Participação de empresas optantes pelo Simples Nacional.

Visualizações:
- Estabelecimentos e empregos por porte.
- Distribuição por natureza jurídica.
- Comparação entre municípios.

**Insight investigado:** avaliar a contribuição dos pequenos negócios para a geração de empregos formais no estado.

## 💡 Principais análises estratégicas

Além dos indicadores tradicionais, o projeto utiliza análises que permitem investigar características estruturais do mercado de trabalho.

### 1. Concentração geográfica do emprego

Investigar quanto os cinco maiores municípios representam do total de empregos formais do estado.

**Objetivo:** identificar a concentração territorial das oportunidades de trabalho.

### 2. Especialização econômica regional

Utilizar o Quociente Locacional (QL) para identificar setores com participação relativa elevada em determinados municípios.

A fórmula utilizada é:

QL = (Emprego do setor no município / Emprego total do município) ÷ (Emprego do setor no estado / Emprego total do estado)

Interpretação:
- QL maior que 1: especialização relativa do município naquele setor.
- QL igual a 1: participação equivalente à média estadual.
- QL menor que 1: participação relativa inferior à média estadual.

**Objetivo:** identificar vocações econômicas regionais e possíveis oportunidades de desenvolvimento.

### 3. Qualidade e remuneração do emprego

Cruzar quantidade de empregos, remuneração média e escolaridade.

**Objetivo:** identificar setores que concentram muitos trabalhadores, mas apresentam remunerações inferiores à média estadual.

### 4. Desigualdade salarial

Comparar a remuneração média entre homens e mulheres, inclusive por escolaridade.

**Objetivo:** investigar diferenças salariais e possíveis desigualdades estruturais.

### 5. Dinâmica de contratação e desligamento

Avaliar o saldo de movimentação e a rotatividade por setor e município.

**Objetivo:** identificar áreas com maior instabilidade e possíveis oportunidades de retenção de trabalhadores.

### 6. Participação dos pequenos negócios

Avaliar a participação dos estabelecimentos de menor porte no emprego formal.

**Objetivo:** compreender a importância dos pequenos negócios para a economia estadual.

> As análises acima representam hipóteses e perguntas de investigação. Os resultados quantitativos serão preenchidos após a execução do pipeline e a validação das bases.

## 🧮 Indicadores e medidas DAX

Entre os principais indicadores desenvolvidos estão:

| Indicador | Finalidade |
|---|---|
| Empregos | Total de vínculos ativos |
| Salário Médio Dez | Remuneração média de dezembro |
| Massa Salarial Dez | Soma das remunerações de dezembro |
| Idade Média | Idade média dos trabalhadores com informação válida |
| % Mulheres | Participação feminina nos vínculos |
| Gap Salarial F vs M | Diferença relativa de remuneração entre os sexos |
| Admissões | Total de admissões |
| Desligamentos | Total de desligamentos |
| Saldo | Diferença entre admissões e desligamentos |
| Rotatividade | Indicador de movimentação dos vínculos |
| Quociente Locacional | Especialização econômica regional |

## 🔎 Qualidade e tratamento dos dados

Um dos principais desafios do projeto é trabalhar com arquivos públicos de grande volume e inconsistências.

Foram estabelecidas regras de tratamento para:

- Padronização de nomes de colunas.
- Conversão de codificação Latin-1 para UTF-8.
- Tratamento de códigos inválidos.
- Identificação de registros sem informação de salário.
- Exclusão de salários inválidos das médias, preservando os vínculos.
- Padronização de faixas etárias.
- Auditoria dos registros entre as camadas raw, staging e fato.
- Comparação dos totais entre as bases de vínculos e estabelecimentos.

Um cuidado importante é não substituir salários ausentes por zero, evitando distorções nas médias salariais.

Também são mantidos registros aparentemente duplicados quando não existe identificador que permita concluir que representam efetivamente o mesmo vínculo ou estabelecimento.

## 📊 Auditoria e validação

O pipeline contempla verificações para avaliar:

1. Consistência dos totais entre as camadas raw, staging e fato.
2. Compatibilidade entre as bases de vínculos e estabelecimentos.
3. Percentual de registros sem informação em variáveis importantes.
4. Quantidade de vínculos sem remuneração válida.
5. Comparação dos totais de empregos com estatísticas oficiais do MTE.

Essas verificações são fundamentais para garantir maior confiabilidade nas análises.

## 📁 Estrutura do repositório

```text
rais-rj-analise/
│
├── README.md
│
├── notebooks/
│   └── rais_rj_pipeline.ipynb
│
├── dados/
│   ├── raw/
│   ├── processed/
│   └── exports/
│
├── sql/
│   ├── 01_staging.sql
│   ├── 02_dimensions.sql
│   ├── 03_facts.sql
│   └── 04_auditoria.sql
│
├── powerbi/
│   └── dashboard_rais_rj.pbix
│
└── imagens/
    ├── visao_geral.png
    ├── setores_salarios.png
    ├── perfil_trabalhadores.png
    ├── movimentacao.png
    └── empresas.png
```

*Observação: a estrutura acima é uma sugestão de organização do repositório. Ajuste os nomes e diretórios aos arquivos efetivamente publicados.*

## 🚀 Como executar o projeto

1. Criar um projeto no Google Cloud e habilitar o BigQuery.
2. Abrir o Google Colab.
3. Importar o notebook `rais_rj_pipeline.ipynb`.
4. Configurar o ID do projeto, ano de referência e modo de carregamento.
5. Disponibilizar os arquivos da RAIS.
6. Executar o pipeline para filtrar e preparar os dados do Rio de Janeiro.
7. Executar as etapas SQL no BigQuery.
8. Realizar as verificações de auditoria.
9. Exportar as tabelas finais em CSV.
10. Importar os arquivos no Power BI Desktop.
11. Configurar os relacionamentos e as medidas DAX.
12. Construir e validar as cinco páginas do dashboard.

**Importante:** a lógica do pipeline foi testada inicialmente com dados sintéticos. A execução com os arquivos originais e no BigQuery real, assim como a auditoria dos resultados, ainda precisa ser concluída.

## ⚠️ Limitações da análise

- A RAIS representa o emprego formal declarado, não abrangendo integralmente o mercado de trabalho informal.
- Os salários são valores nominais do ano de referência.
- Diferenças salariais brutas não comprovam discriminação.
- A análise de um único ano não permite estabelecer tendências históricas.
- A qualidade das conclusões depende da consistência das informações declaradas.
- Os códigos e rótulos das dimensões devem ser validados no layout oficial da RAIS correspondente ao ano analisado.

## 🎯 Competências demonstradas

Este projeto demonstra conhecimentos práticos em:

- Análise exploratória de dados.
- Engenharia e preparação de dados.
- Python e Pandas.
- SQL aplicado à análise de grandes volumes de dados.
- Google BigQuery.
- Modelagem dimensional e modelo estrela.
- Desenvolvimento de indicadores com DAX.
- Business Intelligence e visualização de dados.
- Análise geográfica e econômica.
- Auditoria e qualidade de dados.
- Comunicação de resultados e geração de insights.

## 📌 Fonte dos dados

**Ministério do Trabalho e Emprego — RAIS**

Portal oficial: https://www.gov.br/trabalho-e-emprego/

Os dados utilizados devem ser identificados pelo ano de referência e pela versão dos arquivos disponibilizados pelo MTE.

---

## 👨‍💻 Considerações finais

Este projeto busca demonstrar como dados públicos de grande volume podem ser transformados em informações estratégicas para compreender o mercado de trabalho de uma região.

Mais do que construir dashboards, a proposta é desenvolver um processo analítico completo: desde a extração e preparação dos dados até a modelagem, validação, visualização e interpretação dos resultados.

**O objetivo final é transformar dados em conhecimento para apoiar decisões econômicas, empresariais e políticas públicas relacionadas ao emprego formal no estado do Rio de Janeiro.**
