# 🍷 Le Verromètre

Compagnon de soirée pour **toutes les boissons** — bière, vin, champagne, spiritueux et cocktails. Il suit vos verres en temps réel, vous dit quand boire le prochain, et dans quel état vous serez demain matin.

Page web autonome, sans dépendance, sans serveur, sans collecte de données : un seul fichier `index.html`.

> ⚠️ **Ceci n'est pas un alcootest.** Incertitude de l'ordre de ±30 %. Si vous conduisez, la réponse est zéro verre.

Application sœur du [Bièromètre](https://dads-outils.github.io/bierometre/), dont il reprend le moteur en l'étendant à toutes les boissons.

---

## Ce qu'il apporte en plus du Bièromètre

### Un catalogue de 20 boissons

Chaque boisson porte quatre caractéristiques, et les trois dernières sont celles qui changent tout :

| | volume alcoolisé | degré | **liquide avalé** | **bulles** |
|---|---|---|---|---|
| Pinte de bière | 50 cl | 5° | 500 mL | oui |
| Ballon de vin | 12 cl | 12,5° | 120 mL | non |
| Coupe de champagne | 10 cl | 12° | 100 mL | oui |
| Whisky sec | 4 cl | 40° | 40 mL | non |
| Pastis allongé | 2,5 cl | 45° | **250 mL** | non |

### Le degré effectif

Un pastis titre 45°, mais allongé dans 25 cl d'eau il arrive à l'estomac à **4,5°**. C'est ce degré effectif, et non celui de la bouteille, qui pilote la vitesse d'absorption :

| Degré effectif | Absorption |
|---|---|
| moins de 8 % | un peu ralentie (gros volume à vidanger) |
| 8 à 20 % | la plus rapide |
| 20 à 35 % | ralentie |
| plus de 35 % | nettement ralentie — l'alcool fort retarde la vidange gastrique |

### Les bulles

Les boissons gazeuses accélèrent modestement l'absorption. L'effet est réel mais l'appli le présente comme incertain, et c'est honnête : les études portent sur douze puis vingt-et-un sujets, trois d'entre eux ont absorbé le gazeux **plus lentement**, et pour quatre autres la carbonatation n'a rien changé.

### Le module vessie devient discriminant

À dose d'alcool égale, le choix de la boisson change tout. Pour atteindre la même cible :

- **pastis allongé** → environ 10 passages aux toilettes
- **whisky sec** → environ 2

Quatre centilitres contre deux cent cinquante millilitres avalés : c'est toute la différence.

### Tout est compté en verres standard

Un verre standard contient **10 g d'alcool pur**, quelle que soit la boisson. L'appli affiche en permanence le total, qui se compare directement aux repères de santé publique : 2 par jour, 10 par semaine.

## Hérité du Bièromètre

- **Mode soirée en direct** — boutons « +1 verre » et « +1 verre d'eau », heure réelle enregistrée, journal horodaté, barre d'état collante. L'état survit au rechargement.
- **Étalonnage personnel** — la cible se cale sur votre propre seuil d'ivresse, plafonnée à 0,65 g/L.
- **Capitaine de soirée** — la cible passe à zéro.
- **Demain matin** — alcoolémie au réveil, heure à partir de laquelle le volant redevient envisageable, forme probable.
- **Module autres substances** — déclarer une autre consommation **suspend tout calcul de verres** au lieu d'afficher un chiffre faussement rassurant, et affiche les interactions documentées.
- **Quand appeler le 15** — signes d'alerte et position latérale de sécurité.

## Le modèle

Widmark avec le facteur de diffusion de Seidl, qui dépend du poids **et** de la taille :

```
r_homme = 0,31608 − 0,004821 × P + 0,004632 × T
r_femme = 0,31223 − 0,006446 × P + 0,004466 × T
```

Corrigé de l'âge (−0,22 % d'eau corporelle par année au-delà de 25 ans) et de la composition corporelle (−4 % à +7 %). Élimination hépatique de 0,12 à 0,20 g/L par heure selon la fréquence de consommation.

Chaque verre porte ses propres grammes et sa propre durée d'absorption, ce qui permet de mélanger les boissons dans une même soirée.

Diurèse d'après Eggleton : environ 10 mL d'urine par gramme d'éthanol, en plus du liquide avalé.

## Utilisation

```bash
git clone https://github.com/dads-outils/verrometre.git
cd verrometre
open index.html
```

Aucune installation, aucun build, aucune dépendance externe.

## Repères de sécurité

- Seuil légal en France : **0,5 g/L**, et **0,2 g/L** en permis probatoire ou pour les conducteurs professionnels
- Repères de santé publique : 2 verres standard par jour maximum, pas tous les jours, 10 par semaine au plus
- Zéro alcool en cas de grossesse, de traitement médicamenteux ou d'antécédents de dépendance
- **Alcool Info Service : 0 980 980 930** — **Drogues Info Service : 0 800 23 13 13**

## Sources

- Santé publique France — [repères de consommation et verre standard](https://www.santepubliquefrance.fr/alcool/comment-reduire-les-risques-de-la-consommation-dalcool)
- [Drogues Info Service](https://www.drogues-info-service.fr) — interactions entre substances
- Vidal — [la polyconsommation de substances psychoactives](https://www.vidal.fr/actualites/38218-la-polyconsommation-de-substances-psychoactives.html)
- Observatoire européen des drogues — [polytoxicomanie](https://www.euda.europa.eu/publications/mini-guides/polydrug-use-health-and-social-responses_fr)

## Licence

Tous droits réservés — voir [LICENSE](LICENSE).
