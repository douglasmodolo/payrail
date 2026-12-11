# Guia de leitura

Organizado **por assunto**, não por problema. Use **depois** de propor sua solução e
discuti-la, nunca antes: a leitura aprofunda o que apareceu, não substitui pensar.

> Os números de capítulo foram montados a partir dos sumários e podem variar conforme a
> edição. Confirme no livro antes de marcar um capítulo como lido.

## Livros e artigos

| Sigla | Obra |
|---|---|
| DDIA | *Designing Data-Intensive Applications*, Martin Kleppmann (1ª ed.) |
| ASDI | *Acing the System Design Interview*, Zhiyong Tan |
| SDI1 | *System Design Interview, Vol. 1*, Alex Xu |
| SDI2 | *System Design Interview, Vol. 2*, Alex Xu e Sahn Lam |
| RI | *Release It!*, Michael T. Nygard (2ª ed.) |
| SRE | *Site Reliability Engineering*, Beyer, Jones, Petoff e Murphy (gratuito em sre.google) |
| FSA | *Fundamentals of Software Architecture*, Mark Richards e Neal Ford (1ª ed.) |
| APOSD | *A Philosophy of Software Design*, John Ousterhout (2ª ed.) |
| SEG | *Software Engineering at Google*, Winters, Manshreck e Wright |
| CA | *Clean Architecture*, Robert C. Martin |
| LDDD | *Learning Domain-Driven Design*, Vlad Khononov |
| HFDP | *Head First Design Patterns*, Freeman e Robson (2ª ed.) |
| GoF | *Design Patterns*, Gamma, Helm, Johnson e Vlissides |
| WELC | *Working Effectively with Legacy Code*, Michael Feathers |
| AIE | *AI Engineering*, Chip Huyen |
| BEA | "Building effective agents", Anthropic (artigo, 2024) |
| GA | *Grokking Algorithms*, Aditya Bhargava (2ª ed.) |

## Por assunto

| Assunto | Problemas | Onde aprofundar |
|---|---|---|
| Requisitos não funcionais e estimativas | P12, P39 | DDIA 1 · ASDI 1, 3 · SDI1 1, 2 · FSA 4–6 |
| Modelar o domínio | P1–P3, P10 | LDDD 1–3, 5, 6 |
| Tempo e histórico (lançamentos, eventos) | P2, P10, P29 | LDDD 7 · SDI2 12 |
| Testes | P1–P3, P6 | SEG 11–14 |
| Evolução de schema e de dados | P5 | DDIA 4 |
| Revisão de código, CI e CD | P6, P7, P40 | SEG 9, 19, 23, 24 |
| Concorrência e transações | P8–P10 | DDIA 7 |
| Sistemas de pagamento | P8–P10, P34 | SDI2 11, 12 |
| Armazenamento e índices | P12, P31 | DDIA 3 |
| Cache e escala de leitura | P13 | SDI1 1 · DDIA 5 |
| Escala horizontal e disponibilidade | P14, P36 | SDI1 1 · FSA 4–6 |
| Segurança, autenticação e limite de uso | P15, P16 | ASDI 8, apêndice B · SDI1 4 · RI 11 |
| Mensageria | P17–P19 | DDIA 11 · SDI2 4 · ASDI 9 · SDI1 10 |
| Relacional e não relacional | P20 | DDIA 2 · ASDI 4 |
| Streams e agregação em tempo real | P21 | DDIA 11 · SDI2 6 · ASDI 17 |
| Agentes e ferramentas | P23, P27, P28 | BEA · AIE 6 |
| Avaliar sistemas com LLM | P24–P26 | AIE 3, 4 |
| Busca e recuperação para LLM (RAG) | P25, P26 | AIE 6 |
| Processamento em lote | P29 | DDIA 10 · ASDI 10 |
| Arquivos e entrega de conteúdo | P30, P40 | SDI2 9 · ASDI 12, 13 · SDI1 14, 15 |
| Gerar ids únicos | C2, P33 | SDI1 7 |
| Replicação e particionamento | P32 | DDIA 5, 6 · SDI1 5, 6 · ASDI 4 |
| Separar em serviços | P33 | FSA 2, 3, 13, 17, 18 · LDDD 4, 14 · ASDI apêndice A · CA 15–17, 27 |
| Consistência entre serviços | P34 | DDIA 8, 9 · ASDI 5, apêndice D · LDDD 9 |
| Estabilidade e falhas | P35, cenários | RI 4, 5, 17 |
| Deploy, versões e mudanças seguras | P14, P36, P37, P40 | RI 13, 14 |
| Observabilidade e alertas | P11, P38, P39 | SDI2 5 · SRE 4, 6 |
| Incidentes e postmortems | P39, cenários | SRE 15 · RI 2, 6, 12, 15 |
| Decisões e diagramas de arquitetura | ADRs, C4 | FSA 19–21 · ASDI apêndice C |
| Desenhar o sistema inteiro em voz alta | critério de domínio | SDI1 3 |
| Algoritmos que aparecem no sistema | P9, P10, P15, P21, P23, P32 | GA 5, 6, 10 · SDI1 5 |
| Design de código | sempre | APOSD · CA 7–11 · HFDP · GoF |
| Mudar código existente com segurança | sempre | WELC |
