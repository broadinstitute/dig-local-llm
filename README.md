
# dig-local-llm
Run Ollama models locally and serve them up as a REST API with key.

## Ollama install on Linux
`curl -fsSL https://ollama.com/install.sh | sh`

## Ollama pull and run model
- `ollama pull gemma2:2b`
- `ollama run gemma2:2b`

## Python setup
- This application was developed using `Python 3.10.8`

## Start Ollama application API
- modify the port and API key in the prodStart.txt script
- modify the LLM_LOG_FILE setting in the prodStart.txt script
- then from the python-flask-server directory
- `. ./prodStart.txt`

## Test REST call Ollama application API
- `curl -X POST 'http://127.0.0.1:8082/ask' -H 'Content-Type: application/json' -H 'X-API-Key: change-me' -d '{"prompt":"Explain how to QC scRNA-seq counts and common pitfalls."}'`


## Securely run in production on AWS
- create user
- `sudo adduser --system --group --home /opt/ollama-flask --shell /usr/sbin/nologin ollamaapp`



