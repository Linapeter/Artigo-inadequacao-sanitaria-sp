# Artigo: inadequação sanitária nos municípios urbanos de SP

Análise estatística da inadequação do esgotamento sanitário nos 347 municípios urbanos do Estado de São Paulo, com dados do Censo Demográfico 2022 e Modelos Lineares Generalizados (GLM).

Trabalho da disciplina SME0823 Modelos de Regressão e Aprendizado Supervisionado II (ICMC/USP, 2026/2).

## Resumo

A variável resposta é a contagem de domicílios particulares permanentes (DPP) com esgotamento inadequado. As covariáveis são:

- proporção de DPP com abastecimento de água inadequado;
- proporção de DPP com destino inadequado do lixo;
- rendimento nominal mediano domiciliar (em salários mínimos);
- proporção de DPP em vias sem pavimentação;
- proporção de DPP em vias sem calçada;
- número médio de moradores por domicílio.

Foram comparados os modelos Poisson, Quasi-Poisson, Binomial, Binomial Negativa e Beta-Binomial (aditivo e com termo quadrático para a água), com diagnóstico por resíduos simulados (DHARMa), análise de sensibilidade e validação cruzada com 5 folds. O modelo final é a Beta-Binomial quadrática.

## Estrutura

```
.
├── Trabalho_Reg_II.Rmd        # Código completo da análise (R Markdown)
├── Trabalho_Reg_II.html       # Saída renderizada do Rmd
├── data/
│   └── BASE2022_1.xlsx        # Base municipal construída a partir do Censo 2022
└── artigo/
    ├── 01-arquivoPrincipal.tex             # Artigo em LaTeX
    ├── 01-artigo.tex             # Artigo em LaTeX
    ├── artigo.pdf             # Artigo compilado em pdf
    ├── reference.bib          # Referências usadas no artigo
    └── figs/                  # Figuras usadas no artigo
```

## Como reproduzir

1. Clone o repositório e abra a pasta como projeto no RStudio.
2. Instale os pacotes (o chunk `instalar-pacotes` do Rmd tem a lista):

   ```r
   install.packages(c(
     "readxl", "MASS", "AER", "moments", "knitr", "rmarkdown", "corrplot", "car",
     "dplyr", "ggplot2", "scales", "patchwork", "glmmTMB", "DHARMa", "geobr", "sf"
   ))
   ```

3. Renderize o documento:

   ```r
   rmarkdown::render("Trabalho_Reg_II.Rmd")
   ```

Os mapas usam o pacote `geobr`, que baixa a malha municipal da internet na primeira execução.

## Fonte dos dados

Instituto Brasileiro de Geografia e Estatística (IBGE). Censo Demográfico 2022.

## Autoria

Lina Sun Young Park, sob orientação do Prof. Vicente Garibay Cancho (ICMC/USP).
