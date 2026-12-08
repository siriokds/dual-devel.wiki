[English](https://github.com/siriokds/dual-devel/wiki/Connect-an-RC-player) · **Italiano**

## Dual suona la musica in un player a parte

Dalla versione 2.11.0 Dual non suona più da sé i file audio. Quando premi **F3** su un file di musica, Dual lo passa a un **player RC**: un'app a parte che parla **Player RC**, la lingua di Dual per comandare un player a distanza. Dual dice al player che cosa suonare, e il player lo suona nella sua finestra, con i suoi motori audio.

Va bene qualunque app che parla Player RC. La nostra è **Dual Player**. La colleghi una volta sola, nelle impostazioni di Dual.

## Collegare Dual Player

1. In **Dual Launcher**, installa **Dual Player**. Con lui arrivano i suoi motori audio, **dual-audio**.
2. In Dual, apri **Dual ▸ Impostazioni…** e scegli **Audio ▸ Player esterno RC** (*External RC player* nella schermata).
3. Trascina **Dual Player** dalla cartella **Applicazioni** nel riquadro sotto **L'app del player**. Il riquadro diventa blu e dice **Rilascia per usarla** (*Release to use it*): rilascia. Puoi anche fare clic su **Scegli…**, o sul riquadro vuoto, e scegliere Dual Player.

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-drag-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-drag-dark.png" alt="Impostazioni, Player esterno RC: l'icona di Dual Player trascinata sul riquadro, che diventa blu e dice Rilascia per usarla" width="85%">
</picture>
</p>

4. Dual controlla subito l'app. Il riquadro diventa una scheda con l'icona del player, il suo nome e una capsula verde **Player RC · audio**.
5. Fai clic su **Prova collegamento** (*Test Connection*). Dual avvia Dual Player e si collega: la riga verde **Avviato e collegato: Dual Player 0.1.0** (*Started and connected*) dice che funziona.
6. Fai clic su **OK** per salvare.

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-connected-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-connected-dark.png" alt="Impostazioni, Player esterno RC: la scheda di Dual Player con la capsula verde e, sotto Prova collegamento, la riga verde Avviato e collegato: Dual Player 0.1.0" width="85%">
</picture>
</p>

Da lì in poi, **F3** su un file di musica lo suona in Dual Player.

## Quali file vanno al player

Lo decidono le regole di **Visualizzatori (F3)**: una regola con **Plugin: Player esterno RC** manda i suoi file al player. Dual ha già le regole per i suoi formati audio. Le vedi e le cambi in **Impostazioni ▸ Visualizzatori (F3)**.

## Se qualcosa non va

- **F3 dice «Manca il player»**: non c'è ancora un player collegato. Segui i passi qui sopra.
- **Una capsula rossa «Rifiutata»** sulla scheda: Dual non può usare quell'app, e la riga rossa sotto la scheda dice perché. Per esempio, l'app non parla Player RC, o non è un player audio.
- **«Non c'è più»**: l'app è stata spostata o cancellata. Trascinala di nuovo dal suo posto nuovo.
- **Per cambiare player**, trascina l'altra app sulla scheda. La **✕** in alto a destra sulla scheda toglie il player.
