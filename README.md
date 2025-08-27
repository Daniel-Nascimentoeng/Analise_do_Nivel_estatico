# 💧 Análise de Nível Estático 

Este projeto apresenta a análise dos dados de **nível estático** observados no **piezômetro 112**, instalado no **Laboratório Bacia-Escola do riacho Guaraíra**.  
Os dados utilizados referem-se ao ano de **2018** e fazem parte do **monitoramento hidrológico da bacia experimental**, contribuindo para a compreensão da dinâmica hidrogeológica da região.

---

## 📌 Objetivo
O objetivo principal deste estudo é analisar a **variação do nível estático** ao longo de 2018, identificando **padrões sazonais** e possíveis **anomalias**.  
Essas informações auxiliam em pesquisas sobre **recarga do aquífero** e no entendimento da **dinâmica hidrogeológica** local.

---

## 🛠️ Tecnologias Utilizadas
- **Python**
- **Google Colab** (execução em nuvem)
- **Pandas** (manipulação e análise de dados)

---

## 📈 Etapas da Análise
1. **Importação e leitura dos dados**  
2. **Tratamento e limpeza** (remoção de inconsistências, padronização de datas e horários)  
3. **Análise temporal** e **estatística descritiva**  
4. **Visualizações gráficas** da variação do nível estático (linha, boxplot e histograma)  
5. **Considerações finais** sobre os padrões identificados  

---

## 💡 Curiosidade Hidrológica
📜 O **calendário juliano**, criado por Júlio César em 46 a.C., tinha um ano de 365,25 dias.  
Com o tempo, acumulou um erro de **11 minutos por ano** em relação ao ano solar real.  
Para corrigir esse desvio, em 1582 o **Papa Gregório XIII** instituiu o **calendário gregoriano**, ainda em uso atualmente.  
Esse ajuste é importante em séries temporais longas, pois a precisão do calendário afeta diretamente estudos hidrológicos de longo prazo.

---

## 🏁 Resultados e Análise Final

📅 **Período analisado:** 2018 (dados coletados a cada **15 minutos**)  
📊 **Parâmetros avaliados:** nível estático médio, variações diárias e mensais, distribuição estatística.  

✔️ **Limpeza de dados:** filtro aplicado para manter somente o ano de 2018.  
✔️ **Datas e horários unificados:** conversão para formato padronizado.  
✔️ **Visualizações:** gráficos de linha, boxplot e histograma (utilizando apenas Pandas).  
✔️ **Análises descritivas:** realizadas para séries de 15min, médias diárias e mensais.  

🔎 **Observações:**  
- A série temporal apresentou **variações sazonais** consistentes com períodos de recarga e estiagem.  
- O processo de **resample** foi fundamental para compreender o comportamento em diferentes escalas temporais.  
- Os resultados são relevantes para o **monitoramento hidrogeológico** e podem subsidiar estudos de **gestão de recursos hídricos**.  

---

