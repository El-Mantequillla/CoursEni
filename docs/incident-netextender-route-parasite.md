# Incident VPN NetExtender : serveurs injoignables (route parasite)

> Rapport d'alternance, administration systèmes et réseaux.
> Les données de l'utilisateur sont anonymisées.

## 1. Contexte

Un utilisateur nomade est connecté à **NetExtender** (VPN SonicWall) mais n'accède à aucun serveur de l'entreprise. En agence, le VPN fonctionne pour tous ses collègues.

## 2. Démarche de diagnostic

| Vérification | Commande ou méthode | Résultat |
|---|---|---|
| Connexion VPN et configuration | Interface NetExtender (serveur, domaine, état de la connexion) | Connecté, configuration conforme |
| Configuration IP | `ipconfig /all` (IP, passerelle, DNS, carte virtuelle du VPN) | Conforme, identique à une configuration saine |
| Connectivité vers les serveurs | `ping <IP du serveur>` | Échec |
| Chemin réseau | `tracert <IP du serveur>` (observer le 1er saut) | Le 1er saut est la box, et non le tunnel VPN |
| Table de routage | `route print -4` (destinations, passerelles, itinéraires persistants) | Route anormale : `192.168.100.0` via `192.168.1.1` |

### Commandes utilisées

```bat
ipconfig /all
ping <IP_serveur>
tracert <IP_serveur>
route print -4
```

## 3. Comparaison avec une configuration qui fonctionne

Les mêmes commandes ont été lancées sur le poste d'un collègue d'agence (VPN fonctionnel), puis les résultats ont été comparés.

- L'`ipconfig` est identique entre les deux postes.
- Le `route print` du collègue **ne contient pas** la route `192.168.100.0` via `192.168.1.1`.

C'est la seule différence relevée entre les deux postes.

## 4. Tests croisés

Ils servent à écarter les autres causes possibles.

| Test | Résultat | Conclusion |
|---|---|---|
| Autre utilisateur, même site (agence) | Fonctionne | Le VPN, les serveurs et la configuration côté entreprise ne sont pas en cause |
| Même utilisateur sur sa box | Échec | Problème présent |
| Même utilisateur en partage de connexion mobile | Échec identique | Le fournisseur d'accès, la box et le réseau local ne sont pas en cause : le problème vient du poste |

## 5. Analyse

La route `192.168.100.0` via `192.168.1.1` envoie le trafic destiné au réseau de l'agence vers la passerelle locale (la box) au lieu du tunnel VPN. Cela explique :

- le premier saut du `tracert` qui passe par la box ;
- l'échec du `ping` vers les serveurs.

**Origine de la route (à confirmer)** : route persistante ajoutée manuellement (section « Itinéraires persistants » de `route print`), ancien paramétrage ou conflit avec le client VPN.

## 6. Résolution

Un ticket a été ouvert auprès du service desk pour identifier l'origine de la route et la corriger.

Commandes de suppression envisagées (non appliquées à ce stade) :

```bat
route delete 192.168.100.0
route -p delete 192.168.100.0
```

La seconde commande concerne le cas d'une route persistante.

**Résultat final :** _à compléter_

## 7. Ce que j'ai retenu

- Comparer avec un poste qui fonctionne isole rapidement la différence.
- Les tests croisés (autre utilisateur, autre réseau) permettent d'écarter les causes une par une.
- `tracert` montre où part réellement le trafic, et `route print` explique pourquoi.
