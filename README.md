# Criação de um Programa em Python que verifica autenticidade e Dados de um Cartão

## 📒 Descrição

Foi desenvolvido uma ferramenta com auxilio dos recursos da Azure AI e Pyhton onde foi possível identificar a partir de uma foto se é um cartão de crédito, se sim, as informações são mostradas, se não for, é constatado como inválido.

## 🤖 Tecnologias Utilizadas

Microsoft Azure: Informações de Documento da Azure / Document Intelligence Studio / Conta de Armazenamento da Azure
VsCode 

## 🧐 Processo de Criação

Baseado nas aulas do Bootcamp da DIO, criamos um Grupo de Recursos na Microsoft Azure e implementamos dois recursos, Informações de Documento da Azure e o Conta de Armazenamento da Azure
VsCode , após configurarmos o ambiente, incluindo o blob com imagem de um cartão de crédito, partimos para o VsCode, onde com códigos em Python foi possível desenvolver o programa proposto pela aula, para isso, foi criado uma pasta principal
contendo as seguintes sub-pastas e arquivos:

SRC -> Services
- blob_service.py (configuramos o serviço do blob)
- credit_card_service.py (configuramos a análise do cartão de crédito)

SRC -> Ultils
- Config.py (definimos as configurações da classe)

- App.py (Código do aplicativo em si)
- requirements.txt (ferramentas utilizadas na construção do app)
- .env (configuração das keys e endpoints das ferramentas da azure)

## 🚀 Resultados

- Tela do Cartão Enviado e Válido
<img width="1881" height="1053" alt="Captura de Tela 2025-12-25 às 23 06 55" src="https://github.com/user-attachments/assets/00617cae-2591-40bd-b5be-bf9f0843b619" />
<img width="1881" height="1053" alt="image" src="https://github.com/user-attachments/assets/68806ddb-f6be-4596-904d-5e0164c680d7" />

- Tela do Cartão Enviado e Inválido
<img width="1881" height="1053" alt="image" src="https://github.com/user-attachments/assets/c241226a-cab0-4af1-883a-34a73003e1b8" />


# 💻 Códigos do APP

### blob_service.py
```import os
import streamlit as st
from utils.Config import Config
from azure.storage.blob import BlobServiceClient

def upload_blob(file, file_name):
    """
    Faz upload de um arquivo para o Azure Blob Storage.

    Args:
        file: Arquivo a ser enviado
        file_name: Nome do arquivo no storage

    Returns:
        str: URL do blob enviado ou None em caso de erro
    """
    try:
        blob_service_client = BlobServiceClient.from_connection_string(
            Config.AZURE_STORAGE_CONNECTION_STRING
        )

        blob_client = blob_service_client.get_blob_client(
            container=Config.CONTAINER_NAME, 
            blob=file_name
        )

        blob_client.upload_blob(file, overwrite=True)

        return blob_client.url

    except Exception as ex:
        st.error(f"Erro ao enviar o arquivo para o Azure Blob Storage: {ex}")
        return None
```
### credit_card_service.py
```from azure.core.credentials import AzureKeyCredential
from azure.ai.documentintelligence import DocumentIntelligenceClient
from azure.ai.documentintelligence.models import AnalyzeDocumentRequest
from utils.Config import Config

def analyze_credit_card(card_url):
    """
    Analisa uma imagem de cartão de crédito usando Azure Document Intelligence.

    Args:
        card_url (str): URL da imagem do cartão de crédito

    Returns:
        dict: Dicionário contendo informações do cartão (nome, número, validade, banco)
              ou None em caso de erro
    """
    try:
        credential = AzureKeyCredential(Config.KEY)

        document_client = DocumentIntelligenceClient(Config.ENDPOINT, credential)

        card_info = document_client.begin_analyze_document(
            "prebuilt-creditCard",
            AnalyzeDocumentRequest(url_source=card_url)
        )

        result = card_info.result()

        for document in result.documents:
            fields = document.get('fields', {})

            return {
                "card_name": fields.get('CardHolderName', {}).get('content'),
                "card_number": fields.get('CardNumber', {}).get('content'),
                "expiry_date": fields.get('ExpirationDate', {}).get('content'),
                "bank_name": fields.get('IssuingBank', {}).get('content'),
            }

    except Exception as ex:
        print(f"Erro ao analisar cartão de crédito: {ex}")
        return None
```

### Config.py
```
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    """
    Classe de configuração que carrega variáveis de ambiente.
    Todas as chaves sensíveis são armazenadas no arquivo .env
    """
    ENDPOINT = os.getenv("ENDPOINT")
    KEY = os.getenv("SUBSCRIPTION_KEY")
    AZURE_STORAGE_CONNECTION_STRING = os.getenv("AZURE_STORAGE_CONNECTION_STRING")
    CONTAINER_NAME = os.getenv("CONTAINER_NAME")
```

### app.py
```import streamlit as st
from services.blob_service import upload_blob
from services.credit_card_service import analyze_credit_card

def configure_interface():
    """
    Configura a interface Streamlit para upload e análise de cartões de crédito.
    """
    st.title("Upload de Arquivo DIO - Possato - Azure - Fake Docs")

    uploaded_file = st.file_uploader("Escolha um arquivo", type=["png", "jpg", "jpeg"])

    if uploaded_file is not None:
        file_name = uploaded_file.name

        # Faz upload do arquivo para o Azure Blob Storage
        blob_url = upload_blob(uploaded_file, file_name)

        if blob_url:
            st.success(f"Arquivo {file_name} enviado com sucesso para o Azure Blob Storage")

            # Analisa o cartão de crédito
            credit_card_info = analyze_credit_card(blob_url)
            show_image_and_validation(blob_url, credit_card_info)
        else:
            st.error(f"Erro ao enviar o arquivo {file_name} para o Azure Blob Storage")

def show_image_and_validation(blob_url, credit_card_info):
    """
    Exibe a imagem enviada e o resultado da validação do cartão.

    Args:
        blob_url (str): URL da imagem no Azure Blob Storage
        credit_card_info (dict): Informações extraídas do cartão
    """
    st.image(blob_url, caption="Imagem enviada", use_container_width=True)
    st.write("### Resultado da validação:")

    if credit_card_info and credit_card_info.get("card_name"):
        st.markdown("<h1 style='color: green;'>✓ Cartão Válido</h1>", unsafe_allow_html=True)
        st.write(f"**Nome do Titular:** {credit_card_info['card_name']}")
        st.write(f"**Banco Emissor:** {credit_card_info['bank_name']}")
        st.write(f"**Data de Validade:** {credit_card_info['expiry_date']}")
    else:
        st.markdown("<h1 style='color: red;'>✗ Cartão Inválido</h1>", unsafe_allow_html=True)
        st.write("Este não é um cartão de crédito válido.")

if __name__ == "__main__":
    configure_interface()
```

### requirements.txt
azure.core
azure-ai-documentintelligence
streamlit
azure-storage-blob
python-dotenv

### .env
ENDPOINT = "SEU ENDPOINT"
SUBSCRIPTION_KEY = "SUA SUBSCRIPTION KEY"
AZURE_STORAGE_CONNECTION_STRING = "SUA CONEXÃO STRING"
CONTAINER_NAME = "NOME DO SEU CONTAINER"
