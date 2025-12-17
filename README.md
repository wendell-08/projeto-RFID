# 🔐 Sistema RFID de Controle de Acesso

Um sistema completo de controle de acesso baseado em RFID, desenvolvido com tecnologias modernas para gerenciamento de eventos, participantes e acesso em tempo real.

## 📋 Visão Geral do Projeto

O projeto é composto por **3 componentes principais**:

1. **Frontend** (React) - Interface web para gerenciamento
2. **Backend** (Node.js/Express) - API REST e regras de negócio
3. **IoT** (ESP32) - Leitor RFID embarcado

## 🛠️ Tecnologias Usadas

### Frontend
- **React** - Biblioteca UI
- **React Router** - Roteamento
- **Material-UI / CSS personalizado** - Estilização
- **Contexto API** - Gerenciamento de estado
- **Axios** - Cliente HTTP

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **Sequelize** - ORM para banco de dados
- **JWT** - Autenticação
- **MQTT** - Comunicação com IoT
- **Swagger** - Documentação da API

### IoT
- **ESP32** - Microcontrolador
- **PlatformIO** - Plataforma de desenvolvimento
- **Leitor RFID** - Hardware de leitura

## 📁 Estrutura de Pastas

```
RFID/
├── Projeto_Controle_Acesso_Frontend/    # Frontend React
├── sistema-rfid-controle-acesso/        # Backend Node.js
├── sistema-rfid-controle-acesso_IOT/    # Firmware ESP32
└── md/                                   # Documentação adicional
```

## 🚀 Como Rodar

### Frontend

```bash
cd Projeto_Controle_Acesso_Frontend

# Instalar dependências
npm install

# Rodar em desenvolvimento
npm start

# Build para produção
npm run build
```

**Acesso**: http://localhost:3000

### Backend

```bash
cd sistema-rfid-controle-acesso

# Instalar dependências
npm install

# Configurar banco de dados
# Edite o arquivo .env com as credenciais do banco

# Rodar em desenvolvimento
npm start

# Ou com nodemon (reload automático)
npm run dev
```

**Acesso**: http://localhost:3000/api

### IoT (ESP32)

```bash
cd sistema-rfid-controle-acesso_IOT

# Compilar e fazer upload
pio run -t upload

# Monitorar porta serial
pio device monitor
```

## 🔧 Configuração

### Variáveis de Ambiente (Backend)

Crie um arquivo `.env` na raiz do backend:

```env
DB_HOST=localhost
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_NAME=rfid_acesso
JWT_SECRET=sua_chave_secreta
MQTT_BROKER=mqtt://localhost:1883
PORT=3000
```

## 👥 Funcionalidades Principais

- ✅ Autenticação de usuários (JWT)
- ✅ Gerenciamento de eventos
- ✅ Registro de participantes
- ✅ Monitoramento de acessos em tempo real
- ✅ Integração com leitores RFID (IoT)
- ✅ Dashboard com histórico de acessos
- ✅ Controle de acesso baseado em papéis (RBAC)

## 📊 Modelos de Dados

- **Usuários** - Gerenciadores do sistema
- **Participantes** - Pessoas registradas nos eventos
- **Eventos** - Eventos monitorados
- **Cartões RFID** - Associação UID ↔ Participante
- **Registros de Acesso** - Log de entradas/saídas

## 🔐 Segurança

- Autenticação com JWT
- Validação de entrada com Joi/Yup
- RBAC (Role-Based Access Control)
- Senhas com hash bcrypt
- HTTPS em produção (recomendado)

## 📚 Documentação Adicional

Veja a pasta `/md` para documentação detalhada sobre:
- Guia de sistema de mensagens
- Especificação do ESP32
- Diagramas de fluxo
- Exemplos de API

## 🤝 Contribuindo

1. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
2. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
3. Push para a branch (`git push origin feature/MinhaFeature`)
4. Abra um Pull Request

## 📝 Licença

Este projeto é propriedade privada. Todos os direitos reservados.

---

**Desenvolvido com ❤️**
