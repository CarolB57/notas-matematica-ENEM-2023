
# Aplicação de Modelos de Regressão para Predição de Notas de Matemática no ENEM 2023

Este projeto investiga **como o perfil socioeconômico e escolar de quem está concluindo o ensino médio se relaciona com a nota de Matemática no ENEM**. Usando os microdados do ENEM 2023, divulgados pelo INEP, três modelos de regressão foram treinados e comparados: **Ridge**, **Random Forest** e **LightGBM**.

**Resultado principal:** as variáveis socioeconômicas explicam **cerca de 30% da variação das notas**, e modelos mais flexíveis quase não superam o modelo linear. Isso indica que o limite de desempenho está nas variáveis disponíveis, e não na escolha do modelo.

---

## Sumário

- [Dados](#dados)
- [Pré-processamento](#pré-processamento)
- [Modelagem](#modelagem)
- [Resultados](#resultados)
- [Principais conclusões](#principais-conclusoes)
- [Limitações](#limitações)
- [Como executar](#como-executar)

---

## Dados

- **Fonte:** [Microdados do ENEM 2023 – INEP](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem)
- **Por que 2023:** a partir da edição de 2024, o INEP passou a divulgar o questionário socioeconômico e as notas em bases separadas, sem uma chave que permita ligá-las. Por isso, 2023 foi escolhida como a edição mais recente em que é possível relacionar o perfil de cada participante à sua nota.
- **Variável-alvo:** nota de Matemática (`NU_NOTA_MT`).

### Recorte da amostra

|Filtro|Motivo|
|---|---|
|Presentes na prova de Matemática|Quem faltou não tem nota a ser prevista|
|Concluintes do ensino médio em 2023 (`TP_ST_CONCLUSAO == 2`)|Garante a informação sobre o tipo de escola e uma população mais homogênea|
|Cor/raça declarada (exclusão dos códigos 0 e 6)|A nota média desse grupo não difere substancialmente da média geral|
|Tipo de escola informado|Restavam apenas 5 participantes sem essa informação|

**Amostra final:** 1.043.269 participantes.

### Variáveis utilizadas

|Variável|Descrição|Tipo|
|---|---|---|
|`Q006`|Renda familiar|Ordinal|
|`Q001` / `Q002`|Escolaridade do pai / da mãe|Ordinal (com resposta "não sei")|
|`Q024`|Computador em casa|Ordinal|
|`Q025`|Acesso à internet|Binária|
|`TP_ESCOLA`|Escola pública ou privada|Binária|
|`TP_SEXO`|Sexo|Binária|
|`TP_FAIXA_ETARIA`|Faixa etária|Ordinal|
|`TP_COR_RACA`|Cor/raça|Nominal|
|`REGIAO`|Região do local da prova (a partir de `SG_UF_PROVA`)|Nominal|

---

## Pré-processamento

As transformações foram divididas em duas etapas, para evitar vazamento de informação entre os conjuntos:

**Antes da divisão (regras fixas, que não dependem dos dados):**

- Conversão das respostas do questionário (A, B, C...) em números ordenados (0, 1, 2...).
- Codificação das variáveis binárias em 0/1.
- Agrupamento dos estados em regiões.

**Depois da divisão (ajustadas apenas no conjunto de treino):**

- _One-hot encoding_ de cor/raça e região.
- Na escolaridade dos pais, a resposta "não sei" foi substituída pela mediana do treino, e uma coluna indicadora marca quem deu essa resposta.
- Padronização das variáveis ordinais (somente na regressão Ridge).

**Divisão dos dados:** 70% treino, 15% validação e 15% teste, com semente fixa. Os hiperparâmetros foram escolhidos no conjunto de validação, e o conjunto de teste foi usado uma única vez, para a comparação final. Dado o tamanho da base, uma validação simples foi suficiente, sem validação cruzada.

---

## Modelagem

|Modelo|Ajuste de hiperparâmetros|
|---|---|
|**Ridge**|Busca em grade do coeficiente de penalização α (de 10⁻⁵ a 10⁸)|
|**Random Forest**|Busca aleatória (`RandomizedSearchCV` com `PredefinedSplit`) sobre profundidade, mínimo de observações por folha, fração de amostras e de variáveis|
|**LightGBM**|Otimização bayesiana com Optuna, com _early stopping_ no conjunto de validação|

A interpretação dos modelos usou a **importância por permutação**, calculada no conjunto de teste, e os **coeficientes da regressão Ridge**.

---

## Resultados

### Desempenho

|Modelo|RMSE treino|RMSE validação|RMSE teste|R² teste|
|---|---|---|---|---|
|Baseline (média)|–|–|≈ 128,7|0,00|
|Ridge|107,64|107,38|107,38|0,30|
|Random Forest|106,80|106,66|106,78|0,31|
|LightGBM|106,52|106,27|106,41|0,32|

- Os erros de treino, validação e teste são praticamente iguais em todos os modelos, ou seja, **não há sobreajuste**.
- O LightGBM teve o melhor resultado, mas reduziu o erro em apenas cerca de 1 ponto em relação à Ridge.

### Fatores mais associados à nota

Os três modelos concordaram sobre as variáveis mais importantes: **renda familiar, tipo de escola e sexo**, nessa ordem. Pelos coeficientes da Ridge, mantidas as demais características constantes:

- Estudar em **escola privada** está associado a uma nota cerca de **47 pontos maior**;
- Participantes do **sexo feminino** têm nota prevista cerca de **31 pontos menor**;
- **Um desvio-padrão a mais de renda familiar** está associado a cerca de **23 pontos a mais**.

A **faixa etária** ganhou importância nos modelos baseados em árvores. Uma explicação possível é que o efeito da idade não é linear, uma vez que a nota cai de forma acentuada entre os mais jovens e se estabiliza a partir dos 20 anos, padrão compatível com o atraso escolar.

---
<a id="principais_conclusoes"></a>
## <a id="principais-conclusoes"></a>Principais conclusões

- O perfil socioeconômico explica uma parcela relevante, mas limitada, do desempenho em Matemática ($R^2$ entre 30% e 32%).
- Como modelos não lineares quase não superaram a regressão linear, o limite está nas variáveis disponíveis. Participantes com perfis idênticos têm notas muito diferentes, provavelmente por fatores ausentes da base, como trajetória escolar, qualidade da escola e hábitos de estudo.
- A concordância entre os três modelos sobre os fatores mais importantes reforça a robustez dos resultados.

---

## Limitações

- Os resultados indicam **associações, e não relações de causa e efeito**.
- A análise se restringe aos concluintes do ensino médio na edição de 2023, após os filtros descritos.
- Restrições de acesso adotadas pelo INEP em conformidade com a LGPD, como a retirada da identificação da escola, limitam a inclusão de variáveis potencialmente relevantes.

---

## <a id="como-executar"></a>Como executar

1. Clone o repositório:

```bash
git clone https://github.com/CarolB57/notas-matematica-ENEM-2023.git
cd notas-matematica-ENEM-2023
```

2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Baixe os [microdados do ENEM 2023](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem) e coloque o arquivo `MICRODADOS_ENEM_2023.csv` na pasta do projeto. O arquivo tem vários GB e não está incluído no repositório.
4. Abra e execute o notebook.

### Tecnologias

Python · pandas · NumPy · scikit-learn · LightGBM · Optuna · Matplotlib
