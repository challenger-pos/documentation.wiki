# ADR-001 – Adoção de Kubernetes para Execução das APIs

- **Status:** Aceito
- **Data:** 2026-01-04
- **Decisores:** Arquitetura de Software
- **Contexto Técnico:** AWS, Containers, APIs

---

## Contexto

A aplicação é composta por múltiplas APIs backend que exigem:

- Escalabilidade horizontal
- Padronização do ambiente de execução
- Deploys independentes
- Integração com observabilidade
- Isolamento entre componentes

Foram avaliadas alternativas como execução direta em EC2, ECS e soluções puramente serverless, porém apresentaram limitações de flexibilidade e controle operacional.

---

## Decisão

Adotar **Kubernetes (Amazon EKS)** como plataforma de execução das APIs da aplicação, utilizando containers como unidade padrão de deploy e escalabilidade.

---

## Alternativas Consideradas

- **EC2 com serviços gerenciados manualmente**  
  Alto esforço operacional e baixa elasticidade.

- **Amazon ECS**  
  Menor flexibilidade e menor alinhamento com padrões CNCF.

- **AWS Lambda (Serverless)**  
  Limitações para workloads long-running e maior complexidade para observabilidade.

---

## Consequências

### Positivas
- Escalabilidade automática
- Padronização de runtime
- Melhor observabilidade
- Portabilidade entre ambientes

### Negativas
- Curva de aprendizado do Kubernetes
- Complexidade operacional inicial
- Necessidade de governança do cluster
