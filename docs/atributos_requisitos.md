### Atributos dos Requisitos

**Tabela completa de atributos dos requisito:**

| # | Atributo | Descrição |
| --- | --- | --- |
| 1 | ID | Identificador único do requisito |
| 2 | Descrição | Enunciado resumido do requisito |
| 3 | Prioridade | Importância para o projeto (Alta / Média / Baixa) |
| 4 | Tipo | Funcional (RF) ou Não Funcional (RNF) |
| 5 | Justificativa | Motivo da existência / importância do requisito |
| 6 | Dificuldade | Complexidade estimada de implementação (Baixa / Média / Alta) |

### Tabela de atributos dos requisitos
| ID | Descrição | Prioridade | Tipo | Justificativa | Dificuldade |
| --- | --- | --- | --- | --- | --- |
| RF01 | Criação de partida (com ou sem senha) | Alta | Funcional | Ponto de entrada do sistema para os jogadores | Média |
| RF02 | Número de jogadores válido (12, 14 ou 16) | Alta | Funcional | Garante balanceamento correto dos papéis e dos times | Baixa |
| RF03 | Entrada e saída de jogadores antes do início | Alta | Funcional | Permite montar a sala de forma flexível | Média |
| RF04 | Início apenas com número válido + confirmação do Host | Alta | Funcional | Evita partidas incompletas ou iniciadas indevidamente | Média |
| RF05 | Reinício ou criação de nova partida após o fim | Média | Funcional | Facilita sequências de partidas no mesmo grupo | Baixa |
| RF06 | Distribuição secreta de papéis | Alta | Funcional | Essencial para a mecânica de dedução social | Média |
| RF07 | Equilíbrio entre times Máfia e Civis | Alta | Funcional | Mantém a partida justa conforme o número de jogadores | Média |
| RF08 | Envio privado do papel ao jogador | Alta | Funcional | Garante o sigilo necessário à dedução social | Média |
| RF09 | Lista de papéis definida por tamanho de partida | Alta | Funcional | Garante a composição correta em 12, 14 e 16 jogadores | Baixa |
| RF10 | Alternância automática entre Noite e Dia | Alta | Funcional | Estrutura o ritmo da partida e separa ações de votação | Baixa |
| RF11 | Temporizadores configuráveis de cada fase | Média | Funcional | Dá flexibilidade ao ritmo da partida | Média |
| RF12 | Anúncio de início e fim de cada fase | Média | Funcional | Mantém todos os jogadores sincronizados | Baixa |
| RF13 | Bloquear ações incompatíveis com a fase atual | Alta | Funcional | Impede quebras de regra e mantém a integridade do jogo | Média |
| RF14 | Habilidades apenas durante a Noite | Alta | Funcional | Define o momento correto de uso das habilidades | Baixa |
| RF15 | Processar ações na ordem de prioridade | Alta | Funcional | Resolve conflitos de forma determinística e justa | Alta |
| RF16 | Resolver efeitos e conflitos de ações | Alta | Funcional | Garante que proteção, paralisia, silêncio etc. funcionem corretamente | Alta |
| RF17 | Impedir ações de jogadores mortos ou paralizados | Alta | Funcional | Respeita as regras de estado do jogador | Média |
| RF18 | Feedback privado do resultado da ação | Média | Funcional | Informa o jogador sem quebrar o sigilo da partida | Média |
| RF19 | Bloquear chat geral durante a Noite | Média | Funcional | Impede comunicação indevida no momento das ações secretas | Baixa |
| RF20 | Possess do Demon apenas na noite 1 | Alta | Funcional | Mecânica central do papel Demon; evita desbalanceamento | Média |
| RF21 | Reflexão de ações pelo Squire | Alta | Funcional | Define a identidade e o risco de atacar o Squire | Alta |
| RF22 | Gestão dos direitos de execução (Judge/Police/Demon) | Alta | Funcional | Controla o poder de eliminação especial | Alta |
| RF23 | Ativação do Apprentice quando o Assassin morre | Alta | Funcional | Mantém a pressão da Máfia após a perda do Assassin | Média |
| RF24 | Registrar ações contra Police (e Demon-Police) | Média | Funcional | Permite o relatório de informações da Police | Média |
| RF25 | Discussão livre entre vivos durante o Dia | Alta | Funcional | Momento central de dedução e persuasão social | Baixa |
| RF26 | Cada vivo pode votar em outro vivo | Alta | Funcional | Mecânica principal de eliminação diurna | Baixa |
| RF27 | Peso diferenciado de voto do Villager | Média | Funcional | Diferencia o papel Villager e impacta a votação | Baixa |
| RF28 | Tratamento de empate na votação | Alta | Funcional | Evita eliminação arbitrária em caso de empate | Baixa |
| RF29 | Eliminar o jogador mais votado | Alta | Funcional | Aplica o resultado da votação | Baixa |
| RF30 | Manter status de jogadores e efeitos ativos | Alta | Funcional | Base para todas as regras de vida, morte e efeitos | Média |
| RF31 | Verificação automática de condições de vitória | Alta | Funcional | Encerra a partida corretamente sem intervenção manual | Média |
| RF32 | Vitória da Máfia ao atingir o máximo de noites | Alta | Funcional | Evita partidas infinitas e dá condição de vitória temporal | Baixa |
| RF33 | Vitória dos Civis quando não restam mafia vivos | Alta | Funcional | Condição de vitória dos Civis | Baixa |
| RF34 | Anunciar o time vencedor ao final | Alta | Funcional | Fecha a partida de forma clara para todos | Baixa |
| RF35 | Chat geral restrito ao Dia | Média | Funcional | Permite discussão apenas no momento adequado | Média |
| RF36 | Chat privado entre jogadores | Média | Funcional | Permite alianças e blefes mais elaborados | Média |
| RF37 | Chat privado entre jogadores | Média | Funcional | Permite alianças e blefes mais elaborados | Média |
| RF38 | Interface clara (fase, jogadores, ações) | Alta | Funcional | Reduz confusão e erros de usabilidade | Média |
| RNF01 | Resolução de ações noturnas em menos de 2 segundos | Alta | Não Funcional | Mantém a fluidez da partida mesmo com 16 jogadores | Média |
| RNF02 | Contabilização de votos em menos de 1 segundo | Média | Não Funcional | Evita espera perceptível na fase de votação | Baixa |
| RNF03 | Jogador compreende a fase atual em ≤ 1 minuto | Média | Não Funcional | Reduz a curva de aprendizado para novos jogadores | Média |
| RNF04 | Regras e habilidades sempre acessíveis | Média | Não Funcional | Diminui dúvidas e aumenta a autonomia do jogador | Baixa |
| RNF05 | Sigilo de papéis e resultados de ações privadas | Alta | Não Funcional | Protege a informação privilegiada de cada jogador | Alta |
| RNF6 | Impedir submissão de ação em nome de outro jogador | Alta | Não Funcional | Garante autenticidade e segurança das ações | Média |
| RNF7 | Facilidade de adicionar novos papéis (modularidade) | Média | Não Funcional | Permite evolução do jogo com baixo impacto no código existente | Média |
| RNF8 | Manter suíte de testes para regras críticas | Alta | Não Funcional | Reduz regressões ao alterar o GameEngine | Média |
| RNF9 | Comunicação em tempo real via WebSocket | Alta | Não Funcional | Necessária para sincronização de estado, eventos e chat | Alta |