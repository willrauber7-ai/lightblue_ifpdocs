> [!TIP|style:flat|label:Tips]
> Rotation tests radical changes and new updates first. Compared with normal play, it has numerous changes that may not be fun but are interesting. / Rotation testa alterações radicais e novas atualizações primeiro. Em comparação com o jogo normal, há várias mudanças que podem não ser divertidas, mas são interessantes.
>
> The downside is that Rotation is not very stable (including the client), and it supports relatively few players. / A desvantagem é que Rotation não é muito estável (inclusive o cliente) e suporta relativamente poucos jogadores.
>
> Rotation tries to stay close to vanilla values, generally avoiding excessive arbitrary changes. / Rotation tenta manter os valores próximos dos originais, geralmente evitando alterações arbitrárias exageradas.

## Global changes / Mudanças globais

> [!NOTE|style:flat|label:Note]
> All changes below apply to all modes unless the mode states otherwise. / Todas as mudanças abaixo aplicam-se a todos os modos, salvo indicação em contrário.

### General / Geral

Vote for the next mode after each match; the map is random. / Vote no próximo modo ao final de cada partida; o mapa é aleatório.

> [!NOTE|style:flat|label:Note]
> Maps and modes are shuffled into lists, then rotated in list order, preventing the same map or mode from repeatedly being selected. / Mapas e modos são embaralhados em listas e depois alternados na ordem da lista, evitando que um mesmo mapa ou modo seja escolhido repetidamente.
>
> With no votes or tied votes, the mode selection finds the nearest eligible highest-vote mode in the preshuffled mode list. / Se não houver votos ou houver empate, a seleção escolhe o modo mais próximo elegível entre os mais votados na lista de modos previamente embaralhada.

Respawning is possible during evacuation; evac ship health 27000 (10 bars + 2000) -> 60000 (24 bars). / É possível renascer durante a evacuação; vida da nave de evacuação 27000 (10 barras + 2000) -> 60000 (24 barras).

> [!TIP|style:flat|label:Tips]
> Successful evacuation grants a random killstreak reward in the next match. / Evacuar com sucesso concede uma recompensa de sequência aleatória na partida seguinte.

### Killstreak rewards / Recompensas por sequência de eliminações

Nuclear Titan requirement changed to every 4 kills (players and NPC Titans). / O requisito de Titã Nuclear passa a cada 4 eliminações (jogadores e Titãs NPC).

Cruise missile requirement changed to every 9 kills (players and NPC Titans). / O requisito de míssil de cruzeiro passa a cada 9 eliminações (jogadores e Titãs NPC).

Orbital Strike requirement changed to a streak of 4 kills (players and NPC Titans). / O requisito de Ataque Orbital passa a uma sequência de 4 eliminações (jogadores e Titãs NPC).

SCP-018 requirement changed to a streak of 5 kills (players and NPC Titans). / O requisito de SCP-018 passa a uma sequência de 5 eliminações (jogadores e Titãs NPC).

Fold Weapon requirement changed to a streak of 15 kills (players only). / O requisito da Arma de Dobra passa a uma sequência de 15 eliminações (apenas jogadores).

### AI / IA

AI shooting accuracy and alert-related information are taken from the campaign. / A precisão de tiro e os dados relativos ao estado de alerta da IA são extraídos da campanha.

AI may additionally use the following weapons. / A IA pode usar adicionalmente as seguintes armas.

> Charge Rifle, Archer, Magnetic Grenade. / Rifle de Carga, Archer, Granada Magnética.

AI firing restrictions are removed; AI can now empty an entire magazine if it chooses to. / As restrições de disparo da IA foram removidas; agora ela pode esvaziar um carregador inteiro se quiser.

> [!NOTE|style:flat|label:Note]
> Vanilla AI has many firing limitations that force it to fire only a few rounds and then wait for a configured cooldown. / A IA original possui várias limitações de disparo que a obrigam a disparar apenas alguns tiros e depois esperar o tempo de recarga configurado.

Each infantry squad has one Grunt carrying a battery (90% yellow, 10% green). / Cada esquadrão de infantaria tem um soldado que carrega uma bateria (90% amarela, 10% verde).

Reapers always attempt a nuclear explosion on death. / Reapers sempre tentam uma explosão nuclear ao morrer.

Grunt health increased to 100 and melee damage to 50. / Vida de soldados de infantaria aumentada para 100 e dano corpo a corpo para 50.

Spectre health increased to 150 and melee damage to 100. / Vida de Spectres aumentada para 150 e dano corpo a corpo para 100.

Stalker health increased to 200 and melee damage to 120. / Vida de Stalkers aumentada para 200 e dano corpo a corpo para 120.

#### Shield Captain / Capitão do Escudo

The Shield Captain leads the infantry squad. / O Capitão do Escudo lidera o esquadrão de infantaria.

The Shield Captain has a shield that covers the squad. Approaching it deals corrosive damage. / O Capitão do Escudo tem um escudo que protege o esquadrão. Aproximar-se dele causa dano corrosivo.

The Shield Captain also has personal energy armor with 100 health. / O Capitão do Escudo também possui armadura de energia pessoal com 100 de vida.

----

## Game mode changes / Mudanças nos modos de jogo

> [!NOTE|style:flat|label:Note]
> Game modes are modified from [VoyageDB](https://github.com/DBmaoha)'s [nessie.tempfix](https://github.com/DBmaoha/Super.Mixed.Game/tree/nessie-tempfix). Many thanks! / Os modos de jogo derivam do [nessie.tempfix](https://github.com/DBmaoha/Super.Mixed.Game/tree/nessie-tempfix) de [VoyageDB](https://github.com/DBmaoha). Muito obrigado!

### Attrition / Atrito

#### General / Geral

12-minute matches, no score limit. / Partidas de 12 minutos, sem limite de pontuação.

All AI (Spectres, Stalkers, Reapers) may spawn from the start. / Toda a IA (Spectres, Stalkers, Reapers) pode surgir desde o início.

#### Balance / Equilíbrio

When the score gap is large, the losing side secretly becomes easier to score with. / Quando a diferença de pontos é grande, a obtenção de pontos pela equipe em desvantagem é facilitada discretamente.

#### Final minute / Último minuto

Dynamically calculates a multiplier based on the score gap; during the final minute, score gains are multiplied. / Calcula dinamicamente um multiplicador com base na diferença de pontos; no último minuto, os pontos obtidos são multiplicados.

----

### Pilots vs. Pilots / Pilotos contra Pilotos

#### General / Geral

12-minute matches, no score limit. / Partidas de 12 minutos, sem limite de pontuação.

Disables Pilot Boosts. / Desativa os Reforços de Pilotos.

Pilots respawn carrying a battery. / Pilotos renascem portando uma bateria.

#### Balance / Equilíbrio

When the score gap is large, the losing side secretly becomes easier to score with. / Quando a diferença de pontos é grande, a obtenção de pontos pela equipe em desvantagem é facilitada discretamente.

#### Final minute / Último minuto

Dynamically calculates a multiplier based on the score gap; during the final minute, score gains are multiplied. / Calcula dinamicamente um multiplicador com base na diferença de pontos; no último minuto, os pontos obtidos são multiplicados.

----

### Amped Hardpoint / Ponto estratégico amplificado

#### General / Geral

12-minute matches, score cap of 8000. / Partidas de 12 minutos, pontuação máxima de 8000.

AI (Spectres, Stalkers, Reapers) may spawn. / A IA (Spectres, Stalkers, Reapers) pode surgir.

#### Balance / Equilíbrio

When the score gap is large, the leading side earns capture points more slowly. / Quando a diferença de pontos é grande, a equipe em vantagem ganha pontos de captura mais lentamente.

#### Final minute / Último minuto

Dynamically calculates a multiplier based on the score gap; during the final minute, score gains are multiplied. / Calcula dinamicamente um multiplicador com base na diferença de pontos; no último minuto, os pontos obtidos são multiplicados.

----

### Bounty Hunt / Caça de recompensa

#### General / Geral

12-minute matches; team money cap of 10000. / Partidas de 12 minutos; dinheiro máximo da equipe de 10000.

Titans on the NPC team cannot be rodeoed. / Titãs da equipe NPC não podem sofrer rodeio.

#### Balance / Equilíbrio

With a large score gap, the leading side earns less cash. / Com uma grande diferença de pontos, a equipe em vantagem recebe menos dinheiro.

#### Final minute / Último minuto

Calculates a multiplier based on the difference between both teams' cash; increases the cash-gain multiplier in the final minute. / Calcula um multiplicador com base na diferença de dinheiro entre as equipes; aumenta o multiplicador de obtenção de dinheiro no último minuto.

The banks open immediately and are usable. / Os bancos abrem imediatamente e ficam disponíveis.

----

### Frontier War / Guerra da Fronteira

#### General / Geral

12-minute matches. / Partidas de 12 minutos.

Harvester health set to 80000; shield health set to 20000. / Vida da Colheitadeira ajustada para 80000; vida do escudo para 20000.

Turret health set to 20000; shield health set to 2500. / Vida das torretas ajustada para 20000; vida do escudo para 2500.

Nuclear explosions and killstreak rewards can damage the Harvester, but not at a 1:1 damage ratio (obviously, otherwise one killstreak would destroy it). / Explosões nucleares e recompensas de sequência podem causar dano à Colheitadeira, mas não na proporção de 1:1 (obviamente, senão uma única sequência a destruiria).

Pilots can no longer damage the Harvester shield; they must call down a Titan. / Pilotos não podem mais danificar o escudo da Colheitadeira; precisam chamar um Titã.

#### Balance / Equilíbrio

When Harvester health differs greatly, the disadvantaged side deals more damage to the leading side's Harvester. / Quando a diferença de vida das Colheitadeiras é grande, a equipe em desvantagem causa mais dano à Colheitadeira adversária.

#### Final minute / Último minuto

All turrets are destroyed, the Harvester shield falls to zero and cannot regenerate. / Todas as torretas são destruídas, o escudo da Colheitadeira cai a zero e não pode se regenerar.

Dead players immediately respawn as Titans, while living players without one immediately call down their Titans. / Jogadores mortos renascem imediatamente como Titãs; jogadores vivos sem Titã chamam o seu imediatamente.

----

### Titan Brawl / Briga de Titãs

#### General / Geral

12-minute matches, no score limit. / Partidas de 12 minutos, sem limite de pontuação.

Titan kills award 10 points; Pilot kills award 5 points. / Eliminar Titã concede 10 pontos; eliminar Piloto concede 5 pontos.

Titans may eject while doomed. If the Pilot survives until landing, the killer only gets the 10 Titan-kill points. / Titãs podem ejetar no estado condenado. Se o Piloto sobreviver até tocar o chão, quem o eliminou recebe apenas os 10 pontos pela eliminação do Titã.

After ejection, the Pilot cannot use weapons or abilities and dies on landing. / Após ejetar, o Piloto não pode usar armas ou habilidades e morre ao tocar o chão.

Battery airdrops occur periodically. Breaking one releases 4-6 batteries. / Entregas aéreas de baterias ocorrem periodicamente; destruir uma libera 4-6 baterias.

#### Balance / Equilíbrio

With a large score gap, the leading side receives fewer points. / Com uma grande diferença de pontos, a equipe em vantagem recebe menos pontos.

Removes nine-tier Monarch: Monarch can only upgrade to tier 3. / Remove Monarca de nove níveis: a Monarca pode alcançar somente o nível 3.

#### Final minute / Último minuto

Dynamically calculates a multiplier based on the score gap; during the final minute, score gains are multiplied. / Calcula dinamicamente um multiplicador com base na diferença de pontos; no último minuto, os pontos obtidos são multiplicados.

----

### Capture the Flag / Capturar a bandeira

#### General / Geral

12-minute matches, no respawn cooldown, score cap of 5. / Partidas de 12 minutos, sem tempo de recarga para renascer, pontuação máxima de 5.

Pilots respawn carrying a battery. / Pilotos renascem portando uma bateria.

AI (Spectres, Stalkers, Reapers) may spawn. / A IA (Spectres, Stalkers, Reapers) pode surgir.

Taking the flag from the enemy base awards a Nuclear Titan. / Capturar a bandeira da base inimiga concede um Titã Nuclear.

Successfully returning the flag to the friendly base awards a cruise missile. / Entregar com sucesso a bandeira à base aliada concede um míssil de cruzeiro.

#### Final minute / Último minuto

Highlights all players. / Destaca todos os jogadores.

----

### Marked for Death / Marcado para morrer

12-minute matches, score cap of 12. / Partidas de 12 minutos, pontuação máxima de 12.

Pilots respawn carrying a battery. / Pilotos renascem portando uma bateria.

Killing the marked player awards a Nuclear Titan. / Eliminar o jogador marcado concede um Titã Nuclear.

#### Final minute / Último minuto

Highlights all players. / Destaca todos os jogadores.
