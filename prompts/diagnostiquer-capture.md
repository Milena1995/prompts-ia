# Diagnostiquer une capture d'écran

- **Objectif** : comprendre une erreur affichée à l'écran et trouver quoi tester
- **Modèle testé** : pas encore testé sur un cas réel
- **Dernière mise à jour** : 2026-12-25
- **Inspiré de** : [tutoriel Claude AI de Dr. Firas, partie 4](https://automatisation.notion.site/Tutoriel-Claude-AI-pour-les-d-butants-Formation-compl-te-39e3d6550fd981268566ca9c811ff15c), réécrit. Raisons des changements : [audit](../recherches/2026-12-25-audit-tutoriel-claude.md)

Avant l'envoi : vérifier les onglets, favoris, notifications et données visibles.

## 1. Diagnostic

```text
Voici une capture d'écran d'un problème.
Ce que je faisais : {{action}}. Depuis quand : {{moment}}. Déjà essayé : {{essais}}. Appareil et logiciel : {{environnement}}.
Mon hypothèse : {{hypothèse_ou_aucune}}.

Je ne suis pas technicien. Réponds dans cet ordre :
1. Ce que tu vois : message et code exacts.
2. Ce que cela veut dire, en deux phrases simples.
3. Les causes possibles, de la plus à la moins probable, avec l'indice visible qui soutient chacune. Dis si la capture ne permet pas de choisir entre elles.
4. Les tests à faire, du plus rapide au plus technique. Pour chacun : quoi faire, et ce que chaque résultat permet de conclure.
5. Ce qu'il te faudrait pour être sûr.

Vérifie mon hypothèse avec les faits. Dis clairement si elle est fausse, juste ou impossible à trancher.
Sépare ce que tu vois de ce que tu supposes. Préviens-moi avant tout test qui supprime des données ou change un réglage important.
```

## 2. Expliquer simplement

```text
Explique ce problème à une personne qui n'utilise presque jamais d'ordinateur.
Une seule analogie du quotidien, 100 mots maximum, aucun terme technique. Si l'analogie est inexacte sur un point important, dis-le.
Termine par la première chose à faire.
```

## 3. Garder une fiche réutilisable

```text
Fais de notre échange un arbre de décision en texte :
test -> si oui / si non -> test suivant ou action.
Commence par le test le plus rapide et sans risque. Termine chaque branche par une solution ou par la personne à contacter, avec les informations à lui donner.
N'attribue le problème à {{service}} que si les tests précédents écartent les autres causes.
```

## Variables

| Variable | Description | Exemple |
| --- | --- | --- |
| `{{action}}` | Ce que je faisais | j'ouvrais le site de ma banque |
| `{{essais}}` | Ce que j'ai déjà testé | redémarrage, autre navigateur |
| `{{hypothèse_ou_aucune}}` | Mon idée de la cause | erreur 404 |

## Notes

- Donner l'hypothèse comme une question à vérifier, pas comme un fait, réduit le risque que Claude la suive par politesse.
- Copier le message d'erreur en texte quand c'est possible.
