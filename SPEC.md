# WhatsApp Auto SaaS - Specification

## 1. Project Overview

**Project Name:** WhatsApp Auto
**Type:** SaaS (Software as a Service) - Multi-platform (Web + Mobile)
**Core Functionality:** Automação de mensagens WhatsApp com chatbot, broadcasts e agendamento para pequenos negócios.

## 2. Target Market

- Salões de beleza e barbearias
- Restaurantes e delivery
- Lojas de ecommerce
- Profissionais autônomos (dentistas, médicos, professores)
- Empresas de vendas

## 3. MVP Features

### 3.1 Authentication & Users
- Cadastro/Login (email + senha)
- Dashboard por usuário
- Planos (Free, Pro, Enterprise)

### 3.2 WhatsApp Connection
- Conexão via QR Code (WhatsApp Web API)
- Multiple phone numbers support
- Connection status indicator
- Auto-reconnect on disconnect

### 3.3 Chatbot Builder
- Visual flow builder (no-code)
- Keyword triggers
- Conditional logic
- Quick replies
- Media sending (images, documents)

### 3.4 Broadcast/Messages
- Contact list management
- Message templates
- Scheduled messages
- Bulk messaging with limits
- Message history

### 3.5 Analytics
- Messages sent/received
- Response time metrics
- Customer engagement stats

## 4. Technical Architecture

### 4.1 Frontend
- **Web:** React + TypeScript + TailwindCSS
- **Mobile:** React Native (future)

### 4.2 Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL (production) / SQLite (dev)
- **WhatsApp API:** baileys/whatsapp-web.js

### 4.3 Infrastructure
- **Host:** Render / Railway / Vercel
- **Storage:** Cloudinary (media)
- **Auth:** JWT tokens

## 5. Pricing Model

| Plan | Price | Features |
|------|-------|----------|
| Free | R$ 0 | 1 número, 50 msgs/dia, basic chatbot |
| Pro | R$ 97/mês | 3 números, 500 msgs/dia, advanced chatbot, agendamento |
| Enterprise | R$ 297/mês | Unlimited, API access, priority support |

## 6. Development Phases

### Phase 1 (MVP - 2-3 weeks)
- User auth
- WhatsApp connection
- Basic chatbot
- Simple broadcast

### Phase 2 (v1.1 - 2 weeks)
- Contact management
- Scheduled messages
- Analytics dashboard

### Phase 3 (v2.0 - 4 weeks)
- Mobile app
- Advanced chatbot features
- API for integrations