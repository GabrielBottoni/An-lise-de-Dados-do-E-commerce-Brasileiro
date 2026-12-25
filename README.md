# Análise de Dados do E-commerce Brasileiro

**Um projeto de análise exploratória de dados utilizando informações reais do comércio eletrônico brasileiro.**

## Sobre o projeto

Este projeto tem como objetivo analisar dados de um e-commerce brasileiro, buscando identificar padrões de comportamento dos consumidores, desempenho comercial, distribuição geográfica das vendas e eficiência logística.

A análise utiliza o conjunto de dados público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado no Kaggle, que reúne informações sobre pedidos, clientes, produtos, vendedores e entregas.

O projeto faz parte do meu desenvolvimento em Análise de Dados, com foco na aplicação prática de Python, exploração de dados, construção de indicadores e interpretação de resultados.

## Objetivos

- Explorar e compreender a estrutura dos dados.
- Identificar valores ausentes, duplicidades e possíveis inconsistências.
- Analisar o comportamento das vendas e o desempenho das categorias de produtos.
- Investigar a evolução mensal dos pedidos e do faturamento.
- Avaliar a distribuição geográfica dos clientes e das vendas.
- Analisar indicadores logísticos, tempos de entrega e cumprimento dos prazos estimados.
- Desenvolver conclusões a partir dos dados e identificar oportunidades de investigação.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Linguagem utilizada na análise |
| Pandas | Manipulação, limpeza e análise dos dados |
| NumPy | Operações e cálculos numéricos |
| Matplotlib | Construção de visualizações |
| Seaborn | Visualização e exploração de relações entre variáveis |
| Jupyter Notebook | Desenvolvimento e documentação das análises |

## Base de dados

Este projeto utiliza o conjunto de dados público **Brazilian E-Commerce Public Dataset by Olist**, disponibilizado gratuitamente no Kaggle.

A base reúne aproximadamente 100 mil pedidos realizados entre 2016 e 2018, contendo informações sobre clientes, pedidos, produtos, vendedores, pagamentos e entregas.

**Fonte:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

### Como obter os dados

Os arquivos originais não estão incluídos neste repositório. Para executar o projeto localmente, siga as etapas:

1. Acesse a página do conjunto de dados no Kaggle.
2. Faça login ou crie uma conta gratuita.
3. Clique no botão **Download** para baixar o arquivo compactado.
4. Extraia o conteúdo do arquivo ZIP.
5. Copie os arquivos CSV extraídos para a pasta `data/raw/` do projeto.

Os arquivos necessários incluem:

- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_products_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_geolocation_dataset.csv`
- `product_category_name_translation.csv`

**Importante:** os nomes dos arquivos devem ser mantidos para que os caminhos utilizados no notebook funcionem corretamente.

## Estrutura do projeto

```text
analise-dados-ecommerce-brasileiro/
│
├── data/
│   ├── raw/                 # Dados originais baixados do Kaggle
│   └── processed/           # Dados tratados
│
├── notebooks/
│   └── 01_exploracao_dados.ipynb
│
├── README.md
└── requirements.txt
```

## Resultados da análise exploratória

### 1. Qualidade e integridade dos dados

Na análise inicial da tabela de pedidos, foram identificados:

- **99.441 registros** analisados.
- **8 variáveis** identificadas.
- Nenhuma linha integralmente duplicada.
- Nenhum identificador de pedido duplicado.
- **4.908 valores ausentes** identificados.
- **1.359 possíveis inconsistências** entre aprovação e envio à transportadora.
- **23 possíveis inconsistências** entre envio e entrega ao cliente.

Os resultados reforçam a importância de avaliar a qualidade dos dados antes da construção dos indicadores e interpretações.

### 2. Desempenho comercial e distribuição geográfica

A análise geográfica demonstrou que os estados com maior volume de pedidos não são necessariamente aqueles com maior ticket médio. São Paulo lidera em faturamento e quantidade de pedidos, enquanto a Paraíba apresentou o maior ticket médio.

Também foi identificada uma concentração significativa do faturamento na região Sudeste:

- São Paulo representa aproximadamente **38,33% do faturamento**.
- São Paulo, Rio de Janeiro e Minas Gerais, juntos, representam aproximadamente **63,38%**.

Na análise municipal, São Paulo, Rio de Janeiro e Belo Horizonte lideraram o faturamento. Outros centros urbanos, como Brasília, Curitiba, Campinas, Porto Alegre e Salvador, também apresentaram participação relevante.

A concentração das vendas também foi observada dentro dos estados. No Acre, Rio Branco representou aproximadamente 86,95% do faturamento estadual, enquanto Maceió concentrou 55,28% em Alagoas.

Esses resultados evidenciam a relevância dos principais centros urbanos para o desempenho comercial, além de diferentes padrões de concentração geográfica entre os estados.

### 3. Desempenho logístico

Foram analisados **96.478 pedidos entregues**, considerando o tempo entre a compra e o recebimento pelo cliente.

| Indicador | Resultado |
|---|---:|
| Tempo médio de entrega | 12,56 dias |
| Tempo mediano de entrega | 10,22 dias |
| Tempo médio até a transportadora | 2,85 dias |
| Tempo médio em transporte | 9,33 dias |
| Entregues antes da estimativa | 91,89% |
| Entregues após a estimativa | 8,11% |

Os percentuais de cumprimento do prazo consideram 96.470 pedidos com datas válidas para comparação. Oito pedidos entregues não possuíam informações suficientes para esse cálculo.

### 4. Diferenças logísticas entre estados

A comparação entre os estados revelou diferenças relevantes no cumprimento dos prazos estimados.

- **Alagoas:** maior percentual de atrasos, com 23,93%.
- **Rondônia:** menor percentual de atrasos, com 2,88%.
- **São Paulo:** 5,89% de atrasos e tempo médio de entrega de 8,76 dias.
- **Amazonas:** tempo médio de entrega de 26,43 dias, apesar de apresentar apenas 4,14% de atrasos.

A correlação entre o tempo médio de entrega e o percentual de atrasos apresentou coeficiente de aproximadamente **0,28**, indicando uma associação positiva fraca.

Esse resultado demonstra que velocidade de entrega e cumprimento dos prazos estimados são indicadores distintos e devem ser avaliados conjuntamente.

### 5. Comportamento mensal dos atrasos

A comparação mensal entre Alagoas e São Paulo revelou padrões diferentes de desempenho logístico.

Alagoas apresentou maior variabilidade, com percentuais expressivos de atrasos em abril de 2017 (47,62%), julho de 2017 (46,67%) e março de 2018 (40,74%).

São Paulo manteve índices geralmente menores, mas apresentou um aumento expressivo em agosto de 2018, quando a taxa de atrasos chegou a 15,61%.

A investigação complementar dos pedidos paulistas nesse período identificou diferenças entre vendedores, tanto na proporção de atrasos quanto nos tempos de preparação e transporte. Entretanto, os dados disponíveis não permitem atribuir diretamente a responsabilidade pelos atrasos a vendedores específicos.

### 6. Conclusão da análise exploratória

A análise identificou uma concentração relevante do faturamento em determinados estados e municípios, além de diferenças expressivas no desempenho logístico entre as regiões brasileiras.

Embora a maioria dos pedidos entregues tenha chegado antes da data estimada, foram observadas variações nos tempos de entrega e no cumprimento dos prazos. As investigações complementares também identificaram possíveis inconsistências cronológicas nos registros.

Os resultados reforçam a importância de analisar conjuntamente indicadores comerciais, geográficos e logísticos, considerando as limitações e a qualidade dos dados disponíveis.

*Os resultados apresentados são exploratórios e representam associações observadas no conjunto de dados, não necessariamente relações de causalidade.*

## Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/GabrielBottoni/analise-dados-ecommerce-brasileiro.git
```

### 2. Acesse a pasta do projeto

```bash
cd analise-dados-ecommerce-brasileiro
```

### 3. Crie um ambiente virtual

```bash
python -m venv .venv
```

Ative o ambiente no Windows:

```bash
.venv\Scripts\activate
```

### 4. Instale as dependências

```bash
pip install -r requirements.txt
```

### 5. Disponibilize os dados

Baixe a base no Kaggle conforme as instruções da seção [Base de dados](#base-de-dados) e coloque os arquivos CSV originais na pasta `data/raw/`.

### 6. Execute o notebook

Abra o projeto no VS Code ou Jupyter Notebook e execute:

`notebooks/01_exploracao_dados.ipynb`

## Próximas etapas

- [ ] Finalizar a organização e documentação do notebook.
- [ ] Preparar e validar as tabelas para análise em SQL.
- [ ] Criar um banco de dados relacional no MySQL.
- [ ] Reproduzir análises e desenvolver consultas SQL.
- [ ] Construir um dashboard interativo no Power BI.
- [ ] Consolidar os principais indicadores em uma apresentação visual.

## Autor

**Gabriel Bottoni**

- [LinkedIn](https://www.linkedin.com/in/gabrielbottoni/)
- [GitHub](https://github.com/GabrielBottoni)
