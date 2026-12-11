# Roadmap de tecnologias

O que entra em cada problema: linguagens, ferramentas e serviços, e para que servem no
payrail. É um mapa do que vem pela frente, não o plano: o plano é o
[problems.md](problems.md), e as escolhas ficam nos [ADRs](adr/).

**Como ler a coluna "Estado":**

- **Fixo:** já decidido pelo plano (ver "Decisões já tomadas" no problems.md).
- **Decisão sua:** a escolha sai da discussão do problema. Os nomes entre parênteses são os
  candidatos mais comuns no mercado, não uma recomendação.
- **Escolhido (ADR NNNN):** a decisão foi tomada e registrada.

Onde o assunto do problema é uma técnica (concorrência, idempotência, consistência), a
técnica não aparece aqui: ela sai da sua proposta. Este mapa só lista ferramentas.

**Este arquivo é atualizado sempre que muda o problems.md, um ADR escolhe uma ferramenta ou
um problema termina.**

## Onde estamos

| Problema | Estado |
|---|---|
| P1 | próximo |

---

## Etapa 1 — Fundação

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P1 | Java 21, Spring Boot | Núcleo da API de contas | Fixo |
| P1 | OpenAPI 3.0 | Contrato da API | Fixo |
| P1 | Ferramenta de build | Compilar, testar, empacotar | Decisão sua (Maven, Gradle) |
| P1 | JUnit 5 | Testes automatizados | Fixo na prática: é o padrão do ecossistema |
| P1 | Teste contra o contrato | Falhar quando a API diverge do OpenAPI | Decisão sua |
| P1 | Diagrama C4 | Contexto e containers do sistema | Decisão sua (Structurizr, PlantUML, Mermaid) |
| P2 | Acesso a dados | Gravar contas e histórico | Decisão sua (Spring Data JPA, JdbcClient, jOOQ) |
| P3 | Testes com entradas geradas | Milhares de chaves variadas por execução | Decisão sua (jqwik é o mais usado em Java) |
| P4 | Docker, Docker Compose | Subir tudo com um comando | Fixo |
| P4 | PostgreSQL | Banco principal | Fixo |
| P4 | Banco real nos testes | Testes contra o mesmo Postgres de produção | Decisão sua (Testcontainers é o padrão de mercado) |
| P4 | Permissões e primeiro hook do assistente | Barrar segredo gravado pelo assistente | Fixo (trilha de IA) |
| P5 | Ferramenta de migration | Schema versionado no repositório | Decisão sua (Flyway, Liquibase) |
| P5+ | Segundo hook do assistente | Proteger migration já aplicada | Fixo (trilha de IA) |
| P6 | GitHub Actions, proteção de branch | Build e testes em todo PR, merge barrado se quebrar | Fixo |
| P6 | Análise de vulnerabilidades em dependências | Barrar dependência com falha conhecida | Decisão sua (Dependabot, OWASP Dependency-Check, Trivy) |
| P7 | Revisor de código com IA | Revisão automática em todo PR | Decisão sua |

## Etapa 2 — Correto sob pressão

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P8 | Testes concorrentes em Java | Provocar 100 transferências simultâneas | Fixo (Java) |
| P9 | Injeção de latência e queda de rede | Simular o cliente que desiste e tenta de novo | Decisão sua (Toxiproxy) |
| P10 | — | O assunto é a técnica | — |
| P11 | OpenTelemetry | Métricas e logs instrumentados | Fixo |
| P11 | Banco de busca para logs (NoSQL de documento) | Guardar e consultar os logs; primeiro contato com NoSQL | Fixo: OpenSearch ou Elasticsearch, qual é decisão sua |
| P11 | Painel e armazenamento de métricas | Ver o sistema funcionando | Decisão sua (Prometheus, Grafana) |
| C21 (após P11) | Ferramentas de diagnóstico da JVM | Capturar e analisar a memória (heap dump) | Decisão sua (JDK Flight Recorder, Eclipse MAT, VisualVM) |
| P12 | Gerador de dados | 10 milhões de contas, 50 milhões de lançamentos | Decisão sua |
| P12 | Teste de carga | Medir p50, p95 e p99 de forma repetível | Decisão sua (k6, Gatling, JMeter) |
| P12 | Comando ou skill do assistente | Rodar a carga e resumir os percentis | Fixo (trilha de IA) |
| P13 | Banco chave-valor (NoSQL) | Cache do saldo fora da aplicação, com expiração | Fixo (chave-valor); qual é decisão sua (Redis, Valkey) |
| P14 | Balanceador de carga | Várias instâncias atrás de um endereço | Decisão sua (Nginx, HAProxy, Traefik) |
| P15 | OAuth 2.0 / OpenID Connect | Autenticação | Fixo |
| P15 | Provedor de identidade local | Emitir e validar tokens | Decisão sua (Keycloak é o mais comum) |
| P15 | WAF | Barrar ataques web antes do código | Fixo; produto é decisão sua (ModSecurity, Coraza) |
| P16 | KMS no LocalStack | Guardar as chaves de criptografia | Fixo |
| P16 | Terraform | Criar recursos de nuvem por código | Fixo (desde o P16) |

## Etapa 3 — Fora do caminho da requisição

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P17 | Go | Serviço notificador | Fixo |
| P17 | Kafka | Desacoplar transferência e notificação; base dos eventos das etapas 3 e 4 | Fixo; o ADR do P17 compara com RabbitMQ e SQS |
| P17 | HTTP de saída para o lojista | Avisar sistemas externos | Fixo |
| P18, P19 | — | O assunto é a técnica | — |
| P20 | Banco não relacional | Implementado e medido contra uma opção relacional para relatórios | Fixo (ter um); qual é decisão sua (documento, colunar ou busca) |
| P21 | Processamento de fluxo de eventos | Sinais de fraude em tempo real | Decisão sua |

## Etapa 4 — Copiloto do analista (IA)

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P22 | Angular | Tela do analista | Fixo |
| P22 | BFF | Backend feito para a tela | Fixo; linguagem é decisão sua |
| P23 | SDK de um provedor de LLM | Loop do agente escrito à mão | Fixo (sem framework); provedor é decisão sua |
| P23 | MCP | Expor as ferramentas do agente a um assistente de código | Fixo (trilha de IA) |
| P24 | Python | Avaliador do agente | Fixo |
| P25, P26 | Embeddings e busca vetorial | Casos parecidos e trechos da política | Decisão sua (pgvector, banco vetorial dedicado) |
| P27 | Framework de agentes | Comparar com o loop feito à mão | Fixo: Spring AI ou LangChain4j |
| P28 | Rastreamento de execuções do agente | Prompt, ferramentas, tokens, custo e tempo | Decisão sua |

## Etapa 5 — Lote, arquivos e banco no limite

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P29 | Spring Batch | Fechamento do dia e conciliação | Fixo |
| P30 | S3 no LocalStack | Guardar comprovantes e extratos | Fixo |
| P30 | Lambda no LocalStack | Gerar PDF fora da transferência | Fixo; linguagem é decisão sua |
| P30 | Biblioteca de PDF | Montar o documento | Decisão sua |
| P31 | — | O assunto é a técnica | — |
| P32 | Mais de um servidor PostgreSQL | Escalar e sobreviver à queda do banco | Fixo (Postgres); ferramentas são decisão sua |

## Etapa 6 — Separar, falhar e enxergar

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P33 | gRPC e Protobuf | Chamada síncrona entre os serviços | Fixo |
| P33 | Teste de contrato entre serviços | Barrar mudança que quebra o outro serviço | Decisão sua (Pact, Spring Cloud Contract) |
| P33 | Documento de design | Propor a separação para ser contestada | Fixo |
| P34 | — | O assunto é a técnica | — |
| P35 | Biblioteca de resiliência | Proteger contra a dependência lenta | Decisão sua (Resilience4j é a mais comum no Spring) |
| P35 | Modelos de thread do Java | Comparar capacidade com a dependência lenta | Fixo (Java 21) |
| P36 | Kubernetes local | Orquestrar, reiniciar, escalar, trocar versão | Fixo; ferramenta do cluster é decisão sua (kind, k3d) |
| P36 | Empacotamento dos manifestos | Subir tudo com um comando | Decisão sua (Helm, Kustomize) |
| P37 | Feature flags | Ligar código para uma fração do tráfego | Decisão sua (OpenFeature, Unleash) |
| P37 | Entrega progressiva | Versão nova em parte do tráfego, com volta automática | Decisão sua (Argo Rollouts, Flagger) |
| P38 | OpenTelemetry (rastreamento) | Achar o serviço e a etapa lenta | Fixo; visualizador é decisão sua (Jaeger, Tempo) |
| P39 | SLO e alertas | Saber se o sistema está saudável | Fixo (modelo de SLO); ferramentas são decisão sua |

## Etapa 7 — Na nuvem

| Problema | O que entra | Para que serve no payrail | Estado |
|---|---|---|---|
| P40 | AWS: alarme de orçamento | Não ser surpreendido pela fatura | Fixo |
| P40 | AWS ECS | Rodar os serviços | Fixo |
| P40 | AWS RDS ou Aurora | Banco gerenciado | Fixo; qual dos dois é decisão sua |
| P40 | CDN, WAF | Tela e arquivos estáticos; proteção da API | Fixo |
| P40 | GitHub Actions até a AWS | Deploy a cada merge | Fixo |
| P41 | Terraform | Recriar e apagar o ambiente inteiro | Fixo |
| P42 | Recursos de outra região | Voltar depois da perda de uma região | Decisão sua |

---

## Primeiro contato com cada tecnologia

| Tecnologia | Primeiro problema |
|---|---|
| Java 21, Spring Boot, OpenAPI | P1 |
| Docker, PostgreSQL | P4 |
| GitHub Actions | P6 |
| OpenTelemetry; NoSQL de documento e busca (logs) | P11 |
| NoSQL chave-valor (cache) | P13 |
| OAuth 2.0 / OpenID Connect, WAF | P15 |
| LocalStack, KMS, Terraform | P16 |
| Go, Kafka | P17 |
| NoSQL a fundo, medido contra relacional | P20 |
| Angular | P22 |
| SDK de LLM, MCP | P23 |
| Python | P24 |
| Spring AI ou LangChain4j | P27 |
| Spring Batch | P29 |
| S3, Lambda | P30 |
| gRPC | P33 |
| Kubernetes | P36 |
| AWS | P40 |
