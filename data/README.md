# Estrutura dos Dados

Os dados desta pesquisa são de prontuário clínico e **não estão disponíveis publicamente**  
por razões de privacidade (LGPD) e ética em pesquisa.

Esta pasta deve conter os arquivos abaixo para executar os notebooks.

---

## `transbordar.csv` — Dataset principal

Separador: `;`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id_crt` | int | Identificador do paciente no CRT-SP |
| `idade_atual` | int | Idade atual (anos) |
| `idade_diagnostico` | int | Idade ao diagnóstico de HIV (anos) |
| `data_diagnostico` | str | Data do diagnóstico (`DD/MM/YYYY`) |
| `uf_residencia` | str | UF de residência atual |
| `mun_residencia` | str | Município de residência atual |
| `uf_diagnostico` | str | UF onde ocorreu o diagnóstico |
| `estado_de_nascimento` | str | Estado de nascimento |
| `cep` | str | CEP de residência |
| `raca/cor` | str | Raça/cor autodeclarada |
| `escolaridade` | str | Nível de escolaridade |
| `falha_atual` | float | Falha virológica atual (0/1) |
| `falha_previa` | float | Falha virológica prévia (0/1) |
| `abandono_documentado` | float | Abandono documentado do tratamento (0/1) |
| `nadir_cd4` | float | Nadir de CD4 (células/mm³) |
| `silicone_industrial` | float | Uso de silicone industrial (0/1) |
| `possui_comorbidades` | float | Possui ao menos uma comorbidade (0/1) |
| `Ansiedade` … `Dep. de Substâncias` | float | Condições de saúde mental (0/1 cada) |
| `Maconha` … `Tabaco` | float | Substâncias de uso (0/1 cada) |
| `sifilis_*` | float | Episódios de sífilis (múltiplas colunas, 0/1) |
| `outra_ist_previa` | float | IST prévia ao HIV (0/1) |
| `Sífilis` … `Herpes` | float | ISTs prévias específicas (0/1 cada) |
| `HAV` / `HBV` / `HCV` / `HPV` | float | Sorologias / ISTs (0/1) |

---

## `tarv_prev_e_atual.csv`

Histórico de antirretrovirais (TARV atual e prévia) em formato REDCap.

Colunas: `ID CRT`, desfechos (Sim/Não), e colunas `TARV atual (choice=ARV)` /  
`TARV prévia (choice=ARV.versão)` com valores `Checked` / `Unchecked`.

---

## `infec_oportunistas.csv`

Dados de infecções oportunistas, nadir de CD4 e variáveis clínicas adicionais.

Colunas esperadas: `ID CRT`, `Nadir de CD4`, desfechos (Sim/Não), `Teve infecção oportunista?`,  
`Data do Diagnóstico`, `Raça/Cor`, `Escolaridade`, `CEP`, `O diagnóstico foi em fase AIDS?`,  
colunas de infecções oportunistas específicas (Neurotoxoplasmose … Salmonelose).

---

## `df_comor_silico.csv`

Separador: `;`  
Colunas: `id_crt`, `possui_comorbidades` (Sim/Não), `silicone_industrial` (Sim/Não),  
desfechos `falha_atual`, `falha_previa`, `abandono_documentado`.

---

## `ano_tarv_ist_diag.csv`

Separador: `;`  
Colunas: `id_crt`, desfechos, `ano_inicio_tarv`, `outra_ist_no_diag`,  
`diagnostico_fase_aids`, colunas de ISTs ao diagnóstico (choice=...).

---

## Shapefiles IBGE

Baixar em: https://www.ibge.gov.br/geociencias/downloads-geociencias.html

- `Distritos/SP_distritos_CD2022.shp` — Distritos do Censo 2022, município de São Paulo
- `Bairros/SP_bairros_CD2022.shp` — Bairros do Censo 2022
- `Municipios/SP_Municipios_2024.shp` — Municípios do estado de SP (2024)

---

## `ceps_consultados.csv`

Separador: `;`  
Colunas: `cep`, `bairro`, `localidade` (município), `uf`.  
Gerado por consulta à API ViaCEP para os CEPs da coorte.
