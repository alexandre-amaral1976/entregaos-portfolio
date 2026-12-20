# 06 — Qualidade de Software e Estratégia de Testes

[Voltar ao início](README.md)

## 1. Objetivo

Apresentar a estratégia de qualidade de software do EntregaOS, demonstrando a integração entre engenharia de requisitos, regras de negócio, desenvolvimento, testes, gestão de defeitos e homologação funcional.

A abordagem considera a qualidade como responsabilidade presente durante todo o ciclo de desenvolvimento do produto.

## 2. Diretrizes de qualidade

- Prevenção de defeitos.
- Validação contínua dos requisitos.
- Testes proporcionais aos riscos.
- Priorização dos fluxos críticos.
- Rastreabilidade entre requisitos e testes.
- Automação de cenários relevantes.
- Registro de evidências.
- Tratamento estruturado de defeitos.
- Regressão funcional.
- Melhoria contínua.
- Validação orientada ao valor de negócio.

## 3. Estratégia de qualidade

A estratégia considera atividades de qualidade desde a definição das necessidades de negócio até a validação das funcionalidades desenvolvidas.

```mermaid
flowchart TD
    A[Necessidade de negócio] --> B[Engenharia de requisitos]
    B --> C[Regras de negócio]
    C --> D[Critérios de aceite]
    D --> E[Implementação]
    D --> F[Planejamento de testes]
    E --> G[Execução de testes]
    F --> G
    G --> H{Resultado satisfatório?}
    H -->|Não| I[Registro e análise do defeito]
    I --> J[Correção]
    J --> G
    H -->|Sim| K[Testes de regressão]
    K --> L[Validação funcional]
    L --> M[Homologação do escopo avaliado]
```

## 4. Níveis de teste

| Nível | Objetivo |
|---|---|
| Unitário | Validar comportamentos isolados |
| Integração | Validar comunicação entre componentes |
| Sistema | Avaliar funcionalidades completas |
| Aceitação | Verificar atendimento às necessidades de negócio |

A seleção dos níveis de teste considera a natureza da funcionalidade, sua criticidade e os riscos envolvidos.

## 5. Tipos de teste

| Tipo | Aplicação |
|---|---|
| Funcional | Validar requisitos e regras de negócio |
| Regressão | Identificar impactos de alterações |
| Exploratório | Investigar comportamentos não previstos |
| Integração | Validar comunicação entre serviços |
| API | Avaliar requisições, respostas e tratamento de falhas |
| Segurança | Avaliar autorização e proteção das informações |
| Usabilidade | Avaliar facilidade de utilização |
| Responsividade | Validar interfaces em diferentes resoluções |
| Compatibilidade | Avaliar navegadores e dispositivos |
| Desempenho | Avaliar comportamento sob condições representativas |
| Recuperação | Avaliar recuperação após falhas |
| Aceitação | Validar atendimento aos critérios definidos |

A relação apresenta os tipos de teste considerados na estratégia, não uma declaração de execução integral.

## 6. Priorização baseada em riscos

| Contexto | Criticidade | Justificativa |
|---|---|---|
| Autenticação e autorização | Alta | Proteção das informações |
| Isolamento entre estabelecimentos | Alta | Prevenção de acesso indevido |
| Registro de entregas | Alta | Início do fluxo operacional |
| Distribuição de entregas | Alta | Atribuição de responsabilidade |
| Alteração de situações | Alta | Consistência operacional |
| Confirmação de recebimento | Alta | Formalização da conclusão |
| Planejamento de rotas | Alta | Apoio à execução das entregas |
| Geocodificação | Alta | Identificação dos destinos |
| Acompanhamento operacional | Alta | Visibilidade das operações |
| Histórico e auditoria | Alta | Rastreabilidade |
| Responsividade | Média | Adequação aos dispositivos |
| Refinamentos visuais | Baixa | Impacto predominantemente visual |

A criticidade deverá ser reavaliada conforme alterações de escopo e impactos identificados.

## 7. Técnicas de projeto de testes

A elaboração dos cenários considera técnicas como:

- Particionamento de equivalência.
- Análise de valores-limite.
- Tabelas de decisão.
- Transição de estados.
- Testes baseados em casos de uso.
- Testes baseados em riscos.
- Cenários positivos e negativos.
- Testes exploratórios.
- Especificação BDD.

## 8. Ambiente de testes

A estratégia utiliza ambiente de desenvolvimento containerizado, permitindo avaliar componentes da aplicação e integrações em condições controladas.

Principais componentes:

- Laravel e PHP.
- PostgreSQL.
- Docker Compose.
- Nginx.
- Nominatim.
- OSRM.
- Navegadores web.
- Recursos de localização dos dispositivos.

A validação em dispositivos móveis reais e ambientes comerciais deverá considerar condições específicas de conectividade, permissões e disponibilidade.

## 9. Planejamento de testes funcionais

### 9.1. Gestão de entregas

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-001 | Registrar entrega com dados válidos | Registrar entrega |
| CT-002 | Registrar entrega sem dados obrigatórios | Impedir registro incompleto |
| CT-003 | Distribuir entrega a entregador autorizado | Registrar atribuição |
| CT-004 | Distribuir entrega a entregador sem autorização | Impedir operação |
| CT-005 | Atualizar situação conforme fluxo | Registrar alteração |
| CT-006 | Consultar histórico de entrega | Apresentar informações autorizadas |

### 9.2. Contexto operacional do entregador

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-007 | Iniciar entrega sem operações em andamento | Permitir execução |
| CT-008 | Iniciar outra entrega do mesmo estabelecimento | Permitir execução simultânea |
| CT-009 | Iniciar entrega de outro estabelecimento com operação em andamento | Impedir início |
| CT-010 | Alterar estabelecimento após concluir as entregas | Permitir novo contexto |
| CT-011 | Consultar entregas de outro entregador sem autorização | Impedir acesso |

### 9.3. Endereços e geolocalização

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-012 | Consultar localização de endereço válido | Apresentar resultado disponível |
| CT-013 | Consultar endereço incompleto | Tratar informações insuficientes |
| CT-014 | Ajustar localização no mapa | Registrar localização conforme operação |
| CT-015 | Executar geocodificação reversa | Apresentar informações disponíveis |
| CT-016 | Receber resposta sem número de endereço | Não inventar informação |
| CT-017 | Alterar informação relevante do endereço | Invalidar localização anterior |

### 9.4. Planejamento de rotas

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-018 | Planejar rota com origem válida | Processar planejamento |
| CT-019 | Planejar rota com múltiplos destinos | Considerar destinos elegíveis |
| CT-020 | Planejar rota sem localização atual | Aplicar tratamento alternativo |
| CT-021 | Planejar rota com serviço indisponível | Tratar falha |
| CT-022 | Reprocessar planejamento | Preservar consistência |
| CT-023 | Repetir solicitação de planejamento | Evitar inconsistências |
| CT-024 | Utilizar trajeto diferente da rota sugerida | Não bloquear a execução |
| CT-025 | Recuperar operação após indisponibilidade | Permitir recuperação aplicável |

### 9.5. Confirmação de recebimento

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-026 | Informar código válido | Registrar confirmação |
| CT-027 | Informar código inválido | Rejeitar confirmação por código |
| CT-028 | Informar código em formato inválido | Tratar entrada inadequada |
| CT-029 | Confirmar alternativamente com justificativa | Registrar confirmação declarada |
| CT-030 | Confirmar alternativamente sem justificativa | Impedir confirmação |
| CT-031 | Finalizar entrega com telefone fixo | Aplicar fluxo específico |
| CT-032 | Consultar confirmação registrada | Apresentar informações autorizadas |

### 9.6. Acompanhamento operacional

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-033 | Consultar entregas do estabelecimento | Apresentar contexto autorizado |
| CT-034 | Visualizar múltiplos destinos | Apresentar destinos relevantes |
| CT-035 | Consultar localização indisponível | Informar condição sem inventar dados |
| CT-036 | Concluir entrega acompanhada | Remover destaque de operação em andamento |
| CT-037 | Consultar entrega pelo recebedor autorizado | Apresentar informações permitidas |
| CT-038 | Consultar entrega sem autorização | Impedir exposição indevida |

### 9.7. Segurança e integridade

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-039 | Acessar funcionalidade sem autenticação | Impedir acesso |
| CT-040 | Executar operação sem permissão | Impedir operação |
| CT-041 | Consultar dados de outro estabelecimento | Impedir acesso indevido |
| CT-042 | Enviar informações inconsistentes | Preservar integridade |
| CT-043 | Consultar registros de auditoria autorizados | Apresentar informações permitidas |
| CT-044 | Consultar entregas atribuídas ao entregador autenticado | Exibir somente entregas autorizadas |

Os casos apresentados constituem um catálogo demonstrativo de testes planejados.

## 10. Especificação BDD

### 10.1. Contexto operacional do entregador

```gherkin
Funcionalidade: Execução de entregas

  Cenário: Executar múltiplas entregas do mesmo estabelecimento
    Dado que o entregador possui uma entrega em execução
    E que possui outra entrega do mesmo estabelecimento
    Quando solicitar o início da segunda entrega
    Então a execução simultânea deverá ser permitida

  Cenário: Iniciar entrega de outro estabelecimento
    Dado que o entregador possui uma entrega em execução
    E que possui uma entrega de outro estabelecimento
    Quando solicitar o início da nova entrega
    Então o início simultâneo deverá ser impedido
```

### 10.2. Confirmação alternativa

```gherkin
Funcionalidade: Confirmação de recebimento

  Cenário: Confirmar recebimento com justificativa
    Dado que existe uma entrega elegível para conclusão
    E que a confirmação por código está indisponível
    Quando o entregador selecionar a confirmação alternativa
    E informar uma justificativa válida
    Então a confirmação declarada deverá ser registrada
    E a justificativa deverá ser preservada

  Cenário: Confirmar recebimento sem justificativa
    Dado que o entregador selecionou a confirmação alternativa
    Quando solicitar a confirmação sem informar justificativa
    Então a operação deverá ser impedida
```

### 10.3. Indisponibilidade do serviço de roteamento

```gherkin
Funcionalidade: Planejamento de rotas

  Cenário: Serviço de roteamento indisponível
    Dado que existem entregas elegíveis para planejamento
    E que o serviço de roteamento está indisponível
    Quando o entregador solicitar o planejamento
    Então a indisponibilidade deverá ser tratada
    E os registros operacionais deverão permanecer consistentes
    E a execução das entregas não deverá depender da rota sugerida
```

## 11. Exemplo de caso de teste detalhado

### CT-009 — Restrição de execução entre estabelecimentos

| Campo | Descrição |
|---|---|
| Objetivo | Validar a restrição de execução simultânea entre estabelecimentos |
| Regra relacionada | RN-ENTREGADOR-002 |
| Prioridade | Alta |
| Tipo | Funcional |
| Técnica | Tabela de decisão |
| Pré-condição | Entregador com vínculos válidos com dois estabelecimentos |
| Dados | Entrega A do estabelecimento A e entrega B do estabelecimento B |

### Procedimento

1. Autenticar o entregador.
2. Iniciar a execução da entrega A.
3. Manter a entrega A em andamento.
4. Solicitar o início da entrega B.
5. Verificar o comportamento apresentado.
6. Consultar a situação das duas entregas.

### Resultado esperado

- O início da entrega B deve ser impedido.
- A entrega A deve permanecer em execução.
- A entrega B não deve assumir situação de execução.
- Os registros devem permanecer consistentes.

### Evidências previstas

- Registro da situação inicial.
- Resultado da tentativa de início.
- Situação final das entregas.
- Informações complementares de auditoria, quando aplicáveis.

## 12. Automação de testes

A estratégia de automação considera a priorização de cenários repetitivos, críticos e sujeitos a regressão.

Principais objetivos:

- Validar regras de negócio.
- Reduzir esforço de regressão.
- Identificar impactos de alterações.
- Validar persistência de informações.
- Avaliar tratamento de falhas.
- Apoiar evolução segura do produto.

### 12.1. Aplicação prática no planejamento de rotas

Durante o desenvolvimento do EntregaOS, foi trabalhada uma suíte automatizada relacionada ao planejamento de rotas, denominada PlanejamentoRotaTest.

Os cenários contemplados incluem:

- Definição da origem do planejamento.
- Priorização do contexto do estabelecimento.
- Alternativas relacionadas à disponibilidade de GPS.
- Indisponibilidade de serviços.
- Persistência do planejamento.
- Reprocessamento.
- Recuperação após falhas.
- Preservação de registros protegidos.
- Repetição de solicitações.

Essa atividade representa uma aplicação prática de testes automatizados sobre um fluxo relevante do produto.

Não são apresentados resultados quantitativos de cobertura, tempos de execução ou percentuais de aprovação sem os respectivos relatórios comprobatórios.

## 13. Testes de integração

| Integração | Aspectos avaliados |
|---|---|
| Aplicação e banco de dados | Persistência e consistência |
| Aplicação e Nominatim | Respostas de geocodificação |
| Aplicação e OSRM | Processamento de rotas |
| Interface e mapas | Marcadores e representação geográfica |
| Interface e localização | Permissões e disponibilidade |
| Aplicação e autenticação | Identificação e autorização |
| Aplicação e acompanhamento | Disponibilização de informações autorizadas |

As integrações devem considerar cenários de sucesso, falha, indisponibilidade, respostas incompletas e recuperação.

## 14. Testes de usabilidade e responsividade

A avaliação das interfaces considera:

- Clareza das informações.
- Facilidade de navegação.
- Organização dos campos.
- Redução de interações desnecessárias.
- Consistência visual.
- Feedback das operações.
- Tratamento de mensagens de erro.
- Adequação a dispositivos móveis.
- Aproveitamento do espaço disponível.
- Facilidade de utilização durante a operação.

A estratégia visual prioriza interfaces compactas no ambiente desktop e responsivas em dispositivos móveis.

## 15. Gestão de defeitos

O registro de defeitos deve permitir sua reprodução, avaliação, priorização e acompanhamento.

### 15.1. Estrutura de registro

| Campo | Finalidade |
|---|---|
| Identificador | Rastreabilidade |
| Título | Identificação resumida |
| Descrição | Contextualização do problema |
| Ambiente | Condições de ocorrência |
| Pré-condições | Preparação para reprodução |
| Passos | Sequência para reproduzir |
| Resultado esperado | Comportamento correto |
| Resultado obtido | Comportamento identificado |
| Severidade | Impacto técnico ou operacional |
| Prioridade | Urgência de tratamento |
| Evidências | Comprovação da ocorrência |
| Requisito relacionado | Rastreabilidade funcional |
| Situação | Acompanhamento do tratamento |

### 15.2. Ciclo de vida de referência

```mermaid
flowchart LR
    A[Identificado] --> B[Em análise]
    B --> C[Priorizado]
    C --> D[Em correção]
    D --> E[Disponível para reteste]
    E --> F{Correção validada?}
    F -->|Sim| G[Encerrado]
    F -->|Não| H[Reaberto]
    H --> D
```

## 16. Classificação de severidade

| Severidade | Descrição |
|---|---|
| Crítica | Comprometimento de segurança, integridade ou operação essencial |
| Alta | Funcionalidade relevante indisponível ou incorreta |
| Média | Impacto operacional com alternativa disponível |
| Baixa | Problema de impacto limitado |
| Melhoria | Oportunidade de aprimoramento, não necessariamente um defeito |

Severidade e prioridade devem ser avaliadas separadamente, considerando impacto e necessidade de tratamento.

## 17. Matriz de rastreabilidade

| Requisito | Regra de negócio | Caso de teste |
|---|---|---|
| RF-012 | RN-ENTREGA-001 | CT-001 |
| RF-014 | RN-ENTREGA-003 | CT-003 e CT-004 |
| RF-016 | RN-ENTREGADOR-002 e 003 | CT-008 e CT-009 |
| RF-011 | RN-GEO-009 | CT-017 |
| RF-020 | RN-ROTA-002 | CT-019 |
| RF-022 | RN-ROTA-004 | CT-020 |
| RF-025 | RN-ROTA-001 e 006 | CT-024 |
| RF-027 | RN-ACOMP-002 e 003 | CT-034 e CT-036 |
| RF-031 | RN-CONF-001 e 002 | CT-026 e CT-027 |
| RF-032 | RN-CONF-003 e 004 | CT-029 e CT-030 |
| RF-033 | RN-TELEFONE-001 | CT-031 |
| RF-030 | RN-ACOMP-005 e 006 | CT-037 e CT-038 |
| RF-039 | RN-SEG-001 e 002 | CT-039 a CT-041 |

Os identificadores CT desta matriz correspondem ao catálogo deste documento.

A matriz de requisitos utiliza os identificadores deste catálogo, incluindo CT-044, acrescentado como cenário proposto.

## 18. Estratégia de regressão

A regressão deve considerar:

- Funcionalidades alteradas.
- Regras de negócio relacionadas.
- Dependências entre componentes.
- Integrações afetadas.
- Fluxos críticos.
- Histórico de defeitos.
- Riscos de segurança.
- Persistência das informações.

A abordagem prioriza regressões consolidadas por conjunto funcional, evitando esforço desproporcional em alterações de baixo risco.

## 19. Critérios propostos de entrada e saída

### 19.1. Critérios de entrada

- Escopo da funcionalidade identificado.
- Requisitos e regras disponíveis.
- Critérios de aceite definidos.
- Ambiente de testes disponível.
- Dados de teste preparados.
- Versão identificada.

### 19.2. Critérios de saída

- Cenários críticos executados.
- Resultados registrados.
- Defeitos críticos impeditivos tratados.
- Regressão aplicável executada.
- Riscos residuais avaliados.
- Critérios de aceite verificados.
- Validação funcional registrada.

A homologação deverá considerar o escopo efetivamente avaliado e as limitações conhecidas.

## 20. Indicadores de qualidade propostos

| Indicador | Finalidade |
|---|---|
| Cobertura de requisitos | Avaliar rastreabilidade |
| Taxa de execução de testes | Acompanhar progresso |
| Taxa de aprovação | Avaliar resultados |
| Defeitos por severidade | Identificar impactos |
| Taxa de reabertura | Avaliar efetividade das correções |
| Tempo médio de resolução | Avaliar tratamento de defeitos |
| Cobertura de automação | Acompanhar evolução da automação |
| Defeitos identificados após entrega | Avaliar efetividade da validação |

Os indicadores deverão ser calculados a partir de registros reais.

Não são apresentados valores estimados como resultados comprovados.

## 21. Inteligência artificial aplicada à qualidade

A inteligência artificial generativa é utilizada como ferramenta de apoio em atividades como:

- Revisão de requisitos.
- Identificação de cenários alternativos.
- Elaboração de casos de teste.
- Estruturação de cenários BDD.
- Apoio à implementação de testes automatizados.
- Investigação de falhas.
- Análise de impactos.
- Revisão de documentação.

As decisões de negócio, avaliação dos resultados e validação funcional permanecem sob responsabilidade humana.

Resultados produzidos com apoio de inteligência artificial devem ser revisados e validados antes de sua utilização.

## 22. Situação e limitações

O EntregaOS encontra-se em desenvolvimento e validação do MVP.

A estratégia de qualidade apresentada reúne práticas aplicadas durante o desenvolvimento e propostas para evolução do produto.

Permanecem sujeitos a validação específica:

- Acompanhamento externo em condições reais.
- Compatibilidade integral com dispositivos móveis.
- Comportamento da localização em segundo plano.
- Segurança do ambiente comercial.
- Desempenho sob diferentes volumes operacionais.
- Disponibilidade e recuperação em produção.
- Homologação integrada do produto.

A apresentação dos cenários neste documento não implica sua execução ou aprovação integral.

## 23. Competências profissionais demonstradas

- Planejamento de testes.
- Engenharia de requisitos.
- Análise de riscos.
- Testes funcionais.
- Testes de integração.
- Testes de regressão.
- Testes exploratórios.
- Automação de testes.
- BDD e Gherkin.
- Elaboração de casos de teste.
- Gestão de defeitos.
- Rastreabilidade.
- Critérios de aceite.
- Homologação funcional.
- Indicadores de qualidade.
- Aplicação de inteligência artificial à qualidade de software.

## Limite de validação entre instalações

A restrição RN-ENTREGADOR-002 é uma regra de negócio do produto. Em instalações locais independentes, a verificação está limitada aos dados disponíveis na instalação. A garantia global entre instalações exige coordenação compartilhada, ainda não validada; não se afirma bloqueio global no MVP local.
Os testes CT-009 e CT-010 devem distinguir o contexto local de um futuro cenário integrado entre instalações.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
