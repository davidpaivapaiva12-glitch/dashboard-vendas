# 📊 Dashboard de Vendas

Dashboard interativo de vendas feito com Python, Streamlit e Plotly a partir de um arquivo CSV de exemplo.

## O que mostra

- Faturamento total (indicador principal)
- Vendas por produto (gráfico de barras)
- Vendas por mês (gráfico de linha)

## Tecnologias

- Python
- Pandas
- Streamlit
- Plotly

## Estrutura do projeto

```
dashboard-vendas/
├── app.py            # aplicação Streamlit
├── dados.csv         # dados de exemplo (colunas: data, produto, valor)
├── requirements.txt
└── README.md
```

## Como executar

```bash
pip install -r requirements.txt
streamlit run app.py
```

O dashboard abre no navegador em `http://localhost:8501`.

## Dados

O arquivo `dados.csv` tem as colunas `data`, `produto` e `valor`. Para usar outros dados, basta substituir o arquivo mantendo essas mesmas colunas.
