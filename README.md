# Estudo de Arquitetura de Microserviços com NestJS e RabbitMQ

Este repositório é um projeto de estudo para demonstrar uma arquitetura de microserviços utilizando NestJS como framework e RabbitMQ como message broker para a comunicação assíncrona entre os serviços.

## 🚀 Sobre o Projeto

O objetivo é simular o fluxo de criação de um pedido em um sistema de e-commerce, onde cada responsabilidade é dividida em um microserviço diferente:

*   **API Gateway**: Ponto de entrada único para as requisições dos clientes.
*   **Order Service**: Responsável por orquestrar a criação de um novo pedido.
*   **Payment Service**: Simula o processamento do pagamento do pedido.
*   **Notification Service**: Simula o envio de uma notificação sobre o pedido.

## 🏛️ Arquitetura

O fluxo de criação de um novo pedido (`order`) funciona da seguinte maneira:

1.  O cliente envia uma requisição `POST` para o endpoint `/order` no **API Gateway**.
2.  O **API Gateway** recebe a requisição e emite um evento `order-created` para a fila `order_queue` no RabbitMQ.
3.  O **Order Service**, que está escutando a fila `order_queue`, consome a mensagem.
4.  Após receber o pedido, o **Order Service** emite dois novos eventos:
    *   `process-payment` para a fila `payment_queue`.
    *   `order-notification` para a fila `notification_queue`.
5.  O **Payment Service** consome a mensagem da `payment_queue` para processar o pagamento.
6.  O **Notification Service** consome a mensagem da `notification_queue` para notificar o usuário.

Toda a comunicação entre os serviços é feita de forma assíncrona, garantindo desacoplamento e resiliência.

## 🛠️ Tecnologias Utilizadas

*   NestJS: Framework Node.js para construir aplicações eficientes e escaláveis.
*   RabbitMQ: Message broker para comunicação assíncrona.
*   TypeScript: Superset do JavaScript que adiciona tipagem estática.
*   Nx: Ferramenta de build para gerenciar monorepos.

## 📂 Estrutura do Projeto

O projeto está organizado em um monorepo utilizando Nx. Os diferentes microserviços se encontram dentro da pasta `apps`:

```
/
├── apps/
│   ├── api-gateway/        # Ponto de entrada (HTTP)
│   ├── order-service/      # Orquestrador de pedidos
│   ├── payment-service/    # (Simulado) Serviço de pagamento
│   └── notification-service/ # (Simulado) Serviço de notificação
├── libs/
└── package.json
```

## ⚙️ Como Executar

Siga os passos abaixo para configurar e executar o ambiente de desenvolvimento.

### Pré-requisitos

*   Node.js (v16 ou superior)
*   Docker e Docker Compose 
*   RabbitMQ


### 1. Instalação

Clone o repositório e instale as dependências:

```bash
git clone git@github.com:DiegoReso/nestjs-microservice.git
cd nestjs-microservice
npm install
```

### 2. Executar o RabbitMQ

Para facilitar, você pode usar o Docker para subir uma instância do RabbitMQ com o painel de gerenciamento habilitado.

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

*   O broker estará disponível em `amqp://guest:guest@localhost:5672`.
*   O painel de gerenciamento estará acessível em `http://localhost:15672` (usuário: `guest`, senha: `guest`).

### 3. Executar os Microserviços

Abra um terminal para cada microserviço e execute os seguintes comandos para iniciá-los:

```bash
# Em um terminal, inicie o Order Service
npm run start order-service

# Em outro terminal, inicie o Payment Service
npm run start payment-service

# Em um terceiro terminal, inicie o Notification Service
npm run start notification-service
```

### 4. Executar o API Gateway

Finalmente, inicie o API Gateway, que será o ponto de entrada para as requisições.

```bash
# Em um novo terminal
npm run start api-gateway
```

Neste ponto, todos os serviços estarão rodando e se comunicando através do RabbitMQ.

## ✅ Testando o Fluxo

Para testar, envie uma requisição `POST` para o endpoint `http://localhost:3000/order` com um corpo JSON representando o pedido.

Você pode usar uma ferramenta como Postman, Insomnia ou o comando `curl`:

```bash
curl --location 'http://localhost:3000/order' \
--header 'Content-Type: application/json' \
--data '{
  "orderId": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "customerId": "cust-9876-5432-10fedcba",
  "createdAt": "2023-10-27T10:00:00Z",
  "status": "PENDING",
  "customer": {
    "name": "Diego Fernandes",
    "email": "diego.f@example.com",
    "phone": "+55 (11) 98765-4321"
  },
  "shippingAddress": {
    "street": "Avenida Paulista, 1578",
    "city": "São Paulo",
    "state": "SP",
    "postalCode": "01310-200",
    "country": "BR"
  },
  "items": [
    {
      "productId": "prod-111-222-333",
      "name": "Teclado Mecânico Gamer RGB",
      "quantity": 1,
      "unitPrice": 349.90
    },
    {
      "productId": "prod-444-555-666",
      "name": "Mouse Sem Fio Logitech MX Master 3",
      "quantity": 1,
      "unitPrice": 499.50
    }
  ],
  "payment": {
    "method": "CREDIT_CARD",
    "totalAmount": 849.40
  },
  "notes": "Por favor, entregar em horário comercial."
}'
```

Após enviar a requisição, observe os logs nos terminais de cada serviço. Você verá as mensagens sendo recebidas e processadas em cascata, demonstrando o funcionamento da comunicação assíncrona.

