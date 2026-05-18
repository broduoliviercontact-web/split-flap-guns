# Split-Flap Gun Violence Counter

Compteur split-flap affichant une estimation des morts par armes à feu aux États-Unis.

## Données

- **48 117** morts par armes à feu aux États-Unis (CDC WONDER, 2023)
- Répartition : ~56% suicide, ~41% homicide, ~1% accident, ~1% intervention policière
- Proportionnel au temps écoulé dans l'année courante
- Mise à jour toutes les secondes

## Stack

- HotFX `<hotfx-split-flap>` web component
- Web Audio API (sons mécaniques inline base64)
- Vanilla JS, CSS custom properties
- Déployé sur [here.now](https://here.now)

## Live

https://calm-sonnet-exty.here.now/

## Source

- CDC WONDER — Underlying Cause of Death
- https://wonder.cdc.gov/ucd-icd10.html
