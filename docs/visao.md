# Guerra Civis – Documento de Visão

**Versão:** 2.0  
**Data:** 07/12/2026  
**Alterações nesta versão:**  
- Reescrita completa alinhada à implementação atual
- Ajustes de escopo, papéis, condições de vitória e regras reais do sistema  

---

## 1. Introdução

### 1.1 Objetivo do sistema

O objetivo principal do sistema **Guerra Civis** é proporcionar uma experiência de jogo multijogador online de estratégia e dedução social, inspirada nos clássicos *Cidade Dorme*, *Detetive* e *Lobisomem*, substituindo a condução manual por uma plataforma automatizada.

O sistema permite que grupos de jogadores participem de partidas estruturadas em turnos (Noite e Dia). Os participantes são secretamente divididos entre dois times rivais — **Máfia** e **Civis** — e recebem papéis com habilidades específicas. O objetivo de cada time é eliminar o adversário por meio de ações noturnas e votações diurnas, respeitando as regras e prioridades definidas pelo motor do jogo.

### 1.2 Escopo do desenvolvimento do sistema

O escopo atual do sistema compreende:

- Criação e gerenciamento de partidas
- Distribuição secreta e equilibrada de papéis
- Controle de fases do jogo (Noite e Dia)
- Submissão, validação e resolução de ações noturnas (com prioridade e efeitos especiais)
- Sistema de votação diurna e eliminação
- Verificação automática de condições de vitória
- Mecânicas especiais de papéis
- Manutenção de estado da partida e efeitos temporários
- Comunicação entre jogadores 

---

## 2. Visão geral do sistema

### 2.1 Visão e objetivos

A visão do sistema Guerra Civis é tornar-se uma plataforma independente, estável e justa para a realização de partidas do clássico jogo de dedução social, preservando a essência de estratégia, blefe, trabalho em equipe e tensão social.

**Objetivos principais:**

- Oferecer partidas fluidas com controle claro de fases (Noite e Dia)
- Garantir distribuição justa e secreta de papéis
- Criar base modular e expansível para novos papéis e regras

### 2.2 Contexto e limites do sistema

O sistema opera como aplicação com backend em Go e clientes web/mobile. Ele gerencia o ciclo de vida completo de uma partida: criação, distribuição de papéis, execução de fases, resolução de ações, votação e declaração de vencedor.

### 2.3 Estrutura geral (módulos)

| Módulo | Responsabilidade |
|--------|------------------|
| Gerenciamento de Partidas | Criação, entrada/saída de jogadores, início e finalização |
| Papéis e Habilidades | Distribuição secreta, validação e resolução de ações noturnas |
| Controle de Fases | Alternância Noite/Dia, limpeza de efeitos, anúncios |
| Votação e Eliminação | Contagem de votos, empates e eliminações |
| Estado e Persistência | Estado da partida, jogadores e efeitos  |
| Comunicação | Canais de chat (geral, privado) |

### 2.4 Características dos usuários

**Jogador comum:**
- Familiarizado com jogos de dedução social
- Não possui, necessariamente, conhecimento técnico avançado — a interface deve ser simples e guiada.
- Acesso predominante via dispositivos móveis
- Espera interface clara e regras acessíveis a qualquer momento

**Host:**
- Responsável por criar e iniciar a partida
- Pode configurar parâmetros básicos (quando disponíveis)

---

## 3. Requisitos

### 3.1.1 Requisitos Funcionais

#### Gerenciamento de Partidas
- **RF01:** Permitir criação de uma nova partida (com ou sem senha).
- **RF02:** Definir número mínimo e máximo de jogadores (12, 14 ou 16).
- **RF03:** Permitir entrada e saída de jogadores antes do início da partida.
- **RF04:** Iniciar a partida apenas quando atingir o número válido de jogadores e o Host confirmar.
- **RF05:** Permitir reinício ou criação de nova partida após o término.

#### Distribuição de Papéis
- **RF06:** Distribuir papéis de forma secreta entre os jogadores.
- **RF07:** Garantir equilíbrio entre os times Máfia e Civis conforme o número de jogadores.
- **RF08:** Enviar o papel de forma privada para cada jogador.
- **RF09:** Suportar a lista de papéis definida para cada tamanho de partida (12, 14 e 16 jogadores).

#### Fases do Jogo
- **RF10:** Alternar automaticamente entre as fases Noite e Dia.
- **RF11:** Controlar o tempo de cada fase (configurável).
- **RF12:** Anunciar o início e o fim de cada fase.
- **RF13:** Bloquear ações incompatíveis com a fase atual.

#### Ações Noturnas
- **RF14:** Permitir que jogadores vivos usem suas habilidades apenas durante a Noite.
- **RF15:** Processar as ações na ordem de prioridade definida.
- **RF16:** Resolver efeitos e conflitos de ações.
- **RF17:** Impedir que jogadores mortos ou paralizados submetam ações (exceto regras especiais).
- **RF18:** Enviar feedback privado ao jogador sobre o resultado de sua ação (quando aplicável).
- **RF19:** Bloquear chat geral durante a Noite.

#### Mecânicas Especiais de Papéis
- **RF20:** Permitir que o Demon use Possess apenas na noite 1, copiando o papel do alvo.
- **RF21:** Fazer com que o Squire reflita ações ofensivas/efeito.
- **RF22:** Gerenciar direitos de execução e direito separado do Demon quando este possui papel de Judge.
- **RF23:** Ativar o Apprentice quando o Assassin morre.
- **RF24:** Registrar ações contra a Police (e contra o Demon quando este possui o papel de Police) para relatórios.

#### Fase do Dia e Votação
- **RF25:** Permitir discussão entre jogadores vivos durante o Dia.
- **RF26:** Permitir que cada jogador vivo vote em outro jogador vivo.
- **RF27:** Contabilizar votos com peso 3 para Villager.
- **RF28:** Tratar empates na votação.
- **RF29:** Eliminar o jogador mais votado.

#### Sistema de Vida, Estado e Vitória
- **RF30:** Manter status de cada jogador (vivo, morto, efeitos ativos).
- **RF31:** Verificar automaticamente as condições de vitória ao final das resoluções.
- **RF32:** Máfia vence se o número máximo de noites for atingido.
- **RF33:** Civis vencem se não restar nenhum Mafia vivo.
- **RF34:** Anunciar o time vencedor ao final da partida.

#### Comunicação e Interface
- **RF35:** Disponibilizar chat geral (restrito ao Dia).
- **RF36:** Disponibilizar chat privado entre jogadores.
- **RF37:** Exibir de forma clara: fase atual, informações relevantes da partida e lista de jogadores.
- **RF38:** Tornar as regras e descrições de habilidades acessíveis ao jogador a qualquer momento.

---

### 3.1.2 Requisitos de Qualidade 

| ID | Requisito | Medição / Operacionalização |
|----|-----------|-----------------------------|
| RNF01 | A resolução de todas as ações noturnas de uma partida (até 16 jogadores) deve ocorrer em menos de 2 segundos. | **Quantitativa:** Medição de tempo de execução de `ResolveActions` em testes de performance / benchmark. Meta: p95 < 2s. |
| RNF02 | A contabilização de votos e a determinação do eliminado devem ocorrer em menos de 1 segundo. | **Quantitativa:** Tempo de `CalculateVotes` + `ResolveVoting` < 1s em cenários com 16 jogadores. |
| RNF03 | A interface deve permitir que um jogador compreenda a fase atual e a função de seu cargo em menos de 1 minuto na primeira partida. | **Qualitativa:** Teste de usabilidade com usuários novatos (tarefa cronometrada). Meta: ≥ 90% concluem a tarefa em ≤ 1 min. |
| RNF04 | As regras e descrições de habilidades devem estar acessíveis a qualquer momento durante a partida. | **Qualitativa:** Verificação de presença de tela/modal de regras. **Quantitativa:** 100% dos papéis com descrição disponível. |
| RNF05 | Papéis e resultados de ações noturnas privadas devem ser visíveis apenas ao jogador autorizado. | **Qualitativa + Quantitativa:** Revisão de endpoints e eventos. Testes garantindo que informações privadas não vazam para outros jogadores. |
| RNF06 | Ações de um jogador não devem poder ser submetidas em nome de outro (autenticidade). | **Quantitativa:** Validação de `PlayerID` em `SubmitAction` e testes de tentativa de ação indevida = rejeição. |
| RNF07 | O sistema deve permitir a adição de novos papéis com impacto mínimo nos módulos existentes. | **Qualitativa:** Novos papéis adicionados principalmente via extensão de maps de permissões, prioridades e switch de resolução. |
| RNF08 | O código do GameEngine deve permanecer testável e com suíte de testes automatizados para regras críticas. | **Quantitativa:** Manter suíte de testes executando com sucesso a cada alteração relevante. |
| RNF09 | A comunicação em tempo real deve funcionar via WebSocket entre cliente e servidor. | **Qualitativa:** Verificação de sincronização de estado e eventos em testes de integração (quando disponíveis). |
---

### 3.2 Restrições

| ID | Tipo | Descrição |
|----|------|-----------|
| RES01 | Técnica | A lógica central de regras do jogo deve permanecer no backend, evitando confiança exclusiva no cliente. |
| RES02 | Técnica | O número de jogadores por partida é restrito a 12, 14 ou 16 para manter o balanceamento de papéis. |
| RES03 | de Projeto | O projeto é desenvolvido em Go no backend; |
| RES04 | de Segurança | Informações de papel e resultados privados de ações não devem ser expostas a jogadores não autorizados. |

---

## 3.3 Interfaces

- **Interface do jogador:** Visualização da fase atual, lista de jogadores, ações disponíveis (habilidades/votação), feedback de ações e acesso às regras.
- **Interface de comunicação em tempo real:** Uso de WebSocket (ou equivalente) para sincronização de estado, eventos da partida e chat.
- **Interface do Host:** Criação de partida, acompanhamento de entrada de jogadores e comando de início.

---