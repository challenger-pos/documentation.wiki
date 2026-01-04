# ADR-002 – Uso de API Gateway com Lambda Authorizer

- **Status:** Aceito
- **Data:** 2026-01-04
- **Decisores:** Arquitetura de Software
- **Contexto Técnico:** Segurança, APIs, AWS

---

## Contexto

As APIs precisam ser expostas externamente com:

- Autenticação centralizada
- Controle de acesso
- Proteção contra abuso (rate limit, throttling)
- Baixo acoplamento entre autenticação e serviços backend

A autenticação não deve ser implementada diretamente nas APIs em Kubernetes.

---

## Decisão

Utilizar **AWS API Gateway** como ponto de entrada das requisições externas, com **Lambda Authorizer** responsável pela autenticação e autorização antes do encaminhamento para os serviços internos.

---

## Alternativas Consideradas

- **Autenticação nas próprias APIs**  
  Alto acoplamento e duplicação de lógica.

- **Application Load Balancer com autenticação customizada**  
  Menor flexibilidade e observabilidade.

- **Amazon Cognito**  
  Não atende requisitos de customização do fluxo de autenticação.

---

## Consequências

### Positivas
- Centralização da autenticação
- Redução de acoplamento
- Melhor controle de tráfego
- Evolução independente da estratégia de autenticação

### Negativas
- Custo adicional
- Pequena latência adicional
- Dependência de serviços gerenciados AWS
