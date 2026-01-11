# Lsin-GPT - Chat com AWS Bedrock

Aplicação de chat interativa construída com Streamlit que utiliza modelos Claude da Anthropic via AWS Bedrock. O usuário pode escolher entre os modelos Claude 3 Haiku e Claude 3 Sonnet para interagir.

## Pré-requisitos

- Python 3.9+
- Credenciais AWS configuradas com acesso ao Amazon Bedrock
- As credenciais devem estar configuradas via AWS CLI ou variáveis de ambiente

## Configuração do Ambiente de Desenvolvimento

## Criar e Ativar a Virtual Environment (venv)

### No Linux/macOS:

1. Crie a virtual environment.
```bash
python3 -m venv myenv
```

2. Ative a virtual environment
 ```bash
source myenv/bin/activate
```
### No Windows:

1. Crie a virtual environment.
```bash
python -m venv myenv
```

2. Ative a virtual environment
 ```bash
myenv\Scripts\activate
```
## Instalar Dependências

Com a virtual environment ativada (myenv), instale as dependências necessárias usando o pip e o arquivo requirements.txt.

```bash
pip install -r requirements.txt
```

## Instalar uma Nova Biblioteca

Para instalar uma nova biblioteca dentro da virtual environment (myenv):

```bash
pip install <nome-da-biblioteca>
```

Depois de instalar a biblioteca, atualize o arquivo requirements.txt para refletir as novas dependências:

```bash
pip freeze > requirements.txt
```

## Executar a Aplicação

Após instalar as dependências e configurar as credenciais AWS, execute a aplicação com:

```bash
streamlit run main.py
```

A aplicação abrirá automaticamente no seu navegador padrão em `http://localhost:8501`.

### Desativar a Virtual Environment

Para sair da virtual environment (myenv):

```bash
deactivate
```

