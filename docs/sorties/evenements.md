---
sidebar_position: 3.5
sidebar_label: Événements
---

# Événements

Nous vous prévenons quand un client, un déclarant ou un bien est créé chez nous, et quand une liasse est acceptée par l'administration fiscale.

Les événements arrivent sur le même endpoint que le [webhook de commande](./paiement/webhook.md), avec les mêmes en-têtes.

| `event_type`              | Envoyé quand                                                         |
| ------------------------- | -------------------------------------------------------------------- |
| `order.created`           | Une commande est réglée, voir [Webhook de commande](./paiement/webhook.md) |
| `order.renewed`           | Un abonnement est renouvelé, voir [Webhook de commande](./paiement/webhook.md) |
| `customer.created`        | Un client est créé chez nous                                         |
| `declarant.created`       | Un déclarant est créé chez nous                                      |
| `property.created`        | Un bien est créé chez nous                                           |
| `declaration.transmitted` | Une liasse est télétransmise et acceptée                             |

Les objets que vous nous envoyez par un load ne font pas l'objet d'un événement.

:::warning[Réutilisez l'identifiant reçu]
Un client, un déclarant ou un bien créé chez nous porte un identifiant préfixé `qlw_`. Pour nous le renvoyer dans un load, utilisez cet identifiant : sinon, il est créé en double.
:::

## Champs communs

| Champ        | Description                                    |
| ------------ | ---------------------------------------------- |
| `event_type` | Le type d'événement                            |
| `event_id`   | Identifiant unique de l'événement              |
| `timestamp`  | Date de l'événement                            |
| `customer`   | Le client : son identifiant `id` et son `email` |

## `customer.created`

```json
{
  "event_type": "customer.created",
  "event_id": "evt_5c0e7b9a2f6d4e1c8a3b9d7f2e4a6c1b",
  "timestamp": "2026-12-02T09:45:10+00:00",
  "customer": {
    "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
    "email": "jean.dupont@example.com"
  }
}
```

## `declarant.created`

Le déclarant a le même format que dans la route [Clients](./clients.md).

```json
{
  "event_type": "declarant.created",
  "event_id": "evt_8d2f4a6c1b3e5d7f9a0c2e4b6d8f1a3c",
  "timestamp": "2026-12-02T09:47:02+00:00",
  "customer": {
    "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
    "email": "jean.dupont@example.com"
  },
  "declarant": {
    "id": "qlw_7a1c3e5f-9b2d-4f6a-8c0e-2d4f6a8c0e1b",
    "corporateName": "SCI Dupont",
    "sirenId": null
  }
}
```

## `property.created`

Le bien a le même format que dans la route [Clients](./clients.md).

```json
{
  "event_type": "property.created",
  "event_id": "evt_1f3a5c7e9b0d2f4a6c8e0b2d4f6a8c0e",
  "timestamp": "2026-12-02T09:48:31+00:00",
  "customer": {
    "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
    "email": "jean.dupont@example.com"
  },
  "property": {
    "id": "qlw_9f2c1b84-3d7e-4a21-9c05-6b8f2ea71d43",
    "description": "Studio meublé",
    "declarantId": "qlw_7a1c3e5f-9b2d-4f6a-8c0e-2d4f6a8c0e1b"
  }
}
```

## `declaration.transmitted`

Un seul événement par liasse, avec tous les biens qu'elle couvre.

```json
{
  "event_type": "declaration.transmitted",
  "event_id": "evt_6b8d0f2a4c6e8a0b2d4f6a8c0e2b4d6f",
  "timestamp": "2026-05-12T14:03:27+00:00",
  "customer": {
    "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
    "email": "jean.dupont@example.com"
  },
  "declaration": {
    "declarant_id": "qlw_7a1c3e5f-9b2d-4f6a-8c0e-2d4f6a8c0e1b",
    "year": 2025,
    "property_ids": ["qlw_9f2c1b84-3d7e-4a21-9c05-6b8f2ea71d43", "exemple-propriete"],
    "liasse_pdf_url": "https://qlower-documents.s3.eu-west-3.amazonaws.com/...",
    "acknowledgement_pdf_url": "https://qlower-documents.s3.eu-west-3.amazonaws.com/..."
  }
}
```

| Champ                     | Description                                                    |
| ------------------------- | -------------------------------------------------------------- |
| `declarant_id`            | Identifiant du déclarant                                       |
| `year`                    | Exercice déclaré                                               |
| `property_ids`            | Identifiants des biens couverts                                |
| `liasse_pdf_url`          | Lien de la liasse PDF, valable 7 jours                         |
| `acknowledgement_pdf_url` | Lien de l'accusé de réception, valable 7 jours, ou `null`      |

## Réponse

Répondez **2xx**, y compris pour un événement que vous ne traitez pas. Les reprises sont celles du [webhook de commande](./paiement/errors.md).
