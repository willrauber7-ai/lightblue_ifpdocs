## Rodeo / Rodeio

Uses the classic rodeo mechanic. / Usa a mecânica clássica de rodeio.

> [!NOTE|style:flat|label:Note / Nota]
> Classic rodeo has been fixed and improved by [VoyageDB](https://github.com/DBmaoha)! Many thanks.
>
> Damage is algorithmically balanced; all weapons (some special weapons are balanced separately) have a <strong><font color="#17a2b8">kill time of 2.0±0.2 seconds when dismantling a Titan with 15000 health</font></strong>.
>
> O rodeio clássico foi corrigido e aperfeiçoado por [VoyageDB](https://github.com/DBmaoha)! Muito obrigado.
>
> O dano é equilibrado por algoritmo; todas as armas (algumas especiais são equilibradas separadamente) têm <strong><font color="#17a2b8">tempo de eliminação de 2,0±0,2 segundos ao desmontar um Titã com 15000 de vida</font></strong>.

Increased the effective range of Titan rodeo; it is possible to initiate the climbing action farther away.
<br/>O alcance efetivo do rodeio de Titãs foi aumentado; é possível iniciar a escalada a uma distância maior.

When jumping off during rodeo, dismount velocity is increased. Holding a direction key closer to the direction the target Titan faces reduces the speed gained (minimum 0.6×).
<br/>Ao saltar do Titã durante o rodeio, a velocidade de saída é aumentada. Quanto mais próxima a direção mantida nas teclas for daquela para a qual o Titã está voltado, menor será a velocidade adquirida (mínimo de 0,6×).

> [!NOTE|style:flat|label:Note / Nota]
> This references the real-life principle that pushing off with the legs produces much more force than pushing away with the arms.
>
> Isso se inspira no princípio real de que impulsionar-se com as pernas gera muito mais força do que usar os braços.

### Basic rodeo logic / Introdução à lógica do rodeio

When rodeoed, the enemy Pilot **always removes the Titan's battery**.
<br/>Ao sofrer um rodeio, o Piloto inimigo **sempre remove a bateria do Titã**.

> If the Pilot already carries a battery, the removed battery drops on the ground. / Se o Piloto já tiver uma bateria, a bateria removida cai no chão.

After removing the battery, the Pilot can draw their weapon and attack the battery compartment to doom the Titan quickly.
<br/>Após remover a bateria, o Piloto pode sacar sua arma e atacar o compartimento da bateria para levar rapidamente o Titã ao estado condenado.

Without a friendly Pilot replenishing the battery **(embarking with your own battery does not work)**, the next enemy rodeo Pilot **can draw their weapon directly without removing another battery**.
<br/>Sem que um Piloto aliado reponha a bateria **(embarcar com uma bateria própria não funciona)**, o próximo Piloto inimigo a fazer rodeio **pode sacar sua arma sem precisar remover outra bateria**.

> Well... imagine a reactor torn open and a teammate repairing it with a welding gun. Surely that is how it works!
>
> Bem... imagine um reator aberto e um aliado consertando-o com uma pistola de solda. Certamente é assim!

> [!ATTENTION|style:flat|label:Attention / Atenção]
> After battery removal, `Reactor exposed / Reator exposto` will appear after your Titan's name. <strong><font color="#dc3545">Everybody can see it</font></strong>, so be careful!
>
> Após a remoção da bateria, `Reactor exposed / Reator exposto` será exibido depois do nome do seu Titã. <strong><font color="#dc3545">Todos podem vê-lo</font></strong>; tenha cuidado!

> [!TIP|style:flat|label:Tips / Dicas]
> If you're being rodeoed without Electric Smoke, try disembarking and firing at the rodeoing Pilot. The Titan cooperates by lowering its head and remaining still.
>
> Se estiver sofrendo um rodeio sem Fumaça Elétrica, tente desembarcar e atirar no Piloto montado. O Titã cooperará abaixando a cabeça e ficando parado.

> [!NOTE|style:flat|label:Note / Nota]
> Removing the battery during rodeo <strong><font color="#17a2b8">no longer interrupts cloaking</font></strong>.
>
> Rodeo battery-removal damage <strong><font color="#17a2b8">bypasses shields and damages the chassis directly</font></strong>.
>
> Remover a bateria durante o rodeio <strong><font color="#17a2b8">não interrompe mais a camuflagem</font></strong>.
>
> O dano causado pela remoção de uma bateria em rodeio <strong><font color="#17a2b8">ignora os escudos e atinge diretamente o chassi</font></strong>.

## Battery mechanics / Mecânica das baterias

Green battery restores 1 health bar + full shield, and 40% core.
<br/>A bateria verde restaura 1 barra de vida + escudo completo e 40% do núcleo.

Yellow battery restores 1 health bar + full shield, and 20% core.
<br/>A bateria amarela restaura 1 barra de vida + escudo completo e 20% do núcleo.

> Yellow batteries can pull a Titan out of the doomed state. / Baterias amarelas podem tirar um Titã do estado condenado.

If a dying Titan still has an unremoved battery, it drops one.
<br/>Se um Titã destruído ainda tiver uma bateria não removida, soltará uma.

> 50% chance of green, 50% chance of yellow. / 50% de chance de verde, 50% de chance de amarela.

Batteries can be selected and dropped in the `GUI menu`.
<br/>As baterias podem ser selecionadas e descartadas no `menu GUI`.

> [!TIP|style:flat|label:Tips / Dicas]
> Besides selecting discard in the `GUI menu`, you can quickly discard a battery by holding the `Titan Utility key (default G)` while the menu is closed.
>
> Além de selecionar descarte no `menu GUI`, pode-se descartar rapidamente uma bateria mantendo pressionada a `tecla de habilidade utilitária do Titã (G por padrão)` com o menu fechado.

> [!NOTE|style:flat|label:Note / Nota]
> If you cannot find the key, check **Settings - Controls - Key Bindings**, under `Titan Utility`.
>
> Se não encontrar a tecla, consulte **Configurações - Controles - Ajuste de teclas**, em `Habilidade utilitária do Titã`.

> I never understood why batteries cannot be dropped in vanilla TTF2. Could this be [SCP-198](https://scp-wiki-cn.wikidot.com/scp-198)?
>
> Nunca entendi por que as baterias não podem ser descartadas no TTF2 original. Será que isto é [SCP-198](https://scp-wiki-cn.wikidot.com/scp-198)?
