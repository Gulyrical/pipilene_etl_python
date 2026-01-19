# 🚀 ETL Pipeline - Santander Dev Week (Simulação)

Projeto desenvolvido para demonstrar na prática o fluxo ETL (Extract, Transform, Load) utilizando Python e Pandas.

O objetivo é simular o processamento de dados bancários e a geração de mensagens personalizadas para clientes, inspirado no desafio da Santander Dev Week.

---

## 🧩 Arquitetura do Pipeline

CSV (Entrada)
↓
Extração
↓
Transformação (Enriquecimento de Dados)
↓
Carga em CSV Final


---

## 🛠 Tecnologias Utilizadas

- Python 3
- Pandas
- Git
- GitHub

---

## 📂 Estrutura do Projeto

etl-santander-dev-week/
├── data/
│ └── clientes.csv
├── etl.py
├── requirements.txt
├── .gitignore
└── README.md


---

## ▶️ Como Executar Localmente

### 1️⃣ Clonar Repositóri
git clone https://Gulyrical/pipilene_etl_python


### 2️⃣ Instalar Dependências
pip install -r requirements.txt

### 3️⃣ Executar Pipeline ETL
python etl.py


O arquivo processado será gerado em:
data/mensagens_geradas.csv


---

## 📊 Funcionalidades

✔ Leitura de dados via CSV  
✔ Enriquecimento de dados (geração de mensagens)  
✔ Inclusão de timestamp de processamento  
✔ Escrita de arquivo final  
✔ Código modularizado por etapas ETL  

---

## 📈 Possíveis Evoluções

- Integração com API REST
- Integração com IA real (OpenAI / HuggingFace)
- Persistência em banco de dados
- Containerização com Docker
- Pipeline orquestrado (Airflow)

---

## 👨‍💻 Autor

Luis Gustavo Pacheco  




