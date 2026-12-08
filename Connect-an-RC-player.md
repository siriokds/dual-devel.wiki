**English** · [Italiano](https://github.com/siriokds/dual-devel/wiki/Collegare-un-player-RC)

## Dual plays music in a separate player

From version 2.11.0 Dual no longer plays audio files itself. When you press **F3** on a music file, Dual hands it to an **RC player**: a separate app that speaks **Player RC**, the remote-control language of Dual. Dual tells the player what to play, and the player plays it in its own window, with its own audio engines.

Any app that speaks Player RC will do. Ours is **Dual Player**. You connect it once, in Dual's settings.

## Connect Dual Player

1. In **Dual Launcher**, install **Dual Player**. Its audio engines, **dual-audio**, come with it.
2. In Dual, open **Dual ▸ Settings…** and pick **Audio ▸ External RC player**.
3. Drag **Dual Player** from the **Applications** folder onto the box under **The player's app**. The box turns blue and says **Release to use it**: release. You can also click **Choose…**, or the empty box, and pick Dual Player.

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-drag-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-drag-dark.png" alt="Settings, External RC player: the Dual Player icon dragged onto the box, which turns blue and says Release to use it" width="85%">
</picture>
</p>

4. Dual checks the app at once. The box becomes a card with the player's icon, its name and a green **Player RC · audio** badge.
5. Click **Test Connection**. Dual starts Dual Player and connects to it: the green line **Started and connected: Dual Player 0.1.0** says it works.
6. Click **OK** to save.

<p align="center">
<picture>
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-connected-light.png">
<img src="https://raw.githubusercontent.com/wiki/siriokds/dual-devel/images/connect-player-connected-dark.png" alt="Settings, External RC player: the Dual Player card with the green badge and, under Test Connection, the green line Started and connected: Dual Player 0.1.0" width="85%">
</picture>
</p>

From then on, **F3** on a music file plays it in Dual Player.

## Which files go to the player

The **Viewers (F3)** rules decide: a rule with **Plugin: External RC player** sends its files to the player. Dual comes with rules for its audio formats. You can see and change them in **Settings ▸ Viewers (F3)**.

## If something is wrong

- **F3 says "No player"**: no player is connected yet. Follow the steps above.
- **A red "Refused" badge** on the card: Dual cannot use that app, and the red line under the card says why. For example, the app does not speak Player RC, or it is not an audio player.
- **"No longer there"**: the app was moved or deleted. Drag it in again from its new place.
- **To change player**, drag the other app onto the card. The **✕** at the top right of the card removes the player.
