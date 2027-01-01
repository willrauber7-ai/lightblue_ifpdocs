### Pilot shield / Escudo do Piloto

> [!NOTE|style:flat|label:Note / Nota]
> The Pilot shield uses and references much of the code from [VoyageDB](https://github.com/DBmaoha)'s [Bleedout mode](https://github.com/DBmaoha/Super.Mixed.Game/blob/main/mod/scripts/vscripts/modifiers/modifier_bleedout.gnut) and [Pilot shield battery](https://github.com/DBmaoha/Super.Mixed.Game/blob/main/mod/scripts/vscripts/pilotutil/pilot_shield_battery.gnut). Thank you!
>
> O escudo do Piloto utiliza e referencia grande parte do código do [modo Bleedout](https://github.com/DBmaoha/Super.Mixed.Game/blob/main/mod/scripts/vscripts/modifiers/modifier_bleedout.gnut) e da [bateria do escudo do Piloto](https://github.com/DBmaoha/Super.Mixed.Game/blob/main/mod/scripts/vscripts/pilotutil/pilot_shield_battery.gnut) de [VoyageDB](https://github.com/DBmaoha). Muito obrigado!

Pilots now have a shield with 100 health. / Os Pilotos agora têm um escudo com 100 pontos de vida.

> Inspired by Apex! / Inspirado em Apex!

Embarking your Titan or using batteries restores your shield. / Embarcar no seu Titã ou usar baterias restaura seu escudo.

Pilots can use collected batteries in the `GUI menu`. Green batteries take 1.0 s to use and yellow batteries take 1.5 s.
<br/>Os Pilotos podem usar baterias coletadas no `menu GUI`. As baterias verdes levam 1,0 s para serem usadas e as amarelas, 1,5 s.

> [!TIP|style:flat|label:Tips / Dicas]
> Batteries can be used in the `GUI menu` or directly by holding the `Boost key (default C)`.
>
> As baterias podem ser usadas no `menu GUI` ou diretamente mantendo pressionada a `tecla de Reforço (C por padrão)`.

> [!NOTE|style:flat|label:Note / Nota]
> If you cannot find the key, check **Settings - Controls - Key Bindings**, under `Activate Boost (Multiplayer)`.
>
> Se não encontrar a tecla, consulte **Configurações - Controles - Ajuste de teclas**, em `Ativar Reforço (Multijogador)`.

> [!WARNING|style:flat|label:Warning / Aviso]
> The shield passes <strong><font color="#852d12">excess damage on to the Pilot</font></strong>.
>
> That is, when taking damage <strong><font color="#852d12">greater than the shield's remaining health</font></strong>, the shield breaks and <strong><font color="#852d12">the remaining damage is applied directly to the Pilot</font></strong>, injuring or killing them.
>
> O escudo transfere <strong><font color="#852d12">o dano excedente ao Piloto</font></strong>.
>
> Ou seja, quando se recebe um dano <strong><font color="#852d12">maior do que a vida restante do escudo</font></strong>, ele se rompe e <strong><font color="#852d12">o dano restante é aplicado diretamente ao Piloto</font></strong>, ferindo-o ou matando-o.

> [!ATTENTION|style:flat|label:Attention / Atenção]
> Electric Smoke damage <strong><font color="#dc3545">bypasses the shield and additionally deals 50% damage directly to the Pilot</font></strong>.
>
> Arc Grenades and Plasma Blast Grenades <strong><font color="#dc3545">destroy the shield immediately</font></strong>.
>
> O dano da Fumaça Elétrica <strong><font color="#dc3545">ignora o escudo e causa adicionalmente 50% do dano diretamente ao Piloto</font></strong>.
>
> Granadas de Arco e Granadas de Explosão de Plasma <strong><font color="#dc3545">destroem o escudo imediatamente</font></strong>.
