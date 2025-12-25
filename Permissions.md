# Permissions

Le plugin utilise la permission suivante :

- `security.admin` - Donne accès aux fonctionnalités d'administration (nécessite authentification)
  - Par défaut : OP uniquement

## Exemple avec LuckPerms
```yaml
permission:
  security.admin:
    description: "Accès aux commandes d'administration"
    default: false