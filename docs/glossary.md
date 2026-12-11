# Glossário

Cada termo entra quando aparece num problema. O Claude rascunha a entrada completa e você
revisa: corrige o que estiver errado e reescreve o que não conseguiria explicar sem
consultar (o nível 1 da régua). Um termo ligado a uma decisão de um problema só é
rascunhado depois da discussão da sua proposta, para a entrada não entregar a resposta.

## Modelo de entrada

```markdown
## Termo (sigla por extenso)
- **O que é:** 1–2 frases, sem jargão que não esteja no glossário.
- **Por que existe:** o problema que resolve. O que acontece sem ele?
- **Exemplo no payrail:** um caso concreto, com valores, contas ou requisições.
- **Como funciona:** o mecanismo, em passos. Um diagrama pequeno quando ajudar.
- **Alternativas e trade-offs:**

  | Opção | Ganha | Paga | Quando escolher |
  |---|---|---|---|
  | ... | ... | ... | ... |

- **Prática de mercado:** o que é convenção hoje, ou se a prática é dividida (e quem faz o
  quê).
- **Como falha:** o erro típico de quem usa, e o sintoma que ele produz.
- **Quando não usar:** o custo que não compensa, e em que situação.
- **Confunde com:** termos parecidos e a diferença.
- **No payrail:** onde aparece (problema, ADR, cenário), ou "ainda não".
- **Algoritmo aplicado:** (só se houver) qual algoritmo clássico aparece aqui.
- **Aprofundar:** livro e capítulo (ver o guia de leitura).
```

Nem todo termo precisa de todos os campos: um termo simples pode parar em "Confunde com".
Um termo que envolve uma escolha (por exemplo, lock otimista × pessimista) sempre tem a
tabela de trade-offs.

## Termos a escrever

Já apareceram no planejamento:

- SLI, SLO, orçamento de erro (error budget), jornada crítica, alerta
- Runbook, postmortem, dia de jogo (game day)
- OpenAPI, contrato primeiro × código primeiro
- Segredo, Secrets Manager, KMS, rotação de chave
- LocalStack
- Serverless, Lambda, API Gateway, partida a frio (cold start)
- Alta disponibilidade, balanceador de carga, zona de disponibilidade, health check,
  desligamento gracioso
- Twelve-Factor App
- Infraestrutura como código (IaC), Terraform
- WAF (Web Application Firewall) × AWS Well-Architected Framework
- RDS, Aurora
- CDN
- Kubernetes, pod
- OpenTelemetry, tracing
- OAuth 2.0, OpenID Connect
- gRPC
- BFF (Backend for Frontend)
- Rateio, método do maior resto
- Réplica, sharding, ler o que acabou de escrever (read-your-writes)
- Feature flag, canary, rollback
- RAG, embedding, chunking, re-ranking
- Prompt injection, guardrail
- Hook, skill, subagente, MCP, spec-driven development
- Deadlock, write skew, fencing token
- Paginação por offset × por cursor
- Compatibilidade backward × forward, versionamento de API, teste de contrato
- Webhook, assinatura de mensagem (HMAC)
- Threads de plataforma × virtual threads
- Liveness × readiness, auto scaling
- Documento de design (design doc, RFC)
- Conciliação
- Formato padrão de erro da API
- Kafka: tópico, partição, offset, grupo de consumidores, retenção
- NoSQL: chave-valor, documento, colunar, busca, grafo, vetorial
- LGPD, direito à eliminação, dado pessoal × dado financeiro
- Vulnerabilidade conhecida (CVE), cadeia de dependências
- Heap, coletor de lixo (garbage collector), vazamento de memória, heap dump

## Entradas

## Modelo C4
> Rascunho do Claude, ainda não revisado.

- **O que é:** um jeito de desenhar a arquitetura de um software em quatro níveis de zoom:
  **C**ontexto, **C**ontainers, **C**omponentes e **C**ódigo. Cada nível responde a uma
  pergunta diferente, para um público diferente. Foi criado por Simon Brown.
- **Por que existe:** o desenho de arquitetura típico é um monte de caixas e setas sem
  legenda, que mistura servidor, biblioteca, tabela e pessoa no mesmo plano. Ninguém sabe
  o que uma caixa é, nem o que uma seta significa. O C4 fixa o que cada caixa pode ser em
  cada nível e obriga toda seta a dizer o que passa por ela.
- **Exemplo no payrail:**
  - **Contexto (nível 1):** o payrail é uma caixa só. Em volta dela ficam o cliente, que
    abre conta e transfere, o analista de fraude e, mais tarde, os sistemas externos (banco
    parceiro, provedor de LLM, lojista que recebe avisos). Serve para qualquer pessoa,
    técnica ou não.
  - **Containers (nível 2):** "container" aqui é qualquer coisa que roda ou guarda dados
    separadamente, não o container do Docker. No P1 são a API Spring Boot e o banco. No P17
    entram o Kafka e o notificador em Go, e no P22 a tela Angular e o BFF. Cada seta diz o
    protocolo: "JSON/HTTPS", "SQL", "eventos de transferência via Kafka".
  - **Componentes (nível 3):** o que existe dentro de um container, por exemplo, dentro da
    API: o controller de contas, o serviço de transferência, o repositório de lançamentos.
  - **Código (nível 4):** classes. Quase ninguém desenha esse nível à mão: a IDE mostra.
- **Como funciona:** só quatro tipos de elemento (pessoa, sistema de software, container,
  componente), e cada um tem nome, tecnologia e uma frase do que faz. Cada seta tem uma
  descrição e, nos níveis 2 e 3, a tecnologia. Cada diagrama tem título e legenda. Você
  desenha o nível 1 e o 2 sempre, o 3 só onde ele ajuda a explicar, e o 4 quase nunca.
- **Alternativas e trade-offs:**

  | Opção | Ganha | Paga | Quando escolher |
  |---|---|---|---|
  | C4 | Níveis claros, fácil de ler sem treino, poucas regras | Não cobre bem infraestrutura nem comportamento no tempo (usa diagramas extras para isso) | Documentar a arquitetura de um sistema para o time e para quem chega |
  | UML | Padrão formal, cobre sequência, estados, implantação | Muitos tipos de diagrama e notação pesada; pouca gente lê fluentemente | Quando o time já usa, ou para um diagrama de sequência isolado |
  | arc42 | Modelo completo de documentação de arquitetura (requisitos, restrições, decisões, riscos) | É um documento inteiro, não só um desenho | Sistemas grandes que precisam de documentação formal; ele aceita C4 dentro |
  | Caixas e setas livres | Rápido, bom para um quadro branco | Ambíguo; envelhece mal; cada pessoa lê de um jeito | Conversa rápida que vai para o lixo depois |

- **Prática de mercado:** o C4 virou a escolha mais comum para documentar arquitetura em
  empresas de software, quase sempre só nos níveis 1 e 2, ao lado de ADRs. A ferramenta é
  dividida: diagrama como código (Structurizr, PlantUML com a extensão C4, Mermaid) em
  quem quer o desenho versionado junto do código; ferramentas visuais (draw.io, Miro) em
  quem prioriza velocidade. Em entrevista de system design, o desenho que se espera é
  essencialmente um nível 2 de C4.
- **Como falha:** o diagrama é feito uma vez e nunca mais atualizado, e passa a mentir.
  Outro erro comum é misturar níveis (um componente interno da API ao lado do Kafka), o que
  devolve a confusão que o C4 tenta evitar.
- **Quando não usar:** para mostrar o que acontece passo a passo numa transferência, o C4
  não serve: isso é um diagrama de sequência. Para a rede e os servidores na AWS, um
  diagrama de implantação mostra melhor.
- **Confunde com:** container do Docker (no C4, "container" é qualquer unidade que roda ou
  guarda dados, com ou sem Docker); diagrama de implantação (onde as coisas rodam, e não o
  que elas são).
- **No payrail:** nasce no P1 (contexto e containers) e é atualizado em todo problema que
  muda a arquitetura. É o treino do critério de domínio: desenhar o payrail inteiro em 45
  minutos.
- **Aprofundar:** FSA 21 · c4model.com.
