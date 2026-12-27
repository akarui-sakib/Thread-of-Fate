<p align="center">
  <a href="https://akarui-sakib.github.io/Thread-of-Fate/"><img src="media/cover.png" width="100%" alt="Thread of Fate • 80 seconds • One life, one chance"></a>
</p>

<p align="center">
  <a href="https://akarui-sakib.github.io/Thread-of-Fate/"><img src="media/play.png" width="200" alt="Play Now"></a>
  &nbsp;
  <a href="media/trailer.mp4"><img src="media/watch.png" width="200" alt="Watch the 20-second trailer"></a>
</p>

<h3 align="center">Can you save Gwen this time?</h3>

<p align="center">
  Run through the city, swing over the rooftops and land five web shots before the clock runs out.<br>
  One hit ends the run. The next attempt puts different obstacles in your way.
</p>

<p align="center">
  <a href="media/trailer.mp4"><img src="media/run.gif" width="640" alt="Gameplay loop showing a manhole jump, wall swing, rooftop gunner and boss battle"></a><br>
  <a href="media/trailer.mp4">Watch with sound · 0:20</a> &nbsp; / &nbsp; <a href="#controls">Controls</a> &nbsp; / &nbsp; <a href="#inside-the-game">Inside the game</a>
</p>

## The route

| 01 · Street run | 02 · Swing up |
|:---|:---|
| ![Spider-Man jumping over an open manhole](media/street.png) | ![A web catches the roof above the wall](media/swing.png) |
| Jump open manholes and wrecks. Slide under drones. | Wait for the prompt. A regular jump won't clear the wall. |
| **03 · Rooftop chase** | **04 · The final fight** |
| ![Web shot flying toward a rooftop gunner](media/roofs.png) | ![Spider-Man firing at the green rooftop boss](media/titan.png) |
| One web stops a gunner. A bullet already in flight can still hit you. | Slide under plasma, jump the bombs and fire when the shield drops. |

**The clock** counts down from 1:20. You have 30 seconds on the street, 30 on the rooftops and 20 for the boss. Both wall swings are manual. Beat the timer to unlock the clock tower finale.

## Controls

| Move | Keyboard | Touch |
|---|---|---|
| Jump | <kbd>W</kbd> or <kbd>↑</kbd> or <kbd>Space</kbd> | Tap **Jump** or swipe up on the left |
| Slide | <kbd>S</kbd> or <kbd>↓</kbd> | Tap or hold **Slide**, or swipe down on the left |
| Shoot web | <kbd>X</kbd> or <kbd>Enter</kbd> or double-tap <kbd>Space</kbd> | Tap **Shoot Web** |
| Swing up | Hold <kbd>W</kbd> or <kbd>↑</kbd> and press <kbd>Space</kbd> | Double-tap **Jump** at the wall |

> **Tip** · Use **X** to shoot while keeping your feet on the roof. The first press of a double Space also triggers a jump.

## Inside the game

- **HTML5 Canvas** draws the city in scrolling layers. A low-resolution pixel grid gives the sprites and streets their stepped edges.
- **Vanilla JavaScript** handles movement, collisions, randomized encounters and the timed rescue sequence. The obstacle generator rules out immediate repeats and leaves recovery time between hazards.
- **CSS and Pointer Events** adapt the layout to portrait and landscape screens and let players use both thumbs.
- **Web Audio API** synthesizes action sounds and plays the embedded voice cue.

<details>
<summary><strong>Run locally or explore the source</strong></summary>

Download <a href="index.html">index.html</a> and open the saved file in a browser. The game works offline. No package installation or build step is needed. The <code>media/</code> folder is only for this README.

To explore the code, start with <code>start()</code> for course generation, <code>step()</code> for collision and timing, <code>play()</code> for rendering and <code>film()</code> for the ending.

</details>

---

<p align="center">
  <strong>Thread of Fate</strong> · A fan project by <a href="https://github.com/akarui-sakib">@akarui-sakib</a><br>
  <sub>Spider-Man, Gwen Stacy and the Lizard are Marvel characters. All rights belong to their respective owners. This unofficial fan game is not affiliated with or endorsed by Marvel.</sub>
</p>
