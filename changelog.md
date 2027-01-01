> [!NOTE|style:flat|label:Note / Nota]
> Generally, I do not put code changes in the changelog, only changes you can experience while playing. If a version has few changes, it likely involved extensive refactoring or spaghetti-code fixes.
>
> Geralmente não incluo mudanças no código neste registro; apenas aquelas perceptíveis ao jogar. Se uma versão tiver poucas mudanças, provavelmente houve muita refatoração ou correção de código espaguete.

## 12.9 LTS

- SCP-018 now aims automatically; otherwise it was not very useful.<br/>O SCP-018 agora mira automaticamente; antes não era muito útil.

- Fixed a vanilla bug where Ion aiming/unaiming without the primary weapon equipped and then switching back did not run its aim/unaim callbacks, causing abnormal damage and effects.<br/>Corrigido um bug original em que mirar/desmirar com Íon sem empunhar a arma principal e depois voltar a ela não executava as funções de mira/desmira, causando dano e efeitos anormais.

- Increased effective rodeo range; leaving a rodeo no longer inherits the rodeoed Titan's velocity.<br/>Aumentado o alcance efetivo do rodeio; sair do rodeio não herda mais a velocidade do Titã montado.

- Increased disembark speed: without directional input, disembark no longer has zero XY speed but assumes the negative Y direction (backward).<br/>Aumentada a velocidade de desembarque: sem pressionar teclas direcionais, o desembarque não tem mais velocidade XY zero, mas assume a direção Y negativa (para trás).

- In solemn memory of Stable: it lasted a few hours before I felt pure TTDM would be better and shut it down. Not fun at all.<br/>Em memória solene de Stable: durou algumas horas até eu sentir que TTDM puro seria melhor e desligá-lo. Nada divertido.

## 12.8

- Stable server returned with a clear high-action focus.<br/>Servidor Stable retornou com foco claro em ação intensa.

- Slightly nerfed Monarch.<br/>Monarca recebeu pequena redução de poder.

- Added TTDM battery airdrops.<br/>Adicionadas entregas aéreas de baterias no TTDM.

- Added killstreak reward airdrops.<br/>Adicionadas entregas aéreas de recompensas de sequência.

- Fixed an inexplicable 0.6-second recovery delay on Archon's main weapon charging (why did somebody give it a 0.6-second reload time?).<br/>Corrigida uma demora inexplicável de 0,6 s ao carregar a arma principal do Arconte (por que alguém colocou 0,6 s de tempo de recarga nela?).

- Fixed Archon NPC Titans ignoring charge time and firing at will.<br/>Corrigidos Titãs NPC Arconte ignorando o tempo de carga e disparando à vontade.

- GUI delivery failures no longer change the selected element before closing.<br/>Falhas na entrega da GUI não alteram mais o elemento selecionado antes de fechar.

- Reworked Brute 4's abilities substantially: reduced damage and increased recharge speed.<br/>Reformulado significativamente o conjunto de habilidades do Brute 4: dano reduzido e velocidade de recarga aumentada.

- Team switching can now be forced in modes that disallow it.<br/>Agora é possível forçar a troca de equipe em modos que não a permitem.

- Updated rodeo from upstream, slightly reducing rodeo kill time.<br/>Rodeio atualizado a partir do upstream, reduzindo ligeiramente o tempo de eliminação por rodeio.

- Pulled upstream CTF mode updates.<br/>Importadas atualizações upstream do modo CTF.

- Taking damage no longer closes the GUI; it changes color and displays information.<br/>Receber dano não fecha mais a GUI; ela muda de cor e exibe informações.

- Added colorful chat text; players can use commands to change colors.<br/>Adicionado texto colorido ao chat; jogadores podem alterar cores por comandos.

- Fixed a GUI-related deadlock crash.<br/>Corrigida uma falha de deadlock relacionada à GUI.

- Pressing F during a rodeo no longer throws grenades (why did no one report this after half a year?).<br/>Pressionar F durante o rodeio não arremessa mais granadas (por que ninguém me relatou isto após mais de meio ano?).

- Changed Kraken shield color and health.<br/>Alteradas a cor e a vida do escudo do Kraken.

- Fixed SCP018 progress in the GUI using the orbital strike counter.<br/>Corrigido o progresso do SCP018 na GUI que usava o contador de ataque orbital.

- Fixed a very rare crash bug on War Games.<br/>Corrigida uma falha raríssima no mapa War Games.

- Adjusted cruise missile model collision.<br/>Ajustada a colisão do modelo do míssil de cruzeiro.

- Reconnecting disconnected players now attempts to restore killstreak data.<br/>A reconexão de jogadores desconectados agora tenta restaurar os dados de sequência.

- Fixed area attacks causing cruise missiles to explode early.<br/>Corrigido bug que fazia ataques em área explodirem mísseis de cruzeiro prematuramente.

- Rewrote votecommand.<br/>Reescrito votecommand.

- Separate damagesourceid values now track Nuclear Titans and orbital bombardments for easier balancing.<br/>Valores distintos de damagesourceid agora rastreiam Titãs Nucleares e bombardeios orbitais para facilitar o equilíbrio.

- Rodeo damage on doomed Titans is no longer halved.<br/>O dano de rodeio contra Titãs condenados não é mais reduzido pela metade.

- Fixed some custom weapons turning into vanilla weapon effects after hitting vortexSphere.<br/>Corrigidas certas armas personalizadas que passavam a produzir efeitos da arma original ao atingir vortexSphere.

- Fixed Laser Shot not being able to kill players.<br/>Corrigido o Tiro Laser que não conseguia eliminar jogadores.

- Fixed Atlas marking beam effects transferring to the Pilot upon disembarking.<br/>Corrigido o efeito do feixe de marcação de Atlas que era transferido ao Piloto ao desembarcar.

- Reduced killstreak reward requirements.<br/>Reduzidos os requisitos das recompensas de sequência.

## 12.7

- Further optimized the GUI menu.<br/>Menu GUI otimizado ainda mais.

- Fixed Broadcast not displaying.<br/>Corrigido Broadcast que não aparecia.

- Rewrote HUD message priority.<br/>Reescrita a prioridade das mensagens do HUD.

- Added SCP-018 killstreak reward.<br/>Adicionada a recompensa de sequência SCP-018.

- Fixed some GUI menu bugs.<br/>Corrigidos alguns bugs do menu GUI.

## 12.6

- Added Titan Brawl to Rotation.<br/>Adicionado Briga de Titãs ao Rotation.

- Improved Gravity Lift aerial handling; greatly increased speed.<br/>Melhoradas as sensações aéreas do Elevador Gravitacional; velocidade bastante aumentada.

- Stable Titan acquisition speed changed to 2×.<br/>Velocidade de obtenção de Titãs em Stable alterada para 2×.

- Stable now randomly spawns batteries at match start and grants a battery on first respawn, preventing shield charging problems at the start.<br/>Stable agora gera baterias aleatoriamente no início da partida e concede uma no primeiro renascimento, evitando a falta de baterias para carregar escudos no início.

- Doubled the number of nuclear blasts released by Orbital Strike.<br/>Dobrada a quantidade de explosões nucleares liberadas por Ataque Orbital.

- Rebalanced Archon; weakened its shield.<br/>Arconte reequilibrado; escudo enfraquecido.

- Rebalanced Brute; slightly buffed.<br/>Brute reequilibrado; levemente fortalecido.

- Rotation now supports voting for the mode.<br/>Rotation agora admite votação para selecionar o modo.

- Rebalanced custom abilities, shortening most cooldowns; Smoke Trap can now throw two charges.<br/>Habilidades personalizadas reequilibradas, com maioria das recargas reduzidas; a Armadilha de Fumaça agora pode lançar duas cargas.

- Added Orbital Strike killstreak reward.<br/>Adicionada a recompensa de sequência Ataque Orbital.

## 12.5

- Fixed Bison Charge having no effect when used without any movement key pressed.<br/>Corrigida a Investida do Bisão que não surtia efeito se nenhuma tecla de movimento estivesse pressionada.

## 12.4

- Added a chain lightning effect from Kraken's Ball Lightning sphere to Kraken itself.<br/>Adicionado efeito de corrente elétrica da esfera de Relâmpago Globular do Kraken até o próprio Kraken.

- Titans marked by Atlas now get a corresponding HUD notification.<br/>Titãs marcados por Atlas agora recebem aviso correspondente no HUD.

- Optimized respawn points.<br/>Pontos de renascimento otimizados.

- Fixed Arc Cannon being unable to attack the Harvester.<br/>Corrigido o Canhão de Arco incapaz de atacar a Colheitadeira.

- Fixed cruise missiles sometimes causing accidental out-of-bounds deaths.<br/>Corrigidos mísseis de cruzeiro que às vezes causavam mortes acidentais fora do mapa.

- Updated rodeo-related files from DB's repository.<br/>Arquivos relacionados ao rodeio atualizados a partir do repositório de DB.

- Fixed certain bugs in some Rotation modes.<br/>Corrigidos determinados bugs em alguns modos do Rotation.

- When you disembark while being rodeoed, your Titan now lowers its head to make it easier to shoot the Pilot rodeoing it.<br/>Ao desembarcar durante um rodeio, seu Titã agora abaixa a cabeça para facilitar acertar o Piloto montado.

## 12.3

- Changes based on VoyageDB's _vortex file.<br/>Mudanças baseadas no arquivo _vortex de VoyageDB.

- Vortex Shield now correctly reflects all custom weapons.<br/>Escudo de Vórtice agora reflete corretamente todas as armas personalizadas.

- Fixed Archon's Vortex Shield swallowing bullets.<br/>Corrigido o Escudo de Vórtice do Arconte que engolia projéteis.

## 12.0

- Oh yes, this update really is huge; making those Pilot abilities compatible and optimized was killing me.<br/>Ah, sim, esta atualização é realmente enorme; compatibilizar e otimizar as habilidades dos Pilotos quase me matou.

- Updated seven custom Pilot abilities.<br/>Atualizadas sete habilidades personalizadas dos Pilotos.

- Forgot what else.<br/>Esqueci o resto.

## 11.4

- Fixed cruise missiles potentially causing noclip.<br/>Corrigidos mísseis de cruzeiro que potencialmente causavam noclip.

- Fixed spawn-point selection.<br/>Corrigida a seleção de pontos de renascimento.

## 11.3

- Added voting plugin.<br/>Adicionado plugin de votação.

- Full chatcommand coverage.<br/>Cobertura completa do chatcommand.

- Added libsvm support for spawn points.<br/>Adicionado suporte a libsvm aos pontos de renascimento.

## 11.2

- Fixed Ronin's rapid Sword Block.<br/>Corrigido o Bloqueio de Espada rápido do Ronin.

- Added anti-teabagging system.<br/>Adicionado sistema antiteabagging.

- In Rotation, AI can now use rifles to deplete Titan shields.<br/>Em Rotation, a IA agora pode usar rifles para consumir os escudos de Titãs.

- Fixed spawn-point issues.<br/>Corrigidos problemas nos pontos de renascimento.

- Fixed Pilot shields receiving friendly fire.<br/>Corrigidos escudos de Pilotos recebendo fogo amigo.

- Optimized assorted junk.<br/>Otimizadas várias porcarias.

## 11.1

- Not much was updated; mainly low-level code and experience optimizations, and a large number of bug fixes.<br/>Não foram feitas muitas atualizações; principalmente otimizações de código de baixo nível, experiência e muitas correções de bugs.

- Reworked Bison Q; Kraken's shield now breaks immediately when hit by melee.<br/>Reformulada a habilidade Q do Bisão; o escudo do Kraken agora se rompe imediatamente ao receber ataque corpo a corpo.

- Optimized final-minute and passive balancing in some game modes.<br/>Otimizados o último minuto e o equilíbrio passivo em alguns modos de jogo.

- Fixed Scorch canisters dealing multiplied damage under specific ignition conditions (uncertain, but added a check to prevent this).<br/>Corrigido um bug de dano multiplicado dos recipientes de gás do Chamusco em condições específicas de ignição (incerto, mas adicionei uma verificação para evitá-lo).

- Optimized GUI menu: battery-related elements are now on the second row and opening always redirects to the first element of the first row.<br/>Menu GUI otimizado: elementos relativos a baterias ficam na segunda linha e a abertura sempre redireciona ao primeiro elemento da primeira linha.

## 11.0

- Rebalanced Kraken.<br/>Kraken reequilibrado.

- Fixed many bugs.<br/>Corrigidos muitos bugs.

- Improved Pilot shield hit effects.<br/>Melhorados os efeitos de impacto do escudo do Piloto.

- Restored damage for weapons used by AI.<br/>Restaurado o dano das armas usadas pela IA.

- Reworked Kraken.<br/>Kraken reformulado.

## 10.0

- Added Pilot shields.<br/>Adicionados escudos para Pilotos.

- Reworked Archon's abilities.<br/>Habilidades do Arconte reformuladas.

- Reworked killstreak GUI.<br/>GUI de sequências reformulada.

- Updated nuclear explosion effects.<br/>Efeitos de explosão nuclear atualizados.

- Minor balance changes.<br/>Pequenas mudanças de equilíbrio.

- Completely rebuilt documentation pages.<br/>Páginas de documentação totalmente refeitas.

## 9.0

- Added Rotation server and rotating modes.<br/>Adicionado servidor Rotation e modos rotativos.

> Earlier updates were not recorded. I am too lazy to go through the commit records and fill them all in; nobody cares anyway.
>
> Atualizações anteriores não foram registradas. Tenho preguiça de rever os commits e preencher tudo; de qualquer modo ninguém vai se importar.
