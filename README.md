# Regressão linear: resumo para o exame

Resumo visual de regressão linear simples e múltipla, feito para estudar para o exame de Aprendizagem Supervisionada (Mestrado em Ciência de Dados para Empresas, 2026/27). É uma só página, sem dependências nem passo de build.

## O que tem

- **Recta de mínimos quadrados interactiva**: arrastam-se os pontos ou mexe-se nos coeficientes e vê-se a SQRes, o R² e o r a mudar.
- **Output do `summary()` do R anotado**: cada número tem uma nota; ao passar o rato, a nota e a linha do output acendem-se juntas.
- **Pressupostos**: galeria de gráficos de resíduos bons e maus, quadro com os testes (Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, VIF) e réguas com os limiares.
- **Outliers e influência**, **selecção de variáveis** (AIC, forward, backward, stepwise), **previsão e validação** (treino/teste, MAE, RMSE, k-fold).
- **Armadilhas**: 18 afirmações falsas frequentes, com a correcção.
- **Código R** pronto a copiar, do modelo à validação.

Funciona em ecrã largo e no telemóvel, com tema claro e escuro (segue o do sistema).

## Estrutura

```
public/index.html   a página: HTML, CSS e JavaScript num só ficheiro
netlify.toml        configuração do Netlify (pasta publicada e cabeçalhos)
```

## Ver localmente

Abrir `public/index.html` no browser chega. Para a ver servida, como no Netlify:

```
python -m http.server 8000 --directory public
```

e abrir http://localhost:8000.

## Publicar no Netlify a partir do GitHub

1. Criar um repositório vazio no GitHub e enviar esta pasta:

   ```
   git init
   git add .
   git commit -m "Resumo de regressão linear"
   git branch -M main
   git remote add origin https://github.com/<utilizador>/resumo-regressao-linear.git
   git push -u origin main
   ```

2. No Netlify: **Add new site → Import an existing project → GitHub** e escolher o repositório.
3. Nas opções de build não é preciso mudar nada: o `netlify.toml` já diz que não há comando de build e que a pasta publicada é `public`. Carregar em **Deploy**.
4. Opcional: em **Site configuration → Change site name** escolher um endereço mais curto.

A partir daí, cada `git push` para `main` actualiza o site sozinho.

## Actualizar a página

Editar `public/index.html`, depois:

```
git add .
git commit -m "Descrição da alteração"
git push
```

## Notas

- **Tipos de letra**: Inter e Source Serif 4, das Google Fonts. Sem ligação à internet, a página usa Georgia e a fonte do sistema.
- **Cabeçalhos**: o `netlify.toml` define uma Content Security Policy que só deixa carregar recursos da própria página e das Google Fonts. Se um dia a página passar a carregar outro recurso externo (uma imagem, uma biblioteca), é preciso acrescentar esse domínio à política.
- **Materiais da cadeira**: os slides e as fichas não estão no repositório. A página cita-os pelo número da página.
- É um resumo pessoal de estudo, não material oficial da cadeira. Os números dos exemplos vêm dos slides, das fichas e do Exercício Integrador da Aula 3.
