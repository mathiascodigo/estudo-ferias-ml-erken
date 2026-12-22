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

Ritmo: 6 blocos de 30 minutos por semana, em pelo menos 3 dias diferentes. Cada etapa termina com uma prova sem consulta nos dados da IC, e só passo adiante com nota 8 ou mais. Os exercícios do lago ficam em `codigo/`; as provas com dados da IC ficam no repositório privado.

- [x] **1. Preparação** (14/12 a 20/12): ler o artigo e revisar o básico de Python. `resumo_artigo.md`, `codigo/etapa1.ipynb`, `codigo/prova_etapa1.ipynb`.
- [ ] **2. Ler e limpar os dados** (21/12 a 03/01): `codigo/etapa2.ipynb`.
- [ ] **3. Explorar** (04/01 a 17/01): médias por mês, histogramas e correlação. `codigo/etapa3.ipynb`.
- [ ] **4. Primeiro modelo** (18/01 a 31/01): linha de base e regressão linear. `codigo/etapa4.ipynb`.
- [ ] **5. Gradient Boosting com validação por ano** (01/02 a 21/02): `codigo/etapa5.ipynb`.
- [ ] **6. Interpretar e comparar com o artigo** (22/02 a 28/02): `codigo/etapa6.ipynb`.
- [ ] **7. Criticar o estudo** (01/03 a 14/03): sorteio contra validação por ano, sem as entradas do modelo físico, menos anos de treino. `codigo/etapa7.ipynb`.
- [ ] **8. Conferir o código da IC e apresentar** (início do semestre): chegar a um resultado da IC com código próprio, relatório de reprodução e apresentação.

## Estrutura

```
README.md            este arquivo
diario.md            diário de bordo semanal
resumo_artigo.md     resumo do artigo (etapa 1)
codigo/              meus notebooks, um por etapa
dados/               dados do estudo (não versionados; ver dados/LEIA-ME.md)
figuras/             gráficos gerados pelos notebooks
resultados/          tabelas de métricas e comparações com o artigo
```

## Resultados

Preenchido ao longo do estudo.

| Alvo | Modelo | R² teste 2017–2020 | MAE | Artigo |
|---|---|---|---|---|
| Fósforo total | | | | |
| Fosfato | | | | |
