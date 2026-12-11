# Cenários de incidente

Falhas que acontecem de verdade em produção, simuladas no payrail de propósito. Cada
cenário é um "dia de jogo": você provoca a falha, observa, corrige (se ainda não estiver
protegido) e escreve um postmortem em `docs/postmortems/` (modelo em
[postmortems/README.md](postmortems/README.md)).

Regras:

- Rode o cenário **assim que o problema indicado estiver pronto**. Se rodar antes e ver
  quebrar, melhor ainda: é o nível 3 da régua.
- O cenário diz **o que provocar e o que provar**, não como resolver.
- Sem postmortem, o cenário não conta como feito.
- Alguns cenários se inspiram em incidentes públicos. Leia o relato original **depois** de
  rodar o seu.

| # | Cenário | Depois do | Inspiração |
|---|---|---|---|
| C1 | A resposta que se perdeu | P9 | Padrão comum em pagamentos |
| C2 | O número que acabou | P5 | Basecamp, nov/2018 |
| C3 | A conta quente | P12 | Padrão comum |
| C4 | Avalanche no cache | P13 | Padrão comum |
| C5 | A migração que travou a tabela | P12 | Padrão comum |
| C6 | Duas versões ao mesmo tempo | P14 | Knight Capital, ago/2012 |
| C7 | Tempestade de retentativas | P14 | Padrão comum |
| C8 | Dia do pagamento | P14 | Padrão comum |
| C9 | A regra que travou o firewall | P15 | Cloudflare, jul/2019 |
| C10 | A chave de assinatura venceu | P15 | Padrão comum |
| C11 | O segredo vazou | P16 | Padrão comum |
| C12 | O disco encheu de log | P11 | Padrão comum |
| C13 | A fila de mortos transbordou | P19 | Padrão comum |
| C14 | O agente que não parava | P28 | Padrão comum em agentes |
| C15 | Meia-noite em qual fuso? | P29 | Padrão comum |
| C16 | O backup que não voltava | P32 | GitLab, jan/2017 |
| C17 | Dois primários | P32 | GitHub, out/2018 |
| C18 | A configuração que derrubou tudo | P37 | Cloudflare (nov/2025), Google Cloud (jun/2025), CrowdStrike (jul/2024) |
| C19 | O endereço sumiu | P40 | AWS us-east-1, out/2025 |
| C20 | O evento mudou de formato | P19 | Padrão comum |
| C21 | A memória que não volta | P11 | Padrão comum |

---

### C1. A resposta que se perdeu
- **Provoque:** a transferência é gravada, mas a resposta não chega ao cliente (um proxy
  derruba a resposta). O cliente tenta de novo, primeiro reenviando a mesma requisição,
  depois com a lógica de retentativa de uma camada que não repassa a identificação dela.
- **Prove:** o dinheiro se move uma vez em todos os casos, ou você documenta exatamente qual
  caso ainda move duas vezes e por quê.

### C2. O número que acabou
- **Provoque:** comece a sequência de ids de lançamentos perto do maior valor que o tipo da
  coluna aceita e faça transferências até passar dele.
- **Prove:** você sabia o que ia acontecer antes de rodar, e o sistema tem margem para anos
  de crescimento no volume do P12.

### C3. A conta quente
- **Provoque:** um único recebedor (uma grande loja) recebe 80% de todas as transferências
  durante um teste de carga.
- **Prove:** você mediu o p99 das transferências para essa conta e para as outras, explica
  a diferença e chegou numa meta definida por você.

### C4. Avalanche no cache
- **Provoque:** o cache esvazia de uma vez (reinício) no pico de consultas de saldo.
- **Prove:** o banco não cai, e você mostra no painel o tamanho do pico que chegou nele.

### C5. A migração que travou a tabela
- **Provoque:** com os 50 milhões de lançamentos do P12 e transferências em andamento,
  aplique uma migration que adiciona uma coluna obrigatória e um índice novo.
- **Prove:** as transferências não param durante a migration, e você sabe quais mudanças de
  schema são perigosas numa tabela grande.

### C6. Duas versões ao mesmo tempo
- **Provoque:** durante um deploy, uma instância roda a versão nova (com schema alterado) e
  outra a antiga. Uma delas fica esquecida na versão antiga.
- **Prove:** as duas versões convivem sem corromper dado, e o sistema avisa quando uma
  instância fica numa versão diferente das outras.

### C7. Tempestade de retentativas
- **Provoque:** o banco fica fora por 30 segundos. Quando volta, todos os clientes e todas
  as instâncias tentam de novo ao mesmo tempo.
- **Prove:** o sistema volta a funcionar sozinho, sem que a volta derrube tudo de novo.

### C8. Dia do pagamento
- **Provoque:** um pico de 10 vezes o tráfego normal, concentrado em poucos minutos (dia de
  salário).
- **Prove:** você sabe em qual componente o sistema quebra primeiro, e o que acontece com as
  transferências que não couberam (recusadas, atrasadas, perdidas?).

### C9. A regra que travou o firewall
- **Provoque:** publique no WAF uma regra com uma expressão regular de custo exponencial e
  mande requisições que a disparam.
- **Prove:** você viu a CPU subir e a API parar, e existe um jeito de impedir que uma regra
  assim chegue à produção.

### C10. A chave de assinatura venceu
- **Provoque:** troque a chave que assina os tokens no provedor de identidade com clientes
  conectados.
- **Prove:** a troca acontece sem derrubar ninguém, e um token assinado com a chave antiga
  para de valer quando deve.

### C11. O segredo vazou
- **Provoque:** suponha que a senha do banco e a chave do LLM foram publicadas.
- **Prove:** você troca as duas sem downtime, em minutos, seguindo um passo a passo escrito
  antes.

### C12. O disco encheu de log
- **Provoque:** o volume de logs explode (um erro em loop) até o disco encher.
- **Prove:** você foi avisado antes de encher, e o sistema não para de transferir por causa
  de log.

### C13. A fila de mortos transbordou
- **Provoque:** um bug faz 10% das mensagens irem para a fila de mensagens com falha
  durante uma hora.
- **Prove:** alguém é avisado, nenhuma mensagem se perde e todas são reprocessadas depois do
  conserto.

### C14. O agente que não parava
- **Provoque:** um caso faz o agente entrar em loop, chamando ferramentas sem parar.
- **Prove:** o loop é cortado, o custo fica dentro do teto e o caso segue para o humano.

### C15. Meia-noite em qual fuso?
- **Provoque:** transferências às 23h30 no horário de Brasília, que já são o dia seguinte em
  UTC, rodando o fechamento do dia.
- **Prove:** cada transferência cai no dia certo no fechamento e no extrato, e o ADR diz qual
  é o "dia" do payrail.

### C16. O backup que não voltava
- **Provoque:** apague o banco inteiro e restaure do backup.
- **Prove:** a restauração funciona, você mediu quanto tempo levou e quanto dado se perdeu, e
  existe um teste periódico de restauração.

### C17. Dois primários
- **Provoque:** corte a rede entre os servidores de banco por 40 segundos, o suficiente para
  uma réplica ser promovida enquanto o primário antigo ainda aceita escrita.
- **Prove:** você sabe o que aconteceu com as escritas dos dois lados e se algum centavo
  divergiu.

### C18. A configuração que derrubou tudo
- **Provoque:** publique um arquivo de regras de fraude duplicado (o dobro do tamanho) e,
  depois, um com um campo obrigatório vazio. Rode antes do P37 e de novo depois.
- **Prove:** antes do P37, você viu o estrago. Depois, o arquivo ruim é barrado ou atinge só
  uma fração do tráfego, e volta sozinho.

### C19. O endereço sumiu
- **Provoque:** o endereço de uma dependência gerenciada (fila ou banco) para de resolver na
  nuvem.
- **Prove:** você sabe o que para e o que continua, e o sistema volta sozinho quando o
  endereço volta.

### C20. O evento mudou de formato
- **Provoque:** publique uma versão nova do evento de transferência (primeiro com um campo
  a mais, depois com um campo renomeado) enquanto o notificador ainda roda a versão antiga.
  Depois, o contrário: notificador novo lendo eventos antigos que ainda estão na fila.
- **Prove:** nenhuma notificação se perde nem vai parar na fila de mensagens com falha por
  causa do formato, e você sabe dizer quais mudanças de formato são seguras e quais exigem
  um passo a mais.

### C21. A memória que não volta
- **Provoque:** peça a outra pessoa (ou ao assistente) para plantar um vazamento de memória
  na API, numa branch, sem dizer onde: algo que guarda objetos e nunca solta. Rode um teste
  de carga longo até a instância cair.
- **Prove:** o painel mostrou a memória subindo antes da queda, você achou a causa a partir
  de uma captura da memória da JVM (heap dump), e explica o que o coletor de lixo fez e por
  que não conseguiu liberar aquela memória.
