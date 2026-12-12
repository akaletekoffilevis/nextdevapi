# NextDev API — DANKASSAWA TEAM

API ASP.NET Core Minimal API (.NET 9) avec EF Core SQLite pour la gestion des membres d'équipe.

## Endpoints

| Méthode | Route | Description |
|---------|-------|-------------|
| `GET`    | `/`       | Liste tous les membres |
| `GET`    | `/{id}`   | Détail d'un membre |
| `POST`   | `/`       | Créer un membre |
| `PUT`    | `/{id}`   | Mettre à jour un membre |
| `DELETE` | `/{id}`   | Supprimer un membre |

## Prérequis

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

## Utilisation

```bash
dotnet run
```

Documentation Swagger accessible sur `/swagger` en mode développement.

## Modèle

**TeamMember** : Id, FirstName, LastName, Title, Description, Email, Phone, Address, GroupName, Status

## Base de données

SQLite (fichier `TeamDb.db`). Les migrations EF Core sont déjà appliquées.

## Licence

DistribuÃ© sous licence **MIT**. Voir le fichier [LICENSE](LICENSE).
