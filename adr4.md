# ADR-004 – Adoção do Datadog para Observabilidade

- **Status:** Aceito
- **Data:** 2026-01-04
- **Decisores:** Arquitetura de Software
- **Contexto Técnico:** Observabilidade, Monitoramento

---

## Contexto

A arquitetura distribuída baseada em Kubernetes e serviços AWS exige:

- Monitoramento de aplicações
- Centralização de logs
- Métricas de infraestrutura
- Tracing distribuído
- Alertas proativos

Soluções open-source exigiriam alto esforço de operação e manutenção.

---

## Decisão

Adotar **Datadog** como plataforma central de observabilidade para métricas, logs e traces da aplicação e infraestrutura.

---

## Alternativas Consideradas

- **Prometheus + Grafana + ELK**  
  Alto custo operacional e manutenção contínua.

- **Amazon CloudWatch isolado**  
  Limitações de correlação e visualização.

- **New Relic**  
  Menor aderência percebida às necessidades do time.

---

## Consequências

### Positivas
- Observabilidade unificada
- Redução de MTTR
- Integração nativa com Kubernetes e AWS
- Alertas inteligentes

### Negativas
- Custo baseado em volume de dados
- Dependência de fornecedor externo
- Necessidade de governança de métricas e logs
