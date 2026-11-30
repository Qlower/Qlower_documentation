---
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Configuration

## Mise en service

D'abord en staging, puis à l'identique en production, avec une autre URL et une autre clé de signature.

1. **Votre URL** — vous nous transmettez l'adresse de votre endpoint
2. **Notre clé de signature** — nous vous la fournissons
3. **Le test** — nous envoyons un événement signé `ping` ; votre endpoint répond **2xx**
4. **La commande de test** — nous payons avec la carte `4242 4242 4242 4242` (date future, CVC
   quelconque) ; vous confirmez la réception

## Votre endpoint

- **HTTPS** — reçoit un `POST` en JSON
- **2xx en moins de 30 secondes** — sinon nous réessayons
- **500 ou 503** en cas de problème de votre côté — un 4xx n'est pas retenté, voir
  [Échecs et reprises](./errors.md)
- **Dédoublonnage sur `event_id`** — un même événement peut arriver plusieurs fois
- **Signature vérifiée** à chaque appel — voir ci-dessous

## Vérifier la signature

Chaque appel porte l'en-tête :

```
X-Qlower-Signature: t=1767612138,v1=8d3f1c9a4b...
```

- `t` : horodatage Unix (secondes) de l'envoi
- `v1` : `HMAC-SHA256(clé de signature, "<t>.<corps brut>")`, en hexadécimal

Rejetez l'appel si la signature ne correspond pas ou si `t` a plus de 5 minutes. Calculez-la sur le
corps brut reçu, avant tout parsing du JSON.

<Tabs groupId="langage">
<TabItem value="js" label="Node.js">

```javascript
const crypto = require('crypto');

function isFromQlower(signatureHeader, rawBody) {
  const { t, v1 = '' } = Object.fromEntries(signatureHeader.split(',').map((part) => part.split('=')));
  const expected = crypto
    .createHmac('sha256', process.env.QLOWER_WEBHOOK_SECRET)
    .update(`${t}.${rawBody}`)
    .digest('hex');
  const isRecent = Math.abs(Date.now() / 1000 - t) < 300;
  return isRecent && v1.length === expected.length && crypto.timingSafeEqual(Buffer.from(v1), Buffer.from(expected));
}
```

</TabItem>
<TabItem value="python" label="Python">

```python
import hashlib
import hmac
import os
import time


def is_from_qlower(signature_header, raw_body):
    parts = dict(part.split('=', 1) for part in signature_header.split(',') if '=' in part)
    expected = hmac.new(
        os.environ['QLOWER_WEBHOOK_SECRET'].encode(),
        f"{parts.get('t')}.".encode() + raw_body,
        hashlib.sha256,
    ).hexdigest()
    is_recent = abs(time.time() - int(parts.get('t', 0))) < 300
    return is_recent and hmac.compare_digest(parts.get('v1', ''), expected)
```

</TabItem>
</Tabs>

Si nous changeons de clé de signature, acceptez l'ancienne et la nouvelle le temps de la bascule.
