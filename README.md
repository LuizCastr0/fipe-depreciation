# Análise FIPE — Depreciação e Oportunidades de Mercado

---

## Parte 1 — Para quem vai consumir o projeto

Este projeto analisa o histórico completo de preços da tabela FIPE (5 milhões de registros, de 2001 até 2024) para responder uma pergunta simples: dado o comportamento histórico de depreciação de um veículo, o preço atual está caro, justo ou barato?

A partir disso, o sistema identifica automaticamente quais veículos estão subprecificados em relação ao que o modelo considera o "preço justo" dado o histórico da marca, modelo, combustível e idade do veículo.

### O que o projeto entrega

**Métrica de depreciação (IDPJ — Índice de Desvio de Preço Justo):** cada veículo recebe um score que representa o quanto seu preço atual desvia do preço justo estimado pelo modelo. Um score negativo acima de 15% é classificado como oportunidade de compra.

**Três análises de oportunidade:**

1. Por faixa de preço: a maior concentração de oportunidades está entre R$ 30k e R$ 150k, faixa com melhor liquidez de saída.
2. Por idade do veículo: veículos com 4 a 12 anos de uso apresentam o melhor equilíbrio entre deságio de tabela e custo de manutenção.
3. Por combustível e segmento: Gasolina/Flex até R$ 50k têm maior giro. Diesel entre R$ 50k e R$ 150k têm maior estabilidade de valor para formação de frota.

**Catálogo de oportunidades:** o notebook gera um CSV com score de oportunidade para todos os 5 milhões de registros, permitindo filtrar e priorizar ativos para compra.

**Relatório em PDF:** gerado automaticamente ao rodar o notebook, consolidando as análises e recomendações em formato executivo.

### Como rodar

```bash
# 1. Instale as dependências
pip install -r requirements.txt

# 2. Coloque o arquivo da base FIPE em:
data/raw/tabela_fipe_carros.csv

# 3. Abra e rode o notebook do início ao fim
jupyter notebook notebooks/01_analise.ipynb
```

O notebook detecta automaticamente o nome da coluna de preço no arquivo, então funciona mesmo se o CSV vier com nome diferente de "valor".

O relatório PDF é salvo em `relatorio/` e o CSV enriquecido com scores em `data/carros_fipe_enriquecido_oportunidades.csv`.

---

## Parte 2 — Documentação técnica

### O que foi feito, como foi feito e o que aprendi no processo

**Base de dados**

5.072.999 linhas, 10 colunas. Série histórica de janeiro de 2001 até o período mais recente disponível. O campo `ano_modelo = 32000` representa veículos zero km — isso não estava documentado e foi descoberto pela distribuição dos valores da coluna.

**Engenharia de features**

O primeiro problema foi a comparação temporal: um carro valendo R$ 30.000 em 2001 e outro valendo R$ 30.000 em 2024 são situações completamente diferentes em termos reais. A solução foi ancorar cada veículo ao seu preço de lançamento (o valor mais antigo disponível na série para aquele modelo e ano) e trabalhar com o ratio `valor_atual / valor_lancamento` como target do modelo, em vez do preço absoluto. Isso elimina o efeito da inflação sem precisar de série externa de IPCA, que dependeria de uma API e adicionaria fragilidade ao pipeline.

Features criadas:
- `idade_veiculo`: diferença entre o ano da consulta e o ano do modelo
- `ano_pesquisa` e `mes_calendario`: extraídos de `ano_mes` para capturar sazonalidade
- `valor_base_lancamento`: preço de referência zero km para o ratio

**Modelagem**

Testei duas abordagens antes de chegar no modelo final.

A primeira tentativa foi um modelo de depreciação exponencial ajustado via `scipy.curve_fit`, que é o modelo clássico da literatura econômica de ativos. Funcionou bem para marcas com histórico longo e comportamento regular (Fiat, Volkswagen, GM), mas quebrou para marcas de luxo e esportivos onde a depreciação não segue curva suave — o Lamborghini Huracan STO zero km, por exemplo, aprecia com o tempo em vez de depreciar.

A segunda tentativa foi um LightGBM leve, que resolveu os casos anômalos mas tinha MAPE em torno de 14% — aceitável mas não bom o suficiente para ser acionável como sinal de compra.

O modelo final foi um LightGBM com hiperparâmetros ajustados (mais árvores, profundidade maior, learning rate menor), que chamei de "LightGBM Heavy" no código. Esse chegou ao MAPE de 7.22% no conjunto de validação. Com esse nível de erro, o threshold de 15% de desvio para classificar como oportunidade tem margem razoável acima do ruído do modelo.

**Validação**

A validação foi feita por série temporal: os dados mais recentes (2024) foram separados como teste antes do treino, garantindo que o modelo nunca viu dados do futuro. Isso é necessário porque usar split aleatório em série temporal introduz data leakage — o modelo aprenderia padrões que não existiriam no momento da predição real.

Métricas obtidas no conjunto de teste:
- MAPE: 7.22%
- O modelo identificou 13.000+ veículos com desvio acima de 15% nos dados de 2024

**O que não funcionou como esperado**

O simulador interativo com ipywidgets foi implementado mas não está estável no Google Colab — os widgets renderizam no Jupyter local mas perdem a interatividade quando o notebook é aberto no Colab sem estado de kernel. Isso é uma limitação conhecida do ipywidgets em ambiente sem servidor persistente. A solução de contorno foi exportar o CSV completo com scores, que permite filtrar qualquer veículo sem depender do widget.

O FutureWarning do pandas sobre `observed=False` em groupby com categoria aparece no output mas não afeta o resultado — é uma mudança de comportamento padrão no pandas 2.x que será corrigida em versão futura do notebook.

**Estrutura de arquivos**

```
.
├── notebooks/
│   └── 01_analise.ipynb
├── data/
│   ├── raw/
│   │   └── tabela_fipe_carros.csv       # base original (não incluída no repo)
│   └── carros_fipe_enriquecido_oportunidades.csv  # gerado ao rodar
├── assets_relatorio/                    # gráficos gerados para o PDF
├── relatorio/                           # PDF executivo gerado
├── requirements.txt
└── README.md
```

**Dependências principais**

```
pandas==2.2.2
numpy==1.26.4
scipy==1.13.0
lightgbm==4.3.0
shap==0.45.1
plotly==5.22.0
ipywidgets==8.1.2
reportlab==4.1.0
```

---

### Próximos passos para tornar o projeto aplicável em produção

**1. Atualização automática dos dados**

A tabela FIPE é atualizada mensalmente. O pipeline hoje é manual — você baixa o CSV e roda o notebook. Num contexto produtivo, isso seria substituído por um job agendado (AWS Lambda + EventBridge Scheduler ou Airflow) que consulta a API pública da FIPE, appenda os novos registros ao histórico e dispara o retreino incremental do modelo.

**2. Retreino automático e monitoramento de drift**

O modelo foi treinado em dados até 2024. O mercado muda — o período do chip shortage (2021-2022) inverteu temporariamente a depreciação de seminovos, e o modelo treinado antes desse período teria errado sistematicamente. A solução é monitorar o MAPE em produção contra uma janela de dados recentes e disparar retreino quando o erro ultrapassar um threshold definido. MLflow ou DVC servem para versionar os modelos e comparar métricas entre versões.

**3. API REST**

O pipeline de predição (recebe as características de um veículo, retorna o preço justo estimado e o score de oportunidade) pode ser empacotado como uma API REST com FastAPI. Isso abre duas frentes: uso interno para o time de compras consultar veículos específicos em tempo real, e monetização B2B como ferramenta de validação de garantias para fintechs de crédito automotivo — que precisam estimar o valor real de um veículo dado como garantia de financiamento.

**4. Banco de dados em vez de CSV**

Com 5 milhões de registros e crescimento mensal, o CSV começa a ser problemático. A migração natural seria para um data lake (S3 + Athena para queries ad hoc) ou um banco colunar (Redshift, DuckDB) que suporte queries analíticas eficientes sobre o histórico completo.

**5. Dashboard interativo**

Substituir os gráficos estáticos do notebook por um dashboard em Streamlit ou Metabase, conectado ao banco de dados, que permita ao time de compras filtrar oportunidades por marca, faixa de preço e idade em tempo real, sem precisar rodar o notebook.
