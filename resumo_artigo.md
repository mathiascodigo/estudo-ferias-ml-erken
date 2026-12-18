# Resumo do artigo (etapa 1)

Escrever com as minhas palavras, em meia página:

* O que o estudo prevê, e a partir de quê?

Prevê quando algas em um lago vão crescer, com base em dados bem monitorados ao longo do ano. Os dados são parâmetros coletados diariamente do lago, e mais alguns que são previstos usando um modelo de Machine Learning. Data meteorológica, temperatura da água e corrente são coletadas automaticamente por hora. Já os dados mais químicos da água (NO, NH4, PO4, etc.) são coletados por meio de testes laboratoriais.

* Como os dados foram separados em treino e teste?

Os dados dos anos de 2004-2016 foram utilizados como treino, e o teste foi realizado nos dados dos anos de 2017-2020. Se por exemplo, o modelo usasse como base dados entre 2005-2015 e tentássemos prever parâmetros de 2010 por exemplo, seria muito mais fácil para o modelo pois ele já tem uma base de dados extremamente robusta para aquele período, e macularia o resultado.

* Que modelos foram usados e qual foi o resultado principal?

O modelo usado foi o Gradient Boost Regressor e uma rede neural de long short-term memory. Os modelos tiveram dificuldade em prever quando o crescimento de algas foi anormal, como no verão. O GBR tendo 4.22 mg m⁻³ de MAE e 6.27 mg m⁻³ de RMSE no workflow 2. 

* O que os autores apontam como limitação?

O que os modelo preveem é muito dependente dos dados. Quando eles foram testando em retirar um certo grupo de 3 anos de dados aleatoriamente, às vezes os dados simplesmente não apresentavam bons resultados. Isso me preocupa um pouco sobre minha IC, pois a quantidade e esparsidade de dados é um problema real.

