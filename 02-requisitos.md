# 02 — Engenharia de Requisitos

[Voltar ao início](README.md)

## 1. Objetivo

Apresentar uma seleção dos requisitos funcionais e não funcionais do EntregaOS, demonstrando a aplicação prática de engenharia de requisitos, análise de negócios, especificação funcional e critérios de aceite.

Este documento representa um recorte demonstrativo da documentação do produto.

## 2. Abordagem de engenharia de requisitos

A definição dos requisitos considera as seguintes atividades:

- Identificação de necessidades de negócio.
- Identificação de stakeholders e responsabilidades.
- Análise de processos operacionais.
- Definição e delimitação de escopo.
- Identificação de regras de negócio.
- Especificação de requisitos funcionais e não funcionais.
- Elaboração de histórias de usuário.
- Definição de critérios de aceite.
- Avaliação de dependências e impactos.
- Priorização de funcionalidades.
- Validação funcional e controle de mudanças.

## 3. Classificação dos requisitos

| Identificador | Classificação |
|---|---|
| RF | Requisito funcional |
| RNF | Requisito não funcional |
| RN | Regra de negócio |
| HU | História de usuário |
| CA | Critério de aceite |
| CT | Caso de teste |

## 4. Requisitos funcionais

### 4.1. Gestão de usuários e estabelecimentos

| ID | Requisito |
|---|---|
| RF-001 | Permitir a autenticação dos usuários operacionais. |
| RF-002 | Permitir a gestão dos dados do estabelecimento. |
| RF-003 | Permitir o cadastro e a gestão de entregadores. |
| RF-004 | Permitir vínculos entre entregadores e estabelecimentos. |
| RF-005 | Disponibilizar funcionalidades conforme o perfil do usuário. |

### 4.2. Gestão de recebedores e endereços

| ID | Requisito |
|---|---|
| RF-006 | Permitir o cadastro de recebedores. |
| RF-007 | Permitir o registro de endereços de entrega. |
| RF-008 | Permitir a consulta e a localização geográfica dos endereços. |
| RF-009 | Permitir o ajuste manual da localização no mapa. |
| RF-010 | Permitir a consulta de informações de endereço a partir de coordenadas geográficas. |
| RF-011 | Invalidar a localização anteriormente calculada quando houver alteração relevante do endereço. |

### 4.3. Gestão de entregas

| ID | Requisito |
|---|---|
| RF-012 | Permitir o registro de entregas. |
| RF-013 | Permitir a associação de entregas aos respectivos recebedores. |
| RF-014 | Permitir a distribuição de entregas aos entregadores. |
| RF-015 | Permitir a atualização das situações operacionais. |
| RF-016 | Permitir a execução simultânea de múltiplas entregas de um mesmo estabelecimento. |
| RF-017 | Disponibilizar ao entregador a consulta de suas entregas. |
| RF-018 | Preservar o histórico das entregas concluídas. |

### 4.4. Geolocalização e planejamento de rotas

| ID | Requisito |
|---|---|
| RF-019 | Permitir a obtenção da localização do entregador, mediante autorização. |
| RF-020 | Permitir o planejamento de rotas com múltiplos destinos. |
| RF-021 | Considerar a localização disponível do entregador como referência de origem. |
| RF-022 | Disponibilizar alternativas de origem quando a localização atual estiver indisponível. |
| RF-023 | Permitir o reprocessamento do planejamento de rotas. |
| RF-024 | Disponibilizar a representação das rotas em mapas. |
| RF-025 | Preservar a autonomia do entregador quanto ao trajeto efetivamente realizado. |

### 4.5. Acompanhamento operacional

| ID | Requisito |
|---|---|
| RF-026 | Disponibilizar uma central de acompanhamento das entregas. |
| RF-027 | Permitir a visualização das entregas em mapas. |
| RF-028 | Apresentar as situações operacionais das entregas. |
| RF-029 | Disponibilizar informações de localização do entregador quando disponíveis. |
| RF-030 | Permitir o acompanhamento da entrega pelo recebedor sem necessidade de conta de usuário. |

### 4.6. Confirmação de recebimento

| ID | Requisito |
|---|---|
| RF-031 | Permitir a confirmação de recebimento mediante código numérico de quatro dígitos. |
| RF-032 | Permitir confirmação alternativa mediante justificativa. |
| RF-033 | Disponibilizar tratamento específico para recebedores com telefone fixo. |
| RF-034 | Registrar data, hora, responsável e método de confirmação. |
| RF-035 | Permitir a consulta das informações de conclusão da entrega. |

### 4.7. Auditoria e rastreabilidade

| ID | Requisito |
|---|---|
| RF-036 | Registrar eventos operacionais relevantes. |
| RF-037 | Permitir a identificação dos responsáveis pelas operações registradas. |
| RF-038 | Preservar a rastreabilidade das alterações de situação. |
| RF-039 | Restringir o acesso às informações conforme o contexto operacional autorizado. |

## 5. Requisitos não funcionais

| ID | Categoria | Requisito |
|---|---|---|
| RNF-001 | Usabilidade | Disponibilizar interfaces simples, compactas e orientadas à operação. |
| RNF-002 | Responsividade | Adaptar as interfaces a computadores e dispositivos móveis. |
| RNF-003 | Segurança | Restringir funcionalidades conforme as permissões dos usuários. |
| RNF-004 | Privacidade | Preservar o isolamento das informações entre estabelecimentos. |
| RNF-005 | Comunicação | Utilizar comunicação segura nos acessos externos. |
| RNF-006 | Integridade | Preservar a consistência das informações operacionais. |
| RNF-007 | Rastreabilidade | Registrar eventos relevantes para auditoria. |
| RNF-008 | Manutenibilidade | Organizar a aplicação em componentes com responsabilidades definidas. |
| RNF-009 | Portabilidade | Utilizar ambiente de execução containerizado. |
| RNF-010 | Interoperabilidade | Integrar serviços de mapas, geocodificação e planejamento de rotas. |
| RNF-011 | Evolutividade | Preservar uma base de software comum para evolução futura do produto. |
| RNF-012 | Desempenho | Avaliar o tempo de resposta das operações críticas em condições representativas de utilização. |
| RNF-013 | Recuperabilidade | Prever mecanismos de recuperação de informações e operações diante de falhas. |
| RNF-014 | Compatibilidade | Validar os fluxos operacionais nos dispositivos e navegadores previstos. |
| RNF-015 | Resiliência | Tratar indisponibilidades dos serviços de geolocalização e planejamento de rotas. |

Metas quantitativas de desempenho, disponibilidade e recuperação deverão ser estabelecidas a partir de testes e condições reais de operação.

## 6. Histórias de usuário e critérios de aceite

### HU-001 — Registrar entrega

Como operador do estabelecimento,
quero registrar uma entrega associada a um recebedor e endereço,
para organizar sua execução e acompanhamento.

**Requisitos relacionados:** RF-012 e RF-013.

**Critérios de aceite:**

- CA-001: permitir o registro com as informações obrigatórias.
- CA-002: impedir a conclusão do cadastro quando houver informações obrigatórias ausentes.
- CA-003: disponibilizar a entrega registrada para organização operacional.

### HU-002 — Consultar entregas atribuídas

Como entregador,
quero consultar minhas entregas,
para organizar as atividades sob minha responsabilidade.

**Requisitos relacionados:** RF-014, RF-016 e RF-017.

**Critérios de aceite:**

- CA-004: apresentar as entregas atribuídas ao entregador autenticado.
- CA-005: respeitar o contexto do estabelecimento autorizado.
- CA-006: permitir a consulta de múltiplas entregas do mesmo estabelecimento.

### HU-003 — Planejar rota

Como entregador,
quero visualizar uma rota sugerida para meus destinos,
para apoiar a organização das entregas.

**Requisitos relacionados:** RF-019 a RF-025.

**Critérios de aceite:**

- CA-007: considerar a localização atual quando disponível e aplicável.
- CA-008: disponibilizar tratamento alternativo quando a localização estiver indisponível.
- CA-009: considerar os destinos elegíveis para o planejamento.
- CA-010: permitir o reprocessamento da rota.
- CA-011: não impedir a execução da entrega quando o trajeto realizado divergir da rota sugerida.

### HU-004 — Acompanhar entregas

Como operador do estabelecimento,
quero acompanhar as entregas em andamento,
para obter visibilidade sobre a operação.

**Requisitos relacionados:** RF-026 a RF-029.

**Critérios de aceite:**

- CA-012: apresentar as entregas do estabelecimento autorizado.
- CA-013: apresentar as situações operacionais disponíveis.
- CA-014: apresentar informações geográficas quando disponíveis.
- CA-015: preservar o isolamento das informações de outros estabelecimentos.

### HU-005 — Confirmar recebimento

Como entregador,
quero registrar a confirmação de recebimento,
para formalizar a conclusão da entrega.

**Requisitos relacionados:** RF-031 a RF-035.

**Critérios de aceite:**

- CA-016: permitir a confirmação mediante código válido.
- CA-017: disponibilizar confirmação alternativa mediante justificativa.
- CA-018: aplicar o tratamento específico para telefone fixo.
- CA-019: registrar as informações de conclusão.
- CA-020: preservar a rastreabilidade da confirmação.

### HU-006 — Acompanhar minha entrega

Como recebedor,
quero consultar o andamento da minha entrega,
para obter informações sobre sua situação.

**Requisitos relacionados:** RF-030.

**Critérios de aceite:**

- CA-021: permitir acesso sem criação de conta de usuário.
- CA-022: restringir a consulta à entrega autorizada.
- CA-023: apresentar as informações operacionais disponíveis.
- CA-024: proteger informações de outras entregas.

A disponibilização externa dessa funcionalidade depende da validação da infraestrutura de comunicação e segurança.

## 7. Exemplo de especificação BDD

### Cenário: confirmação de recebimento com código válido

```gherkin
Funcionalidade: Confirmação de recebimento

  Cenário: Confirmar entrega com código válido
    Dado que existe uma entrega em situação elegível
    E que o entregador está autorizado a executá-la
    Quando informar o código válido de recebimento
    Então a confirmação deverá ser registrada
    E a entrega deverá ser concluída
    E os dados da confirmação deverão ser preservados

  Cenário: Informar código inválido
    Dado que existe uma entrega em situação elegível
    Quando o entregador informar um código inválido
    Então a confirmação por código não deverá ser aceita
    E a entrega não deverá ser concluída por esse método

  Cenário: Confirmar recebimento por método alternativo
    Dado que a confirmação por código não está disponível
    Quando o entregador selecionar a confirmação alternativa
    E informar uma justificativa válida
    Então o método alternativo deverá ser registrado
    E a justificativa deverá ser preservada
```

## 8. Matriz de rastreabilidade

| Necessidade de negócio | Requisito | História | Caso de teste proposto |
|---|---|---|---|
| Centralizar entregas | RF-012 | HU-001 | CT-001 e CT-002 |
| Organizar atividades do entregador | RF-017 | HU-002 | CT-044 |
| Apoiar planejamento de rotas | RF-020 | HU-003 | CT-019 |
| Tratar indisponibilidade de localização | RF-022 | HU-003 | CT-020 |
| Preservar autonomia do entregador | RF-025 | HU-003 | CT-024 |
| Acompanhar operações | RF-026 | HU-004 | CT-033 e CT-035 |
| Confirmar recebimento | RF-031 | HU-005 | CT-026 e CT-027 |
| Registrar confirmação alternativa | RF-032 | HU-005 | CT-029 e CT-030 |
| Disponibilizar acompanhamento ao recebedor | RF-030 | HU-006 | CT-037 e CT-038 |

## 9. Priorização dos requisitos

A priorização considera valor de negócio, dependências técnicas, riscos operacionais e viabilidade de implementação.

Como representação demonstrativa, utiliza-se a classificação MoSCoW.

| Prioridade | Descrição | Exemplos |
|---|---|---|
| Must Have | Essencial ao MVP | Registro, distribuição, execução, acompanhamento e confirmação de entregas |
| Should Have | Importante para a operação | Refinamentos de geolocalização e melhorias de produtividade |
| Could Have | Complementar | Indicadores avançados e personalizações adicionais |
| Won't Have | Fora da entrega inicial | Gestão financeira completa, marketplace e controle de jornada |

## 10. Controle de mudanças

As alterações de requisitos devem considerar:

1. Identificação da necessidade de mudança.
2. Análise de impacto funcional e técnico.
3. Avaliação de dependências.
4. Avaliação de riscos.
5. Definição de prioridade.
6. Validação da alteração.
7. Atualização dos requisitos e critérios de aceite.
8. Implementação e testes.
9. Registro da decisão.

O objetivo é preservar a coerência entre escopo, regras de negócio, implementação e qualidade do produto.

## 11. Considerações sobre implementação

Os requisitos apresentados representam a especificação funcional e a evolução planejada do produto.

Sua presença neste documento não implica que todos estejam implementados, testados ou homologados.

A validação deve considerar evidências de execução, testes funcionais, testes integrados e critérios de aceite aplicáveis.

## 12. Competências profissionais demonstradas

- Engenharia de requisitos.
- Especificação funcional.
- Requisitos funcionais e não funcionais.
- Histórias de usuário.
- Critérios de aceite.
- BDD e Gherkin.
- Rastreabilidade de requisitos.
- Priorização de backlog.
- Análise de impacto.
- Controle de mudanças.
- Integração entre análise de negócios e qualidade de software.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
