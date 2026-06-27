# Mapeamento de Padrões Sociais: Uma Análise da Relação entre Criminalidade, Educação e Aspectos Demográficos

Este repositório contém o desenvolvimento completo do **Projeto A3 de Inteligência Artificial**, realizado para o curso de Ciência da Computação do Centro Universitário Una. O objetivo principal do estudo é mapear padrões sociais relacionados à criminalidade no estado de Minas Gerais por meio da análise integrada de indicadores educacionais, demográficos e de segurança pública.

Utilizando técnicas avançadas de Ciência de Dados e Aprendizado de Máquina Não Supervisionado, o projeto integra bases públicas governamentais e aplica modelos conexionistas de agrupamento para reconhecer estruturas ocultas e identificar aglomerados de municípios com características socioeducacionais semelhantes.

---

## 🚀 Estrutura do Projeto

O projeto foi dividido em um pipeline modularizado de três grandes camadas:

1. **Engenharia e ETL de Dados:** Centralizado no notebook `codigo_A3_IA_tratamento_dados.ipynb`, responsável por extrair dados brutos do MJSP, INEP e IBGE, tratar inconsistências, aplicar tabelas dinâmicas e unificar as bases por município em matrizes anuais de 2022 a 2024.
2. **Modelagem por IA Híbrida:** Centralizado no notebook `codigo_treinamento_a3_som_v1.ipynb`, onde os dados são normalizados e submetidos ao treinamento de uma rede neural de Mapas Auto-Organizáveis (SOM) para redução de dimensionalidade e mapeamento topológico, seguida pelo agrupamento refinado do K-Means[cite: 2, 3].
3. **Visualização Analítica:** Criação de dashboards interativos no Power BI para facilitar o diagnóstico situacional e a tomada de decisão baseada em evidências.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

* **Linguagem Principal:** Python
* **Manipulação de Dados:** `pandas`, `numpy`
* **Machine Learning & Redes Neurais:** `MiniSom` (Self-Organizing Maps) e `scikit-learn` (`KMeans`, `MinMaxScaler`)
* **Visualização Científica:** `matplotlib` (U-Matrix e Component Planes)
* **Data Mining Auxiliar:** Plataforma BigML (Descoberta de Regras de Associação)
* **Business Intelligence:** Microsoft Power BI

---

## 🧠 Como Funciona o Pipeline Técnico

### 1. Processamento e Limpeza de Dados (`codigo_A3_IA_tratamento_dados.ipynb`)
O primeiro script automatiza o tratamento das bases de dados. Os dados de criminalidade do SINESP sofrem filtragem para o estado de Minas Gerais e exclusão de registros sem município identificado. Uma tabela dinâmica (`pivot_table`) transpõe os eventos de criminalidade em colunas, unificando os totais de vítimas por cidade. 

As bases populacionais (IBGE) e de rendimento escolar (INEP) são limpas, corrigidas contra divergências de grafia municipal (como o remapeamento de "Barão de Monte Alto" para "Barão do Monte Alto") e integradas via junções à esquerda (`merge`). São criadas variáveis consolidadas de crimes letais, tentativas de homicídio, fatalidades no trânsito e médias de evasão escolar.

### 2. Treinamento da Inteligência Artificial (`codigo_treinamento_a3_som_v1.ipynb`)
Com a base limpa, as variáveis de criminalidade são mitigadas contra o efeito populacional, sendo convertidas em taxas por 100 mil habitantes. O pipeline seleciona três dimensões explicativas: a categoria de evasão escolar, a taxa de crimes letais intencionais e a densidade demográfica. 

Após a normalização linear via `MinMaxScaler`, os dados alimentam uma grade quadrada de 10x10 neurônios (100 protótipos). O SOM executa 45.000 iterações de aprendizado competitivo, reduzindo a dimensionalidade do problema e mantendo a vizinhança topológica. O desempenho é validado pelo cálculo do Erro de Quantização (QE) e Erro Topográfico (TE).

### 3. Agrupamento Híbrido por K-Means e U-Matrix
Para consolidar os 100 neurônios do SOM em macro-regiões homogêneas, aplica-se o algoritmo K-Means sobre a matriz de pesos sinápticos. Utilizando o Método do Cotovelo (Elbow Method), determinou-se matematicamente a divisão ideal em 3 clusters estáveis. A separação física e os gradientes de intensidade das variáveis são validados visualmente pela geração da U-Matrix e dos Component Planes.

---

## 📊 Insights extraídos dos Clusters (Média 2022-2024)

A aplicação combinada dos modelos não supervisionados revelou três padrões demográficos e sociais nítidos no estado de Minas Gerais:

* **Cluster 1 – O Bloco da Alta Evasão e Grandes Metrópoles:** Concentra as cidades com os piores índices de evasão escolar (mediana em torno de 4.0 a 5.0). Agrupa as regiões metropolitanas e de maior adensamento urbano do estado, combinando alta densidade demográfica e taxas de criminalidade persistentes.
* **Cluster 2 – O Cinturão Intermediário (Alerta de Interiorização):** Formado em grande parte por cidades médias e pequenas. Revelou um fenômeno preocupante de interiorização da violência, apresentando em determinados períodos taxas médias de criminalidade letal proporcionalmente mais severas do que os grandes polos urbanos.
* **Cluster 3 – O Cluster da Paz Social e Retenção Escolar:** Isola os municípios do interior que alcançam excelente desempenho educacional (mediana de evasão escolar em 1.0) e mantêm a mediana de criminalidade letal zerada, passando anos sem nenhum registro de homicídio.

---

## ⚖️ Considerações Éticas

Seguindo diretrizes humanísticas e de conformidade com a LGPD, o projeto utiliza estritamente dados públicos e consolidados em nível municipal fornecidos por portais governamentais. Nenhuma informação pessoal ou individualizável foi acessada. 

O objetivo do estudo não é realizar previsões determinísticas ou classificações que estigmatizem territórios ou grupos sociais, mas sim fornecer ferramentas científicas que auxiliem na compreensão dos fatores estruturais da violência e no suporte a políticas públicas baseadas em evidências reais.

---

## 👥 Autores

* **Arthur F. M. Paiva**
* [**Filipe D. Barral**](https://www.linkedin.com/in/barral0/)
* **Júlia L. J. Souza**
* **Kaique P. Ferreira**
* [**Pedro Paulo Dias Duarte**](https://www.linkedin.com/in/pedropaulodiasduarte/)
* [**Rodrigo C. F. Cunha**](https://www.linkedin.com/in/rodrigo-c%C3%ADcero-651736312/)

*Discentes de Graduação em Ciência da Computação – Centro Universitário Una (Una Bom Despacho).*

**Professores Orientadores:** 
* [Prof. Edmilson Silva](https://www.linkedin.com/in/edmilson-ferreira-silva-34945b26/)
* [Prof. Nilton Assis](https://www.linkedin.com/in/nilton-raimundo-de-assis-j%C3%BAnior-748a9169/)
* [Prof.ª Stella Lamounier](https://www.linkedin.com/in/stella-dornelas-msc-85793445/)
* Prof. Mario Teixeira

---
> 📄 **Nota:** Para acessar o relatório acadêmico completo em formato PDF, navegue até a pasta `/documentos` deste repositório.