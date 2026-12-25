# Lire un document scanné ou une photo

- **Objectif** : transcrire une image difficile à lire sans que Claude comble les trous
- **Modèle testé** : pas encore testé sur un cas réel
- **Dernière mise à jour** : 2026-12-25
- **Inspiré de** : [tutoriel Claude AI de Dr. Firas, partie 4](https://automatisation.notion.site/Tutoriel-Claude-AI-pour-les-d-butants-Formation-compl-te-39e3d6550fd981268566ca9c811ff15c), réécrit. Raisons des changements : [audit](../recherches/2026-12-25-audit-tutoriel-claude.md)

Avant l'envoi : redresser l'image, couvrir les données personnelles avec des rectangles pleins et exporter en PNG ou JPG. Demander à Claude de ne pas répéter une donnée ne la cache pas.

## 1. Lire

```text
L'image jointe est {{type_de_document}}. Les zones noires sont masquées volontairement : n'essaie pas de les deviner.

Fais seulement une lecture, sans explication ni conseil.
1. Décris les zones visibles et les langues présentes.
2. Transcris {{éléments}} dans un tableau : {{colonnes}} | lecture | raison du doute.

Dans la colonne « lecture », choisis :
- nette : tous les caractères sont lisibles ;
- douteuse : plusieurs lectures sont possibles, donne-les toutes ;
- illisible : écris [illisible] à la place de la valeur.

Recopie les noms inconnus tels quels, même s'ils te semblent mal écrits. Ne te sers pas du sens de la phrase pour compléter un chiffre ou un mot.
Transcris les notes manuscrites et les tampons à part, car ils peuvent modifier le texte imprimé.
Termine par la liste des valeurs que je dois comparer à l'original en premier.
```

Comparer ensuite chaque nombre, date, nom et dose à l'original, y compris les lignes « nettes ».

## 2. Utiliser la transcription corrigée

```text
Voici la transcription que j'ai vérifiée :
<transcription>
{{transcription_corrigée}}
</transcription>

Transforme-la en {{livrable}} pour {{destinataire}}.
Utilise seulement ces informations. Garde visibles les [illisible] et les informations manquantes, sans calculer ni supposer une valeur à leur place.
Ajoute les questions à poser à {{professionnel_ou_service}} pour lever chaque doute.
```

## 3. Traduire un document en plusieurs langues

```text
Transcris le texte en {{langue}} ligne par ligne, puis traduis-le en français.
Tableau : texte original | traduction | lecture (nette, douteuse, illisible).
Si une lecture douteuse change la traduction, donne les deux traductions.
```

## Variables

| Variable | Description | Exemple |
| --- | --- | --- |
| `{{type_de_document}}` | Nature de l'image | une facture scannée |
| `{{colonnes}}` | Champs à relever | article, quantité, prix |
| `{{livrable}}` | Résultat voulu | tableau de dépenses |

## Notes

- **Ordonnance ou document médical** : s'en servir pour préparer des questions, jamais pour décider d'une prise. Faire confirmer le planning par un pharmacien ou un médecin avant de l'utiliser.
- « Nette » reste l'avis de Claude sur sa propre lecture, et les modèles sont souvent trop sûrs d'eux. Seule la comparaison avec l'original compte.
