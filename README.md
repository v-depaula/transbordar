# TRANSBORDAR — Epidemiologia de Pessoas Transfemininas Vivendo com HIV/AIDS

Estudo de coorte retrospectivo com pessoas transfemininas acompanhadas no  
**Centro de Referência e Treinamento em DST/Aids (CRT-SP)**, São Paulo, Brasil.

## Objetivo

Identificar fatores sociodemográficos, clínicos e de tratamento associados a três desfechos:

| Sigla | Desfecho |
|-------|----------|
| **FVA** | Falha Virológica Atual |
| **FVP** | Falha Virológica Prévia |
| **AD**  | Abandono Documentado do tratamento ARV |

---

## Habilidades Técnicas

| Área | Ferramentas |
|------|-------------|
| Análise estatística | `statsmodels`, `scipy` — regressão logística, OR, IC 95%, testes T e Mann-Whitney |
| Visualização | `matplotlib`, `seaborn` — forest plots, histogramas, diagrama Sankey, gráficos de barras |
| Análise geoespacial | `geopandas`, `geoplot`, `fiona` — mapas coropléticos da Região Metropolitana de SP |
| Manipulação de dados | `pandas`, `numpy` — limpeza, recodificação, engenharia de variáveis |
| Geração de relatórios | `reportlab` — PDFs tabulados multi-seção com figuras |

---

## Organização dos Notebooks

> O GitHub às vezes falha ao renderizar notebooks. Use os links **nbviewer** abaixo para visualização garantida.

| Notebook | Conteúdo | Visualizar |
|----------|----------|------------|
| `01_demographics.ipynb` | Distribuição de idade (atual e ao diagnóstico), raça/cor, escolaridade; OR univariados e interação raça × idade | [![nbviewer](https://img.shields.io/badge/nbviewer-abrir-blue?logo=jupyter)](https://nbviewer.org/github/v-depaula/transbordar/blob/main/01_demographics.ipynb) |
| `02_geographic_analysis.ipynb` | Mapas coropléticos da RMSP: distribuição da coorte, nadir de CD4, episódios de sífilis, dependência de substâncias, uso de silicone industrial | [![nbviewer](https://img.shields.io/badge/nbviewer-abrir-blue?logo=jupyter)](https://nbviewer.org/github/v-depaula/transbordar/blob/main/02_geographic_analysis.ipynb) |
| `03_clinical_factors.ipynb` | Nadir de CD4, diagnóstico em fase AIDS, infecções oportunistas, ISTs (sífilis, HPV, HAV/HBV/HCV), saúde mental, dependência de substâncias, comorbidades | [![nbviewer](https://img.shields.io/badge/nbviewer-abrir-blue?logo=jupyter)](https://nbviewer.org/github/v-depaula/transbordar/blob/main/03_clinical_factors.ipynb) |
| `04_arv_analysis.ipynb` | OR de cada antirretroviral (ITRN, ITRNN, IP, II) para FVA/FVP/AD; análise por esquema (TDF/3TC/DTG, DTG, EFZ) | [![nbviewer](https://img.shields.io/badge/nbviewer-abrir-blue?logo=jupyter)](https://nbviewer.org/github/v-depaula/transbordar/blob/main/04_arv_analysis.ipynb) |
| `05_report_generation.ipynb` | Compila tabelas e figuras em relatórios PDF via ReportLab | [![nbviewer](https://img.shields.io/badge/nbviewer-abrir-blue?logo=jupyter)](https://nbviewer.org/github/v-depaula/transbordar/blob/main/05_report_generation.ipynb) |

> Execute os notebooks em ordem. O notebook 05 depende das imagens geradas pelos anteriores.

---

## Resultados Selecionados

As figuras abaixo estão incluídas no repositório e são geradas pelos notebooks 01–04.

**Forest plots — OR por faixa etária:**

| Figura | Desfecho |
|--------|----------|
| `Forest plot — FVA.png` | Falha Virológica Atual |
| `Forest plot — FVP.png` | Falha Virológica Prévia |
| `Forest plot — AD.png`  | Abandono Documentado |

**Outros:**
- `forest_plot_silicone_industrial.png` — impacto do uso de silicone industrial nos desfechos
- `forest_plot_mental_health_and_td.png` — saúde mental e abandono do tratamento
- `forestplot.png` — OR de antirretrovirais (FVA, FVP, AD)
- `sankey_hbv_serology.png` — sorologia HBV da coorte
- `mapa_nadir_cd4_regiao_metropolitana_sp.png` — distribuição geográfica do nadir de CD4

---

## Dados

Os dados são provenientes de prontuário clínico e **não estão incluídos** neste repositório  
em conformidade com a **LGPD** e os princípios éticos de pesquisa com dados sensíveis.

Consulte [`data/README.md`](data/README.md) para a descrição completa do esquema esperado,  
incluindo nomes de colunas e codificação das variáveis.

### Arquivos necessários

| Arquivo | Descrição |
|---------|-----------|
| `data/transbordar.csv` | Dataset principal (demográficos + clínicos + desfechos) |
| `data/tarv_prev_e_atual.csv` | Histórico de TARV (atual e prévia) por paciente |
| `data/infec_oportunistas.csv` | Infecções oportunistas e nadir de CD4 |
| `data/df_comor_silico.csv` | Comorbidades + silicone industrial |
| `data/ano_tarv_ist_diag.csv` | Ano de início da TARV, ISTs e diagnóstico |
| `data/ceps_consultados.csv` | Geocodificação de CEPs (bairro → distrito de SP) |
| `data/Distritos/SP_distritos_CD2022.shp` | Shapefile IBGE — distritos do município de SP |
| `data/Bairros/SP_bairros_CD2022.shp` | Shapefile IBGE — bairros |
| `data/Municipios/SP_Municipios_2024.shp` | Shapefile IBGE — municípios da RMSP |

> Os shapefiles IBGE são públicos e podem ser baixados em [ibge.gov.br](https://www.ibge.gov.br/geociencias/downloads-geociencias.html).

---

## Instalação

```bash
pip install -r requirements.txt
```
