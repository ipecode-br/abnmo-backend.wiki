# 📡 Padrão de Respostas da API

Este documento descreve o padrão de respostas para as rotas da API, garantindo consistência no consumo dos dados pelo front-end.

---

## ✅ Resposta de Sucesso

Todas as requisições bem-sucedidas devem retornar o seguinte formato:

```json
{
  "success": true,
  "message": "Mensagem descritiva do sucesso",
  "data": {
    // Dados retornados pela operação
  }
}

Todas as respostas de erro devem seguir este formato:

json
{
  "success": false,
  "message": "Mensagem descritiva do erro",
  "data":null
}