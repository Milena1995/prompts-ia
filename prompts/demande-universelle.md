# Demande universelle

- **Objectif** : transformer une demande floue en consigne complète, pour n'importe quelle tâche
- **Modèle testé** : pas encore testé sur un cas réel
- **Dernière mise à jour** : 2026-12-25
- **Inspiré de** : [tutoriel Claude AI de Dr. Firas, partie 1](https://automatisation.notion.site/Tutoriel-Claude-AI-pour-les-d-butants-Formation-compl-te-39e3d6550fd981268566ca9c811ff15c), réécrit. Raisons des changements : [audit](../recherches/2026-12-25-audit-tutoriel-claude.md)

## Prompt

Supprimer les lignes inutiles : une question simple n'a besoin que de la tâche et du format.

```text
<contexte>
Je suis {{mon_rôle}}. Ce travail sert à {{but_concret}}.
Il sera lu par {{destinataire}}, qui sait déjà {{ce_qu_il_sait}} et doit pouvoir {{ce_qu_il_doit_faire_ensuite}}.
</contexte>

<source>
{{texte_ou_données}}
</source>

<tâche>
{{verbe_d_action}} {{objet_précis}}.
</tâche>

<format>
{{structure}}, {{longueur}}, ton {{ton}}.
</format>

<critères>
Le résultat est réussi si :
- {{critère_vérifiable_1}}
- {{critère_vérifiable_2}}
Limite à respecter : {{contrainte}}, parce que {{raison}}.
</critères>

S'il manque une information qui changerait le résultat, pose-moi tes questions en une seule fois avant de commencer. Pour le reste, choisis l'hypothèse la plus probable et signale-la à la fin. N'invente aucun fait, chiffre ou nom : écris [À COMPLÉTER : ...] à l'endroit concerné.
```

## Variables

| Variable | Description | Exemple |
| --- | --- | --- |
| `{{but_concret}}` | À quoi sert le résultat | décider du budget 2027 |
| `{{destinataire}}` | Qui lit | comité de direction |
| `{{critère_vérifiable_1}}` | Ce qu'on peut contrôler en relisant | chaque point contient un chiffre du rapport |
| `{{raison}}` | Pourquoi la limite existe | le lecteur lit sur son téléphone |

## Trois exemples remplis

**Email**

```text
Rédige un email à un client professionnel pour annoncer que sa livraison aura 3 jours de retard. La nouvelle date est le {{date}} et la cause est {{cause}}. Nous offrons {{geste_commercial}}.
Ton factuel et rassurant, 100 mots maximum, objet compris. La nouvelle date doit apparaître dans les deux premières phrases, car c'est ce que le client cherche.
N'ajoute ni promesse ni cause que je n'ai pas données.
```

**Synthèse de rapport**

```text
Le rapport est joint. Le comité de direction doit décider {{décision}} et n'aura pas lu le rapport.
Donne les 5 points qui pèsent le plus sur cette décision, du plus au moins important. Pour chacun : le constat, le chiffre exact avec sa page, et ce qu'il implique.
Termine par ce que le rapport ne permet pas de trancher.
```

**Code**

```text
Écris une fonction Python valider_email(texte) qui renvoie True ou False.
Retire les espaces au début et à la fin, ignore la casse, et renvoie False pour une valeur vide ou qui n'est pas du texte. Vérifie seulement le format, pas l'existence de l'adresse.
Fournis des tests pytest pour les cas valides, invalides et limites, et indique ce que la fonction ne détecte pas.
```

## Notes

- Le rôle (« agis comme un expert ») est facultatif. Il aide pour le ton, pas pour l'exactitude. Décrire le lecteur est plus utile.
- Si le style ou le format compte beaucoup, ajouter 3 à 5 exemples variés, chacun entre `<example>` et `</example>`. Un seul exemple risque d'être imité de trop près.
- Placer un long document au-dessus de la consigne.
