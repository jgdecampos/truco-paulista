# Regras de Negócio - MVP do Truco Paulista

## RN-001 — Unicidade do Nome do Jogador
**Título:**
Unicidade do nome do jogador enquanto online.

**Descrição:**
Não existem dois jogadores ativos utilizando o mesmo nome de identificação simultaneamente na plataforma.

**Origem:**
Mapa de Usuários e Objetivos (HU-01), Mapa de Fluxos (FL-01) e Mapa de Dados (`jogador`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada sempre que um jogador acessa a plataforma e informa um nome para identificação.

**Regra:**
O sistema deve validar se o nome informado é válido e não está sendo utilizado por nenhum outro jogador ativo na plataforma (`jogador.nome` único). Caso seja válido e esteja disponível, o jogador é registrado com `status_conexao = online` e redirecionado ao menu principal.

**Exceções:**
Caso o nome seja inválido ou já esteja em uso, o sistema deve rejeitar o acesso, exibir uma mensagem de erro e solicitar um novo nome.

**Dados envolvidos:**
`jogador.id_jogador`, `jogador.nome`, `jogador.status_conexao`.

**Prioridade:**
Alta

**Status:**
Aprovado

**Requisitos relacionados:**
RF-001, RNF-004

**Observações:**
No MVP não existe cadastro de contas entre sessões, a identificação é temporária e vinculada à sessão ativa.

## RN-002 — Remoção de Jogador Após Desconexão 
**Título:**
Exclusão do registro do jogador ao desconectar.

**Descrição:**
Os dados de identificação de um jogador não são mantidos no banco de dados após sua saída ou expiração do prazo de reconexão.

**Origem:**
Mapa de Fluxos (Seção 5 - Desconexão de jogadores) e decisões de modelagem do Mapa de Dados.

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada quando um jogador encerra sua sessão voluntariamente ou quando perde a conexão e ultrapassa o limite de 1 minuto sem reconexão.

**Regra:**
Ao detectar perda de conexão, o sistema deve alterar `jogador.status_conexao` para `desconectado` e registrar `jogador.desconectado_em`. Caso o jogador não retorne em até 1 minuto, seu registro deve ser removido da tabela `jogador`, liberando o nome para uso por outros participantes.

**Exceções:**
Se o jogador restabelecer a conexão dentro do prazo de 1 minuto, seu registro é mantido e `status_conexao` retorna para `online`.

**Dados envolvidos:**
`jogador.id_jogador`, `jogador.nome`, `jogador.status_conexao`, `jogador.desconectado_em`.

**Prioridade:**
Alta

**Status:**
Aprovado

**Requisitos relacionados:**
RF-010, RF-011, RNF-004

**Observações:**
A remoção garante a unicidade direta na coluna `jogador.nome` sem necessidade de manter histórico de sessões no MVP.

## RN-003 — Criação de Sala, Código de Acesso e Limite de Participantes

**Título:**
Geração de código único e limite de dois jogadores por sala.

**Descrição:**
Salas privadas permitem o ingresso de participantes por meio de código de acesso, restringindo a lotação a 2 jogadores.

**Origem:**
Mapa de Usuários e Objetivos (HU-04, HU-05, HU-06, HU-07), Mapa de Fluxos (FL-02, FL-03) e Mapa de Dados (`sala`, `sala_jogador`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada ao criar uma nova sala ou ao tentar ingressar em uma sala existente.

**Regra:**
Ao criar uma sala, o sistema deve gerar um `codigo_acesso` único, vincular o criador (`sala.id_jogador_criador` e registro em `sala_jogador`) e definir `sala.status = aguardando`. Um segundo jogador pode ingressar informando o código válido. Quando o segundo participante ingressa, ambos são notificados e a sala atinge sua capacidade máxima de 2 jogadores (`sala.status = pronta`).

**Exceções:**
O sistema deve impedir o ingresso e exibir mensagem apropriada caso:
- O código informado não exista ou seja inválido ("Sala não encontrada");
- A sala já possua 2 participantes ("Sala cheia");
- A sala já esteja encerrada ou indisponível ("Sala não encontrada").

**Dados envolvidos:**
`sala.id_sala`, `sala.codigo_acesso`, `sala.status`, `sala.id_jogador_criador`, `sala_jogador.id_sala`, `sala_jogador.id_jogador`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-002, RF-003, RNF-004

**Observações:**
No MVP o jogo é exclusivamente entre 2 jogadores (1x1) e o ingresso ocorre somente por código de acesso.

## RN-004 — Cancelamento e Encerramento de Sala por Inatividade ou Desconexão
**Título:**
Encerramento de sala sem participantes e invalidação do código.

**Descrição:**
Uma sala em espera sem jogadores deve ser encerrada e ter seu código de acesso invalidado.

**Origem:**
Mapa de Fluxos (FL-02 e Seção 5 — Salas sem participantes).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada enquanto uma sala está aguardando participantes ou quando todos os participantes da sala perdem conexão.

**Regra:**
O jogador criador pode cancelar a espera e encerrar a sala manualmente a qualquer momento antes do início da partida. Caso todos os participantes conectados à sala percam a conexão, o sistema deve aguardar até 1 minuto por uma reconexão, se ninguém retornar dentro desse prazo, a sala deve ser encerrada (`sala.status = encerrada`) e seu `codigo_acesso` invalidado.

**Exceções:**
Caso apenas um jogador perca a conexão durante a espera e o outro permaneça conectado, a sala não é encerrada e continua disponível para receber um segundo participante.

**Dados envolvidos:**
`sala.id_sala`, `sala.codigo_acesso`, `sala.status`, `sala_jogador`, `jogador.status_conexao`, `jogador.desconectado_em`.

**Prioridade:**
Alta

**Status:**
Aprovado

**Requisitos relacionados:**
RF-002, RF-010, RNF-002

**Observações:**
Aplica-se também à transição para o início da partida (FL-04): se um jogador desconectar antes do início e não retornar em 60 segundos, a partida é cancelada (`motivo_encerramento = cancelada_antes_inicio`).

## RN-005 — Relação Única entre Sala e Partida
**Título:**
Restrição de uma única partida por sala no MVP.

**Descrição:**
Uma sala abrange somente uma única partida, não sendo possível realizar revanches.

**Origem:**
Mapa de Usuários e Objetivos (HU-23 definida como V2) e Mapa de Dados (`partida.id_sala` com restrição `unique`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada na criação e no encerramento de uma partida vinculada a uma sala.

**Regra:**
Cada registro em `sala` pode estar associado a, no máximo, um único registro em `partida` (relação 1:1). Após o encerramento da partida, os jogadores não possuem opção de revanche na mesma sala e devem retornar ao menu principal caso desejem iniciar um novo jogo.

**Exceções:**
Não há exceções no MVP. A funcionalidade de revanche está planejada apenas para a versão V2 (HU-23).

**Dados envolvidos:**
`sala.id_sala`, `partida.id_partida`, `partida.id_sala`.

**Prioridade:**
Média

**Status:**
Aprovado

**Requisitos relacionados:**
RF-004, RF-009, RNF-004

**Observações:**
O fluxo FL-06 deverá ser mantido alinhado a esta regra no MVP, desconsiderando o desvio de revanche, que não será implementado no MVP.

## RN-006 — Preparação da Partida, Baralho e Distribuição de Cartas
**Título:**
Configuração inicial da partida e de cada rodada do Truco Paulista.

**Descrição:**
Define como o baralho é preparado, como as cartas são distribuídas aos jogadores e como a carta _vira_ é definida no início de cada rodada.

**Origem:**
Mapa de Usuários e Objetivos (HU-10, HU-11, HU-12), Mapa de Fluxos (FL-04) e Mapa de Dados (`carta`, `rodada`, `carta_rodada`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada quando os dois jogadores estão confirmados na sala para iniciar a partida e no início de cada nova rodada enquanto a partida estiver em andamento.

**Regra:**
O sistema deve utilizar o baralho padrão de Truco Paulista composto por 40 cartas fixas (`4, 5, 6, 7, Q, J, K, A, 2, 3` nos naipes `ouros`, `espadas`, `copas` e `paus`). A cada rodada, o sistema deve:
1. Embaralhar as 40 cartas;
2. Distribuir 3 cartas distintas para cada um dos 2 jogadores (registradas em `carta_rodada` com `jogada = false`);
3. Virar 1 carta distinta das distribuídas (`rodada.id_carta_vira`) para definição das manilhas da rodada;
4. Definir o primeiro jogador da vez (`rodada.id_jogador_vez`) e inicializar `rodada.valor_pontos = 1`;
5. Exibir a cada jogador apenas as suas próprias cartas e a carta _vira_.

**Exceções:**
Se um dos jogadores perder a conexão durante a preparação e não retornar em até 60 segundos, a partida deve ser cancelada (`partida.status = cancelada` e `motivo_encerramento = cancelada_antes_inicio`).

**Dados envolvidos:**
`carta`, `partida.status`, `rodada.id_carta_vira`, `rodada.id_jogador_vez`, `rodada.valor_pontos`, `carta_rodada`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-004, RF-005, RNF-003

**Observações:**
Nenhuma carta pode se repetir entre as mãos dos dois jogadores e a carta _vira_ dentro da mesma rodada.

## RN-007 — Controle de Turno e Validação de Jogada
**Título:**
Validação da vez do jogador e uso único de cada carta na rodada.

**Descrição:**
Aapenas o jogador da vez pode realizar uma jogada e somente cartas disponíveis em sua mão sejam jogadas, sempre visíveis.

**Origem:**
Mapa de Usuários e Objetivos (HU-13, HU-14, HU-15), Mapa de Fluxos (FL-05), Mapa de Dados (`rodada`, `carta_rodada`, `jogada`) e decisões de modelagem.

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada sempre que um jogador tenta selecionar e jogar uma carta durante uma rodada em andamento.

**Regra:**
O sistema deve permitir a jogada somente se:
1. A partida estiver com `status = em_andamento` e a rodada com `status = em_andamento`;
2. Não houver um `pedido_truco` com `status = pendente` aguardando resposta;
3. O jogador solicitante for o `rodada.id_jogador_vez`;
4. A carta selecionada pertencer ao jogador naquela rodada (`carta_rodada.id_jogador`) e ainda não tiver sido utilizada (`carta_rodada.jogada = false`).

Ao validar a jogada, o sistema deve registrar o lance em `jogada` (com `ordem_jogada` 1 ou 2), marcar `carta_rodada.jogada = true` e exibir a carta jogada para ambos os participantes.

**Exceções:**
Tentativas de jogar fora da vez ou de jogar uma carta já utilizada devem ser bloqueadas pelo sistema. No MVP não existe a opção de jogar carta coberta (escondida).

**Dados envolvidos:**
`partida.status`, `rodada.status`, `rodada.id_jogador_vez`, `pedido_truco.status`, `carta_rodada.jogada`, `jogada.id_carta_rodada`, `jogada.ordem_jogada`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-005, RF-006, RNF-001, RNF-003

**Observações:**
Cada registro de `carta_rodada` possui relação 1:1 com `jogada`, impedindo no nível de dados que a mesma carta seja jogada duas vezes na mesma rodada.

## RN-008 — Apuração das Disputas e Determinação do Vencedor da Rodada
**Título:**
Resolução das disputas de duas cartas e atualização da pontuação da partida.

**Descrição:**
Como cada comparação de duas cartas (disputa) é avaliada e quando a rodada é concluída para contabilizar pontos aos jogadores.

**Origem:**
Mapa de Usuários e Objetivos (HU-18, HU-19), Mapa de Fluxos (FL-05) e Mapa de Dados (`disputa`, `rodada`, `partida_jogador`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada sempre que os dois jogadores completam suas jogadas dentro de uma `disputa` (duas cartas na mesa).

**Regra:**
Cada rodada é composta por até 3 disputas (`disputa.numero_disputa` = 1, 2 ou 3). Ao receber as duas cartas de uma disputa, o sistema deve compará-las conforme a hierarquia do Truco Paulista (considerando a carta _vira_ e a ordem dos naipes para manilhas: Paus > Copas > Espadas > Ouros) e registrar o resultado (`disputa.id_jogador_vencedor` ou `disputa.empate = true`), exibindo-o aos jogadores. Quando a condição de término da rodada (melhor de 3 disputas) for atingida, o sistema deve definir `rodada.id_jogador_vencedor`, marcar `rodada.status = finalizada` e somar `rodada.valor_pontos` ao campo `partida_jogador.pontuacao` do vencedor.

**Exceções:**
Se um pedido de truco for recusado durante a rodada, a rodada é finalizada imediatamente em favor do solicitante, sem necessidade de concluir as disputas restantes (conforme RN-009).

**Dados envolvidos:**
`disputa.numero_disputa`, `disputa.id_jogador_vencedor`, `disputa.empate`, `rodada.id_carta_vira`, `rodada.valor_pontos`, `rodada.id_jogador_vencedor`, `rodada.status`, `partida_jogador.pontuacao`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-008, RNF-001, RNF-005

**Observações:**
A pontuação deve ser atualizada e exibida em tempo real ao final de cada rodada.

## RN-009 — Pedidos e Aumentos de Truco na Rodada
**Título:**
Escalonamento de pontuação em disputa por meio de pedidos de truco.

**Descrição:**
Solicitação, aceitação, aumento ou recusa de pedidos de truco para elevar os pontos em disputa na rodada atual.

**Origem:**
Mapa de Usuários e Objetivos (HU-16, HU-17), Mapa de Fluxos (FL-05), Mapa de Dados (`pedido_truco`, `rodada`) e decisões de modelagem.

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada quando um jogador solicita truco ou responde a um pedido de truco pendente durante uma rodada em andamento.

**Regra:**
Cada rodada inicia valendo 1 ponto (`rodada.valor_pontos = 1`). Durante a rodada, um jogador pode criar um `pedido_truco` com `status = pendente`, propondo o próximo valor na progressão do Truco Paulista: **3 (truco) → 6 → 9 → 12**. O adversário deve escolher uma das três ações:
- **Aceitar:** o pedido passa para `status = aceito`, `rodada.valor_pontos` é atualizado para `valor_proposto` e a disputa de cartas continua;
- **Aumentar:** o pedido atual passa para `status = aumentado`, `rodada.valor_pontos` assume o valor do pedido anterior que foi superado e um novo `pedido_truco` (`status = pendente`) é criado com o próximo valor da progressão, invertendo a obrigação de resposta;
- **Recusar:** o pedido passa para `status = recusado`, a rodada é encerrada imediatamente (`rodada.status = finalizada`) e o solicitante vence a rodada recebendo o `rodada.valor_pontos` vigente antes do pedido recusado.

**Exceções:**
Não é permitido propor valor superior a 12 pontos. No MVP não se aplica a regra especial de "Mão de 11".

**Dados envolvidos:**
`pedido_truco.id_pedido_truco`, `pedido_truco.id_rodada`, `pedido_truco.id_jogador_solicitante`, `pedido_truco.valor_proposto`, `pedido_truco.status`, `rodada.valor_pontos`, `rodada.status`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-007, RNF-001, RNF-003

**Observações:**
O registro em `pedido_truco` mantém a sequência completa dos aumentos da rodada e impede que o mesmo jogador aumente consecutivamente sem resposta do adversário.

## RN-010 — Condição de Vitória e Encerramento da Partida
**Título:**
Vitória ao atingir 12 pontos e exibição do resultado final.

**Descrição:**
Determina o critério normal de término da partida e a apresentação do vencedor aos participantes.

**Origem:**
Mapa de Usuários e Objetivos (Objetivo Principal, HU-19, HU-20, HU-21), Mapa de Fluxos (FL-06) e Mapa de Dados (`partida`, `partida_jogador`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada ao término de cada rodada, após a atualização da pontuação dos jogadores em `partida_jogador.pontuacao`.

**Regra:**
Assim que um dos jogadores atingir ou ultrapassar **12 pontos**, o sistema deve encerrar a partida imediatamente, definindo `partida.status = finalizada`, `partida.id_jogador_vencedor` com o jogador vencedor e `partida.motivo_encerramento = pontuacao_atingida`. Em seguida, deve apresentar o resultado final e o vencedor aos jogadores, oferecendo a opção de retornar ao menu principal.

**Exceções:**
A partida também pode ser encerrada antes de qualquer jogador atingir 12 pontos em caso de desconexão definitiva de um ou ambos os participantes (conforme RN-011).

**Dados envolvidos:**
`partida_jogador.pontuacao`, `partida.status`, `partida.id_jogador_vencedor`, `partida.motivo_encerramento`.

**Prioridade:**
Crítica

**Status:**
Aprovado

**Requisitos relacionados:**
RF-008, RF-009, RNF-005

**Observações:**
No MVP não há funcionalidade de compartilhamento de captura de tela do resultado (HU-21/V2).

## RN-011 — Pausa, Reconexão e Desistência por Desconexão em Partida
**Título:**
Preservação de estado por 1 minuto e tratamento de abandono durante a partida.

**Descrição:**
Define o comportamento do sistema quando um ou ambos os jogadores perdem a conexão durante uma partida em andamento.

**Origem:**
Mapa de Fluxos (FL-05 e Seção 5 — Desconexão de jogadores) e Mapa de Dados (`partida`, `jogador`).

**Stakeholders envolvidos:**
Jogadores e desenvolvedor.

**Condição:**
Aplicada quando o sistema detecta a perda de conexão de pelo menos um participante durante uma partida com `status = em_andamento`.

**Regra:**
1. Ao detectar desconexão de um jogador, o sistema deve alterar `partida.status` para `pausada`, preservando o estado exato da partida (pontuação, rodada, disputas, cartas e pedidos de truco), e iniciar contagem de até **1 minuto** a partir de `jogador.desconectado_em`;
2. Se o jogador reconectar dentro de 1 minuto, a partida retorna para `status = em_andamento` exatamente do ponto onde foi pausada;
3. Se o jogador não retornar após 1 minuto, a partida é encerrada (`partida.status = finalizada`), declarando o participante conectado como `partida.id_jogador_vencedor` com `motivo_encerramento = desistencia_desconexao`;
4. Se ambos os jogadores perderem a conexão e nenhum retornar dentro de 1 minuto, a partida é encerrada sem vencedor (`partida.id_jogador_vencedor = null` e `motivo_encerramento = ambos_desconectados`).

**Exceções:**
Caso a desconexão ocorra antes do início efetivo da partida (durante a preparação em FL-04), após 60 segundos sem retorno a partida é cancelada sem vencedor (`partida.status = cancelada` e `motivo_encerramento = cancelada_antes_inicio`).

**Dados envolvidos:**
`jogador.status_conexao`, `jogador.desconectado_em`, `partida.status`, `partida.id_jogador_vencedor`, `partida.motivo_encerramento`.

**Prioridade:**
Alta

**Status:**
Aprovado

**Requisitos relacionados:**
RF-010, RNF-002

**Observações:**
Esta regra é o principal motivo de persistência temporária do estado da partida no banco de dados durante o jogo.

## RN-012 — Limpeza dos Dados Operacionais Após o Término da Partida
**Título:**
Remoção dos registros da sala e da partida após encerramento.

**Descrição:**
Dados gerados durante uma sala e sua partida não são mantidos para histórico após a conclusão do jogo.

**Origem:**
Decisões de modelagem do projeto e Mapa de Dados.

**Stakeholders envolvidos:**
Desenvolvedor.

**Condição:**
Aplicada após o encerramento definitivo de uma partida (`finalizada` ou `cancelada`) ou de uma sala (`encerrada`).

**Regra:**
Após o término da partida, quando uma sala se encontrar `encerrada` , o sistema deve remover do banco de dados os registros da `sala` e da `partida`, bem como todos os registros dependentes (`sala_jogador`, `partida_jogador`, `rodada`, `pedido_truco`, `carta_rodada`, `disputa` e `jogada`).

**Exceções:**
A tabela `carta` (catálogo fixo das 40 cartas do baralho de Truco Paulista) nunca deve ser removida. Os registros de `jogador` de participantes que retornaram ao menu principal e permanecem online também são mantidos até sua desconexão (conforme RN-002).

**Dados envolvidos:**
`sala`, `sala_jogador`, `partida`, `partida_jogador`, `rodada`, `pedido_truco`, `carta_rodada`, `disputa`, `jogada`.

**Prioridade:**
Média

**Status:**
Aprovado

**Requisitos relacionados:**
RF-009, RF-011, RNF-004

**Observações:**
-