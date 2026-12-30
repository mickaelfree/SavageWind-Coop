# Savage Wind Co-op sur Legion Go · Originale et Blood

**À 20 W, les deux versions tiennent 30 FPS par joueur avec le plafond habituel.**
Sans plafond, Blood réduit d’environ 70 % la part des images qui prennent plus de 40 ms
pour chacun des deux joueurs. La moyenne baisse de 0,75 FPS pour J1 et varie de 0,02 FPS pour J2.

![FPS moyens, 1 % bas, part des images dépassant 40 ms et variation des temps de rendu sur les deux vues](Graphiques-Savage-Wind.png)

## Explorer les résultats

| Fichier | Contenu |
| --- | --- |
| [Graphiques interactifs](Graphiques-Savage-Wind.html) | Choix du joueur, de la puissance et du seuil de durée. Télécharger le fichier HTML et l’ouvrir dans un navigateur. Il fonctionne hors ligne. |
| [Graphiques en PDF](Graphiques-Savage-Wind.pdf) | Quatre planches, dont la comparaison avec le moteur natif 0.7.7. |
| [Rapport en PDF](Comparatif-Savage-Wind.pdf) | Résultats par passage, temps de rendu et protocole. |
| [Mesures en CSV](Mesures-Savage-Wind.csv) | Une ligne par joueur et par minute. |
| [Traces au format ZIP](Traces-Savage-Wind.zip) | Durée de chaque image, conditions de test, mesures et méthode de calcul. |

## Conditions et limites

Le 30 décembre 2026, neuf lancements ont fourni **60 044 images en 16 minutes** sur une
Legion Go Z1 Extreme sous Bazzite 45. Les deux joueurs restent immobiles devant le château
d’Hyrule. Chaque vue utilise 1280 × 1600 pixels, sans génération d’images. Gamescope fonctionne
sans sortie sur la dalle. Ces mesures décrivent la cadence du moteur dans cette scène fixe.

La comparaison principale à 20 W sans plafond porte sur 32 459 images. Chaque version a
effectué deux passages de deux minutes, en inversant l’ordre au second passage. À 15 W, le
processeur était bridé et la température variait pendant la mesure. Ces essais sont indicatifs.

La version installée est la 0.7.6.1. Le portage hybride avec Blood 0.0.26 et le témoin natif
utilisent la base 0.7.7. Les résultats incluent les changements de code natif et de compilation.
Ce dossier contient les résultats et les données de mesure. Le code du portage est conservé séparément.
