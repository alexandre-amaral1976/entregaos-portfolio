# 01 — Visão e Escopo

[Voltar ao início](README.md)

## 1. Identificação do projeto

| Informação | Descrição |
|---|---|
| Produto | EntregaOS |
| Segmento | Gestão operacional de entregas |
| Natureza | Projeto independente |
| Responsável | Alexandre Amaral |
| Início efetivo | 29/11/2026 |
| Início do desenvolvimento | 01/12/2026 |
| Estágio | Desenvolvimento e validação do MVP |

## 2. Contexto de negócio

Estabelecimentos comerciais que realizam entregas próprias frequentemente utilizam ferramentas de comunicação, controles manuais e aplicações isoladas para organizar suas operações.

A ausência de uma solução integrada pode dificultar a distribuição das entregas, o acompanhamento dos entregadores, a comunicação com os recebedores e a rastreabilidade das operações.

O EntregaOS foi concebido para centralizar essas atividades em uma plataforma orientada à simplicidade operacional.

## 3. Problemas de negócio identificados

- Informações operacionais descentralizadas.
- Dificuldade de acompanhar o andamento das entregas.
- Dependência de contatos manuais entre os envolvidos.
- Ausência de histórico operacional estruturado.
- Dificuldade de organizar múltiplos destinos.
- Incerteza sobre a localização dos pontos de entrega.
- Ausência de mecanismos padronizados de confirmação de recebimento.

## 4. Visão do produto

Disponibilizar uma solução integrada de gestão de entregas que permita aos estabelecimentos organizar suas operações, aos entregadores executar suas atividades com autonomia e aos recebedores acompanhar o andamento das entregas.

A solução busca equilibrar simplicidade, rastreabilidade, segurança e eficiência operacional.

## 5. Objetivos de negócio

### 5.1. Objetivo geral

Centralizar e sistematizar o processo de gestão e acompanhamento de entregas próprias.

### 5.2. Objetivos específicos

- Melhorar a visibilidade operacional.
- Simplificar o registro e a distribuição de entregas.
- Apoiar o planejamento de rotas.
- Facilitar a localização dos destinos.
- Melhorar a comunicação com os recebedores.
- Registrar evidências de conclusão das entregas.
- Preservar o histórico das operações.
- Reduzir a dependência de controles paralelos.

## 6. Público-alvo

Estabelecimentos comerciais que realizam entregas próprias, incluindo:

- Restaurantes e lanchonetes.
- Farmácias.
- Supermercados.
- Distribuidoras.
- Lojas de comércio local.
- Outros estabelecimentos com operações próprias de entrega.

## 7. Stakeholders e perfis operacionais

| Perfil | Responsabilidades |
|---|---|
| Estabelecimento | Organizar, distribuir e acompanhar entregas |
| Entregador | Executar entregas, consultar destinos e atualizar situações operacionais |
| Recebedor | Acompanhar a entrega e participar da confirmação de recebimento |

O recebedor não necessita de uma conta de usuário para participar do fluxo previsto.

## 8. Fluxo operacional de referência

```mermaid
flowchart TD
    A[Pedido recebido] --> B[Registro da entrega]
    B --> C[Distribuição ao entregador]
    C --> D[Saindo]
    D --> E[Em rota]
    E --> F[Entregando]
    F --> G[Confirmação de recebimento]
    G --> H[Entregue]
    H --> I[Histórico operacional]
```

O fluxo representa a visão funcional de referência do produto.

## 9. Escopo do MVP

### 9.1. Gestão operacional

- Registro e organização das entregas.
- Cadastro de recebedores e endereços.
- Gestão de entregadores.
- Vínculos entre entregadores e estabelecimentos.
- Distribuição e acompanhamento das entregas.
- Atualização das situações operacionais.

### 9.2. Geolocalização e rotas

- Identificação geográfica dos destinos.
- Consulta e posicionamento de endereços em mapas.
- Planejamento de rotas com múltiplos destinos.
- Utilização da localização do entregador como referência de origem.
- Recálculo de rotas quando necessário.
- Preservação da autonomia operacional do entregador.

### 9.3. Acompanhamento

- Central de acompanhamento operacional.
- Visualização das entregas em mapas.
- Consulta das situações das entregas.
- Acompanhamento pelo recebedor, condicionado à disponibilidade da infraestrutura de comunicação externa.

### 9.4. Confirmação de recebimento

- Validação por código numérico.
- Confirmação alternativa mediante justificativa.
- Tratamento específico para recebedores com telefone fixo.
- Registro de data, hora, responsável e método de confirmação.

### 9.5. Segurança e rastreabilidade

- Autenticação dos usuários operacionais.
- Controle de acesso conforme responsabilidades.
- Isolamento das informações dos estabelecimentos.
- Registro de eventos operacionais relevantes.
- Preservação do histórico das entregas.

## 10. Fora do escopo inicial

- Controle de jornada dos entregadores.
- Gestão de escalas de trabalho.
- Confirmação obrigatória por fotografia.
- Marketplace de entregadores.
- Gestão financeira completa.
- Processamento de pagamentos.
- Gestão de estoque.
- Integrações comerciais específicas com sistemas externos.

Funcionalidades adicionais poderão ser avaliadas conforme necessidades de negócio e evolução do produto.

## 11. Premissas e restrições

- Priorizar simplicidade e facilidade de utilização.
- Utilizar tecnologias abertas sempre que tecnicamente viável.
- Preservar a autonomia do entregador na execução das rotas.
- Evitar dependências desnecessárias de serviços pagos.
- Priorizar interfaces responsivas e compactas.
- Preservar a segurança e o isolamento das informações.
- Considerar conexão com a internet como requisito operacional.
- Validar separadamente os mecanismos de acesso externo seguro.
- Priorizar funcionalidades essenciais ao MVP.

## 12. Modelo inicial de disponibilização

O modelo inicial considera instalações independentes por estabelecimento, com execução local e disponibilidade de conexão com a internet.

A arquitetura deve preservar uma base de software comum, permitindo evolução futura para um modelo centralizado de Software como Serviço (SaaS), com suporte a múltiplos estabelecimentos.

A disponibilidade externa, os mecanismos de comunicação segura e a infraestrutura de hospedagem devem ser avaliados e validados antes da disponibilização comercial.

## 13. Indicadores de sucesso propostos

| Indicador | Finalidade |
|---|---|
| Tempo de registro da entrega | Avaliar eficiência operacional |
| Tempo médio de entrega | Apoiar análise de desempenho |
| Entregas concluídas | Acompanhar produtividade |
| Entregas com confirmação registrada | Avaliar rastreabilidade |
| Ocorrências operacionais | Identificar oportunidades de melhoria |
| Divergências de localização | Avaliar qualidade dos endereços |

Os indicadores representam propostas de avaliação do produto, não resultados comerciais já mensurados.

## 14. Critérios gerais de sucesso do MVP

- Permitir o registro e a distribuição de entregas.
- Permitir a execução do fluxo operacional pelo entregador.
- Disponibilizar informações de localização e rotas.
- Permitir o acompanhamento operacional pelo estabelecimento.
- Viabilizar a confirmação e o registro da conclusão.
- Preservar a integridade e a rastreabilidade das informações.
- Validar os principais cenários funcionais e integrados.

## 15. Competências profissionais demonstradas

- Análise de problemas e oportunidades de negócio.
- Identificação de stakeholders.
- Definição da visão de produto.
- Delimitação de escopo.
- Modelagem de processos.
- Identificação de premissas e restrições.
- Priorização de funcionalidades.
- Definição de indicadores.
- Planejamento de critérios de sucesso.
- Alinhamento entre necessidades de negócio e soluções tecnológicas.

---

**Autor:** Alexandre Amaral

Documento demonstrativo para portfólio profissional.

[Voltar ao início](README.md)
