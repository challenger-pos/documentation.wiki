# Diagrama ER
![Diagrama ER](https://github.com/challenger-pos/documentation/blob/main/images/DiagramaER.png)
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