# Regressão linear: resumo para o exame

Resumo visual de regressão linear simples e múltipla, feito para estudar para o exame de Aprendizagem Supervisionada (Mestrado em Ciência de Dados para Empresas, 2026/27). É uma só página, sem dependências nem passo de build.

## O que tem

- **Recta de mínimos quadrados interactiva**: arrastam-se os pontos ou mexe-se nos coeficientes e vê-se a SQRes, o R² e o r a mudar.
- **Output do `summary()` do R anotado**: cada número tem uma nota; ao passar o rato, a nota e a linha do output acendem-se juntas.
- **Pressupostos**: galeria de gráficos de resíduos bons e maus, quadro com os testes (Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, VIF) e réguas com os limiares.
- **Outliers e influência**, **selecção de variáveis** (AIC, forward, backward, stepwise), **previsão e validação** (treino/teste, MAE, RMSE, k-fold).
- **Armadilhas**: 18 afirmações falsas frequentes, com a correcção.
- **Auto-teste**: 50 afirmações de verdadeiro ou falso, em rondas de 10 ou todas de uma vez; a justificação só aparece depois da resposta, e no fim dá para repetir as erradas.
- **Código R** pronto a copiar, da importação dos dados à validação.

Funciona em ecrã largo e no telemóvel, com modo claro e escuro: por omissão segue o do sistema, e o botão na barra de navegação muda-o (a escolha fica guardada no browser).

## Estrutura

```
public/index.html   a página: HTML, CSS e JavaScript num só ficheiro
netlify.toml        configuração do Netlify (pasta publicada e cabeçalhos)
```
