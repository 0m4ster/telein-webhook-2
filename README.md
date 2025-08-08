# Telein Webhook API v2.0

API para receber e processar webhooks do Telein, integrando com a API da IPLUC para criação automática de leads.

## 🚀 Funcionalidades

- **Webhook Endpoint**: Recebe dados do Telein via POST e GET
- **Integração IPLUC**: Envia leads automaticamente para a API da IPLUC
- **Formatação de Telefone**: Formata números de telefone automaticamente
- **Logs Detalhados**: Sistema completo de logging para debug
- **Múltiplos Eventos**: Suporte a diferentes tipos de eventos do Telein
- **Configuração Dinâmica**: Endpoints para configurar API keys e endpoints

## 📋 Pré-requisitos

- Python 3.8+
- Conta na IPLUC com API key
- Acesso ao Telein para configurar webhooks

## 🛠️ Instalação

1. **Clone o repositório**:
```bash
git clone https://github.com/0m4ster/telein-webhook-2.git
cd telein-webhook-2
```

2. **Instale as dependências**:
```bash
pip install -r requirements.txt
```

3. **Configure as variáveis de ambiente**:
```bash
# Windows
set IPLUC_API_KEY=sua_api_key_aqui

# Linux/Mac
export IPLUC_API_KEY=sua_api_key_aqui
```

## ⚙️ Configuração

### 1. Configurar API Key da IPLUC

Via endpoint:
```bash
curl -X POST "https://seu-dominio.com/config/ipluc-api-key" \
     -H "Content-Type: application/json" \
     -d '"sua_api_key_aqui"'
```

Via variável de ambiente:
```bash
export IPLUC_API_KEY=sua_api_key_aqui
```

### 2. Testar Conexão

```bash
curl -X POST "https://seu-dominio.com/test/ipluc-connection"
```

### 3. Configurar Telein

Configure o Telein para enviar webhooks para:
```
https://seu-dominio.com/webhook/telein
```

## 🚀 Deploy

### Render.com (Recomendado)

1. Conecte seu repositório ao Render
2. Configure as variáveis de ambiente:
   - `IPLUC_API_KEY`: Sua API key da IPLUC
3. Deploy automático a cada push

### Heroku

1. Crie um app no Heroku
2. Configure as variáveis de ambiente
3. Deploy via Git

### Local

```bash
python endvan.py
```

## 📡 Endpoints

### Webhook Principal
- **POST** `/webhook/telein` - Recebe webhooks do Telein
- **GET** `/webhook/telein` - Compatibilidade com Telein

### Configuração
- **POST** `/config/ipluc-api-key` - Configura API key da IPLUC
- **GET** `/config/api-keys` - Visualiza configuração das API keys
- **POST** `/config/endpoints` - Configura endpoints de destino

### Testes
- **POST** `/test/ipluc-connection` - Testa conexão com IPLUC
- **POST** `/test/telein-data` - Testa com dados simulados
- **GET** `/test/webhook` - Testa webhook

### Status
- **GET** `/` - Status da API
- **GET** `/health` - Health check
- **GET** `/status` - Status detalhado da configuração
- **GET** `/debug/environment` - Debug das variáveis de ambiente

## 📊 Formato dos Dados

### Dados Recebidos do Telein
```json
{
  "event_type": "key_pressed",
  "key": "2",
  "client_data": {
    "nome": "João Silva",
    "telefone": "11999999999",
    "cpf": "12345678901",
    "mailing": "Campanha URA",
    "campanha": "INSS"
  }
}
```

### Dados Enviados para IPLUC
```json
{
  "id": 1234567,
  "status_id": 15391,
  "nome": "João Silva",
  "telefone_1": "11999999999",
  "cpf": "12345678901",
  "utm_source": "URA",
  "cod_convenio": "INSS",
  "referrer": "Campanha URA",
  "utm_campaign": "INSS"
}
```

## 🔧 Configuração Avançada

### Endpoints de Destino
```bash
curl -X POST "https://seu-dominio.com/config/endpoints" \
     -H "Content-Type: application/json" \
     -d '{
       "lead_created": "https://api.ipluc.com/api/salvar-lead",
       "campaign_updated": "https://api.ipluc.com/api/salvar-lead"
     }'
```

### Logs
A API possui sistema completo de logging:
- Logs de debug detalhados
- Logs de erro com stack trace
- Logs de sucesso com timestamps

## 🐛 Debug

### Verificar Status
```bash
curl "https://seu-dominio.com/status"
```

### Debug de Ambiente
```bash
curl "https://seu-dominio.com/debug/environment"
```

### Teste Completo
```bash
curl -X POST "https://seu-dominio.com/test/telein-data"
```

## 📝 Changelog

### v2.0
- ✅ Suporte completo ao Telein
- ✅ Integração com IPLUC
- ✅ Formatação automática de telefone
- ✅ Sistema de logs detalhado
- ✅ Endpoints de configuração
- ✅ Deploy automático no Render

### v1.0
- ✅ Webhook básico
- ✅ Integração inicial

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🆘 Suporte

Para suporte, entre em contato:
- Email: suporte@seudominio.com
- Issues: [GitHub Issues](https://github.com/0m4ster/telein-webhook-2/issues)

## 🔗 Links Úteis

- [Documentação IPLUC](https://api.ipluc.com/docs)
- [Documentação Telein](https://telein.com.br/docs)
- [Render.com](https://render.com)
- [FastAPI](https://fastapi.tiangolo.com/)

---

**Desenvolvido com ❤️ para integração Telein + IPLUC**
