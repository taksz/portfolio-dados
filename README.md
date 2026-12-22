# Portfólio de Dados

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
</p>

Projetos de análise de dados, Python e SQL, feitos durante meus estudos de Ciência da Computação na UDF.

## Projetos

1. **[analise-vendas](analise-vendas/)** — Análise de vendas de e-commerce: geração de dataset, carga em SQL (SQLite), consultas de negócio, análise exploratória com pandas em notebook Jupyter, comparação com dados reais do IBGE (API SIDRA) e dashboard em Power BI, com versão web em Streamlit. [Ver README do projeto](analise-vendas/README.md) | [Ver notebook](analise-vendas/notebooks/analise_exploratoria.ipynb) | [Demonstração ao vivo](https://dashboard-vendas-vxtp.onrender.com).
2. **[etl-dados-df](https://github.com/taksz/etl-dados-df)** — Pipeline ETL (extração → transformação → validação → carga) da inflação oficial (IPCA) de Brasília: consome a API pública do IBGE com requests e novas tentativas, achata o JSON, aplica 6 regras de qualidade antes de gravar, carrega em SQLite de forma idempotente e registra tudo com logging. *Repositório próprio.* [Ver repositório](https://github.com/taksz/etl-dados-df).
3. **[modelo-preditivo](https://github.com/taksz/modelo-preditivo)** — Classificação com pandas e scikit-learn sobre a base pública Bank Marketing (UCI): separação treino/teste estratificada, comparação com baseline, validação cruzada, análise de overfitting e remoção de vazamento de dados, tudo em um notebook Jupyter. *Repositório próprio.* [Ver repositório](https://github.com/taksz/modelo-preditivo) | [Ver notebook](https://github.com/taksz/modelo-preditivo/blob/main/notebooks/modelo_preditivo.ipynb).
4. **[gastos-df](https://github.com/taksz/gastos-df)** — Site interativo "Para onde vai o dinheiro do DF": mostra quanto o Governo do Distrito Federal pagou de 2019 até hoje, por área, órgão e fornecedor, com busca, comparação ano a ano e tema claro e escuro. Um robô em Python baixa os arquivos oficiais de dados abertos (ZIP com CSV em latin-1), agrega em streaming, valida antes de gravar (tudo ou nada, com trava contra queda do total) e protege a privacidade: pessoas físicas, folha de pagamento e repasses entre órgãos aparecem só somados. A página é HTML, CSS e JavaScript puros, sem biblioteca de gráficos, e o GitHub Actions roda os testes e publica no GitHub Pages. *Repositório próprio.* [Ver repositório](https://github.com/taksz/gastos-df) | [Demonstração ao vivo](https://taksz.github.io/gastos-df/).

Outros projetos meus, de automação e desenvolvimento web, ficam em repositórios próprios no [meu perfil](https://github.com/taksz).

## Sobre mim

Estudante do 6º semestre de Ciência da Computação (UDF), Brasília - DF. Busco estágio em Dados, Automação, Python ou TI.
