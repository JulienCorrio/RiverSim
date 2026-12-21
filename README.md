![River Sim 2.4 — Exemple fictif au flop avec deux as contre un adversaire](assets/river-sim.svg)

# River Sim 2.4

**River Sim est une application Mac d’aide à la décision mathématique au poker.** Elle permet d’étudier une main de Texas Hold’em et de voir comment les probabilités évoluent à mesure que le plateau se complète. Elle fonctionne dans sa propre fenêtre, sans Chrome ni extension.

> **Betclic et autres plateformes de poker en argent réel**
>
> RiverSim fonctionne avec Betclic. Cette compatibilité peut évoluer. **N’utilisez jamais River Sim pendant une partie de poker sur Betclic.** Le [règlement de Betclic (p. 155–156)](https://dam.begmedia.com/account/terms-and-conditions/BetclicFr/Fr/PDF/8.2.pdf#page=155) interdit notamment les outils qui indiquent en temps réel quelles actions jouer. Vous êtes responsable de votre utilisation de River Sim et du respect du règlement en vigueur sur chaque plateforme.
>
> River Sim est indépendant de tout opérateur. Son usage est réservé aux simulations sans argent réel qui autorisent l’analyse et à l’étude hors partie de mains terminées dont l’utilisation est permise.

## Étudier une main

Avec **A♠ A♥** sur un flop **K♠ 7♦ 2♣**, l’exemple intégré donne les probabilités suivantes face à un adversaire dont les cartes sont tirées au hasard.

| Victoire seule | Partage | Défaite |
| :---: | :---: | :---: |
| **88,7 %** | **0,1 %** | **11,2 %** |

Ces valeurs dépendent des cartes connues et du nombre de joueurs encore en jeu. Elles ne tiennent pas compte du comportement de l’adversaire. La probabilité de victoire seule exclut les partages.

- **Démo** fait avancer une main fictive du préflop à la rivière.
- **Image** analyse une capture locale. Vérifiez les cartes et le nombre de joueurs, vous compris.
- **Combinaison à la rivière** indique la probabilité de terminer avec une paire, un brelan, une couleur ou une autre combinaison.
- **Capsule** réduit le panneau aux trois probabilités principales.

Face à un seul adversaire, dès le flop, River Sim examine toutes les distributions possibles. Dans les autres situations, le moteur simule 40 000 tirages.

<h3>Une main en mode Démo</h3>
<p>Cliquez sur <strong>Tour suivant</strong> pour révéler les cartes et voir les probabilités évoluer.</p>
<p align="center"><img width="48%" src="assets/flop.png" alt="Au flop, deux as face à un adversaire donnent 88,7 % de chances de victoire."> <img width="48%" src="assets/river.png" alt="À la rivière, le neuf et le valet de pique ramènent les chances de victoire à 82,7 %."></p>
<p>Cliquez sur <strong>Démo</strong> en haut du panneau pour afficher la capsule. Cliquez dessus pour revenir à la vue complète.</p>
<p align="center"><img width="440" src="assets/capsule.png" alt="Capsule à la rivière avec 82,7 % de victoire, 0,1 % de partage et 17,2 % de défaite."></p>

## Installation sur Mac

**[Télécharger River Sim 2.4 pour Mac](https://github.com/JulienCorrio/RiverSim/raw/refs/heads/main/RiverSim-Mac-2.4.zip)** · [Notes de version et empreinte SHA-256](RELEASE.md)

**Configuration requise** — Mac Apple Silicon, macOS 14 ou version ultérieure.

1. Décompressez l’archive `RiverSim-Mac-2.4.zip`.
2. Glissez `River Sim.app` dans le dossier Applications, puis ouvrez-la.
3. Vérifiez la main fictive avec **Démo**. Aucune capture d’écran n’est nécessaire pour cet essai.

L’application est signée localement et n’a pas été notariée par Apple. macOS peut bloquer son ouverture. Les éditions Windows et Linux ne sont pas distribuées dans cette version.

## Stabilité de la lecture

Deux lectures concordantes confirment les cartes. Une image immobile conserve l’affichage. En cas de lecture incomplète, le voyant orange signale que les dernières valeurs sont provisoires, pendant 2,4 secondes au maximum et jusqu’à deux lectures manquées. Si le signal est interrompu, les probabilités disparaissent. **Nouvelle main** efface la lecture précédente.

## Responsabilité de l’utilisateur

> **Toute utilisation frauduleuse ou contraire au règlement d’une plateforme est interdite.**
>
> En tant qu’auteur de River Sim, je n’autorise ni la triche, ni la collusion, ni le contournement des règles, ni l’assistance en jeu interdite. Chaque utilisateur doit vérifier les règles applicables avant toute utilisation. Il répond de ses actes et des décisions qu’il prend.
>
> **Dans les limites permises par la loi applicable, je décline toute responsabilité pour les conséquences d’un usage frauduleux, interdit ou détourné de River Sim par un utilisateur**, notamment les pertes financières, les sanctions, les restrictions de compte ou les litiges avec un opérateur qui en résultent. Cette mention ne supprime aucun droit ni aucune responsabilité que la loi ne permet pas d’écarter.
>
> Les cartes et le nombre de joueurs peuvent être mal reconnus. Les probabilités calculées ne garantissent aucun résultat ni aucun gain. Le jeu en argent réel expose à des pertes et à un risque de dépendance.
