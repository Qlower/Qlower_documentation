---
sidebar_position: 3.5
sidebar_label: Paiements effectués
---

# Paiements effectués

Pour les partenaires qui nous délèguent l'encaissement : nous encaissons vos clients, nous les
facturons, et nous vous notifions chaque commande réglée.

## Ce que nous prenons en charge

- **Paiement** — checkout et abonnements Stripe
- **Facture** — générée et envoyée au client avec un email de confirmation : rien à faire de votre côté
- **Notification** — un événement `order.created` ou `order.renewed` à chaque règlement
- **Relecture** — une route pour relire vos paiements, voir [ci-dessous](#lire-les-paiements)

## Ce qui vous revient

- **Votre endpoint** — il reçoit les événements et vérifie leur signature, voir
  [Configuration](./webhooks/configuration.md)
- **Le traitement** — vous activez les biens et exercices payés, listés dans `coverage`, voir
  [Événements](./webhooks/evenements.md#ordercreated-et-orderrenewed)
- **L'archivage de la facture** — le lien `invoice.pdf_url` est valable 7 jours : téléchargez-la à
  réception si vous devez la conserver

## Le flux

```
   Client                Qlower                        Vous
     │                     │                            │
     │  1. paie ──────────▶│                            │
     │                     │  2. génère la facture      │
     │  3. reçoit ◀────────│                            │
     │     la facture      │                            │
     │                     │  4. order.created ────────▶│
     │                     │                            │  5. active
     │                     │◀───────── 2xx ─────────────│     le service
```

## Lire les paiements

Relisez vos paiements à tout moment, par exemple pour vous resynchroniser après une indisponibilité de
votre endpoint.

### Requête

```
GET /api/third_party/payments
```

Les en-têtes, l'enveloppe de réponse, la pagination et les erreurs communes sont décrits dans la [vue d'ensemble](./presentation.md#appeler-une-route-de-lecture).

#### Paramètres

Tous les paramètres sont facultatifs.

| Paramètre    | Type    | Description                                                                  |
| ------------ | ------- | ---------------------------------------------------------------------------- |
| `email`      | string  | Ne renvoie que les paiements du client portant cet email, sans tenir compte de la casse |
| `paid_since` | string  | Ne renvoie que les paiements effectués depuis cette date                     |
| `page`       | integer | Numéro de page, à partir de 1                                                |
| `page_size`  | integer | Nombre de paiements par page : 100 par défaut et au maximum                  |

Les paiements sont renvoyés du plus récent au plus ancien.

```
GET /api/third_party/payments?email=marie.martin@example.com
GET /api/third_party/payments?paid_since=2026-08-01&page=2
```

### Réponse (200 OK)

Chaque paiement a le format de l'événement [`order.created` ou `order.renewed`](./webhooks/evenements.md#ordercreated-et-orderrenewed).
Le lien `invoice.pdf_url` est valable 7 jours à partir de l'appel.

```json
{
  "status": 1,
  "errors": "",
  "results": {
    "count": 1,
    "page": 1,
    "results": [
      {
        "event_type": "order.created",
        "event_id": "evt_1U10P7BRvWe0K5pq93AePnrD",
        "order_id": 3051,
        "customer": { "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513", "email": "marie.martin@example.com" },
        "order": { "total_amount": 315.0, "coverage": [{ "year": 2026, "property": { "external_id": "00322f69-c2a2-41d3-9848-0d74c838a6c4" } }] },
        "invoice": { "pdf_url": "https://qlower-documents.s3.eu-west-3.amazonaws.com/..." }
      }
    ]
  }
}
```

### Erreurs

| Code  | Cas                                             |
| ----- | ----------------------------------------------- |
| `400` | `paid_since` n'est pas une date ISO 8601 valide |

Si vous encaissez vous-même vos clients, la route renvoie une liste vide.
