# WhatsApp Auto SaaS

## Como rodar o projeto

### 1. Pré-requisitos
- Node.js 18+
- npm ou yarn

### 2. Backend

```bash
cd backend
npm install
npm run db:init
npm run dev
```

O backend vai rodar em: http://localhost:3001

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

O frontend vai rodar em: http://localhost:3000

### 4. Como usar

1. Acesse http://localhost:3000
2. Crie uma conta (ou use admin@whatsappauto.com / admin123)
3. Clique em "Conectar WhatsApp"
4. Escaneie o QR Code com seu WhatsApp
5. Pronto! Você pode enviar mensagens, ver contatos e criar chatbots

## Funcionalidades do MVP

- ✅ Cadastro/Login
- ✅ Conexão WhatsApp (QR Code)
- ✅ Envio de mensagens
- ✅ Lista de contatos
- ✅ Histórico de mensagens
- ✅ Criação de fluxos de chatbot
- ✅ Dashboard com estatísticas

## Próximos passos

- App mobile (React Native)
- Agendamento de mensagens
- Chatbot visual (arrastar e soltar)
- Integração com CRM
- API pública