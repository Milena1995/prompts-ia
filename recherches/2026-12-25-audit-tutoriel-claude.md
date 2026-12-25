# Audit des prompts du tutoriel « Claude AI pour les débutants »

- **Date** : 2026-12-25
- **Question** : les prompts de ce tutoriel sont-ils bons, et que changer d'après la documentation et la recherche ?
- **Page étudiée** : [tutoriel de Dr. Firas](https://automatisation.notion.site/Tutoriel-Claude-AI-pour-les-d-butants-Formation-compl-te-39e3d6550fd981268566ca9c811ff15c), 6 parties

## En bref

La base est bonne : contexte précis, format demandé, sources exigées, lecture séparée de l'interprétation. Les prompts sur les documents et les images demandaient surtout des retouches. L'automatisation des réseaux sociaux avait un vrai défaut : elle pouvait publier deux fois le même post.

Les textes d'origine ne sont pas recopiés, car ils appartiennent à leur auteur. Le dépôt contient des versions réécrites, avec un lien vers la page.

## Verdict par partie

| Partie | Verdict | Principal changement | Nouvelle version |
| --- | --- | --- | --- |
| 1. Modèle universel | Bon, à ajuster | Rôle facultatif, ajout des critères de réussite et des raisons | [demande-universelle](../prompts/demande-universelle.md) |
| 2. Documents | Très bon | Extrait exact et page exigés, règles posées dès le premier message | [analyser-document](../prompts/analyser-document.md) |
| 3. Notion | Bon | Lien de la page parente, arrêt si doublon, secrets masqués, relecture | [creer-page-notion](../prompts/creer-page-notion.md) |
| 4. Scan | Bon, prudence | Tampons et notes transcrits au lieu d'être ignorés, vérification humaine avant usage | [lire-document-scanne](../prompts/lire-document-scanne.md) |
| 4. Capture d'écran | Très bon | Hypothèse à vérifier, tests qui départagent les causes | [diagnostiquer-capture](../prompts/diagnostiquer-capture.md) |
| 5. Cowork | Moyen | Règles contradictoires retirées, accord demandé avant une action irréversible | [configurer-cowork](../prompts/configurer-cowork.md) |
| 6. Réseaux sociaux | À ne pas utiliser tel quel | Validation humaine, protection contre les doublons | [equipe-editoriale](../prompts/equipe-editoriale.md) |

## Problèmes précis

1. **Double publication (partie 6).** Le tutoriel programme les posts à l'étape 5, puis déplace le fichier d'idée à l'étape 7. Si l'étape 6 échoue, ou si un seul réseau a reçu le post, le fichier reste en attente et tout repart le lendemain. La nouvelle version note chaque envoi avant et après.
2. **Publication sans relecture (partie 6).** Le premier prompt publie directement. Il s'appuie sur une note que Claude donne à son propre texte.
3. **Consignes contradictoires (partie 5).** Les préférences interdisent tout texte à compléter, mais les instructions globales demandent d'écrire [INFO MANQUANTE]. Elles demandent aussi un plan avant l'exécution sans dire s'il faut attendre un accord.
4. **Tampons et notes manuscrites ignorés (partie 4).** Sur une ordonnance, une note manuscrite peut changer la dose.
5. **Fichiers de contexte lus automatiquement (partie 5).** L'aide officielle consultée ne le confirme pas. Il faut le demander dans les instructions.

## Ce que dit la recherche

| Idée du tutoriel | Ce que montrent les sources | Conséquence |
| --- | --- | --- |
| Donner un rôle d'expert | 162 rôles testés sur 9 modèles ouverts : pas de gain d'exactitude en général. Préciser le public aide un peu plus [1]. Anthropic conseille un rôle pour le ton et le cadre [2]. | Rôle facultatif, lecteur obligatoire |
| Une question par message | Quand les consignes arrivent au compte-gouttes, les résultats baissent de 39 % en moyenne, sur 15 modèles [3]. | But et règles au premier message, puis une question à la fois |
| « Base-toi uniquement sur le document » | Conseil confirmé, comme les citations exactes et le droit de dire « je ne sais pas ». Le risque d'erreur baisse sans disparaître [4]. | Extrait et page exigés, contrôle humain |
| Colonne « confiance » | Les modèles d'image étudiés sont souvent trop sûrs d'eux [5]. | Raison du doute et comparaison avec l'original |
| « Corrige-moi si je me trompe » | Aucun modèle testé ne corrige plus de 43 % des idées fausses de patients sans consigne spéciale. Une consigne de méfiance aide, mais fait aussi rejeter des questions justes [6]. | Verdict à trois issues : fausse, juste, impossible à trancher |
| Note de 8/10 avant publication | Les modèles jugent leurs propres textes avec indulgence, même avec une grille objective [7]. | Relecture humaine |
| Majuscules et interdits | Anthropic conseille un ton normal et des consignes positives, avec leur raison [2]. | Moins d'interdits, mieux expliqués |

## Limites

- Les nouvelles versions n'ont pas encore été testées sur de vrais documents.
- Plusieurs études portent sur des modèles plus anciens ou différents de ceux de Claude aujourd'hui. Les chiffres donnent une tendance, pas une prévision.
- Les études ont été lues à travers les résumés de Lacuna Research, pas en texte intégral.

## Points du tutoriel qui ont changé

- L'aide de Claude place les instructions globales dans « Instructions for Claude » pour les comptes passés à la nouvelle interface [8].
- Les tâches programmées tournent dans le cloud, sauf si elles utilisent un dossier local [9].
- Le dépôt Blotato contient maintenant 9 skills, et non 7 [10].

## Sources

Consultées le 2026-12-25.

1. [When "A Helpful Assistant" Is Not Really Helpful](https://lacuna.tiptreesystems.com/work/when-a-helpful-assistant-is-not-really-helpful), EMNLP Findings 2024
2. [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), Anthropic
3. [LLMs Get Lost In Multi-Turn Conversation](https://lacuna.tiptreesystems.com/work/llms-get-lost-in-multi-turn-conversation), ICLR 2026
4. [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations), Anthropic
5. [Object-Level Verbalized Confidence Calibration in Vision-Language Models](https://lacuna.tiptreesystems.com/work/object-level-verbalized-confidence-calibration-in-vision), prépublication 2025
6. [Cancer-Myth](https://openreview.net/forum?id=fOXLhZIaUj), ICLR 2026
7. [Self-Preference Bias in Rubric-Based Evaluation](https://lacuna.tiptreesystems.com/work/self-preference-bias-in-rubric-based-evaluation-8y8d), COLM 2026
8. [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude), aide Claude
9. [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork), aide Claude
10. [blotato-skills](https://github.com/Blotato-Inc/blotato-skills), GitHub

## À creuser

- Tester chaque prompt sur trois cas réels et noter les corrections nécessaires.
