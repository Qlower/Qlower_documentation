---
sidebar_position: 2
sidebar_label: Lien du dashboard
---

# Lien du dashboard

Chacun de vos clients dispose d'un espace à votre marque, le dashboard. Il y retrouve ses biens, ses déclarations et les services que vous lui avez ouverts. Il y accède par l'adresse de votre espace, la même pour tous vos clients.

## L'adresse de votre espace

Votre espace a sa propre adresse, à votre nom, sur le domaine `espacefiscal.com` :

```
https://<votre-marque>.<code>.espacefiscal.com
```

| Élément          | Exemple            | Sens                                                                    |
| ---------------- | ------------------ | ----------------------------------------------------------------------- |
| `<votre-marque>` | `votremarque`      | Le nom de votre marque, pour que vos clients reconnaissent leur espace  |
| `<code>`         | `k7m2xq`           | Un code de six caractères propre à votre espace, attribué par nos soins |
| Domaine          | `espacefiscal.com` | Le domaine commun à tous les espaces partenaires                        |

Le code est indispensable : sans lui, connaître votre nom ne suffit pas à trouver l'adresse de votre espace. Il vous est communiqué à l'ouverture de vos accès.

Chaque client est rattaché à un seul espace, celui du partenaire qui nous l'a transmis : il ne peut pas se connecter à l'espace d'un autre partenaire.

## Ce que reçoit votre client

À la création de son compte, votre client reçoit par email son lien d'accès, à votre marque. Vous n'avez rien à lui envoyer.

## Ce que vous affichez

L'adresse de votre espace, pour que votre client y accède depuis votre outil sans retrouver un email reçu des semaines plus tôt. Affichez la même adresse à tous, ou le [lien direct](#le-lien-direct-sur-option) de chaque client si l'option est activée. Elle ne figure pas dans l'accusé de réception de vos loads ; l'adresse de staging vous est communiquée avec vos accès de test.

## Le lien direct, sur option

Sur demande, nous activons pour votre compte un lien propre à chaque client, qui l'ouvre directement dans son
dashboard, sans code.

- **À usage unique, valable 7 jours** — un lien déjà utilisé ou expiré ramène à l'écran d'accès
- **Dans l'accusé de réception de vos loads** — champ `clients[].dashboard_url`
- **Régénéré à la demande** — `POST /api/third_party/clients/{id}/dashboard-link`, voir ci-dessous
- **Réservé à votre client** — ce lien ouvre son compte : générez-le au moment où il clique, ne le transmettez à
  personne d'autre

```
POST /api/third_party/clients/qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513/dashboard-link
```

```json
{ "status": 1, "errors": "", "results": { "dashboard_url": "https://votremarque.k7m2xq.espacefiscal.com/login?link=…" } }
```

| Code  | Cas                                    |
| ----- | -------------------------------------- |
| `403` | L'option n'est pas activée             |
| `404` | Aucun de vos clients ne porte cet `id` |

## Ce que cette adresse n'est pas

:::info[Cette adresse n'est pas un identifiant de connexion]
Elle ouvre l'écran d'accès de l'espace : votre client saisit son email, reçoit un code à six chiffres, puis entre dans son espace. Il n'a aucun mot de passe à créer.
:::

Vous pouvez donc l'afficher dans votre outil sans précaution particulière : sans accès à la boîte mail du client, elle ne donne accès à rien. Chaque connexion est journalisée.

Transmettez-nous l'adresse email que votre client utilise réellement. C'est celle qu'il devra saisir pour retrouver les biens que vous nous avez envoyés.
