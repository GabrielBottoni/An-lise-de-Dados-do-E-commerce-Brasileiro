## Base de dados

Este projeto utiliza o conjunto de dados público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado gratuitamente no Kaggle.

A base reúne aproximadamente 100 mil pedidos realizados entre 2016 e 2018, contendo informações sobre clientes, pedidos, produtos, vendedores, pagamentos e entregas.

**Fonte:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

### Como obter os dados

Para executar o projeto localmente, siga as etapas:

1. Acesse a página do conjunto de dados no Kaggle:
   https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

2. Faça login ou crie uma conta gratuita no Kaggle.

3. Clique no botão **Download** para baixar o arquivo compactado contendo os arquivos CSV.

4. Extraia o conteúdo do arquivo ZIP.

5. Copie os arquivos CSV extraídos para a pasta `data/raw/` do projeto.

A estrutura deverá ficar semelhante a esta:

```text
analise-dados-ecommerce-brasileiro/
│
├── data/
│   ├── raw/
│   │   ├── olist_orders_dataset.csv
│   │   ├── olist_order_items_dataset.csv
│   │   ├── olist_products_dataset.csv
│   │   ├── olist_customers_dataset.csv
│   │   ├── olist_sellers_dataset.csv
│   │   ├── olist_order_payments_dataset.csv
│   │   ├── olist_order_reviews_dataset.csv
│   │   ├── olist_geolocation_dataset.csv
│   │   └── product_category_name_translation.csv
│   │
│   └── processed/
│
├── notebooks/
│   └── 01_exploracao_dados.ipynb
│
├── README.md
└── requirements.txt
```

**Importante:** os arquivos originais não estão incluídos neste repositório. É necessário baixá-los diretamente do Kaggle e adicioná-los localmente antes de executar o notebook.

Os dados tratados e os resultados das análises são gerados durante a execução do projeto.
