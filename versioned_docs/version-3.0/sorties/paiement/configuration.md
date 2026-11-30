---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Configuration

## Mise en service

1. Vous nous transmettez l'URL de votre endpoint de staging
2. Nous convenons du secret de signature de staging : vous le choisissez (au moins 32 caractères
   aléatoires) ou nous le générons. Il circule par lien à usage unique, jamais par email
3. Nous envoyons un événement de test signé (`event_type: "ping"`) : votre endpoint répond **2xx**
4. Nous passons une commande de test, vous confirmez la réception. Carte Stripe de test :
   `4242 4242 4242 4242`, date future, CVC quelconque
5. Mêmes étapes en production, avec une autre URL et un autre secret

## Votre endpoint

- En **HTTPS**, reçoit du JSON
- Répond **2xx** en moins de **30 secondes** ; **500** ou **503** en cas de problème de votre côté, un
  4xx n'est pas retenté (voir [Échecs et reprises](./errors.md))
- Déduplique sur `event_id` : une même commande peut arriver plusieurs fois
- Vérifie la signature de chaque appel

## Vérifier la signature

Chaque appel porte l'en-tête :

```
X-Qlower-Signature: t=1767612138,v1=8d3f1c9a4b...
```

- `t` : horodatage Unix (secondes) de l'envoi
- `v1` : `HMAC-SHA256(secret, "<t>.<corps brut>")`, en hexadécimal

Rejetez l'appel si la signature ne correspond pas ou si `t` a plus de 5 minutes. Calculez-la sur le
corps brut reçu, avant tout parsing du JSON.

<Tabs groupId="langage">
<TabItem value="js" label="Node.js / Express">

```javascript
const crypto = require('crypto');

const TOLERANCE_SECONDS = 300;

function isRequestAuthentic(headers, rawBody) {
  const signature = headers['x-qlower-signature'] || '';
  const { t, v1 } = Object.fromEntries(signature.split(',').map(part => part.split('=')));
  if (!t || !v1) return false;
  if (Math.abs(Date.now() / 1000 - Number(t)) > TOLERANCE_SECONDS) return false;

  const expected = crypto
    .createHmac('sha256', process.env.QLOWER_WEBHOOK_SECRET)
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
    signature = headers.get('X-Qlower-Signature', '')
    parts = dict(p.split('=', 1) for p in signature.split(',') if '=' in p)
    if 't' not in parts or 'v1' not in parts:
        return False
    if abs(time.time() - int(parts['t'])) > TOLERANCE_SECONDS:
        return False

    expected = hmac.new(
        os.environ['QLOWER_WEBHOOK_SECRET'].encode(),
        f"{parts['t']}.".encode() + raw_body,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(parts['v1'], expected)
```

</TabItem>
</Tabs>

Si nous changeons de secret, acceptez l'ancien et le nouveau le temps de la bascule.

## Staging et production

|  | Staging | Production |
|--|---------|------------|
| Paiements | Stripe en mode test, aucun débit | Paiements réels |
| Factures | générées, marquées « TEST » | officielles |
| Emails | pas d'envoi aux clients réels | envoyés aux clients |
