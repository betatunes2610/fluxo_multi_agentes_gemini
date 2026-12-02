# Fluxo Multiagentes com Google Gemini e n8n

Projeto de automação inteligente utilizando múltiplos agentes de IA, desenvolvidos com Google Gemini e orquestrados pelo n8n.

O objetivo é direcionar automaticamente as solicitações dos usuários para o agente especialista adequado, garantindo organização, agilidade e qualidade no atendimento.

## 1. Objetivo do projeto

Criar um fluxo multiagentes capaz de identificar a intenção do usuário, classificar sua solicitação e encaminhá-la ao agente responsável.

O sistema contempla quatro categorias:

- **TÉCNICO:** dúvidas técnicas, problemas e suporte.
- **COMERCIAL:** vendas, produtos, propostas e informações comerciais.
- **FINANCEIRO:** boletos, segunda via, cobranças, pagamentos, notas fiscais e reembolsos.
- **OUTRO:** solicitações que não se enquadram nas categorias anteriores.

## 2. Arquitetura do fluxo

```text
                    INÍCIO
                       |
                       v
              AGENTE 1 - TRIAGEM
                (Google Gemini)
                       |
                       v
                SWITCH / ROTEADOR
                       |
          +------------+------------+
          |            |            |
          v            v            v
       TÉCNICO      COMERCIAL    FINANCEIRO
          |            |            |
          v            v            v
      AGENTE 2A    AGENTE 2B     AGENTE 2C
          |            |            |
          +------------+------------+
                       |
                       v
             AGENTE 3 - REVISOR
                (Qualidade)
                       |
                       v
                 RESPOSTA FINAL
```

### Fluxo alternativo

```text
SWITCH / ROTEADOR
       |
       v
  EXTRA OUTPUT
       |
       v
AGENTE DE ORIENTAÇÃO
       |
       v
AGENTE 3 - REVISOR
       |
       v
 RESPOSTA FINAL
```

## 3. Hierarquia dos agentes

### Agente 1 — Triagem (Orquestrador)

Responsável por interpretar a mensagem do usuário e identificar a categoria correta.

Deve retornar exclusivamente uma das seguintes categorias:

- TECNICO
- COMERCIAL
- FINANCEIRO
- OUTRO

Regras de classificação:

- Problemas técnicos e suporte: TECNICO.
- Vendas, produtos e propostas: COMERCIAL.
- Boletos, segunda via, cobranças, pagamentos, notas fiscais e reembolsos: FINANCEIRO.
- Solicitações não identificadas: OUTRO.

### Switch — Roteador

Responsável por encaminhar a solicitação conforme a classificação recebida pelo Agente 1.

| Categoria | Destino |
|---|---|
| TECNICO | Agente 2A |
| COMERCIAL | Agente 2B |
| FINANCEIRO | Agente 2C |
| OUTRO | Agente de Orientação |

**Importante:** os valores de comparação do Switch devem ser exatamente iguais aos retornados pelo Agente 1.

### Agente 2A
