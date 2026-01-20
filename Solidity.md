# Solidity
**Presentation** : Solidity est un langage de programmation orienté objet de haut niveau, conçu spécifiquement pour l'écriture de "Smart Contracts" (contrats intelligents) sur des plateformes blockchain comme Ethereum et Avalanche2.
## Installation and configuration
Pour le projet ft_transcendence, nous utilisons Hardhat, l'environnement de développement de référence pour compiler, tester et déployer des contrats Solidity.
```bash
# Installation de Hardhat et des dépendances essentielles
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox
```
## Configuration
Voici un exemple de configuration de base pour hardhat.config.ts incluant le support pour le réseau Avalanche (C-Chain) mentionné dans le sujet3.
```TypeScript
import { HardhatUserConfig } from "hardhat/config";
import "@nomicfoundation/hardhat-toolbox";

const config: HardhatUserConfig = {
  solidity: "0.8.24", // Version stable recommandée
  networks: {
    avalanche_testnet: {
      url: 'https://api.avax-test.network/ext/bc/C/rpc',
      accounts: [process.env.PRIVATE_KEY || ""], // Toujours utiliser un .env [cite: 180]
    }
  }
};

export default config;
```

## Use cases
>[!NOTE]
>Solidity est typé statiquement et supporte l'héritage, les bibliothèques et les types complexes définis par l'utilisateur.[!TIP] Utilisez >toujours les dernières versions stables du compilateur (0.8.x+) pour bénéficier des vérifications de débordement (overflow) arithmétique >intégrées. 

>[!IMPORTANT]
>Pour ft_transcendence, le sujet impose l'utilisation d'Avalanche et de Solidity pour enregistrer les scores des tournois de manière immuable. 

>[!WARNING]
>Les fonctions public ou external coûtent du "Gas". Optimisez la visibilité de vos fonctions pour réduire les coûts de transaction.

>[!CAUTION] 
>Une fois déployé, un Smart Contract est immuable. Toute erreur de logique ou faille de sécurité (comme la réentrance) est définitive si aucun pattern d'upgrade n'est prévu5.

## Do's & Don'ts
|✅ Do | ❌ Don't|
|-- | --|
|Utiliser require() pour valider les entrées et conditions. | Ne jamais stocker de mots de passe ou données sensibles en clair sur la blockchain.|
|Suivre le style guide officiel (CamelCase pour les fonctions, etc.). | Ne pas ignorer les avertissements du compilateur lors de la build.|
|Utiliser des variables constant ou immutable pour économiser du Gas. | Éviter les boucles trop longues ou infinies qui bloqueraient la transaction.|

## Resources
|Type|Ressource|Notes|
|-- | -- | --|
|📄|[Official Solidity Docs](https://docs.soliditylang.org/en/v0.8.33/)|Documentation complète du langage|
|📄|[Avalanche Docs](https://build.avax.network/docs/primary-network)|Spécificités pour le déploiement sur Avalanche|
|💻|[OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts)|Standards sécurisés (ERC20, Ownable)|
|💡|[Solidity by Example](https://solidity-by-example.org/)|Exemples de code concrets et isolés|
|📘|[Mastering Ethereum](https://github.com/ethereumbook/ethereumbook)|Guide profond sur l'écosystème EVM|