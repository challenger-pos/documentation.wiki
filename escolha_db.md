# Escolha do Banco de Dados
### _Postgresql_
A escolha do PostgreSQL é fundamentada em seu robusto ecossistema de segurança e ampla adoção por grandes empresas. O banco oferece recursos enterprise-grade como Row Level Security (RLS), criptografia nativa via pgcrypto, autenticação SCRAM-SHA-256 e auditoria detalhada com pgAudit, atendendo a requisitos rigorosos de compliance e proteção de dados. Sua consolidação no mercado é evidenciada pela adoção em organizações como Apple, Spotify, Instagram e NASA, além de governos de diversos países, demonstrando capacidade comprovada para lidar com cargas críticas em escala global.

Como banco consolidado há mais de 25 anos em produção, o PostgreSQL combina maturidade técnica com inovação constante, mantendo releases anuais com melhorias significativas. Sua comunidade ativa de mais de 1.000 contribuidores e o suporte empresarial de fornecedores como EnterpriseDB, AWS, Google Cloud e Azure garantem evolução contínua e estabilidade operacional. Esta combinação de segurança avançada, validação em ambientes corporativos de grande porte e consolidação como solução open-source enterprise justifica sua seleção como SGBD padrão para projetos que demandam confiabilidade, escalabilidade e conformidade com padrões internacionais.


***

## 1. 🧱 Lista de Entidades

| Entidade               | Atributos Principais                                                                 | Chave Primária |
|------------------------|--------------------------------------------------------------------------------------|----------------|
| **users**              | email, password_hash, role, created_at, updated_at                                  | `id` (UUID)    |
| **customers**          | name, document_number, phone, email, created_at, updated_at                         | `id` (UUID)    |
| **vehicles**           | customer_id, license_plate, brand, model, year, created_at, updated_at              | `id` (UUID)    |
| **parts**              | name, description, price, stock_quantity, reserved_stock, minimum_stock             | `id` (UUID)    |
| **work_orders**        | customer_id, vehicle_id, created_by_id, assigned_mechanic_id, status, total_amount  | `id` (UUID)    |
| **work_orders_parts**  | work_order_id, part_id, quantity, unit_price                                        | `id` (UUID)    |
| **services**           | name, description, base_price, estimated_time_min                                   | `id` (UUID)    |
| **work_orders_services** | work_order_id, service_id, quantity, applied_price                               | `id` (UUID)    |

---

## 2. 🔗 Relacionamentos Detalhados

### a) customers — vehicles
- **Cardinalidade**: 1:N
- **Participação**: obrigatória em `vehicles`
- **Descrição**: Cada veículo pertence a um cliente.

### b) customers — work_orders
- **Cardinalidade**: 1:N
- **Participação**: obrigatória em `work_orders`
- **Descrição**: Cada ordem de serviço é solicitada por um cliente.

### c) vehicles — work_orders
- **Cardinalidade**: 1:N
- **Participação**: obrigatória em `work_orders`
- **Descrição**: A ordem de serviço está associada a um veículo.

### d) users — work_orders (created_by_id e assigned_mechanic_id)
- **Cardinalidade**: 1:N
- **Participação**: opcional
- **Descrição**: Um usuário pode criar ou ser designado para ordens de serviço.

### e) work_orders — work_orders_parts
- **Cardinalidade**: 1:N
- **Participação**: obrigatória
- **Descrição**: Cada ordem pode incluir várias peças.

### f) parts — work_orders_parts
- **Cardinalidade**: 1:N
- **Participação**: obrigatória
- **Descrição**: Cada peça pode ser usada em várias ordens.

### g) work_orders — work_orders_services
- **Cardinalidade**: 1:N
- **Participação**: obrigatória
- **Descrição**: Cada ordem pode incluir vários serviços.

### h) services — work_orders_services
- **Cardinalidade**: 1:N
- **Participação**: obrigatória
- **Descrição**: Cada serviço pode ser aplicado em várias ordens.

---

## 3. 🔐 Integridade Referencial
![Diagrama ER](url)

