# ADR-003 – Uso de PostgreSQL em AWS RDS

- **Status:** Aceito
- **Data:** 2026-01-04
- **Decisores:** Arquitetura de Software
- **Contexto Técnico:** Persistência de Dados, AWS

---

## Contexto

A aplicação exige:

- Transações ACID
- Integridade referencial
- Consultas complexas
- Alta confiabilidade
- Redução do esforço operacional

---

## Decisão

Adotar **PostgreSQL** como banco de dados relacional principal, hospedado em **AWS RDS**, aproveitando serviços gerenciados de backup, alta disponibilidade e manutenção.

---

## Alternativas Consideradas

- **PostgreSQL self-hosted em Kubernetes**  
  Alto custo operacional e maior risco.

- **DynamoDB / NoSQL**  
  Não atende bem consultas relacionais e integridade.

- **Amazon Aurora PostgreSQL**  
  Custo inicial mais elevado para o cenário atual.

---

## Consequências

### Positivas
- Banco maduro e confiável
- Alta disponibilidade gerenciada
- Backups automáticos
- Facilidade de manutenção

### Negativas
- Custo maior que soluções self-managed
- Dependência da AWS
- Escalabilidade predominantemente vertical
