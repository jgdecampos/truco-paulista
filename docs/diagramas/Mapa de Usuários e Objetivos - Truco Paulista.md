# Mapa de Usuários e Objetivos - MVP do Truco Paulista

## 1. Visão Geral do Sistema
* **Nome do Sistema:** Jogo de cartas Truco Paulista
* **Objetivo de Negócio:** Criar partidas de truco paulista online entre 2 jogadores
* **Público-Alvo Principal:** Pessoas que gostam de truco, principalmente universitários

---

## 2. Perfis de Usuários e Objetivos

### Usuário 1: Jogador
* **Descrição:** Usa o sistema quando quer facilidade e praticidade para jogar uma partida de truco paulista online com uma pessoa aleatória ou com seus amigos.
	* **Objetivo Principal:** Jogar uma partida de truco com outra pessoa buscando vencer a partida alcançando os 12 pontos.
* **Dores e Gargalos Atuais:** Necessidade de sempre levar um baralho de truco para os locais para poder jogar, partidas demoradas devido ao tempo de embaralhar as cartas e cortar.
* **Métrica de Sucesso:** Uma partida concluída em até 10 minutos.

---

## 3. Mapa de Atividades e Histórias (User Story Mapping)

### Atividade 1: Acesso a plataforma
* **Objetivo da Etapa:** Permitir que o jogador se identifique e acesse as funcionalidades disponíveis na plataforma.
* **Histórias de Usuário:**
  * HU-01:**[MVP]** Como jogador, quero ter um nome para poderem ser identificado durante a partida.
    * *Regra de negócio / Critério:* validar nomes únicos enquanto o usuário estiver on-line 
 * HU-02: **[MVP]** Como jogador, quero ter acesso ao menu principal para escolher o que desejo fazer
 * HU-03: **[V2]** Como jogador, quero possuir uma conta para manter minha identificação entre diferentes sessões.

### Atividade 2: Criar ou ingressar em uma partida
* **Objetivo da Etapa:** Permitir que o jogador crie sua própria partida ou ingresse em uma existente.
* **Histórias de Usuário:**
  * HU-04: **[MVP]** Como jogador, quero criar uma sala para iniciar uma partida com outra pessoa.
  * HU-05: **[MVP]** Como jogador, quero receber um código de acesso após criar uma sala para compartilhá-lo com outro jogador.
  * HU-06: **[MVP]** Como jogador, quero inserir o código de uma sala para ingressar em uma partida criada por outra pessoa.
  * HU-07: **[MVP]** Como jogador, quero visualizar quando outro participante ingressar na minha sala para saber quando a partida poderá começar.
  * HU-08: **[V2]** Como jogador, quero visualizar salas disponíveis para ingressar em uma partida sem precisar receber um convite.
  * HU-09: **[V3]** Como jogador, quero encontrar automaticamente um adversário disponível para começar uma partida.

### Atividade 3: Iniciar uma partida
* **Objetivo da Etapa:** Disponibilizar as cartas necessárias para o início da partida.
* **Histórias de Usuário:**
  * HU-10: **[MVP]** Como jogador, quero receber minhas cartas automaticamente para iniciar a partida.
  * HU-11: **[MVP]** Como jogador, quero visualizar minhas cartas para decidir quais jogar.
  * HU-12: **[MVP]** Como jogador, quero visualizar as informações da partida para acompanhar seu andamento.

### Atividade 4: Jogar uma rodada de truco
* **Objetivo da Etapa:** Permitir que os jogadores joguem uma rodada de truco.
* **Histórias de Usuário:**
  * HU-13: **[MVP]** Como jogador, quero visualizar de quem é a vez de jogar para saber quando posso realizar minha jogada.
  * HU-14: **[MVP]** Como jogador, quero selecionar uma carta da minha mão para jogar.
  * HU-15: **[MVP]** Como jogador, quero visualizar a carta jogada pelo adversário para acompanhar a rodada.
  * HU-16: **[MVP]** Como jogador, quero pedir truco para aumentar a pontuação em disputa.
  * HU-17: **[MVP]** Como jogador, quero aceitar, aumentar ou recusar um pedido de truco para decidir como continuar a disputa.

### Atividade 5: Pontuação
* **Objetivo da Etapa:** Contabilizar pontuação de acordo com as jogadas e definir um vencedor ao fim da partida
* **Histórias de Usuário:**
 * HU-18: **[MVP]** Como jogador, eu quero visualizar o resultado de cada disputa de duas cartas jogadas durante a rodada.
  * HU-19: **[MVP]** Como jogador, eu quero visualizar minha pontuação em tempo real para acompanhar durante o jogo.
    * *Regra de negócio / Critério:* exibir e atualizar informações de pontuação a cada rodada jogada.

### Atividade 6: Término da partida
* **Objetivo da Etapa:** Poder compartilhar o resultado da partida e voltar a jogar.
* **Histórias de Usuário:**
 * HU-20: **[MVP]** Como jogador, quero visualizar o vencedor e o resultado final da partida para saber quem ganhou.
 * HU-21: **[MVP]** Como jogador, eu quero poder voltar ao menu para ingressar em uma nova partida.
 * HU-21: **[V2]** Como jogador, eu quero poder compartilhar o resultado para mandar para salvar ou mandar para alguém.
	* *Regra de negócio / Critério:* exibir opção de fazer uma captura da tela de vencedor e salvar no computador
 * HU-23: **[V2]** Como jogador, eu quero poder ter uma revanche com quem acabei de jogar para tentar vencer depois de ser derrotado, ou vencer novamente.

---
## 4. Para a IA
* **Prioridade Atual:** Focar nos itens marcados com MVP.