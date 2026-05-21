# Agent Email DevOps — Guide d'utilisation

> Version 1.0.0 — Communication prestataire-to-prestataire (Référent DevOps → Team cloud externe)

## C'est quoi ?

Un agent conversationnel en question/réponse qui génère automatiquement un email professionnel et technique, prêt à copier dans Outlook. Le contexte et l'action attendue saisis en brut sont **reformulés par IA** pour garantir un ton professionnel et cohérent.

## Comment l'utiliser

1. Ouvrir l'agent dans claude.ai
2. Répondre aux questions une par une
3. Cliquer **"Générer l'email ✨"** à la dernière étape
4. Choisir l'onglet souhaité : **Objet**, **Corps**, ou **Email complet**
5. **Copier** et coller dans Outlook (la signature est ajoutée automatiquement par Outlook)

## Structure de l'email généré

```
Objet : [APP] [ENV] — Sujet court [Priorité]

Tenant AWS : [tenant]
Application & environnement : [app] — [env]

Bonjour,

[Contexte reformulé par IA]

[Action attendue + ressources reformulées par IA]

[Deadline si applicable]

Pourriez-vous nous confirmer [confirmation attendue] ?

Cordialement,

Ticket suivi RAS : [T4-XXX]
```

## Questions posées par l'agent

| # | Champ | Type |
|---|---|---|
| 1 | Application | Texte libre |
| 2 | Environnement | Chips (Dev / Staging / Preprod / Prod / Tous) |
| 3 | Tenant AWS | Texte libre |
| 4 | Priorité | Chips (Haute / Moyenne / Basse) |
| 5 | Sujet | Texte libre |
| 6 | Contexte | Texte libre (reformulé par IA) |
| 7 | Action attendue | Texte libre (reformulé par IA) |
| 8 | Ressources concernées | Texte libre (reformulé par IA) |
| 9 | Deadline | Texte libre |
| 10 | Confirmation attendue | Chips (Prise en charge / Délai / Bonne réalisation / CR) |
| 11 | Ticket RAS | Texte libre |

## Fonctionnement de la reformulation IA

Les champs **Contexte**, **Action attendue** et **Ressources** sont envoyés à Claude (claude-sonnet) qui les reformule avec un ton sobre et technique adapté à une communication prestataire-to-prestataire.

En cas d'indisponibilité de l'API, un email de fallback est généré avec les réponses brutes — prêt à retoucher manuellement.

## Fichiers

| Fichier | Description |
|---|---|
| `email-agent-config.json` | Configuration complète : questions, options, template, prompt IA |
| `email-agent-README.md` | Ce fichier |

## Modifier les questions ou le template

Éditer `email-agent-config.json`. Structure d'une question :

```json
{
  "id": "identifiant_unique",
  "label": "Label affiché dans le récap",
  "text": "Question posée à l'utilisateur",
  "type": "text | textarea | chips",
  "placeholder": "Texte d'aide",
  "options": ["Option 1", "Option 2"]
}
```

## Changelog

| Version | Modifications |
|---|---|
| 1.0.0 | Version initiale — flow email DevOps prestataire-to-prestataire |

## Stack

- Interface : claude.ai (artifact HTML interactif)
- Reformulation : API Anthropic claude-sonnet-4-20250514
- Format de sortie : texte brut compatible Outlook (copier-coller direct)
- Signature : gérée par Outlook, non incluse dans la génération
