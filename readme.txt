 Projeto Integrador IV-A: Pipeline de Big Data para Filtro de Tecnologia 

[![Apache Spark](https://img.shields.io/badge/Apache_Spark-FFFFFF?style=for-the-badge&logo=apachespark&logoColor=#E35A16)](https://spark.apache.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&color=525252)](https://colab.research.google.com/)

Projeto desenvolvido para a disciplina de Big Data e Inteligência Artificial da Pontifícia Universidade Católica de Goiás (PUC Goiás).

professor: Thalles Bruno G. N. dos Santos  
Data: 03/04/2026  

---

## 📌 1. Contextualização Extensionista

Organização Parceira: Ludo Consultoria.
O Problema: Durante a elaboração de diagnósticos e pesquisas de mercado para seus clientes, a equipe da Ludo Consultoria gasta muito tempo realizando levantamentos manuais sobre inovações. Há uma dificuldade no processamento de grandes volumes de dados acadêmicos e técnicos para identificar tendências e soluções semelhantes de forma ágil, o que encarece e atrasa as entregas de *benchmark* tecnológico.
Solução: Um pipeline de dados em nuvem que automatiza a coleta, limpeza e processamento distribuído de artigos científicos (usando a API pública OpenAlex), gerando um ranking automatizado de tendências tecnológicas. Essa ferramenta acelera a pesquisa da consultoria e agrega valor analítico aos serviços prestados aos clientes.

 2. Arquitetura da Solução em Nuvem

A solução foi projetada utilizando conceitos de Cloud Computing e computação distribuída:

Modelo de Serviço:** PaaS (Plataforma como Serviço), utilizando o ambiente gerenciado do Google Colab para provisionamento transparente de clusters.
Armazenamento:** Arquitetura de *Data Lake* simplificada.
   Camada Bronze (Raw):** Dados brutos ingeridos em formato JSON.
    Camada Gold (Analytics):** Dados processados e agregados em CSV.
Processamento Distribuído:** Apache Spark (via PySpark), responsável por paralelizar a limpeza de textos (NLP) e a agregação dos dados na memória.

 3. Fluxo da Pipeline de Dados (ETL)

O arquivo `pipeline_tecnologia.py` (ou notebook no Colab) executa as seguintes etapas:

1.  Ingestão de Dados (Extract):Consome a API REST do OpenAlex, buscando metadados de trabalhos recentes na área de tecnologia/Inteligência Artificial.
2.  Armazenamento (Load - Bronze) Salva os dados brutos simulando um Object Storage na nuvem.
3.  Processamento Paralelo (Transform): O Spark realiza a leitura distribuída do arquivo JSON.
     Limpeza de texto: conversão para minúsculas e remoção de caracteres especiais.
     Tokenização: separação de frases em palavras.
    Filtro de Stopwords: remoção de termos irrelevantes da língua inglesa.
     MapReduce/Agregação: contagem da frequência de cada termo tecnológico.
4. Disponibilização (Load - Gold):** Exportação das palavras-chave mais citadas em formato CSV particionado.

# 4. Como Executar o Projeto

Como o projeto utiliza tecnologias de Big Data que exigem a máquina virtual do Java (JVM), recomendamos a execução via Google Colab para evitar conflitos de ambiente local.

1.  Acesse o [Google Colab](https://colab.research.google.com/).
2.  Faça o upload do arquivo do notebook (extensão `.ipynb`) disponível neste repositório.
3.  Na primeira célula, instale o PySpark executando: `!pip install pyspark`
4.  Execute a célula principal da *pipeline*. O processo conectará na API, rodará o Spark e gerará os resultados em CSV.

 5. Resultados Obtidos e Limitações
Resultados e Benefícios: A pipeline otimiza o trabalho da equipe da Ludo Consultoria, substituindo horas de busca em repositórios por um processo de poucos segundos. Os consultores conseguem visualizar rapidamente quais tecnologias estão em alta para recomendar aos seus clientes com base em dados concretos.
Limitações Atuais: Limites de requisições por segundo na API pública e dependência de análises baseadas apenas na frequência de palavras isoladas (ausência de análise semântica vetorial).
Perspectivas de Evolução: Substituir a contagem de palavras simples por modelos avançados de NLP (LLMs / Embeddings) para extrair contextos tecnológicos mais ricos e conectar as análises com ferramentas de visualização (Power BI/Looker).