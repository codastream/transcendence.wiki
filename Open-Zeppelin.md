# OpenZeppelin (Ownable)
**Presentation :** OpenZeppelin est la bibliothèque standard de référence pour le développement de Smart Contracts sécurisés. Le module Ownable fournit un mécanisme de contrôle d'accès simple permettant de restreindre l'exécution de certaines fonctions à un compte unique (le propriétaire).

## Installation and configuration
Dans le cadre de ton projet Hardhat pour ft_transcendence :
```Bash
npm install @openzeppelin/contracts
```
## Configuration
Pour utiliser le contrôle d'accès dans ton contrat Solidity, il suffit d'importer et d'hériter du contrat Ownable.
```Solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract MyContract is Ownable {
    // Le constructeur doit passer l'adresse du owner initial à la classe parente
    constructor(address initialOwner) Ownable(initialOwner) {}

    // Cette fonction ne peut être appelée que par le owner
    function restrictedAction() public onlyOwner {
        // Logique sécurisée
    }
}
```
## Use cases
>[!NOTE]
>Par défaut, l'adresse passée au constructeur devient le owner. Le modificateur onlyOwner vérifie automatiquement si msg.sender correspond à cette adresse.

>[!TIP]
>Si tu déploies via un script Hardhat, assure-toi de passer l'adresse de ton compte de déploiement au constructeur pour en devenir le propriétaire immédiat.

>[!IMPORTANT]
>Dans ton fichier GameStorage.sol, l'utilisation de onlyOwner sur storeTournament est cruciale pour empêcher n'importe quel utilisateur de falsifier les scores du tournoi sur la blockchain.

>[!WARNING]
>Si tu perds la clé privée de l'adresse du propriétaire, tu ne pourras plus jamais appeler les fonctions protégées par onlyOwner.

>[!CAUTION]
>Évite de transférer la propriété (transferOwnership) à une adresse erronée, car cela verrouillerait définitivement l'accès aux fonctions administratives.

## Do's & Don'ts
|✅ Do|❌ Don't|
|-- | --|
|Utiliser onlyOwner pour les fonctions critiques (ajout de données, retraits de fonds).|Ne pas laisser le propriétaire par défaut si vous prévoyez une décentralisation progressive.|
|Toujours initialiser le Ownable avec une adresse valide dans le constructeur.|N'utilisez pas Ownable si vous avez besoin de plusieurs administrateurs (utilisez AccessControl à la place).|

## Resources
|Type|Ressource|Notes|
|-- | -- | --|
|📄|[Ownable API Reference](https://docs.openzeppelin.com/contracts/5.x/api/access)|Documentation technique officielle|
|💻|[GitHub Source Code](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/access/Ownable.sol)|Code source du contrat Ownable|
|💡|[Access Control Guide](https://docs.openzeppelin.com/contracts/5.x/access-control)|Comparatif entre Ownable et Roles|
|📦|[NPM Package](https://www.npmjs.com/package/@openzeppelin/contracts)|Lien vers le package officiel|
