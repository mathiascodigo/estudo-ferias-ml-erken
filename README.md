# Estudo de férias: prever nutrientes de laboratório com machine learning

Reprodução, com código escrito por mim do zero, de parte do estudo:

> Lin, S.; Pierson, D. C.; Mesman, J. P. (2023). Prediction of algal blooms via data-driven machine learning models: an evaluation using data from a well-monitored mesotrophic lake. *Geoscientific Model Development*, 16, 35–46. [Artigo](https://gmd.copernicus.org/articles/16/35/2023/) · [código e dados dos autores](https://github.com/Shuqi-Lin/Erken_Algal_Bloom_Machine_Learning_Model) · Zenodo: doi 10.5281/zenodo.7149563

Este estudo faz parte da minha iniciação científica sobre predição de parâmetros de qualidade da água com machine learning ([repositório da IC](https://github.com/mathiascodigo/ic-ml-qualidade-agua), privado). A ideia é a mesma: usar o que é medido com facilidade para estimar o que exige laboratório.

## Recorte

- **Alvos:** fósforo total (TotP) e fosfato (PO4) do Lago Erken, Suécia.
- **Entradas:** clima, vazões, temperatura da água, gelo e as três variáveis do modelo físico do lago (thermD, MLD, W).
- **Treino e teste:** treino com 2004–2016, teste com 2017–2020, como no artigo.
- **Modelos:** linha de base, regressão linear e Gradient Boosting (scikit-learn).
- **Fora do recorte:** a previsão da clorofila e a rede LSTM (extras, se sobrar tempo).

## Como este código foi escrito

Todo o código deste repositório foi digitado por mim. O Claude (IA da Anthropic) foi usado só como tutor: explica conceitos com exemplos que não são do estudo, dá pistas quando eu travo e revisa o código sem reescrevê-lo. O autocompletar com IA do editor fica desligado. Os notebooks dos autores servem de gabarito e só são abertos depois de eu terminar cada etapa. O registro semana a semana está em [`diario.md`](diario.md).

## Etapas

Ritmo: 30 minutos por dia, de segunda a sábado.

- [ ] **1. Preparação** (14/12 a 20/12): ler o artigo, instalar Python e Jupyter, revisar o básico. Entrega: `resumo_artigo.md`.
- [ ] **2. Ler e limpar os dados** (21/12 a 03/01): `codigo/01_dados.py`.
- [ ] **3. Explorar** (04/01 a 17/01): `codigo/02_exploracao.py`, gráficos em `figuras/`.
- [ ] **4. Primeiro modelo** (18/01 a 31/01): linha de base e regressão linear, `codigo/03_primeiro_modelo.py`.
- [ ] **5. Gradient Boosting** (01/02 a 14/02): `codigo/04_boosting.py`.
- [ ] **6. Validação cruzada** (15/02 a 21/02): `codigo/05_validacao.py`.
- [ ] **7. Interpretar e comparar com o artigo** (22/02 a 28/02): `codigo/06_comparacao.py`.
- [ ] **8. Criticar o estudo** (01/03 a 14/03): validação por ano, sem as entradas do modelo físico, menos anos de treino. `codigo/07_critica.py`.
- [ ] **9. Levar para a IC** (início do semestre): o mesmo roteiro com os dados do Paraná, `codigo/08_tibagi.py`.
- [ ] **10. Fechar** (início do semestre): organizar o código e escrever o relatório de reprodução.

## Estrutura

```
README.md            este arquivo
diario.md            diário de bordo semanal
resumo_artigo.md     resumo do artigo (etapa 1)
codigo/              meus scripts, um por etapa
dados/               dados do estudo (não versionados; ver dados/LEIA-ME.md)
figuras/             gráficos gerados pelos scripts
resultados/          tabelas de métricas e comparações com o artigo
```

## Resultados

Preenchido ao longo do estudo.

| Alvo | Modelo | R² teste 2017–2020 | MAE | Artigo |
|---|---|---|---|---|
| Fósforo total | | | | |
| Fosfato | | | | |
