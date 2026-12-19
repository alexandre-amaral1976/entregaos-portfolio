# 05 — Segurança da Informação e Privacidade

[Voltar ao início](README.md)

## 1. Objetivo

Apresentar as diretrizes de segurança da informação, privacidade, controle de acesso, integridade e continuidade operacional consideradas no desenvolvimento do EntregaOS.

O documento demonstra a integração entre análise de negócios, engenharia de requisitos, arquitetura, gestão de riscos e qualidade de software.

## 2. Princípios de segurança

A estratégia de segurança considera os seguintes princípios:

- Confidencialidade.
- Integridade.
- Disponibilidade.
- Menor privilégio.
- Segregação de responsabilidades.
- Isolamento das informações.
- Minimização de dados pessoais.
- Rastreabilidade das operações.
- Segurança desde a concepção.
- Privacidade desde a concepção.
- Tratamento proporcional aos riscos identificados.

## 3. Ativos de informação

| Ativo | Necessidade de proteção |
|---|---|
| Credenciais de acesso | Prevenir utilização indevida |
| Dados dos estabelecimentos | Preservar confidencialidade e isolamento |
| Dados dos entregadores | Proteger informações pessoais e operacionais |
| Dados dos recebedores | Restringir utilização às finalidades autorizadas |
| Endereços de entrega | Evitar exposição indevida |
| Coordenadas geográficas | Proteger informações de localização |
| Registros de entregas | Preservar integridade e disponibilidade |
| Códigos de confirmação | Evitar utilização indevida |
| Registros de auditoria | Preservar rastreabilidade |
| Configurações da aplicação | Evitar exposição de informações sensíveis |

## 4. Autenticação e autorização

A solução considera a identificação dos usuários operacionais e a autorização das funcionalidades conforme suas responsabilidades.

### 4.1. Autenticação

Diretrizes consideradas:

- Identificação individual dos usuários operacionais.
- Proteção das credenciais.
- Armazenamento seguro de senhas.
- Controle de sessões.
- Tratamento de tentativas de acesso indevido.
- Encerramento seguro das sessões.
- Proteção das funcionalidades restritas.

### 4.2. Autorização

A autorização deve considerar:

- Perfil do usuário.
- Vínculo com o estabelecimento.
- Contexto operacional.
- Responsabilidade sobre a entrega.
- Natureza da operação solicitada.

A autorização deve ser validada no servidor, não dependendo exclusivamente de controles visuais da interface.

## 5. Matriz conceitual de acesso

| Funcionalidade | Operador | Entregador | Recebedor |
|---|---|---|---|
| Gestão de entregadores | Autorizado | Não | Não |
| Gestão de recebedores | Autorizado | Não | Não |
| Registro de entregas | Autorizado | Não | Não |
| Distribuição de entregas | Autorizado | Não | Não |
| Consulta de entregas | Estabelecimento | Entregas atribuídas | Entrega autorizada |
| Planejamento de rotas | Conforme permissão | Entregas atribuídas | Não |
| Atualização da execução | Conforme permissão | Entregas atribuídas | Não |
| Acompanhamento operacional | Estabelecimento | Contexto autorizado | Entrega autorizada |
| Confirmação de recebimento | Conforme regra aplicável | Autorizado | Participação na validação |
| Consulta de histórico | Conforme permissão | Conforme permissão | Não |

A matriz representa uma visão conceitual dos acessos esperados, não uma reprodução integral das permissões implementadas.

## 6. Isolamento entre estabelecimentos

O isolamento das informações constitui uma diretriz fundamental do produto.

### 6.1. Modelo local

A estratégia inicial considera instalações independentes por estabelecimento.

Cada instalação deve preservar seu próprio contexto operacional, dados e configurações.

### 6.2. Evolução Multi-Tenant

A evolução futura para o modelo SaaS deverá considerar:

- Identificação do estabelecimento associado à operação.
- Isolamento lógico das informações.
- Validação de contexto em operações protegidas.
- Restrições de consultas e alterações.
- Proteção contra acesso cruzado.
- Testes específicos de isolamento.
- Controle de acesso administrativo.

A existência de uma arquitetura preparada para evolução não representa comprovação de isolamento Multi-Tenant em produção.

## 7. Segurança no acompanhamento pelo recebedor

O recebedor poderá acompanhar uma entrega sem necessidade de criação de conta de usuário.

Essa característica exige controles específicos para evitar exposição indevida de informações.

Diretrizes consideradas:

- Restringir a consulta à entrega autorizada.
- Utilizar mecanismos de acesso não previsíveis.
- Evitar exposição desnecessária de identificadores internos.
- Limitar as informações disponibilizadas.
- Avaliar validade e encerramento do acesso.
- Proteger contra consultas não autorizadas.
- Utilizar comunicação segura.

A disponibilização externa depende da validação dos mecanismos de acesso, conectividade e proteção das informações.

## 8. Segurança na confirmação de recebimento

O fluxo de confirmação considera:

- Código numérico de quatro dígitos.
- Validação do código informado.
- Confirmação alternativa mediante justificativa.
- Tratamento específico para telefone fixo.
- Identificação do responsável pela confirmação.
- Registro de data e hora.
- Preservação do método utilizado.

### 8.1. Controles complementares propostos

- Avaliar limites de tentativas de validação.
- Avaliar o período de validade dos códigos.
- Impedir reutilização indevida após a conclusão.
- Evitar exposição desnecessária dos códigos.
- Registrar ocorrências relevantes.
- Restringir alterações posteriores aos registros de confirmação.

O código de recebimento constitui um mecanismo de confirmação operacional, não um mecanismo de autenticação de alta segurança.

Os controles complementares dependem de especificação e validação técnica.

## 9. Privacidade e proteção de dados pessoais

O EntregaOS considera os princípios da Lei Geral de Proteção de Dados Pessoais (LGPD) como referência para definição de requisitos de privacidade.

### 9.1. Categorias de dados

| Categoria | Finalidade operacional |
|---|---|
| Identificação | Identificar os participantes da operação |
| Contato | Apoiar comunicação relacionada à entrega |
| Endereço | Identificar o destino |
| Geolocalização | Apoiar execução e acompanhamento |
| Histórico operacional | Preservar rastreabilidade |
| Confirmação de recebimento | Registrar conclusão da entrega |

### 9.2. Diretrizes de privacidade

- Coletar somente informações necessárias.
- Definir finalidades de utilização.
- Restringir acessos conforme responsabilidades.
- Evitar exposição desnecessária de dados pessoais.
- Avaliar períodos de retenção.
- Prever tratamento de solicitações dos titulares.
- Avaliar mecanismos de exclusão ou anonimização.
- Proteger informações durante armazenamento e transmissão.
- Documentar responsabilidades dos envolvidos no tratamento.

A definição das bases legais, responsabilidades dos agentes de tratamento e políticas de retenção deverá considerar o contexto efetivo de utilização do produto.

A adoção dessas diretrizes não constitui certificação ou declaração de conformidade integral com a LGPD.

## 10. Privacidade da geolocalização

A utilização de informações de localização deve estar associada às necessidades operacionais do produto.

Diretrizes consideradas:

- Solicitar autorização técnica para acesso à localização do dispositivo.
- Informar a finalidade da utilização.
- Restringir a visualização aos contextos autorizados.
- Evitar coleta desnecessária.
- Avaliar períodos de armazenamento.
- Preservar a autonomia operacional do entregador.
- Não utilizar divergências de rota como mecanismo automático de penalização.

O controle de jornada e o monitoramento de atividades particulares não integram o escopo inicial.

A autorização concedida pelo dispositivo não substitui a avaliação da base legal aplicável ao tratamento de dados pessoais.

## 11. Auditoria e rastreabilidade

A estratégia de auditoria considera o registro de eventos relevantes para identificação das operações realizadas.

### 11.1. Eventos de interesse

| Evento | Finalidade |
|---|---|
| Autenticação | Identificar ocorrências de acesso |
| Cadastro de entrega | Identificar origem do registro |
| Distribuição de entrega | Identificar atribuição de responsabilidade |
| Alteração de situação | Preservar histórico operacional |
| Alteração relevante de endereço | Preservar consistência das informações |
| Planejamento de rota | Apoiar rastreabilidade do processamento |
| Confirmação de recebimento | Registrar conclusão |
| Confirmação alternativa | Preservar método e justificativa |
| Falha de autorização | Apoiar identificação de acessos indevidos |

### 11.2. Informações de auditoria

Conforme a natureza do evento, os registros poderão considerar:

- Identificação do responsável.
- Data e hora.
- Tipo de operação.
- Entidade relacionada.
- Contexto operacional.
- Resultado da operação.
- Informações complementares necessárias.

Os registros devem evitar armazenamento desnecessário de credenciais, códigos de confirmação e dados pessoais sensíveis.

## 12. Segurança da aplicação

A avaliação de segurança deve considerar referências reconhecidas, como o OWASP Top 10.

| Risco | Controle considerado |
|---|---|
| Controle de acesso inadequado | Validação de autorização no servidor |
| Injeção de comandos | Validação de entradas e consultas parametrizadas |
| Exposição de informações | Restrição de dados retornados |
| Falhas de autenticação | Proteção de credenciais e sessões |
| Configurações inseguras | Revisão das configurações do ambiente |
| Componentes vulneráveis | Avaliação e atualização de dependências |
| Requisições não autorizadas | Proteção dos fluxos e operações |
| Falhas de auditoria | Registro e avaliação de eventos relevantes |
| Exposição de segredos | Proteção de credenciais e configurações |
| Comunicação insegura | Utilização de HTTPS nos acessos externos |

Os controles apresentados constituem diretrizes de segurança e pontos de avaliação, não resultados de auditoria ou testes de invasão.

## 13. Segurança da infraestrutura

A estratégia de infraestrutura deve considerar:

- Separação de responsabilidades entre serviços.
- Restrição de acessos administrativos.
- Proteção das configurações dos containers.
- Restrição de exposição de serviços internos.
- Proteção do banco de dados.
- Gestão segura de credenciais.
- Atualização de componentes.
- Comunicação segura.
- Monitoramento de disponibilidade.
- Estratégias de recuperação.

### 13.1. Conectividade externa

A disponibilização externa do ambiente local exige avaliação de:

- HTTPS.
- Certificados digitais.
- Restrições de conectividade.
- CGNAT.
- Disponibilidade da conexão.
- Proteção dos pontos de acesso.
- Exposição controlada da aplicação.

A conexão local com a internet não garante disponibilidade externa segura.

## 14. Continuidade operacional

A estratégia de continuidade deverá considerar mecanismos proporcionais à criticidade das operações.

### 14.1. Backup e recuperação

Diretrizes propostas:

- Definição das informações que devem ser protegidas.
- Periodicidade de execução dos backups.
- Proteção das cópias.
- Controle de acesso aos arquivos.
- Avaliação de armazenamento externo.
- Verificação de integridade.
- Testes de restauração.
- Documentação dos procedimentos.
- Definição das responsabilidades operacionais.

### 14.2. Indicadores de recuperação

| Indicador | Finalidade |
|---|---|
| RPO | Definir a perda máxima de dados aceitável |
| RTO | Definir o tempo aceitável para recuperação |
| Taxa de sucesso dos backups | Avaliar confiabilidade das cópias |
| Taxa de sucesso das restaurações | Avaliar capacidade de recuperação |

Os valores de referência deverão ser definidos conforme requisitos de negócio, infraestrutura e testes realizados.

## 15. Matriz demonstrativa de riscos

| ID | Risco | Impacto potencial | Tratamento proposto |
|---|---|---|---|
| RS-001 | Acesso não autorizado | Alto | Autenticação e autorização |
| RS-002 | Exposição de dados entre estabelecimentos | Alto | Isolamento e testes de acesso |
| RS-003 | Exposição de dados do recebedor | Alto | Restrição de consultas |
| RS-004 | Utilização indevida de código de confirmação | Alto | Validação e controles complementares |
| RS-005 | Perda de informações | Alto | Backup e recuperação |
| RS-006 | Indisponibilidade da aplicação | Alto | Avaliação de infraestrutura e continuidade |
| RS-007 | Exposição de credenciais | Alto | Gestão segura de segredos |
| RS-008 | Coleta excessiva de localização | Alto | Minimização e controle de finalidade |
| RS-009 | Dependências vulneráveis | Alto | Avaliação e atualização |
| RS-010 | Informações geográficas inconsistentes | Médio | Validação e ajuste operacional |

A classificação representa uma avaliação preliminar de impacto potencial.

A determinação do nível efetivo de risco exige avaliação de probabilidade, exposição, controles existentes e risco residual.

## 16. Cenários de teste de segurança propostos

| ID | Cenário | Resultado esperado |
|---|---|---|
| TS-001 | Acessar funcionalidade protegida sem autenticação | Impedir acesso |
| TS-002 | Consultar entrega sem autorização | Impedir acesso |
| TS-003 | Consultar dados de outro estabelecimento | Impedir exposição |
| TS-004 | Alterar identificadores em uma requisição | Validar autorização |
| TS-005 | Informar código de confirmação inválido | Rejeitar confirmação por código |
| TS-006 | Confirmar alternativamente sem justificativa | Impedir operação |
| TS-007 | Consultar entrega de outro recebedor | Impedir acesso |
| TS-008 | Enviar informações inválidas | Tratar entrada inadequada |
| TS-009 | Consultar informações sem permissão | Restringir dados |
| TS-010 | Recuperar informações a partir de backup | Validar integridade da recuperação |

Os cenários representam propostas de validação, não evidências de testes de segurança executados.

## 17. Rastreabilidade de segurança

| Requisito | Diretriz relacionada |
|---|---|
| RF-001 | Autenticação |
| RF-005 | Autorização por perfil |
| RF-030 | Acesso restrito do recebedor |
| RF-031 | Validação da confirmação |
| RF-034 | Rastreabilidade da confirmação |
| RF-036 | Auditoria |
| RF-039 | Controle de acesso |
| RNF-003 | Segurança |
| RNF-004 | Isolamento e privacidade |
| RNF-005 | Comunicação segura |
| RNF-006 | Integridade |
| RNF-007 | Rastreabilidade |
| RNF-013 | Recuperabilidade |

Consultar [02 — Engenharia de Requisitos](02-requisitos.md) e [03 — Regras de Negócio](03-regras-de-negocio.md).

## 18. Considerações sobre validação

A segurança do produto deve ser avaliada continuamente durante seu desenvolvimento e evolução.

Este documento não constitui:

- Certificação de segurança.
- Relatório de teste de invasão.
- Auditoria independente.
- Declaração de conformidade integral com a LGPD.
- Garantia de disponibilidade.
- Comprovação de implementação integral dos controles apresentados.

A disponibilização comercial deverá considerar evidências técnicas, validações funcionais, avaliação de riscos e condições reais de operação.

## 19. Referências

- [Lei Geral de Proteção de Dados Pessoais — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
- [Autoridade Nacional de Proteção de Dados — ANPD](https://www.gov.br/anpd/pt-br)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)

As referências constituem fontes de orientação para análise e evolução dos requisitos de segurança.

## 20. Competências profissionais demonstradas

- Engenharia de requisitos de segurança.
- Análise de requisitos não funcionais.
- Gestão de riscos tecnológicos.
- Controle de acesso.
- Modelagem de permissões.
- Privacidade e proteção de dados.
- Conhecimentos de LGPD.
- Auditoria e rastreabilidade.
- Análise de vulnerabilidades potenciais.
- Planejamento de continuidade operacional.
- Especificação de cenários de teste.
- Alinhamento entre negócio, arquitetura e segurança.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
