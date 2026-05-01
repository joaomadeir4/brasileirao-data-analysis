# Análise de Performance Ofensiva: Regressão Linear no Brasileirão 2024
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0-blueviolet)
![Linguagem](https://img.shields.io/badge/linguagem-Python-blue)
![Data Science](https://img.shields.io/badge/campo-Data%20Science-green)

No papel, o **Expected Goals (xG)** é a métrica definitiva para medir a qualidade das chances criadas. Mas será que no caos do Brasileirão 2024 a estatística se sustenta? 

Este projeto analisa a eficiência dos finalizadores do campeonato usando **Regressão Linear Simples**. O objetivo foi direto: entender o quanto o xG realmente explica os gols marcados e identificar quem está "dobrando" a lógica estatística.

---

### 🛠️ Workflow Técnico
Em vez de apenas rodar um modelo, segui a lógica de um pipeline de dados profissional:

*   **Ingestão:** Coleta automatizada via `kagglehub`.
*   **Tratamento:** Limpeza e normalização com `pandas` para evitar que outliers irrelevantes sujassem a regressão.
*   **Modelagem:** Aplicação de Regressão Linear via `scikit-learn` para calcular a aderência entre expectativa e realidade.
*   **Visualização:** Plotagem da linha de tendência sobre a dispersão dos dados reais para validação visual imediata.

### 📈 Os Números (Brasileirão 2024)
Os resultados do modelo entregam insights claros sobre a precisão da métrica:
*   **Coeficiente de Inclinação (Slope):** ~0.91
*   **Intercepto:** ~0.007

**O veredito:** A relação é fortíssima. Para cada **1.0 de xG** gerado, a média de conversão é de **0.91 gols**. Isso prova que o xG é um preditor extremamente fiel da performance ofensiva no futebol brasileiro atual.

---

### 💡 Valor de Negócio & Scouting
Análise de dados no futebol não é só estatística, é suporte à decisão:

1.  **Scouting Preciso:** Identificar jogadores que performam consistentemente acima do esperado (finalizadores de elite).
2.  **Identificação de Oportunidades:** Encontrar atletas com xG alto mas poucos gols (indicativo de "azar" momentâneo ou má fase, representando potenciais compras na baixa).
3.  **Análise de Risco:** Basear contratações em volume de criação e eficiência real, fugindo de "artilheiros de uma temporada só".

---

### 🚀 Stack Utilizada
*   **Linguagem:** Python 3.11+
*   **Manipulação:** `pandas` & `numpy`
*   **Machine Learning:** `scikit-learn`
*   **Visualização:** `matplotlib` & `seaborn`

### 🏃 Como Executar
```bash
# Clone o repositório
git clone [https://github.com/joaomadeir4/joaomadeir4.git](https://github.com/joaomadeir4/joaomadeir4.git)

# Instale as dependências
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub

# Inicie o ambiente
jupyter notebook
