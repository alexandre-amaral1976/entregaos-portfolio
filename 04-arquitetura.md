# 04 — Arquitetura de Sistemas

[Voltar ao início](README.md)

## 1. Objetivo

Apresentar a visão arquitetural do EntregaOS, demonstrando a relação entre necessidades de negócio, requisitos não funcionais, componentes tecnológicos, integrações e decisões de arquitetura.

Este documento apresenta uma visão demonstrativa, preservando detalhes internos de implementação e informações sensíveis.

## 2. Diretrizes arquiteturais

A arquitetura do EntregaOS considera os seguintes princípios:

- Simplicidade operacional.
- Separação de responsabilidades.
- Modularidade.
- Segurança das informações.
- Integridade dos dados.
- Isolamento dos contextos operacionais.
- Manutenibilidade.
- Portabilidade do ambiente.
- Redução de dependências externas desnecessárias.
- Evolução incremental do produto.
- Equilíbrio entre custo, complexidade e valor de negócio.

## 3. Visão geral da solução

O EntregaOS utiliza uma arquitetura web modular, com persistência relacional, ambiente containerizado e integração com serviços especializados de geolocalização e planejamento de rotas.

A estratégia inicial prioriza a execução local por estabelecimento, preservando possibilidades de evolução para uma arquitetura SaaS Multi-Tenant.

## 4. Diagrama de arquitetura lógica

```mermaid
flowchart TD
    subgraph Usuarios["Perfis de utilização"]
        A[Operador do estabelecimento]
        B[Entregador]
        C[Recebedor]
    end

    subgraph Apresentacao["Camada de apresentação"]
        D[Interface web responsiva]
        E[Interface móvel]
        F[Consulta de acompanhamento]
    end

    subgraph Aplicacao["Camada de aplicação"]
        G[Nginx]
        H[Laravel e PHP]
        I[Livewire]
        J[Serviços de negócio]
        K[Autenticação e autorização]
    end

    subgraph Persistencia["Camada de persistência"]
        L[(PostgreSQL)]
    end

    subgraph Geografico["Serviços geográficos"]
        M[OpenStreetMap]
        N[Leaflet]
        O[Nominatim]
        P[OSRM]
    end

    A --> D
    B --> E
    C -. Acesso externo condicionado .-> F

    D --> G
    E --> G
    F --> G

    G --> H
    H --> I
    H --> J
    H --> K

    J --> L
    K --> L

    D --> N
    E --> N
    F --> N

    N --> M
    J --> O
    J --> P
```

O diagrama representa a organização lógica dos componentes e não uma topologia física definitiva de produção.

## 5. Stack tecnológica

| Tecnologia | Responsabilidade |
|---|---|
| Laravel 11 | Framework principal da aplicação |
| PHP | Implementação da lógica de aplicação |
| Livewire 4 | Interfaces interativas e integração com componentes backend |
| PostgreSQL 17 | Persistência relacional |
| Nginx | Servidor web |
| PHP-FPM | Processamento das requisições PHP |
| Docker | Containerização dos componentes |
| Docker Compose | Organização do ambiente de execução |
| OpenStreetMap | Base de dados cartográficos |
| Leaflet | Visualização e interação com mapas |
| Nominatim | Geocodificação direta e reversa |
| OSRM | Cálculo e planejamento de rotas |
| Geolocation API | Obtenção de localização autorizada |
| PWA | Estratégia de acesso multiplataforma |
| Capacitor | Tecnologia considerada para integração com recursos móveis |
| Git | Controle de versionamento |
| Linux / WSL | Ambiente de desenvolvimento |

A adoção de tecnologias móveis adicionais depende da validação dos requisitos de execução em dispositivos reais.

## 6. Organização em camadas

### 6.1. Camada de apresentação

Responsável pela interação com os usuários.

Principais responsabilidades:

- Interfaces web responsivas.
- Formulários operacionais.
- Central de acompanhamento.
- Visualização de mapas.
- Consulta de entregas.
- Apresentação de situações operacionais.
- Interação com recursos de localização.

### 6.2. Camada de aplicação

Responsável pela coordenação dos fluxos e operações.

Principais responsabilidades:

- Receber e validar solicitações.
- Coordenar operações de negócio.
- Aplicar controles de acesso.
- Integrar componentes internos.
- Acionar serviços especializados.
- Tratar respostas e exceções.

### 6.3. Camada de domínio

Responsável pela representação das necessidades e regras de negócio.

Principais contextos:

- Estabelecimentos.
- Entregadores.
- Recebedores.
- Endereços.
- Entregas.
- Planejamento de rotas.
- Confirmação de recebimento.
- Acompanhamento operacional.
- Auditoria.

### 6.4. Camada de persistência

Responsável pelo armazenamento e recuperação das informações.

Principais responsabilidades:

- Persistência de entidades.
- Integridade referencial.
- Consistência transacional.
- Histórico operacional.
- Recuperação de informações.
- Suporte à rastreabilidade.

### 6.5. Camada de integração

Responsável pela comunicação com serviços especializados.

Principais responsabilidades:

- Geocodificação.
- Geocodificação reversa.
- Planejamento de rotas.
- Tratamento de indisponibilidades.
- Validação das respostas recebidas.
- Conversão de informações para utilização pela aplicação.

A separação apresentada representa uma visão lógica de responsabilidades, sem pressupor a adoção integral de uma metodologia arquitetural específica.

## 7. Modelo conceitual de dados

```mermaid
erDiagram
    ESTABELECIMENTO ||--o{ VINCULO : possui
    ENTREGADOR ||--o{ VINCULO : participa
    ESTABELECIMENTO ||--o{ ENTREGA : gerencia
    ENTREGADOR o|--o{ ENTREGA : executa
    RECEBEDOR ||--o{ ENDERECO : possui
    RECEBEDOR ||--o{ ENTREGA : recebe
    ENDERECO ||--o{ ENTREGA : referencia
    ENTREGA ||--o{ HISTORICO : registra
    ENTREGA ||--o| CONFIRMACAO : possui
```

O modelo representa relacionamentos conceituais de negócio.

Não constitui uma reprodução do esquema físico do banco de dados ou de suas estruturas internas.

## 8. Integrações geográficas

### 8.1. OpenStreetMap

Utilizado como referência de dados cartográficos para representação geográfica e suporte aos serviços de localização e roteamento.

### 8.2. Leaflet

Biblioteca utilizada para interação com mapas, marcadores, coordenadas e representação visual de trajetos.

### 8.3. Nominatim

Serviço utilizado para operações de geocodificação.

Responsabilidades:

- Consultar coordenadas a partir de endereços.
- Consultar informações de endereço a partir de coordenadas.
- Apoiar a localização de destinos.
- Retornar informações disponíveis na base geográfica.

A aplicação deve tratar informações incompletas e divergências sem inventar dados indisponíveis.

### 8.4. OSRM

Serviço utilizado para cálculo e planejamento de rotas.

Responsabilidades:

- Processar origens e destinos.
- Calcular trajetos.
- Retornar informações de roteamento.
- Apoiar o planejamento de múltiplas entregas.

A rota calculada possui caráter orientativo, preservando a autonomia do entregador.

### 8.5. Estratégia de execução local

Os serviços Nominatim e OSRM são utilizados em ambiente local de desenvolvimento, com bases geográficas referentes ao Paraná.

Essa estratégia busca:

- Reduzir dependência de serviços externos de geocodificação e roteamento.
- Avaliar previsibilidade de custos.
- Preservar maior controle sobre o ambiente.
- Permitir evolução conforme a necessidade de cobertura geográfica.

A expansão para outras regiões exige avaliação de recursos computacionais, armazenamento, atualização das bases e capacidade operacional.

A utilização dos dados cartográficos deve observar as respectivas licenças e condições de uso.

## 9. Fluxo de integração para planejamento de rotas

```mermaid
sequenceDiagram
    actor E as Entregador
    participant I as Interface
    participant A as Aplicação
    participant B as Banco de dados
    participant R as Serviço OSRM

    E->>I: Solicitar planejamento
    I->>A: Enviar solicitação e origem disponível
    A->>B: Consultar entregas autorizadas
    B-->>A: Retornar destinos elegíveis
    A->>A: Validar origem e destinos
    A->>R: Solicitar cálculo de rota

    alt Serviço disponível
        R-->>A: Retornar informações da rota
        A->>B: Registrar planejamento
        A-->>I: Disponibilizar resultado
        I-->>E: Apresentar rota sugerida
    else Serviço indisponível
        A->>A: Tratar falha
        A-->>I: Informar indisponibilidade
        I-->>E: Disponibilizar tratamento operacional
    end
```

O fluxo representa uma visão funcional da integração, sem expor endpoints, credenciais ou contratos internos.

## 10. Tratamento de falhas de integração

As integrações devem considerar cenários como:

| Cenário | Comportamento esperado |
|---|---|
| Localização atual indisponível | Avaliar origem alternativa |
| Endereço incompleto | Permitir avaliação e complementação |
| Coordenadas inválidas | Impedir utilização de dados inconsistentes |
| Serviço de roteamento indisponível | Informar indisponibilidade e preservar a operação |
| Resposta incompleta | Validar dados antes de utilizá-los |
| Alteração relevante de endereço | Invalidar a localização anterior e reprocessar |
| Repetição de solicitação | Preservar a consistência das informações |
| Falha durante processamento | Tratar a exceção e permitir recuperação aplicável |

## 11. Arquitetura de infraestrutura

### 11.1. Ambiente de desenvolvimento

O ambiente utiliza containerização para organizar os componentes necessários à aplicação.

```mermaid
flowchart TD
    A[Ambiente Linux / WSL] --> B[Docker Compose]

    subgraph Containers["Serviços containerizados"]
        C[Nginx]
        D[PHP-FPM / Laravel]
        E[(PostgreSQL)]
        F[Nominatim]
        G[OSRM]
    end

    B --> C
    B --> D
    B --> E
    B --> F
    B --> G

    C --> D
    D --> E
    D --> F
    D --> G
```

A representação é conceitual e não inclui configurações de rede, volumes, portas ou credenciais.

### 11.2. Benefícios da containerização

- Padronização do ambiente.
- Organização das dependências.
- Separação de serviços.
- Facilidade de reprodução do ambiente.
- Suporte à manutenção.
- Redução de conflitos de configuração.
- Apoio à evolução da infraestrutura.

## 12. Estratégia de disponibilização

### 12.1. EntregaOS Local

Modelo inicial previsto:

- Instalação independente por estabelecimento.
- Execução local da aplicação.
- Base de software comum.
- Contexto operacional isolado.
- Conexão com a internet como requisito operacional.

A existência de conexão com a internet não garante, por si só, acesso externo à aplicação.

Aspectos como HTTPS, conectividade pública, CGNAT, disponibilidade e proteção dos acessos externos devem ser validados.

### 12.2. EntregaOS Cloud

Evolução arquitetural prevista:

- Hospedagem centralizada.
- Modelo SaaS.
- Suporte a múltiplos estabelecimentos.
- Isolamento lógico dos contextos.
- Autenticação centralizada.
- Gestão de disponibilidade.
- Monitoramento centralizado.
- Evolução dos mecanismos de segurança.

O modelo Cloud representa uma evolução planejada, não uma infraestrutura de produção já disponibilizada.

## 13. Decisões arquiteturais

| ID | Decisão | Justificativa |
|---|---|---|
| ADR-001 | Arquitetura web modular | Reduzir complexidade inicial e facilitar evolução |
| ADR-002 | Laravel e PostgreSQL | Utilizar tecnologias consolidadas para aplicação e persistência |
| ADR-003 | Docker Compose | Padronizar e organizar o ambiente |
| ADR-004 | Instalação local inicial | Viabilizar uma estratégia incremental de disponibilização |
| ADR-005 | Serviços geográficos locais | Reduzir dependências externas de geocodificação e roteamento |
| ADR-006 | Interfaces responsivas | Atender diferentes contextos operacionais |
| ADR-007 | Evolução futura para SaaS | Preservar possibilidades de expansão |
| ADR-008 | Rota orientativa | Preservar autonomia operacional |
| ADR-009 | Validação específica de acesso externo | Evitar assumir conectividade pública sem comprovação |

Os identificadores ADR representam uma organização demonstrativa das decisões arquiteturais para este portfólio.

## 14. Riscos técnicos e estratégias de tratamento

| Risco | Estratégia proposta |
|---|---|
| Indisponibilidade de serviços geográficos | Tratamento de falhas e alternativas operacionais |
| Dados geográficos incompletos | Validação e ajustes manuais |
| Consumo elevado de recursos | Avaliação de capacidade e delimitação geográfica |
| Restrições de localização em dispositivos móveis | Testes em dispositivos e sistemas operacionais reais |
| Interrupção de rastreamento em segundo plano | Avaliação de limitações técnicas e alternativas |
| Restrições de conectividade externa | Validação de infraestrutura e acesso seguro |
| Acesso indevido a informações | Autorização e isolamento de contextos |
| Perda de informações | Estratégia de backup e recuperação |
| Crescimento da complexidade | Modularidade e evolução incremental |

## 15. Relação entre requisitos e arquitetura

| Necessidade | Componente ou decisão |
|---|---|
| Gestão operacional | Laravel e serviços de negócio |
| Interface responsiva | Livewire e tecnologias web |
| Persistência e integridade | PostgreSQL |
| Visualização geográfica | Leaflet e OpenStreetMap |
| Localização de destinos | Nominatim |
| Planejamento de rotas | OSRM |
| Localização do entregador | Geolocation API |
| Portabilidade do ambiente | Docker Compose |
| Segurança de acesso | Autenticação e autorização |
| Evolução comercial | Estratégia Local e Cloud |

## 16. Considerações sobre validação

A arquitetura deve ser avaliada continuamente quanto a:

- Adequação aos requisitos de negócio.
- Compatibilidade entre componentes.
- Segurança das integrações.
- Integridade das informações.
- Consumo de recursos computacionais.
- Comportamento diante de falhas.
- Compatibilidade com dispositivos móveis.
- Viabilidade de disponibilização comercial.

A execução local dos componentes não representa homologação automática de todos os cenários de produção.

## 17. Competências profissionais demonstradas

- Análise de arquitetura de sistemas.
- Avaliação de alternativas tecnológicas.
- Especificação de integrações.
- Modelagem conceitual de dados.
- Modelagem de componentes.
- Diagramas de sequência.
- Análise de requisitos não funcionais.
- Avaliação de riscos técnicos.
- Documentação de decisões arquiteturais.
- Análise de dependências.
- Alinhamento entre negócio e tecnologia.
- Planejamento de evolução de produtos.

## Limite de validação entre instalações

A restrição RN-ENTREGADOR-002 é uma regra de negócio do produto. Em instalações locais independentes, a verificação está limitada aos dados disponíveis na instalação. A garantia global entre instalações exige coordenação compartilhada, ainda não validada; não se afirma bloqueio global no MVP local.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
