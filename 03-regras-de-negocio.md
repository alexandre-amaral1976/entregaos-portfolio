# 03 — Regras de Negócio

[Voltar ao início](README.md)

## 1. Objetivo

Apresentar uma seleção das regras de negócio do EntregaOS, demonstrando a transformação de necessidades operacionais em condições, restrições e comportamentos esperados do sistema.

As regras buscam preservar a consistência das operações, a autonomia dos usuários, a segurança das informações e a rastreabilidade das entregas.

## 2. Princípios de negócio

- Simplicidade operacional.
- Autonomia do entregador.
- Centralização das informações.
- Rastreabilidade das operações.
- Isolamento das informações dos estabelecimentos.
- Tratamento adequado de exceções.
- Integridade dos registros.
- Priorização das necessidades essenciais ao negócio.

## 3. Gestão de estabelecimentos

| ID | Regra de negócio |
|---|---|
| RN-EST-001 | Cada estabelecimento deve possuir um contexto operacional próprio. |
| RN-EST-002 | Os usuários devem acessar somente informações compatíveis com suas permissões e vínculos. |
| RN-EST-003 | As operações de um estabelecimento não devem interferir nas operações de outros estabelecimentos. |
| RN-EST-004 | O modelo inicial considera instalações independentes por estabelecimento. |

## 4. Gestão de entregadores

| ID | Regra de negócio |
|---|---|
| RN-ENTREGADOR-001 | Um entregador poderá possuir vínculos com múltiplos estabelecimentos. |
| RN-ENTREGADOR-002 | Um entregador poderá manter entregas em execução de apenas um estabelecimento por vez. |
| RN-ENTREGADOR-003 | Um entregador poderá executar simultaneamente múltiplas entregas do mesmo estabelecimento. |
| RN-ENTREGADOR-004 | A mudança de contexto operacional para outro estabelecimento dependerá da conclusão das entregas em execução. |
| RN-ENTREGADOR-005 | O controle de jornada e escalas de trabalho não integra o escopo inicial do produto. |

### 4.1. Tabela de decisão — Contexto operacional

| Entregas em execução | Estabelecimento da nova entrega | Resultado esperado |
|---|---|---|
| Nenhuma | Estabelecimento com vínculo válido | Permitir início |
| Uma ou mais | Mesmo estabelecimento | Permitir início |
| Uma ou mais | Outro estabelecimento | Impedir início simultâneo |
| Todas concluídas | Outro estabelecimento com vínculo válido | Permitir mudança de contexto |
| Qualquer situação | Estabelecimento sem vínculo válido | Impedir execução |

### 4.2. Justificativa de negócio

A restrição busca evitar conflitos operacionais entre estabelecimentos sem impedir que o entregador mantenha múltiplos vínculos comerciais.

A regra não representa controle de jornada, exclusividade contratual ou vínculo empregatício.

## 5. Gestão de entregas

| ID | Regra de negócio |
|---|---|
| RN-ENTREGA-001 | Toda entrega deve estar associada ao estabelecimento responsável. |
| RN-ENTREGA-002 | Toda entrega deve possuir informações suficientes para identificação do destino. |
| RN-ENTREGA-003 | A execução deve estar associada a um entregador autorizado. |
| RN-ENTREGA-004 | As alterações de situação devem respeitar o fluxo operacional aplicável. |
| RN-ENTREGA-005 | A conclusão deve possuir registro do método de confirmação utilizado. |
| RN-ENTREGA-006 | O histórico das entregas concluídas deve ser preservado. |

### 5.1. Situações operacionais

| Situação | Significado |
|---|---|
| Pedido recebido | Entrega registrada para organização operacional |
| Saindo | Preparação para início do deslocamento |
| Em rota | Deslocamento em direção aos destinos |
| Entregando | Procedimento de entrega em andamento |
| Entregue | Entrega concluída conforme o método aplicável |

### 5.2. Fluxo operacional de referência

```mermaid
stateDiagram-v2
    [*] --> PedidoRecebido
    PedidoRecebido --> Saindo
    Saindo --> EmRota
    EmRota --> Entregando
    Entregando --> Entregue
    Entregue --> [*]
```

O fluxo representa a sequência operacional principal, sem detalhar todas as possíveis exceções e operações administrativas.

## 6. Endereços e geolocalização

| ID | Regra de negócio |
|---|---|
| RN-GEO-001 | O endereço informado pelo recebedor constitui referência operacional para identificação do destino. |
| RN-GEO-002 | A localização geográfica deve apoiar a identificação do ponto de entrega. |
| RN-GEO-003 | O sistema deve permitir ajustes manuais da localização quando necessário. |
| RN-GEO-004 | A geocodificação reversa não deve inventar informações de endereço indisponíveis. |
| RN-GEO-005 | O ponto geográfico deve representar preferencialmente o acesso operacional ao destino. |
| RN-GEO-009 | Alterações relevantes no endereço devem invalidar a localização anteriormente calculada e exigir novo processamento. |

### 6.1. Tratamento de divergências

Quando houver divergência entre o endereço informado e o resultado obtido por serviços de geocodificação:

- Preservar o endereço informado como referência operacional.
- Permitir avaliação e ajuste da localização.
- Não preencher automaticamente informações inexistentes.
- Evitar assumir precisão geográfica não comprovada.
- Reprocessar a localização quando houver alteração relevante.

## 7. Planejamento de rotas

| ID | Regra de negócio |
|---|---|
| RN-ROTA-001 | A rota calculada possui caráter orientativo e não obrigatório. |
| RN-ROTA-002 | O planejamento deve considerar os destinos elegíveis do contexto operacional autorizado. |
| RN-ROTA-003 | A origem do planejamento deve considerar a localização disponível do entregador e as alternativas previstas. |
| RN-ROTA-004 | A indisponibilidade da localização atual deve possuir tratamento alternativo. |
| RN-ROTA-005 | O planejamento poderá ser reprocessado conforme necessidade operacional. |
| RN-ROTA-006 | Divergências entre a rota sugerida e o trajeto efetivamente realizado não devem gerar bloqueios ou penalidades automáticas. |

### 7.1. Autonomia operacional

O entregador poderá considerar fatores não representados pelo serviço de roteamento, como:

- Condições reais das vias.
- Restrições temporárias de circulação.
- Acessos específicos aos destinos.
- Condições de segurança.
- Conhecimento local.

A solução atua como ferramenta de apoio à decisão, preservando a autonomia do responsável pela execução.

## 8. Acompanhamento operacional

| ID | Regra de negócio |
|---|---|
| RN-ACOMP-001 | O estabelecimento deve acompanhar somente entregas pertencentes ao contexto autorizado. |
| RN-ACOMP-002 | O mapa operacional deve considerar os destinos relevantes das entregas em acompanhamento. |
| RN-ACOMP-003 | Trajetos de entregas concluídas não devem permanecer destacados como operações em andamento. |
| RN-ACOMP-004 | Informações de localização devem ser apresentadas conforme sua disponibilidade. |
| RN-ACOMP-005 | O recebedor deve acessar somente informações relacionadas à entrega autorizada. |
| RN-ACOMP-006 | O acompanhamento pelo recebedor não deve exigir criação de conta de usuário. |

A disponibilização do acompanhamento externo depende da validação dos mecanismos de conectividade e segurança.

## 9. Confirmação de recebimento

| ID | Regra de negócio |
|---|---|
| RN-CONF-001 | O método principal de confirmação utiliza código numérico de quatro dígitos. |
| RN-CONF-002 | Códigos inválidos não devem confirmar o recebimento pelo método principal. |
| RN-CONF-003 | Deve existir método alternativo de confirmação declarada. |
| RN-CONF-004 | A confirmação alternativa deve possuir justificativa. |
| RN-CONF-005 | A confirmação deve registrar data, hora, entregador e método utilizado. |
| RN-CONF-006 | A justificativa deve ser preservada quando aplicável. |
| RN-CONF-007 | A confirmação obrigatória por fotografia não integra o escopo do MVP. |

## 10. Tratamento de telefone fixo

### RN-TELEFONE-001

Quando o recebedor possuir telefone fixo como meio de contato, o fluxo não deverá exigir validação pelo recebedor mediante código enviado ao telefone.

Nessa situação:

1. O entregador registra a finalização da entrega.
2. O operador do estabelecimento realiza a validação aplicável.
3. O método utilizado deve permanecer identificado.
4. Os registros operacionais devem preservar a rastreabilidade.

### 10.1. Tabela de decisão — Confirmação

| Condição | Método | Resultado esperado |
|---|---|---|
| Código válido disponível | Código numérico | Registrar confirmação |
| Código informado inválido | Código numérico | Não aceitar confirmação por código |
| Código indisponível e justificativa informada | Confirmação declarada | Registrar método e justificativa |
| Confirmação alternativa sem justificativa | Confirmação declarada | Impedir confirmação alternativa |
| Recebedor com telefone fixo | Finalização pelo entregador e validação pelo operador | Aplicar fluxo específico |

## 11. Segurança e rastreabilidade

| ID | Regra de negócio |
|---|---|
| RN-SEG-001 | Operações protegidas devem exigir identificação e autorização do usuário. |
| RN-SEG-002 | O acesso às informações deve respeitar o contexto operacional autorizado. |
| RN-SEG-003 | A consulta de uma entrega pelo recebedor não deve permitir acesso a outras entregas. |
| RN-AUD-001 | Eventos operacionais relevantes devem possuir registro de auditoria. |
| RN-AUD-002 | Os registros devem permitir identificar o responsável e o momento da operação, quando aplicável. |
| RN-AUD-003 | Informações relevantes de conclusão devem ser preservadas para consultas posteriores. |

## 12. Exemplo de especificação BDD

### Funcionalidade: execução de entregas por estabelecimento

```gherkin
Funcionalidade: Contexto operacional do entregador

  Cenário: Iniciar outra entrega do mesmo estabelecimento
    Dado que o entregador possui uma entrega em execução
    E que existe outra entrega do mesmo estabelecimento
    Quando solicitar o início da nova entrega
    Então a execução simultânea deverá ser permitida

  Cenário: Iniciar entrega de outro estabelecimento
    Dado que o entregador possui uma entrega em execução
    E que existe uma entrega de outro estabelecimento
    Quando solicitar o início dessa entrega
    Então o início simultâneo deverá ser impedido

  Cenário: Alterar o contexto após concluir as entregas
    Dado que o entregador concluiu suas entregas em execução
    E que possui vínculo válido com outro estabelecimento
    Quando iniciar uma entrega desse estabelecimento
    Então o novo contexto operacional deverá ser permitido
```

## 13. Rastreabilidade entre requisitos e regras

| Requisito | Regra relacionada | Objetivo |
|---|---|---|
| RF-004 | RN-ENTREGADOR-001 | Permitir múltiplos vínculos |
| RF-016 | RN-ENTREGADOR-002 e 003 | Controlar execução simultânea |
| RF-011 | RN-GEO-009 | Preservar consistência geográfica |
| RF-025 | RN-ROTA-001 e 006 | Preservar autonomia |
| RF-027 | RN-ACOMP-002 e 003 | Organizar visualização operacional |
| RF-030 | RN-ACOMP-005 e 006 | Restringir acesso do recebedor |
| RF-031 | RN-CONF-001 e 002 | Validar código |
| RF-032 | RN-CONF-003 e 004 | Tratar confirmação alternativa |
| RF-033 | RN-TELEFONE-001 | Tratar telefone fixo |
| RF-034 | RN-CONF-005 e 006 | Preservar rastreabilidade |
| RF-039 | RN-SEG-001 e 002 | Restringir acesso |

Os requisitos referenciados estão descritos no documento [02 — Engenharia de Requisitos](02-requisitos.md).

## 14. Análise de impacto e controle de mudanças

Alterações nas regras de negócio devem considerar possíveis impactos sobre:

- Requisitos funcionais.
- Fluxos operacionais.
- Interfaces de usuário.
- Modelo de dados.
- Integrações.
- Segurança e permissões.
- Cenários de teste.
- Documentação funcional.
- Experiência dos usuários.

A avaliação desses impactos busca evitar inconsistências entre decisões de negócio e comportamento do sistema.

## 15. Considerações sobre validação

Este documento apresenta regras selecionadas para fins demonstrativos.

A validação das regras deve considerar testes funcionais, testes integrados, cenários de exceção e evidências de execução.

A especificação de uma regra não implica automaticamente sua implementação ou homologação técnica.

## 16. Competências profissionais demonstradas

- Identificação e especificação de regras de negócio.
- Análise de restrições operacionais.
- Modelagem de fluxos e estados.
- Elaboração de tabelas de decisão.
- Tratamento de exceções.
- Especificação BDD.
- Rastreabilidade entre requisitos e regras.
- Análise de impacto.
- Controle de mudanças.
- Alinhamento entre negócio, desenvolvimento e qualidade.

## Limite de validação entre instalações

A restrição RN-ENTREGADOR-002 é uma regra de negócio do produto. Em instalações locais independentes, a verificação está limitada aos dados disponíveis na instalação. A garantia global entre instalações exige coordenação compartilhada, ainda não validada; não se afirma bloqueio global no MVP local.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
