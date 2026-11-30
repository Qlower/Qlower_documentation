---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Configuration

## Ce que vous nous transmettez

| Information | Description |
|-------------|-------------|
| **URL staging** | Votre endpoint de test, ex. `https://staging.partenaire.com/api/qlower/orders` |
| **URL production** | Votre endpoint de production |

## Le secret de signature *(recommandé)*

Une clé HMAC par environnement : nous signons chaque appel avec, vous le vérifiez. Deux possibilités :

- **vous le choisissez** et nous le transmettez : au moins 32 caractères aléatoires ;
- **nous le générons** et vous le transmettons.

Dans les deux cas, il circule par lien à usage unique, jamais par email.

## Exigences de l'endpoint

- **HTTPS** obligatoire
- Accepte `Content-Type: application/json`
- Répond **2xx** en cas de succès
- Répond **500** ou **503** en cas de problème de votre côté : un 4xx ne sera pas retenté (voir [Échecs et reprises](./errors.md))
- Répond en moins de **30 secondes**
- Déduplique sur `event_id` — une même commande peut vous parvenir plusieurs fois

## Sécuriser l'endpoint

La signature prouve que l'appel vient de Qlower, que le corps n'a pas été altéré et qu'il n'est pas
un rejeu. Dès qu'un secret est en place pour l'environnement, nous ajoutons :

```
X-Qlower-Signature: t=1767612138,v1=8d3f1c9a4b...
```

- `t` — horodatage Unix (secondes) de l'envoi
- `v1` — `HMAC-SHA256(secret, "<t>.<corps brut>")`, en hexadécimal

Isolez la vérification dans une fonction, appelée en entrée de l'endpoint (voir
[Le webhook de commande](./webhook.md#implémentation)), et rejette proprement une requête à laquelle
il manque la signature attendue :

<Tabs groupId="langage">
<TabItem value="js" label="Node.js / Express">

```javascript
const crypto = require('crypto');

const TOLERANCE_SECONDS = 300;

function isRequestAuthentic(headers, rawBody) {
  const secret = process.env.QLOWER_WEBHOOK_SECRET;
  if (!secret) return true;

  const signature = headers['x-qlower-signature'];
  if (!signature) return false;

  const { t, v1 } = Object.fromEntries(signature.split(',').map(part => part.split('=')));
  if (!t || !v1) return false;
  if (Math.abs(Date.now() / 1000 - Number(t)) > TOLERANCE_SECONDS) return false;

  const expected = crypto
    .createHmac('sha256', secret)
    .update(`${t}.`)
    .update(rawBody)
    .digest('hex');

  return v1.length === expected.length
    && crypto.timingSafeEqual(Buffer.from(v1), Buffer.from(expected));
}
```

</TabItem>
<TabItem value="python" label="Python / Flask">

```python
import hashlib
import hmac
import os
import time

TOLERANCE_SECONDS = 300


def is_request_authentic(headers, raw_body):
    secret = os.environ.get('QLOWER_WEBHOOK_SECRET')
    if not secret:
        return True

    signature = headers.get('X-Qlower-Signature')
    if not signature:
        return False

    parts = dict(p.split('=', 1) for p in signature.split(',') if '=' in p)
    if 't' not in parts or 'v1' not in parts:
        return False
    if abs(time.time() - int(parts['t'])) > TOLERANCE_SECONDS:
        return False

    expected = hmac.new(
        secret.encode(),
        f"{parts['t']}.".encode() + raw_body,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(parts['v1'], expected)
```

</TabItem>
</Tabs>

:::caution[Signez le corps brut, pas le JSON reparsé]
La signature porte sur les octets exacts que nous avons postés. Un framework qui parse puis
re-sérialise le JSON (ordre des clés, espaces, encodage des accents) produira un condensé différent.
Récupérez le corps brut **avant** tout middleware de parsing.
:::

Le rejet au-delà de 5 minutes protège du rejeu. Nos nouvelles tentatives re-signent avec un
horodatage frais, elles ne sont donc jamais rejetées par ce contrôle. Si nous régénérons le secret,
acceptez l'ancien et le nouveau le temps de la bascule.

## Environnements

|  | Staging | Production |
|--|---------|------------|
| Paiements | Stripe en mode test, aucun débit | Paiements réels |
| Factures | générées, marquées « TEST » | officielles |
| Emails | pas d'envoi aux clients réels | envoyés aux clients |

Carte de test Stripe : `4242 4242 4242 4242`, n'importe quelle date future, n'importe quel CVC.

## Mise en service

Nous n'enregistrons une URL qu'après l'avoir testée : à l'enregistrement, nous lui envoyons un
événement de test (`event_type: "ping"`). Si votre endpoint ne répond pas **2xx**, l'URL est refusée.
Votre endpoint doit donc être en ligne et accepter le `ping` avant que nous le configurions.

1. Vous nous transmettez l'URL de staging, et votre endpoint répond 2xx à un `ping`
2. Nous enregistrons l'URL : un premier `ping` part immédiatement. Il n'est signé que si un secret
   existe déjà pour cet environnement : acceptez-le sans `X-Qlower-Signature` tant que vous n'avez
   pas convenu de secret
3. Nous convenons du secret de signature : vous nous le transmettez, ou nous le générons et vous le
   transmettons
4. Nous vous envoyons un `ping` de test, cette fois signé : il valide que vous vérifiez la signature
   avec le bon secret
5. Nous passons une commande de test, vous validez la réception
6. Validation conjointe, puis mêmes étapes en production, avec l'URL et le secret de production
