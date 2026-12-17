# Detec-o-de-Anomalias-em-Transa-es-em-Python


# Detecção de Fraude em Cartão de Crédito

Projeto de Machine Learning desenvolvido para identificar transações fraudulentas em cartões de crédito utilizando dados reais altamente desbalanceados.

## 1. O Problema e o Desbalanceamento
Em operações reais de cartão de crédito, as fraudes representam uma parcela mínima das transações. Neste dataset, **99,83% das transações são normais (Classe 0)** e apenas **0,17% são fraudes (Classe 1)**.

Por causa desse desbalanceamento extremo, a **acurácia engana**: um modelo ingênuo que classifica todas as transações como "normais" atinge mais de 99,8% de acurácia, mas falha em detectar qualquer fraude. Por isso, a avaliação do projeto foca exclusivamente na **Classe 1 (Fraude)** utilizando três métricas principais:
* **Recall (Revocação):** Mede quantas das fraudes reais o modelo conseguiu capturar (prioridade para evitar prejuízo financeiro).
* **Precisão:** Mede quantas das transações bloqueadas como fraude eram realmente fraudulentas (evita bloquear cartões de clientes legítimos).
* **F1-Score:** Média harmônica que equilibra Precisão e Recall.

## 2. Preparação dos Dados
O dataset é carregado diretamente via URL no notebook (sem necessidade de armazenar arquivos pesados no repositório) e passa pelas seguintes etapas:
* **Transformação Logarítmica (`np.log1p`):** Aplicada na coluna `Amount` (gerando `Amount_log`) para reduzir a forte assimetria causada por transações de valores muito altos.
* **Divisão Estratificada (`stratify=y`):** Separação de 80% para treino e 20% para teste garantindo que a proporção de 0,17% de fraudes seja mantida exatamente igual nos dois conjuntos.
* **Padronização (`StandardScaler`):** Ajustado apenas nos dados de treino (`fit_transform`) e aplicado nos dados de teste (`transform`) para evitar vazamento de dados (*data leakage*).

## 3. Comparação entre os Modelos
Foram treinados três algoritmos distintos, utilizando técnicas de ponderação para dar maior peso à classe minoritária (fraude):

| Modelo | Precisão (Fraude) | Recall (Fraude) | F1-Score (Fraude) |
| :--- | :---: | :---: | :---: |
| **Regressão Logística** (Baseline) | `[0.XX]` | `[0.XX]` | `[0.XX]` |
| **Random Forest** (`class_weight='balanced'`) | `[0.XX]` | `[0.XX]` | `[0.XX]` |
| **XGBoost** (`scale_pos_weight`) | `[0.XX]` | `[0.XX]` | `[0.XX]` |

*(Nota: Preencher a tabela acima com os valores exatos da tabela `resultados` gerada no notebook).*

## 4. Limiar de Decisão e Explicabilidade (SHAP)
* **Ajuste de Limiar (Threshold):** O padrão dos classificadores é marcar fraude apenas quando a probabilidade passa de `0.5` (50%). Ao reduzir o limiar para **`0.3` (30%)** no Random Forest e no XGBoost, o **Recall aumentou**, permitindo capturar fraudes que antes passavam despercebidas, ao custo de uma leve redução na Precisão.
* **O que o SHAP mostrou:** A análise de importância de variáveis e os gráficos do SHAP revelaram quais componentes PCA mais influenciaram o modelo a classificar uma transação como fraudulenta, com destaque para as variáveis **`[ex: V14, V17, V12, V10]`** *(substitua pelas top 3 ou 4 variáveis que apareceram no topo do seu gráfico SHAP)*.

## 5. Diferenciais e Evoluções Aplicadas
Em relação ao fluxo base apresentado nas aulas, este projeto incluiu:
* **Avaliação visual completa:** Geração de matrizes de confusão individuais para cada algoritmo, gráfico comparativo de barras das métricas e curvas ROC / Precision-Recall.
* **Tratamento de peso específico por algoritmo:** Comparação prática entre o uso de `class_weight='balanced'` (no Random Forest e GridSearch) e o cálculo exato da razão entre classes via `scale_pos_weight` no XGBoost.
* **Otimização focada no negócio:** Uso de `Pipeline` integrado ao `GridSearchCV` com `scoring='recall'` para garantir que a busca de hiperparâmetros priorizasse a detecção máxima de fraudes.

## Como Executar
1. Abra o arquivo `.ipynb` deste repositório no **Google Colab** ou **Jupyter Notebook**.
2. Execute todas as células sequencialmente (`Ambiente de execução > Executar tudo`). Os dados serão baixados automaticamente da fonte oficial.

