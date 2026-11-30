---
sidebar_position: 2
sidebar_label: Événements
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Événements

Votre endpoint reçoit un `POST` en JSON à chaque événement. Répondez **2xx** dès que vous l'avez pris
en charge, y compris pour un événement que vous ne traitez pas.

## En-têtes

```
Content-Type: application/json
User-Agent: Qlower-Partner-Notifier/1.0
X-Qlower-Signature: t=1767612138,v1=8d3f1c9a...
```

La vérification de `X-Qlower-Signature` est décrite dans [Configuration](./configuration.md#vérifier-la-signature).

## Types d'événements

| `event_type`              | Envoyé quand                                                         |
| ------------------------- | -------------------------------------------------------------------- |
| `order.created`           | Une commande est réglée : achat unique ou première échéance d'un abonnement |
| `order.renewed`           | Une échéance de renouvellement d'un abonnement est réglée             |
| `customer.created`        | Un client est créé chez nous                                         |
| `declarant.created`       | Un déclarant est créé chez nous                                      |
| `property.created`        | Un bien est créé chez nous                                           |
| `declaration.transmitted` | Une liasse est télétransmise et acceptée                             |
| `ping`                    | Test pendant la mise en service : ne contient que `event_type` et `timestamp` |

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

## `order.created` et `order.renewed`

```json
{
  "event_type": "order.created",
  "event_id": "evt_1U10P7BRvWe0K5pq93AePnrD",
  "order_id": 3051,
  "timestamp": "2026-08-05T08:42:18+00:00",

  "customer": {
    "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
    "first_name": "Marie",
    "last_name": "Martin",
    "email": "marie.martin@example.com",
    "phone": "+33687654321"
  },

  "order": {
    "total_amount": 315.0,
    "currency": "EUR",
    "payment_date": "2026-08-05T08:42:18+00:00",
    "is_subscription": true,
    "products": [
      {
        "product_id": "prod_UysoTyUjG5IsMB",
        "product_name": "BIC réel (LMNP ou LMP), SCI (IR ou IS)",
        "quantity": 1,
        "unit_price": 315.0,
        "amount": 315.0
      }
    ],
    "coverage": [
      {
        "year": 2026,
        "property": {
          "external_id": "00322f69-c2a2-41d3-9848-0d74c838a6c4",
          "name": "Appartement Bordeaux"
        }
      }
    ]
  },

  "invoice": {
    "pdf_url": "https://qlower-documents.s3.eu-west-3.amazonaws.com/...",
    "pdf_filename": "facture_20260805.pdf",
    "number": "082A05A2-0530"
  }
}
```

### Champs

| Champ | Type | Description |
|-------|------|-------------|
| `event_type` | string | `order.created` ou `order.renewed` |
| `event_id` | string | Identifiant de l'événement, identique d'une tentative à l'autre : votre clé de dédoublonnage |
| `order_id` | integer | Notre identifiant de commande |
| `timestamp` | string | Date de l'événement (ISO 8601) |

Un `order.renewed` prolonge un abonnement existant : même abonnement, nouvel exercice dans `coverage`.

#### Modifications d'un abonnement

- **Ajout d'un bien** — `order.created`, avec seulement les biens ajoutés dans `coverage`
- **Échéance annuelle** — `order.renewed`, avec le nouvel exercice
- **Résiliation, remboursement, changement de formule ou de quantité** — aucun événement

### `customer`

| Champ | Description |
|-------|-------------|
| `id` | Notre identifiant du client, préfixé `qlw_` ; `null` si l'acheteur n'a pas de compte chez nous |
| `first_name` | Peut être vide |
| `last_name` | Peut être vide |
| `email` | Toujours renseigné |
| `phone` | Peut être vide |

### `order`

| Champ | Type | Description |
|-------|------|-------------|
| `total_amount` | float | Montant total payé, TVA incluse |
| `currency` | string | Code ISO 4217, ex. `"EUR"` |
| `payment_date` | string | Date du paiement (ISO 8601) |
| `is_subscription` | boolean | `true` si le règlement provient d'un abonnement |
| `products` | array | Produits achetés |
| `coverage` | array | Biens et exercices couverts |

#### `products[]`

| Champ | Type | Toujours présent |
|-------|------|------------------|
| `product_id` | string | Oui |
| `product_name` | string | Oui |
| `quantity` | integer | Oui |
| `unit_price` | float | Oui |
| `amount` | float | Non |
| `sub_items` | array | Non |

Sur un prix par tranches, `sub_items[]` détaille chaque tranche :

```json
{
  "product_id": "prod_P6P4ct2l0xBRSB",
  "product_name": "Abonnement fiscal autonome",
  "quantity": 2,
  "unit_price": 199.5,
  "amount": 399.0,
  "sub_items": [
    { "description": "Abonnement fiscal autonome 2026 pour 1 propriété", "quantity": 1, "unit_price": 269.0, "amount": 269.0 },
    { "description": "1 propriété additionnelle", "quantity": 1, "unit_price": 130.0, "amount": 130.0 }
  ]
}
```

#### `coverage[]`

Une entrée par bien et par exercice payés.

| Champ | Type | Description |
|-------|------|-------------|
| `year` | integer | Exercice fiscal couvert |
| `property.external_id` | string | Identifiant du bien |
| `property.name` | string | Libellé du bien |

- **`external_id` sans préfixe** — votre identifiant, celui d'un bien transmis par l'[entrée](../../entree/structure.md)
- **`external_id` préfixé `qlw_`** — un bien créé par le client au paiement : créez-le chez vous et
  réutilisez cet identifiant si vous nous le renvoyez par un load
- **`coverage` vide** — aucun bien concerné : achat sans exercice, ou acheteur sans compte chez nous

### `invoice`

| Champ | Type | Description |
|-------|------|-------------|
| `pdf_url` | string | URL signée de notre facture PDF, **valide 7 jours** |
| `pdf_filename` | string | Nom de fichier suggéré |
| `number` | string | Numéro de facture unique |

Le bloc est toujours renseigné.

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

Le déclarant a le même format que dans la route [Clients](../clients.md).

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

Le bien a le même format que dans la route [Clients](../clients.md).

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

## Implémentation

- **Corps brut** — lisez-le avant tout parsing, pour vérifier la signature
- **Une seule transaction** — enregistrez l'`event_id`, avec une contrainte d'unicité, et le traitement ensemble
- **Doublon** — si l'`event_id` est déjà enregistré, répondez **2xx** sans rien refaire

<Tabs groupId="langage">
<TabItem value="js" label="Node.js / Express">

```javascript
const HANDLED_EVENTS = new Set(['order.created', 'order.renewed']);
const QLOWER_PREFIX = 'qlw_';
const UNIQUE_VIOLATION = '23505';

app.post('/api/qlower/orders', express.raw({ type: 'application/json' }), async (req, res) => {
  if (!isRequestAuthentic(req.headers, req.body)) return res.sendStatus(401);

  const event = JSON.parse(req.body);
  if (!HANDLED_EVENTS.has(event.event_type)) return res.sendStatus(200);

  try {
    await db.transaction(async tx => {
      await tx.orders.insert({
        qlower_event_id: event.event_id,
        qlower_order_id: event.order_id,
        customer_email: event.customer.email,
        amount: event.order.total_amount,
        invoice_url: event.invoice.pdf_url,
      });

      for (const { year, property } of event.order.coverage) {
        if (property.external_id.startsWith(QLOWER_PREFIX)) await tx.properties.create(property);
        await tx.declarations.activate(property.external_id, year);
      }
    });
    res.sendStatus(200);
  } catch (error) {
    if (error.code === UNIQUE_VIOLATION) return res.sendStatus(200);
    logger.error('Webhook Qlower en échec', { event_id: event.event_id, error });
    res.sendStatus(500);
  }
});
```

</TabItem>
<TabItem value="python" label="Python / Flask">

```python
HANDLED_EVENTS = {'order.created', 'order.renewed'}
QLOWER_PREFIX = 'qlw_'

@app.route('/api/qlower/orders', methods=['POST'])
def handle_qlower_order():
    if not is_request_authentic(request.headers, request.get_data()):
        return '', 401

    event = request.get_json()
    if event['event_type'] not in HANDLED_EVENTS:
        return '', 200

    try:
        with db.session.begin():
            db.session.add(Order(
                qlower_event_id=event['event_id'],
                qlower_order_id=event['order_id'],
                customer_email=event['customer']['email'],
                amount=event['order']['total_amount'],
                invoice_url=event['invoice']['pdf_url'],
            ))

            for line in event['order']['coverage']:
                property_data = line['property']
                if property_data['external_id'].startswith(QLOWER_PREFIX):
                    create_property(property_data)
                activate_declaration(property_data['external_id'], line['year'])
    except IntegrityError:
        return '', 200
    except Exception:
        logger.exception('Webhook Qlower en échec', extra={'event_id': event['event_id']})
        return '', 500

    return '', 200
```

</TabItem>
</Tabs>
