# Mapa de Fluxos - MVP do Truco Paulista

## 1. Identificação

- **Sistema:** Jogo de cartas Truco Paulista
- **Objetivo:** Representar visualmente os processos realizados pelos usuários e pelo sistema.
- **Escopo:** Funcionalidades priorizadas como MVP.

## 2. Legenda dos diagramas

| Símbolo   | Significado                |
| --------- | -------------------------- |
| Oval      | Início ou término do fluxo |
| Retângulo | Ação ou processamento      |
| Losango   | Decisão ou condição        |
| Seta      | Direção do fluxo           |

## 3. Índice de Fluxos

- FL-01: Acesso à plataforma
- FL-02: Criar sala
- FL-03: Ingressar em sala
- FL-04: Iniciar partida
- FL-05: Executar rodada de truco
- FL-06: Encerrar partida

---

## 4. Especificação dos Fluxos

### FL-01: Acesso à plataforma

- **Atividade relacionada:** Acesso à plataforma.
- **Objetivo:** Permitir que o jogador se identifique e acesse o menu principal.
- **Ator principal:** Jogador.
- **Gatilho:** O jogador acessa a plataforma.
- **Pré-condições:** A plataforma está disponível.

**Diagrama:**

```mermaid
flowchart TD
    A([Início]) --> B[Jogador acessa a plataforma]
    B --> C[Informa um nome]
    C --> D{Nome válido e disponível?}
    D -->|Não| E[Exibir mensagem de erro]
    E --> C
    D -->|Sim| F[Registrar identificação do jogador]
    F --> G[Exibir menu principal]
    G --> H([Fim])
```

**Fluxos alternativos e exceções:**
- Nome inválido ou já utilizado: informar o problema e solicitar outro nome.

**Pós-condições:** Jogador identificado e com acesso ao menu principal.

**Histórias relacionadas:** HU-01, HU-02, HU-03.

---

### FL-02: Criar sala

- **Atividade relacionada:** Criar ou ingressar em uma partida.
- **Objetivo:** Permitir que o jogador crie uma sala e obtenha um código para convidar outro participante.
- **Ator principal:** Jogador.
- **Gatilho:** O jogador seleciona a opção de criar sala.
- **Pré-condições:** Jogador identificado e na tela principal.

**Diagrama:**

```mermaid
flowchart TD
    A([Início]) --> B[Jogador seleciona Criar sala]
    B --> C[Sistema cria uma sala]
    C --> D[Sistema gera código de acesso]
    D --> E[Sistema exibe código ao jogador]
    E --> F[Sala aguarda segundo jogador]
    F --> G{Outro jogador ingressou?}
    G -->|Não| H{Deseja cancelar?}
    H -->|Não| F
    H -->|Sim| I[Jogador seleciona Encerrar sala]
    I --> J([Fim])
    G -->|Sim| K[Sistema confirma os dois participantes]
    K --> L([Sala pronta para iniciar])
```

**Fluxos alternativos e exceções:**
- O jogador pode cancelar a espera e encerrar a sala.
- Caso o jogador perca a conexão, o sistema aguardará até 1 minuto por sua reconexão, antes de encerrar.
- Se não houver nenhum jogador conectado após o período de espera de 1 minuto, a sala será encerrada e código invalidado.

**Pós-condições:** Sala criada e disponível para receber um segundo jogador ou pronta para iniciar a partida.

**Histórias relacionadas:** HU-04, HU-05, HU-07.

---

### FL-03: Ingressar em sala

- **Atividade relacionada:** Criar ou ingressar em uma partida.
- **Objetivo:** Permitir que o jogador entre em uma sala utilizando um código de acesso.
- **Ator principal:** Jogador.
- **Gatilho:** O jogador seleciona a opção de ingressar em uma sala.
- **Pré-condições:** Jogador identificado e na tela principal.

**Diagrama:**

```mermaid
flowchart TD
    A([Início]) --> B[Jogador seleciona Ingressar em sala]
    B --> C[Informa código de acesso]
    C --> D[Sistema consulta a sala]
    D --> E{Sala existe?}
    E -->|Não| F[Exibir mensagem: Sala não encontrada]
    F --> C
    E -->|Sim| G{Sala está cheia?}
    G -->|Sim| H[Exibir mensagem: Sala cheia]
    H --> C
    G -->|Não| I[Adicionar jogador à sala]
    I --> J[Confirmar ingresso]
    J --> K[Notificar os participantes]
    K --> L([Fim])
```

**Fluxos alternativos e exceções:**
- Código inexistente ou inválido.
- Sala já completa.
- Sala encerrada ou indisponível.

**Pós-condições:** Jogador ingressou na sala.

**Histórias relacionadas:** HU-06.

---

### FL-04: Iniciar partida

- **Atividade relacionada:** Iniciar uma partida.
- **Objetivo:** Preparar a partida e distribuir as cartas aos participantes.
- **Ator principal:** Jogadores.
- **Gatilho:** Dois jogadores ingressam na mesma sala.
- **Pré-condições:** Sala criada e dois participantes conectados.

**Diagrama:**

```mermaid
flowchart TD
    A([Início]) --> B[Confirmar participantes]
    B --> C[Sistema prepara o baralho]
    C --> D[Embaralhar cartas]
    D --> E[Distribuir cartas]
    E --> F[Definir primeiro jogador]
    F --> G[Virar uma carta]
    G --> H[Exibir cartas aos participantes]
    H --> I([Partida iniciada])
```

**Fluxos alternativos e exceções:**
- Caso um dos jogadores perca a conexão antes do início da partida, o sistema aguardará até 60 segundos por sua reconexão.
- Caso o jogador saia ou perca a conexão e não retorne, após 1 minuto a partida é cancelada.
- Falha durante a preparação da partida.

**Pós-condições:** Cartas distribuídas e partida pronta para a primeira jogada.

**Histórias relacionadas:** HU-10, HU-11.

---

### FL-05: Jogar rodada de truco

- **Atividade relacionada:** Jogar uma rodada de truco.
- **Objetivo:** Permitir que os jogadores realizem suas jogadas e determinem o resultado da rodada.
- **Ator principal:** Jogadores.
- **Gatilho:** Início de uma rodada.
- **Pré-condições:** Partida iniciada e cartas distribuídas.

**Diagrama:**

```mermaid
flowchart TD
    A([Início da rodada]) --> B[Identificar jogador da vez]
    B --> C{Existe pedido de truco?}
    C -->|Sim| D[Responder ao pedido]
    D --> E{Aceitou?}
    E -->|Não| F[Determinar vencedor da rodada]
    F --> K[Atualizar pontuação]
    E -->|Sim| G[Continuar disputa]
    E -->|Aumentou| H[Encaminhar novo pedido]
    H --> D
    C -->|Não| G
    G --> I[Jogador seleciona e joga uma carta]
    I --> J[Sistema valida e apresenta a jogada]
    J --> L{Condição de término da rodada atingida?}
    L -->|Não| B
    L -->|Sim| M[Determinar vencedor da rodada]
    M --> K
    K --> N([Fim da rodada])
```

**Fluxos alternativos e exceções:**
- Tentativa de jogar fora da vez.
- Caso um dos jogadores perca a conexão durante a partida, o sistema pausará o jogo por até 1 minuto e preservará seu estado atual.
	- Caso ele retorne a partida voltará do estado onde foi pausada.
	- Caso não retorne, o jogador conectado será declarado vencedor por desistência do adversário.
- Caso ambos os jogadores percam a conexão e nenhum retorne dentro do período de 1 minuto, a partida será encerrada sem vencedor.

**Pós-condições:** Resultado da rodada determinado e pontuação atualizada.

**Histórias relacionadas:** HU-13, HU-14, HU-15, HU-16, HU17.

---

### FL-06: Encerrar partida

- **Atividade relacionada:** Término da partida.
- **Objetivo:** Apresentar o resultado final e permitir que o jogador escolha como continuar.
- **Ator principal:** Jogadores.
- **Gatilho:** Um jogador alcança 12 pontos.
- **Pré-condições:** Partida em andamento.

**Diagrama:**

```mermaid
flowchart TD
    A([Início]) --> B[Sistema identifica pontuação final]
    B --> C[Determinar vencedor]
    C --> D[Apresentar resultado da partida]
    D --> E{O jogador deseja revanche?}
    E -->|Sim| F[Solicitar nova partida]
    F --> G[Preparar nova partida]
    G --> H([Nova partida])
    E -->|Não| I[Retornar ao menu principal]
    I --> J([Fim])
```

**Fluxos alternativos e exceções:**
- Jogador não aceita a revanche.
- Um dos jogadores sai da plataforma.

**Pós-condições:** Partida encerrada e resultado apresentado.

**Histórias relacionadas:** HU-20, HU-21, HU-23.

---

## 5. Observações e pendências

### Desconexão de jogadores
- O sistema deverá identificar quando um jogador perder a conexão com a plataforma.
- Será concedido um período de até 1 minuto para que o jogador restabeleça sua conexão.
- Durante uma partida, a desconexão de um participante deverá pausar por 1 minuto o jogo, preservando seu estado atual.
	- Caso o jogador retorne dentro do período estabelecido, a partida deverá continuar de onde foi interrompida.
	- Caso o jogador não retorne durante uma partida, o participante conectado será declarado vencedor por desistência do adversário.
- Caso ambos os jogadores percam a conexão e não retornem dentro do período estabelecido, a partida será encerrada sem vencedor.
### Salas sem participantes
- Quando todos os participantes de uma sala perderem a conexão, o sistema deverá aguardar até 1 minuto por uma possível reconexão.
- Caso nenhum participante retorne, a sala deverá ser encerrada.
- O código de acesso de uma sala encerrada deverá ser invalidado.
- Caso apenas um jogador permaneça conectado durante a espera, a sala deverá continuar disponível para receber outro participante.
