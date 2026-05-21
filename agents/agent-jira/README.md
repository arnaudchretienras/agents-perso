# Agent Jira — Guide d'utilisation

> Version 1.1.0 — Suppression Terraform/IaC, ajout Tenant AWS

## C'est quoi ?

Un agent conversationnel en question/réponse qui génère automatiquement le corps d'un ticket Jira formaté en Markdown, prêt à coller.

## Deux modes disponibles

| Mode | Usage |
|---|---|
| **User Story / Feature** | Nouvelles fonctionnalités, évolutions produit |
| **Tâche technique DevOps** | Infrastructure, CI/CD, migrations, incidents |

## Comment l'utiliser

1. Ouvrir l'agent dans claude.ai
2. Choisir le type de ticket
3. Répondre aux questions une par une (certaines ont des boutons cliquables)
4. Cliquer **"Générer le ticket"** à la dernière étape
5. **Copier** le corps généré et le coller directement dans Jira

## Structure des tickets générés

### User Story
```
En tant que [qui]
Je veux [quoi]
Afin de [pourquoi]

Contexte technique
Critères d'acceptation
Definition of Done
Metadata (priorité, estimation)
```

### Tâche technique DevOps
```
Objectif
Tenant(s) AWS concernés
Périmètre (services AWS, composants)
Environnements concernés
Étapes techniques
Risques & impacts
Definition of Done
Metadata (priorité, estimation)
```

## Fichiers

| Fichier | Description |
|---|---|
| `jira-agent-config.json` | Configuration complète des flows (questions, options, templates) |
| `jira-agent-README.md` | Ce fichier |

## Modifier les templates

Le fichier `jira-agent-config.json` contient toute la configuration.
Pour ajouter une question, modifier les options des chips, ou changer le template de sortie, éditer ce fichier.

Structure d'une question :
```json
{
  "id": "identifiant_unique",
  "label": "Label affiché dans le récap",
  "text": "Question posée à l'utilisateur",
  "type": "text | textarea | chips",
  "placeholder": "Texte d'aide (pour text/textarea)",
  "options": ["Option 1", "Option 2"]
}
```

## Changelog

| Version | Modifications |
|---|---|
| 1.1.0 | Suppression question Terraform/IaC, ajout question Tenant AWS (flow DevOps) |
| 1.0.0 | Version initiale — flows User Story et Tâche technique DevOps |

## Stack

- Interface : claude.ai (artifact HTML interactif)
- Format de sortie : Markdown compatible Jira
- Export : `.md` (corps du ticket) ou `.json` (réponses + corps)
