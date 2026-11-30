# Requisitos - MVP do Truco Paulista

# 1. Requisitos Funcionais

## RF-001 — Identificação do Jogador e Acesso ao Menu Principal
**Título:**
Identificação temporária do jogador na plataforma.

**Descrição:**
O sistema deve registrar a identificação do jogador e liberar o acesso ao menu principal quando o nome informado for válido e não estiver em uso por outro jogador ativo, conforme a RN-001.

**Objetivo:**
Permitir que o jogador se identifique de forma rápida e única durante a sessão para participar de partidas sem necessidade de criar conta.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador.

**Pré-condições:**
A plataforma deve estar disponível e acessível ao jogador.

**Entradas:**
Nome de identificação informado pelo jogador (`jogador.nome`).

**Processamento esperado:**
Validar se o nome informado atende às regras de formato (não vazio/inválido) e verificar na base de dados se já existe outro jogador ativo com o mesmo nome. Caso esteja disponível, persistir o registro em `jogador` com `status_conexao = online`.

**Saídas/Resultados:**
Confirmação da identificação do jogador e exibição do menu principal com as opções disponíveis (criar sala e ingressar em sala).

**Pós-condições:**
O jogador encontra-se registrado na tabela `jogador` com `status_conexao = online` e posicionado no menu principal.

**Fluxos alternativos/exceções:**
- Nome vazio, inválido ou já utilizado por outro jogador ativo: o sistema exibe mensagem de erro e solicita que o jogador informe outro nome.

**Regras de negócio relacionadas:**
RN-001

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- O jogador deve conseguir acessar o menu principal ao informar um nome válido e disponível.
- O sistema deve impedir o acesso caso o nome já esteja sendo utilizado por outro jogador online.
- O registro do jogador deve ser criado com `status_conexao = online`.

**Casos de uso relacionados:**
UC-01

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-002 — Criação de Sala e Geração de Código de Acesso
**Título:**
Criação de sala privada com código de convite.

**Descrição:**
O sistema deve criar uma sala privada com código de acesso único quando um jogador identificado selecionar a opção de criar sala, mantendo-a em espera até o ingresso do segundo participante ou seu cancelamento, conforme RN-003 e RN-004.

**Objetivo:**
Permitir que um jogador crie uma sala particular e compartilhe o código para convidar outro participante a jogar.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador (criador da sala).

**Pré-condições:**
O jogador deve estar identificado (`status_conexao = online`) e no menu principal.

**Entradas:**
Comando de criação de sala (e, opcionalmente, comando de cancelamento/encerramento da sala em espera).

**Processamento esperado:**
Gerar um `codigo_acesso` único, criar o registro em `sala` com `status = aguardando` e `id_jogador_criador` preenchido, e vincular o jogador criador em `sala_jogador`.

**Saídas/Resultados:**
Exibição da tela de sala em espera contendo o `codigo_acesso` gerado e o status de aguardando o segundo jogador.

**Pós-condições:**
Sala criada e disponível para receber um segundo participante por meio do código de acesso.

**Fluxos alternativos/exceções:**
- Cancelamento pelo criador: caso o criador selecione "Encerrar sala" antes do ingresso de outro jogador, a sala passa para `status = encerrada`, o código é invalidado e o jogador retorna ao menu principal.
- Desconexão do criador durante a espera: aplica-se o prazo de reconexão de 1 minuto (RF-010 / RN-004).

**Regras de negócio relacionadas:**
RN-003, RN-004

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- Ao clicar em criar sala, um código de acesso único deve ser gerado e exibido ao criador.
- A sala deve permanecer com `status = aguardando` enquanto possuir apenas 1 jogador.
- O criador deve conseguir cancelar a espera e encerrar a sala antes da entrada do segundo jogador.

**Casos de uso relacionados:**
UC-03, UC-04, UC-05

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-003 — Ingresso em Sala por Código de Acesso
**Título:**
Entrada em sala existente via código de acesso.

**Descrição:**
O sistema deve vincular um segundo jogador a uma sala disponível quando ele informar um código de acesso válido, notificando ambos os participantes sobre a lotação completa da sala, conforme a RN-003.

**Objetivo:**
Permitir que um jogador entre em uma sala criada por outra pessoa utilizando o código compartilhado.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador (convidado).

**Pré-condições:**
O jogador deve estar identificado no menu principal e possuir um código de acesso de uma sala ativa.

**Entradas:**
Código de acesso informado pelo jogador (`sala.codigo_acesso`).

**Processamento esperado:**
Consultar a tabela `sala` pelo código informado, validar se a sala existe, se está com `status = aguardando` e se possui menos de 2 jogadores em `sala_jogador`. Sendo válida, inserir o jogador em `sala_jogador` e atualizar `sala.status = pronta`.

**Saídas/Resultados:**
Confirmação de ingresso na sala e notificação em tempo real para ambos os participantes de que a sala está completa e pronta para iniciar.

**Pós-condições:**
Dois jogadores vinculados em `sala_jogador` e sala com `status = pronta`.

**Fluxos alternativos/exceções:**
- Código inexistente ou sala encerrada: exibir mensagem "Sala não encontrada" e permitir nova tentativa.
- Sala já com 2 jogadores: exibir mensagem "Sala cheia" e impedir o ingresso.

**Regras de negócio relacionadas:**
RN-003

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- O jogador deve ingressar na sala ao digitar um código válido de uma sala com apenas 1 participante.
- O criador da sala deve visualizar imediatamente a entrada do segundo jogador.
- O sistema deve bloquear a entrada de um terceiro jogador na mesma sala.

**Casos de uso relacionados:**
UC-02, UC-04

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-004 — Preparação da Partida e Distribuição de Cartas
**Título:**
Início automático da partida e configuração inicial da rodada.

**Descrição:**
O sistema deve criar a partida, embaralhar o baralho de 40 cartas, distribuir 3 cartas para cada participante, virar a carta _vira_ e definir o primeiro jogador da vez quando os dois participantes forem confirmados na sala, conforme RN-005 e RN-006.

**Objetivo:**
Automatizar a preparação da partida e das rodadas, eliminando o tempo manual de embaralhar, cortar e distribuir cartas.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Sistema (acionado pela confirmação dos dois jogadores na sala).

**Pré-condições:**
Sala com `status = pronta`, dois jogadores conectados e nenhuma partida previamente criada para aquela sala.

**Entradas:**
Identificador da sala (`sala.id_sala`), identificadores dos 2 jogadores e catálogo fixo de 40 cartas (`carta`).

**Processamento esperado:**
1. Criar registro em `partida` (relação 1:1 com `sala`) com `status = preparando` e criar os registros dos 2 jogadores em `partida_jogador` com `pontuacao = 0`.
2. Embaralhar as 40 cartas do catálogo `carta`.
3. Criar a primeira `rodada` com `numero_rodada = 1`, `valor_pontos = 1`, `status = em_andamento`, `id_carta_vira` sorteada e `id_jogador_vez` definido.
4. Distribuir 3 cartas distintas para cada jogador na tabela `carta_rodada` com `jogada = false` (sem repetição entre os jogadores e a carta _vira_).
5. Atualizar `sala.status = em_partida` e `partida.status = em_andamento`.

**Saídas/Resultados:**
Exibição da tela de partida iniciada, apresentando a cada jogador apenas suas 3 cartas, a carta _vira_, o placar zerado e quem inicia jogando.

**Pós-condições:**
Partida em andamento, primeira rodada criada e cartas distribuídas prontas para a primeira jogada.

**Fluxos alternativos/exceções:**
- Desconexão de um jogador durante a preparação: aguardar até 60 segundos; caso não retorne, cancelar a partida (`partida.status = cancelada` e `motivo_encerramento = cancelada_antes_inicio`).
- Falha técnica durante a preparação: interromper o início e notificar os participantes.

**Regras de negócio relacionadas:**
RN-005, RN-006

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- Cada jogador deve receber exatamente 3 cartas distintas entre si e distintas da carta _vira_.
- A carta _vira_ deve ser exibida para ambos os jogadores.
- O placar inicial deve ser 0 a 0 e o valor inicial da rodada deve ser 1 ponto.
- Não deve ser possível criar mais de uma partida para a mesma sala.

**Casos de uso relacionados:**
UC-04, UC-11

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-005 — Exibição do Estado da Partida e Controle de Turno
**Título:**
Visualização em tempo real das informações da partida.

**Descrição:**
O sistema deve exibir e atualizar continuamente as informações da partida e indicar o jogador da vez enquanto a partida estiver em andamento, conforme RN-006 e RN-007.

**Objetivo:**
Permitir que ambos os jogadores acompanhem o andamento da rodada, saibam quando podem agir e visualizem o placar atualizado.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador.

**Pré-condições:**
Partida com `status = em_andamento` (ou `pausada`).

**Entradas:**
Estado atual das tabelas `partida`, `partida_jogador`, `rodada`, `carta_rodada`, `disputa`, `jogada` e `pedido_truco`.

**Processamento esperado:**
Consultar e sincronizar o estado da partida para cada participante, filtrando as cartas de `carta_rodada` para que cada jogador visualize apenas as suas próprias cartas não jogadas, enquanto exibe publicamente a carta _vira_, as cartas já jogadas na mesa, o resultado das disputas, o valor da rodada, eventual pedido de truco pendente, o indicador de turno (`rodada.id_jogador_vez`) e a pontuação dos dois jogadores.

**Saídas/Resultados:**
Interface da partida atualizada em tempo real para ambos os participantes.

**Pós-condições:**
Ambos os jogadores visualizam o estado consistente e atualizado da partida.

**Fluxos alternativos/exceções:**
- Partida pausada por desconexão: exibir aviso de pausa e contagem regressiva de 1 minuto para reconexão do adversário.

**Regras de negócio relacionadas:**
RN-006, RN-007, RN-008

**Prioridade:**
Alta

**Status:**
Proposto

**Critérios de aceite:**
- O jogador deve visualizar claramente de quem é a vez de jogar.
- O jogador nunca deve visualizar as cartas ainda não jogadas da mão do adversário.
- O placar, o valor da rodada e as cartas na mesa devem ser atualizados imediatamente após cada evento.

**Casos de uso relacionados:**
UC-06, UC-09, UC-11

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-006 — Realização e Validação de Jogada de Carta
**Título:**
Seleção e lançamento de carta na mesa.

**Descrição:**
O sistema deve registrar e exibir a carta jogada na mesa quando o jogador da vez selecionar uma carta disponível de sua mão e não houver pedido de truco pendente, conforme a RN-007.

**Objetivo:**
Permitir que os jogadores executem suas jogadas de forma segura e ordenada durante as disputas da rodada.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador (da vez).

**Pré-condições:**
Partida e rodada com `status = em_andamento`, nenhum `pedido_truco` com `status = pendente` e turno pertencente ao jogador solicitante.

**Entradas:**
Identificador da carta da mão selecionada (`carta_rodada.id_carta_rodada`) e identificador do jogador.

**Processamento esperado:**
Validar que é a vez do jogador (`rodada.id_jogador_vez`), que a carta pertence a ele na rodada atual e que `carta_rodada.jogada = false`. Criar o registro em `jogada` vinculado à `disputa` corrente (com `ordem_jogada` = 1 ou 2), atualizar `carta_rodada.jogada = true` e passar a vez ao adversário (se `ordem_jogada = 1`) ou acionar a apuração da disputa (se `ordem_jogada = 2`).

**Saídas/Resultados:**
Carta removida da mão disponível do jogador e exibida aberta na mesa para ambos os participantes.

**Pós-condições:**
Jogada persistida em `jogada`, carta marcada como utilizada em `carta_rodada` e turno atualizado.

**Fluxos alternativos/exceções:**
- Tentativa de jogar fora da vez: o sistema bloqueia a ação e mantém o estado atual.
- Tentativa de jogar com pedido de truco pendente: o sistema bloqueia a ação até que o pedido seja respondido.
- Tentativa de jogar carta já utilizada: o sistema rejeita a ação.

**Regras de negócio relacionadas:**
RN-007

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- Apenas o jogador da vez deve conseguir jogar uma carta.
- A mesma carta não pode ser jogada mais de uma vez na mesma rodada.
- A carta jogada deve ficar imediatamente visível para o adversário.
- Não deve existir opção de jogar carta coberta no MVP.

**Casos de uso relacionados:**
UC-06

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-007 — Solicitação e Resposta a Pedidos de Truco
**Título:**
Gestão de pedidos e aumentos de truco na rodada.

**Descrição:**
O sistema deve registrar pedidos de truco e processar as respostas de aceitação, aumento ou recusa do adversário durante uma rodada em andamento, atualizando a pontuação em disputa conforme a RN-009.

**Objetivo:**
Permitir a mecânica de aposta característica do Truco Paulista (truco, seis, nove e doze) para aumentar os pontos disputados na rodada.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Jogador.

**Pré-condições:**
Partida e rodada com `status = em_andamento` e valor da rodada inferior a 12 pontos.

**Entradas:**
Ação de solicitar truco ou ação de resposta ao pedido pendente (`aceitar`, `aumentar` ou `recusar`).

**Processamento esperado:**
- Ao solicitar truco: criar registro em `pedido_truco` com `id_jogador_solicitante`, `valor_proposto` no próximo nível (3, 6, 9 ou 12) e `status = pendente`, notificando o adversário.
- Ao aceitar: atualizar `pedido_truco.status = aceito` e `rodada.valor_pontos = valor_proposto`, retomando a disputa de cartas.
- Ao aumentar: atualizar o pedido anterior para `status = aumentado`, atualizar `rodada.valor_pontos` para o valor superado e criar um novo `pedido_truco` (`status = pendente`) com o próximo nível da progressão, transferindo a decisão ao outro jogador.
- Ao recusar: atualizar `pedido_truco.status = recusado`, encerrar a rodada imediatamente (`rodada.status = finalizada`) e atribuir `rodada.valor_pontos` (valor vigente antes do pedido) ao solicitante.
    

**Saídas/Resultados:**
Notificação do pedido ou da resposta aos jogadores, atualização do valor em disputa na interface ou encerramento imediato da rodada com atualização do placar.

**Pós-condições:**
Pedido registrado/atualizado em `pedido_truco` e estado da rodada e pontuação coerentes com a decisão.

**Fluxos alternativos/exceções:**
- Tentativa de aumentar além de 12 pontos: opção indisponível/bloqueada pelo sistema.
- Tentativa de pedir truco novamente pelo mesmo jogador antes de resposta ou aumento adversário: ação bloqueada.

**Regras de negócio relacionadas:**
RN-009

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- O sistema deve respeitar estritamente a progressão de valores: 1 → 3 → 6 → 9 → 12.
- Ao aceitar, a rodada deve continuar valendo o novo valor proposto.
- Ao recusar, a rodada deve terminar imediatamente somando ao solicitante o valor vigente anterior ao pedido recusado.
- Ao aumentar, o pedido anterior deve ficar com status `aumentado` e um novo pedido pendente deve ser criado para o outro jogador responder.

**Casos de uso relacionados:**
UC-07, UC-08

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-008 — Apuração das Disputas, Rodadas e Atualização da Pontuação
**Título:**
Cálculo de vencedor das disputas, da rodada e atualização do placar.

**Descrição:**
O sistema deve comparar as duas cartas jogadas ao término de cada disputa, determinar o vencedor da rodada quando a condição de término for atingida e atualizar a pontuação dos jogadores em tempo real, conforme a RN-008.

**Objetivo:**
Automatizar a avaliação das cartas conforme a hierarquia do Truco Paulista e manter o placar sempre correto e transparente.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Sistema (acionado após a segunda jogada de uma disputa).

**Pré-condições:**
Existência de duas jogadas registradas na `disputa` atual de uma rodada em andamento.

**Entradas:**
As duas cartas jogadas na `disputa`, a carta _vira_ da `rodada` (`rodada.id_carta_vira`) e o histórico das disputas anteriores da mesma rodada.

**Processamento esperado:**
1. Determinar a força de cada carta segundo a regra do Truco Paulista (manilhas definidas pela carta imediatamente superior à _vira_, ordenadas por naipe: Paus > Copas > Espadas > Ouros; demais cartas na ordem 3 > 2 > A > K > J > Q > 7 > 6 > 5 > 4).
2. Registrar `disputa.id_jogador_vencedor` ou `disputa.empate = true`.
3. Verificar se a condição de término da rodada (melhor de 3 disputas) foi atingida.
4. Caso a rodada continue, criar a próxima `disputa` (`numero_disputa` seguinte) e definir `rodada.id_jogador_vez`.
5. Caso a rodada termine, definir `rodada.id_jogador_vencedor`, `rodada.status = finalizada` e somar `rodada.valor_pontos` ao `partida_jogador.pontuacao` do vencedor.
6. Se nenhum jogador atingiu 12 pontos, iniciar automaticamente a próxima rodada (nova distribuição de cartas conforme RF-004).

**Saídas/Resultados:**
Exibição do resultado da disputa (vencedor ou empate), atualização imediata do placar ao fim da rodada e transição para a próxima disputa ou próxima rodada.

**Pós-condições:**
Disputa (e, se aplicável, rodada) finalizada com resultado registrado e `partida_jogador.pontuacao` atualizado.

**Fluxos alternativos/exceções:**
- Empate em disputa: registrar `disputa.empate = true` e `disputa.id_jogador_vencedor = null`, aplicando os critérios de desempate da melhor de 3 do Truco Paulista.
- Pontuação igual ou superior a 12 pontos: acionar imediatamente o encerramento da partida (RF-009).

**Regras de negócio relacionadas:**
RN-008, RN-010

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- O sistema deve identificar corretamente manilhas e hierarquia de naipes a partir da carta _vira_.
- Os jogadores devem visualizar o resultado de cada disputa de duas cartas.
- Ao finalizar a rodada, o placar deve ser atualizado imediatamente somando `rodada.valor_pontos` ao vencedor.

**Casos de uso relacionados:**
UC-06, UC-09

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-009 — Encerramento da Partida e Retorno ao Menu Principal
**Título:**
Finalização da partida, exibição do vencedor e retorno ao menu.

**Descrição:**
O sistema deve encerrar a partida quando um jogador atingir 12 pontos ou ocorrer encerramento por desconexão, apresentar o resultado final aos participantes e disponibilizar o retorno ao menu principal, conforme RN-005 e RN-010.

**Objetivo:**
Concluir formalmente a partida, informar claramente o vencedor e permitir que o jogador inicie ou ingresse em uma nova sala pelo menu principal.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Sistema (no encerramento) e Jogador (ao retornar ao menu).

**Pré-condições:**
Um jogador atingiu ou ultrapassou 12 pontos em `partida_jogador.pontuacao` ou houve timeout de desconexão durante a partida.

**Entradas:**
Pontuação final dos participantes, motivo do encerramento e comando do jogador para voltar ao menu principal.

**Processamento esperado:**
Atualizar `partida.status = finalizada`, preencher `partida.id_jogador_vencedor` (ou nulo se ambos desconectaram) e `partida.motivo_encerramento`, atualizar `sala.status = encerrada` e exibir a tela de resultado final com botão para retornar ao menu principal.

**Saídas/Resultados:**
Tela de encerramento contendo o nome do vencedor (quando houver), a pontuação final e a opção de voltar ao menu principal.

**Pós-condições:**
Partida e sala encerradas; jogadores redirecionados ao menu principal ao selecionarem a opção de retorno.

**Fluxos alternativos/exceções:**
- Encerramento por desistência/desconexão do adversário: exibir ao jogador conectado que ele venceu por desistência do adversário.
- Desconexão de ambos os jogadores: encerrar a partida sem vencedor (`id_jogador_vencedor = null`).

**Regras de negócio relacionadas:**
RN-005, RN-010, RN-012

**Prioridade:**
Crítica

**Status:**
Proposto

**Critérios de aceite:**
- A partida deve ser encerrada imediatamente assim que um jogador alcançar 12 pontos.
- O resultado final e o vencedor devem ser exibidos corretamente na tela.
- Não deve haver opção de revanche nem de compartilhamento de captura de tela no MVP.
- O jogador deve conseguir retornar ao menu principal mantendo sua identificação ativa.

**Casos de uso relacionados:**
UC-10, UC-13

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-010 — Controle de Desconexão, Pausa e Reconexão
**Título:**
Detecção de queda de conexão, pausa de 1 minuto e retomada.

**Descrição:**
O sistema deve detectar a perda de conexão de qualquer jogador, pausar a partida preservando seu estado atual por até 1 minuto e retomar ou encerrar a sala/partida conforme o retorno do participante, atendendo às RN-002, RN-004 e RN-011.

**Objetivo:**
Evitar que quedas momentâneas de internet interrompam definitivamente a partida, ao mesmo tempo em que impede que salas ou partidas fiquem travadas indefinidamente.

**Stakeholders:**
Jogadores e desenvolvedor.

**Ator principal:**
Sistema (monitoramento de conexão) e Jogador (ao reconectar).

**Pré-condições:**
Jogador identificado na plataforma (em sala em espera, preparação de partida ou partida em andamento).

**Entradas:**
Evento de perda de conexão ou evento de reconexão do jogador e carimbo de tempo (`jogador.desconectado_em`).

**Processamento esperado:**
1. Ao detectar desconexão: atualizar `jogador.status_conexao = desconectado` e gravar `jogador.desconectado_em`.
2. Se estiver em partida em andamento: alterar `partida.status = pausada` preservando integralmente o estado no banco e iniciar contagem de 1 minuto.
3. Se o jogador reconectar dentro de 1 minuto: restaurar `jogador.status_conexao = online`, limpar `desconectado_em` e retomar `partida.status = em_andamento` do ponto exato em que parou.
4. Se exceder 1 minuto sem reconexão:
    - Em sala em espera sem nenhum conectado: encerrar sala (`sala.status = encerrada`) e invalidar código.
    - Em preparação da partida: cancelar partida (`partida.status = cancelada`, `motivo_encerramento = cancelada_antes_inicio`).
    - Em partida com 1 conectado: encerrar partida declarando o jogador conectado como vencedor (`motivo_encerramento = desistencia_desconexao`).
    - Em partida com ambos desconectados: encerrar partida sem vencedor (`motivo_encerramento = ambos_desconectados`).

**Saídas/Resultados:**
Notificação de pausa/reconexão aos participantes conectados ou encerramento automático da sala/partida após o limite de 1 minuto.

**Pós-condições:**
Partida retomada com estado intacto ou sala/partida devidamente encerrada.
**Fluxos alternativos/exceções:**
- Se durante a espera em sala apenas 1 jogador desconectar e o outro permanecer conectado, a sala permanece ativa aguardando novo participante.

**Regras de negócio relacionadas:**
RN-002, RN-004, RN-011

**Prioridade:**
Alta

**Status:**
Proposto

**Critérios de aceite:**
- A queda de conexão de um jogador durante a partida deve pausar o jogo imediatamente e preservar cartas, turno e pontuação.
- O jogador que reconectar em até 60 segundos deve voltar exatamente ao ponto em que a partida parou.
- Após 60 segundos sem retorno durante uma partida, o adversário conectado deve ser declarado vencedor por desistência.
- Após 60 segundos sem nenhum participante conectado em uma sala, o código de acesso deve ser invalidado.

**Casos de uso relacionados:**
UC-04, UC-11, UC-12

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

## RF-011 — Limpeza de Dados Operacionais Após Encerramento
**Título:**
Remoção de registros temporários de jogadores, salas e partidas encerradas.

**Descrição:**
O sistema deve excluir do banco de dados os registros de jogadores desconectados definitivamente e os dados operacionais de salas e partidas encerradas após o término do fluxo de exibição de resultados, preservando o catálogo de cartas, conforme RN-002 e RN-012.

**Objetivo:**
Manter o banco de dados enxuto no MVP, liberar nomes de jogadores desconectados para reutilização e evitar acúmulo de dados transacionais sem histórico.

**Stakeholders:**
Desenvolvedor.

**Ator principal:**
Sistema.

**Pré-condições:**
Jogador desconectado definitivamente (após prazo de 1 minuto ou saída explícita) ou sala/partida com status `encerrada`, `finalizada` ou `cancelada`.

**Entradas:**
Eventos de expiração de reconexão, saída da plataforma ou conclusão da visualização do resultado final pelos jogadores.

**Processamento esperado:**
Remover da base de dados os registros de `jogada`, `disputa`, `carta_rodada`, `pedido_truco`, `rodada`, `partida_jogador`, `partida`, `sala_jogador` e `sala` vinculados ao jogo encerrado, e remover da tabela `jogador` os usuários desconectados definitivamente.

**Saídas/Resultados:**
Base de dados limpa de registros encerrados e nomes de jogadores desconectados novamente disponíveis.

**Pós-condições:**
Somente jogadores ativos, salas/partidas em curso e o catálogo fixo da tabela `carta` permanecem persistidos.

**Fluxos alternativos/exceções:**
- Jogadores que retornaram ao menu principal e permanecem online não devem ter seu registro excluído da tabela `jogador`.
- A tabela `carta` nunca deve ser alterada ou excluída.

**Regras de negócio relacionadas:**
RN-002, RN-012

**Prioridade:**
Média

**Status:**
Proposto

**Critérios de aceite:**
- Após o encerramento e saída dos jogadores da tela de resultado, nenhum registro da sala ou partida encerrada deve permanecer no banco.
- Após desconexão definitiva de um jogador, outro usuário deve conseguir acessar a plataforma utilizando o mesmo nome.
- As 40 cartas da tabela `carta` devem permanecer intactas após qualquer rotina de limpeza.

**Casos de uso relacionados:**
UC-10, UC-12, UC-13

**Tarefas relacionadas:**
A definir

**Casos de teste relacionados:**
A definir

# 2. Requisitos Não Funcionais

## RNF-001 — Tempo de Resposta e Sincronização em Tempo Real
**Categoria:**
Desempenho

**Descrição:**
O sistema deve propagar ações de jogada, pedidos de truco, resultados de disputas e atualizações de placar em tempo real entre os dois participantes da partida.

**Justificativa:**
O Truco Paulista é um jogo dinâmico; atrasos perceptíveis prejudicam a experiência de jogo e comprometem a métrica de sucesso do negócio de concluir uma partida em até 10 minutos.

**Métrica/Critério mensurável:**
O tempo entre a confirmação de uma jogada ou pedido de truco por um jogador e sua exibição na tela do adversário deve ser inferior a 500 ms em condições normais de rede, e a distribuição de cartas entre rodadas deve ocorrer em menos de 1 segundo.

**Escopo:**
Funcionalidades de sala e partida em andamento (RF-003 a RF-008).

**Prioridade:**
Alta

**Status:**
Proposto

**Requisitos relacionados:**
RF-003, RF-005, RF-006, RF-007, RF-008

**Casos de teste relacionados:**
A definir

## RNF-002 — Tolerância a Desconexões e Preservação de Estado
**Categoria:**
Confiabilidade

**Descrição:**
O sistema deve preservar integralmente o estado da partida no banco de dados durante interrupções de rede, garantindo retomada sem perda de cartas, turno, apostas ou pontuação dentro da janela de 1 minuto.

**Justificativa:**
Quedas breves de conexão são comuns em redes universitárias e móveis; a preservação do estado garante justiça esportiva e evita frustração dos jogadores.

**Métrica/Critério mensurável:**
100% das partidas pausadas cujo jogador reconecte em até 60 segundos devem ser retomadas com todos os dados (`rodada`, `disputa`, `carta_rodada`, `pedido_truco` e `partida_jogador.pontuacao`) idênticos ao instante anterior à queda.

**Escopo:**
Gestão de salas, preparação e execução de partidas.

**Prioridade:**
Alta

**Status:**
Proposto

**Requisitos relacionados:**
RF-002, RF-004, RF-010

**Casos de teste relacionados:**
A definir

## RNF-003 — Sigilo das Cartas e Validação de Regras no Servidor
**Categoria:**
Segurança

**Descrição:**
O sistema deve executar todas as validações de turno, distribuição de cartas, pedidos de truco e cálculo de pontuação no servidor, enviando a cada cliente exclusivamente as suas próprias cartas não jogadas.

**Justificativa:**
Impede trapaças comuns em jogos online (como inspecionar tráfego de rede para descobrir as cartas do adversário ou forjar jogadas fora da vez).

**Métrica/Critério mensurável:**
Nenhuma requisição ou mensagem recebida pelo cliente de um jogador pode conter os identificadores, valores ou naipes das cartas ainda não jogadas da mão do adversário; 100% das tentativas de jogada fora da vez enviadas diretamente à API/servidor devem ser rejeitadas.

**Escopo:**
Preparação da partida, exibição do estado, jogadas e pedidos de truco.

**Prioridade:**
Crítica

**Status:**
Proposto

**Requisitos relacionados:**
RF-004, RF-005, RF-006, RF-007

**Casos de teste relacionados:**
A definir

## RNF-004 — Integridade da Base
**Categoria:**
Confiabilidade

**Descrição:**
O sistema deve garantir no banco de dados as restrições de unicidade e integridade definidas no Mapa de Dados e executar a remoção consistente dos dados temporários após o encerramento de sessões e partidas.

**Justificativa:**
Assegura que não ocorram nomes duplicados entre jogadores ativos, códigos de sala repetidos, múltiplas partidas na mesma sala ou registros órfãos no banco de dados.

**Métrica/Critério mensurável:**
0 violações de unicidade (`jogador.nome`, `sala.codigo_acesso`, `partida.id_sala`, `jogada.id_carta_rodada`) e 0 registros órfãos remanescentes após o encerramento de salas/partidas e desconexão definitiva dos jogadores.

**Escopo:**
Camada de persistência e banco de dados de todo o sistema.

**Prioridade:**
Alta

**Status:**
Proposto

**Requisitos relacionados:**
RF-001, RF-002, RF-003, RF-004, RF-009, RF-011

**Casos de teste relacionados:**
A definir

## RNF-005 — Usabilidade e Clareza da Interface do Jogo
**Categoria:**
Usabilidade

**Descrição:**
O sistema deve apresentar uma interface intuitiva e direta que permita identificar facilmente o turno atual, as cartas disponíveis, o resultado de cada disputa, os pedidos de truco e o placar sem necessidade de instruções externas.

**Justificativa:**
O público-alvo busca facilidade e praticidade para iniciar e concluir partidas rápidas (em até 10 minutos) com amigos ou desconhecidos.

**Métrica/Critério mensurável:**
Um novo usuário deve conseguir informar seu nome, criar ou ingressar em uma sala e realizar sua primeira jogada em até 2 minutos sem auxílio externo, com feedback visual imediato de turno e pontuação.

**Escopo:**
Todo o sistema (menu principal, sala de espera e tela de partida).

**Prioridade:**
Alta

**Status:**
Proposto

**Requisitos relacionados:**
RF-001, RF-002, RF-003, RF-005, RF-008, RF-009

**Casos de teste relacionados:**
A definir

## RNF-006 — Compatibilidade com Navegadores Web
**Categoria:**
Compatibilidade

**Descrição:**
O sistema deve funcionar corretamente nos principais navegadores web modernos em dispositivos desktop e móveis sem necessidade de instalação de plugins ou aplicativos adicionais.

**Justificativa:**
Garante praticidade de acesso para universitários e jogadores casuais que desejam jogar rapidamente apenas compartilhando um código de sala.

**Métrica/Critério mensurável:**
Todas as funcionalidades do MVP devem operar sem falhas de layout ou de comunicação em tempo real nas duas últimas versões estáveis de Google Chrome, Mozilla Firefox, Microsoft Edge e Safari.

**Escopo:**
Todo o sistema.

**Prioridade:**
Média

**Status:**
Proposto

**Requisitos relacionados:**
RF-001, RF-002, RF-003, RF-005, RF-006, RF-007, RF-009

**Casos de teste relacionados:**
A definir