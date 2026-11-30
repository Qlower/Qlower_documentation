---
sidebar_position: 4
sidebar_label: Clients
---

# Clients

Relisez vos clients tels qu'ils sont chez nous : ce que vous nous avez transmis, plus ce que vos clients ont
modifié ou ajouté depuis leur espace. Un load ne modifie jamais un objet existant : ce que votre client
saisit est conservé.

- **`GET /api/third_party/clients`** — tous vos clients, page par page
- **`GET /api/third_party/clients/{id}`** — un seul client, par son `id`
- **`POST /api/third_party/clients/{id}/dashboard-link`** — un lien d'accès direct à son dashboard, sur option, voir
  [Lien du dashboard](./dashboard.md#le-lien-direct-sur-option)

Les en-têtes, l'enveloppe de réponse et les erreurs communes sont décrits dans la
[vue d'ensemble](./presentation.md#appeler-une-route-de-lecture).

## Ce que contient un client

- **Le client** — son `id`, son `email`, son nom et la date de sa dernière modification
- **`declarants[]`** — ses déclarants actifs, chacun avec ses biens dans `properties[]`
- **`properties[]`** — ses biens rattachés à aucun déclarant

```json
{
  "id": "qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513",
  "email": "jean.dupont@example.com",
  "firstName": "Jean",
  "lastName": "Dupont",
  "updatedAt": "2026-12-02T09:45:10+00:00",
  "declarants": [
    {
      "id": "DECL9876543211",
      "corporateName": "Mon Entreprise",
      "sirenId": "123456789",
      "properties": [
        { "id": "exemple-propriete", "type": "A", "description": "Appartement 1", "declarantId": "DECL9876543211" }
      ]
    }
  ],
  "properties": []
}
```

L'exemple est abrégé : chaque déclarant et chaque bien porte toutes ses clés, à `null` quand la donnée
n'est pas renseignée.

### Champs du client

| Champ        | Description                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------- |
| `id`         | Notre identifiant du client, préfixé `qlw_`                                                  |
| `email`      | Email du client, celui qui lui sert à se connecter                                           |
| `firstName`  | Prénom                                                                                       |
| `lastName`   | Nom                                                                                          |
| `updatedAt`  | Dernière modification du client, de l'un de ses déclarants ou de l'un de ses biens          |

### Déclarants et biens

Ils ont les mêmes clés qu'en entrée, sauf quelques-unes :

| Objet     | Description des clés                          | Clés non restituées                |
| --------- | --------------------------------------------- | ---------------------------------- |
| Déclarant | [Déclarant](../entree/models/declarants.md)   | `associates`                       |
| Bien      | [Propriété](../entree/models/properties.md)   | `bldgNb`, `telNumber`, `documents` |

Ne sont pas restitués : les transactions, les biens désactivés et les biens de simulation. L'`id` de chaque
objet suit la règle des [identifiants](./presentation.md#identifiants).

## Lister vos clients

```
GET /api/third_party/clients
GET /api/third_party/clients?email=jean.dupont@example.com
GET /api/third_party/clients?updated_since=2026-12-01T00:00:00Z&page=2
```

| Paramètre       | Description                                                                    |
| --------------- | ------------------------------------------------------------------------------ |
| `email`         | Le client portant cet email, sans tenir compte de la casse                     |
| `updated_since` | Les clients modifiés depuis cette date (ISO 8601)                              |
| `page`          | Numéro de page, à partir de 1                                                  |
| `page_size`     | Clients par page : 100 par défaut, 500 au maximum                              |

Tous les paramètres sont facultatifs. Les clients arrivent par ordre de création, dans `results` :

```json
{ "status": 1, "errors": "", "results": { "count": 1, "page": 1, "results": [ { "id": "qlw_…" } ] } }
```

Pour vous resynchroniser, conservez la date de votre dernier appel et passez-la en `updated_since`.

## Lire un seul client

```
GET /api/third_party/clients/qlw_3b7e91d0-5c2a-4f8e-b1d6-0a9c4e27f513
```

Le client arrive dans `results`, sans pagination. Utile pour relire un client reçu par un
[événement](./webhooks/evenements.md).

## Erreurs

| Code  | Cas                                                     |
| ----- | ------------------------------------------------------- |
| `400` | `updated_since` n'est pas une date ISO 8601 valide      |
| `404` | Aucun de vos clients ne porte cet `id`                  |
