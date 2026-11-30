---
sidebar_position: 3
---

# Échecs et reprises

## Codes de réponse

| Code | Notre action |
|------|--------------|
| **2xx** | Événement livré |
| **408, 409, 425, 429** | Nouvelle tentative |
| **500, 502, 503, 504** | Nouvelle tentative |
| **Injoignable** ou **pas de réponse en 30 secondes** | Nouvelle tentative |
| **Autres 4xx et 5xx** | Échec définitif |

:::warning[Un incident de votre côté se répond en 500 ou 503]
Un 4xx est un refus définitif : nous ne renvoyons pas l'événement.
:::

## Nouvelles tentatives

Un échec transitoire est renvoyé jusqu'à 5 fois :

| Tentative | Délai depuis la précédente |
|-----------|----------------------------|
| 2 | 30 secondes |
| 3 | 2 minutes |
| 4 | 10 minutes |
| 5 | 30 minutes |
| 6 | 1 heure |

Une indisponibilité de moins de **2 h 45** se rattrape donc sans intervention. Passé la dernière
tentative, l'événement n'est plus renvoyé.

## Vos bonnes pratiques

- **Dédoublonnez sur `event_id`** — un même événement peut arriver plusieurs fois, voir
  [Implémentation](./evenements.md#implémentation)
- **Répondez vite** — si votre traitement est long, répondez **2xx** puis traitez en tâche de fond. Un
  2xx vaut livraison : un échec ensuite chez vous ne sera pas renvoyé

## Support

Pour une commande (`order.created`, `order.renewed`), nous conservons chaque tentative et pouvons la
renvoyer à votre demande. Contactez vos interlocuteurs habituels chez Qlower avec :

- l'`event_id` ou l'`order_id`
- l'environnement : staging ou production
