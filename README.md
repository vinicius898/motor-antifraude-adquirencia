# 🛡️ Motor Anti-Fraude para Adquirência (Otimização por Impacto Financeiro)

Este projeto demonstra a arquitetura e a modelagem estatística de um sistema de prevenção a fraudes em pagamentos (cartão não presente), desenvolvido com foco nas métricas de negócio e na escalabilidade operacional.

## 📌 O Problema
Na indústria de pagamentos (adquirência), o risco de fraude não pode ser tratado como um problema de classificação binária simples focada em acurácia. Bloquear clientes legítimos (falsos positivos) gera perda de receita e fricção, enquanto aprovar fraudes (falsos negativos) resulta em perdas diretas por *chargebacks* (estornos).

O desafio não é apenas detectar a fraude, mas **encontrar o ponto de equilíbrio matemático que maximize o lucro líquido da operação.**

## ⚙️ Arquitetura da Solução

O pipeline foi construído considerando um ambiente de alta volumetria de dados, aplicando técnicas exigidas para perfis seniores:

1. **Engenharia de Dados (Otimização):**
   * Processamento inicial com *downcasting* de variáveis (ex: de `float64` para `float16` ou `float32`) para redução drástica do uso de memória RAM, permitindo o carregamento de bases massivas antes da paralelização.
2. **Feature Engineering (Inteligência Temporal e Comportamental):**
   * Criação de *velocity features*: mapeamento do comportamento médio histórico de cada cartão e cálculo da razão de desvio para a transação atual.
   * Extração de sazonalidade: mapeamento de janelas de risco com base na hora do dia e dia da semana.
3. **Validação Temporal (Prevenção a Vazamento de Dados):**
   * O *split* de treino e teste foi feito de forma estritamente cronológica. O modelo treina no passado e é avaliado no futuro, simulando o ambiente produtivo real.
4. **Modelagem Preditiva (XGBoost):**
   * Uso de gradiente impulsionado por árvores, com balanceamento nativo na função de custo (`scale_pos_weight`) para lidar com o extremo desbalanceamento das classes (fraude representa ~3.5% da base).
5. **Governança e Monitoramento (PSI):**
   * Implementação do cálculo de *Population Stability Index* (PSI) para monitorar desvios na distribuição dos dados de produção (*Data Drift*).

## 💰 Tradução para Impacto de Negócio

Em vez de otimizar para a métrica estatística ROC-AUC, o limiar de decisão (*threshold*) foi calibrado financeiramente. 

O algoritmo vetorizado simulou o fluxo de caixa comparando a implantação do modelo versus a aprovação total:
* **Falso Positivo:** Custo de perda da taxa de adquirência (MDR de 2%).
* **Falso Negativo:** Custo integral do estorno (100% do valor da compra).
* **Verdadeiro Positivo:** Valor integral do estorno evitado.

### 📈 Resultado Financeiro
O modelo encontrou a política ótima de risco em um **score de corte de 0.37**. 
Aplicar esta política rigorosa gerou uma economia líquida comprovada de **$337.171,84** no período de teste, equilibrando perfeitamente o atrito do cliente bom com a agressividade necessária contra as fraudes.

Além disso, o indicador de estabilidade (**PSI = 0.0088**) confirmou que o motor de decisão está robusto e não requer retreinamento imediato.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python
* **Processamento e Otimização:** Pandas, Numpy
* **Machine Learning:** XGBoost, Scikit-learn
* **Visualização:** Matplotlib, Seaborn

---
*Projeto desenvolvido para demonstração de capacidade técnica em ciência de dados aplicada a meios de pagamento.*
