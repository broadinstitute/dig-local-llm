
# dig-local-llm
Run Ollama models locally and serve them up as a REST API with key.

## Ollama install on Linux
`curl -fsSL https://ollama.com/install.sh | sh`

## Ollama pull and run model
- `ollama pull gemma2:2b`
- `ollama run gemma2:2b`

## Start Ollama application API
- modify the port and API key in the prodStart.txt script
- modify the LLM_LOG_FILE setting in the prodStart.txt script
- then from the python-flask-server directory
- `. ./prodStart.txt`

## Test REST call Ollama application API
- `curl -G 'http://127.0.0.1:8082/ask' -H 'X-API-Key: change-me' --data-urlencode 'prompt=Explain how to QC scRNA-seq counts and common pitfalls.'`



