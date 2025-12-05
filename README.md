Análise de Dados - Marketing Bancário
Projeto de análise exploratória de dados sobre campanhas de marketing bancário, utilizando Python, Pandas e técnicas de visualização de dados.
Descrição
Este projeto realiza uma análise exploratória completa de um dataset de marketing bancário, identificando padrões e características que influenciam a resposta dos clientes a campanhas de marketing. A análise inclui tratamento de dados, estatísticas descritivas, visualizações e insights para otimização de estratégias comerciais.
Tecnologias

Python 3
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook

Funcionalidades

Carregamento e limpeza de dados
Tratamento de valores nulos
Análise estatística descritiva
Visualizações (histogramas, boxplots, gráficos de pizza e barras)
Contagens normalizadas de variáveis categóricas
Pivot tables para análise cruzada
Identificação de padrões de resposta a campanhas

Como executar

Clone o repositório
Instale as dependências: pip install pandas numpy matplotlib seaborn jupyter
Abra o notebook: jupyter notebook analise_marketing.ipynb
Execute as células sequencialmente

Estrutura do Projeto

analise_marketing.ipynb - Notebook principal com análises
marketing_data.csv - Dataset original
README.md - Documentação do projeto

Dataset
O dataset contém informações de clientes bancários com as seguintes variáveis:

customerid - Identificador único do cliente
age - Idade do cliente
job - Profissão
marital - Estado civil
education - Nível de escolaridade
jobedu - Combinação de profissão e educação
salary - Salário
pdays - Dias desde o último contato
response - Resposta à campanha (texto)
response_flag - Resposta à campanha (0 = Não, 1 = Sim)

Resultados
O projeto identifica e analisa:

Perfil demográfico dos clientes mais responsivos
Distribuição de variáveis numéricas (idade, salário, pdays)
Padrões em variáveis categóricas (profissão, educação, estado civil)
Taxa de resposta a campanhas por segmento
Correlações entre características dos clientes e sucesso da campanha

Autor
Alef Felipe dos Santos Silva

Email: aleffelipe760@gmail.com