# Avalanche (Blockchain)

> **Présentation :** Avalanche est une blockchain de nouvelle génération (Layer 1) conçue pour être **rapide**, **scalable** et **sécurisée**, permettant l’exécution de **smart contracts** et l’ancrage de données immuables dans un registre décentralisé.

---

## Vulgarisation : qu’est-ce que la blockchain ?

Une blockchain est un **registre distribué** partagé entre plusieurs acteurs indépendants (nœuds).  
Les données sont regroupées en **blocs**, horodatées, puis reliées cryptographiquement entre elles.

Principes fondamentaux :
- **Immuabilité** : une donnée validée ne peut plus être modifiée.
- **Traçabilité** : chaque écriture est vérifiable publiquement.
- **Décentralisation** : absence d’autorité centrale.
- **Confiance algorithmique** : la confiance repose sur la cryptographie et le consensus.

Dans le projet, la blockchain agit comme un **tiers de confiance technique**.

---

## Pourquoi stocker les résultats de chaque tournoi sur la blockchain ?

### Objectifs
- **Garantir l’intégrité** des résultats.
- **Prouver l’authenticité** d’un tournoi à un instant donné.
- **Assurer la transparence** vis-à-vis des utilisateurs et évaluateurs.
- **Empêcher toute falsification a posteriori**.

### Approche retenue
- Les données complètes restent **off-chain** (base applicative).
- La blockchain stocke :
  - un **hash métier (snapshot)**,
  - un **timestamp blockchain**,
  - des métadonnées minimales.

> [!IMPORTANT]  
> La blockchain n’est pas utilisée comme base de données, mais comme **preuve immuable** de l’état des données.

---

## Pourquoi Avalanche ?

### Avantages techniques
- **Finalité rapide** (quelques secondes).
- **Frais de transaction faibles**.
- **Haute capacité transactionnelle**.
- **Compatibilité EVM** (Ethereum Virtual Machine).
- **Consensus Snowman** : performant et déterministe.

### Avantages projet
- Déploiement simple sur **testnet (Fuji)**.
- Écosystème mature (Hardhat, Ethers.js).
- Excellente lisibilité pédagogique pour un projet académique.
- Bon compromis entre **performance, coût et sécurité**.

> [!TIP]  
> Avalanche permet de démontrer une intégration blockchain réaliste sans contraintes économiques excessives.

---

## Pourquoi utiliser Solidity ?

Solidity est le langage de référence pour écrire des **smart contracts** sur les blockchains compatibles EVM.

### Raisons du choix
- Standard de l’écosystème Ethereum / Avalanche.
- Large communauté et documentation abondante.
- Support natif des **events** (logs).
- Intégration directe avec Hardhat et Ethers.js.
- Langage fortement typé, orienté contrat.

### Rôle dans le projet
- Définition des structures de tournoi.
- Enregistrement des snapshots hashés.
- Émission d’événements blockchain.
- Interface fiable entre backend et blockchain.

---

## Installation et configuration (exemple)

```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox
```

---

## Configuration (exemple)
```bash
{
  "AVALANCHE_RPC_URL": "https://api.avax-test.network/ext/bc/C/rpc",
  "BLOCKCHAIN_PRIVATE_KEY": "0x...",
  "GAME_STORAGE_ADDRESS": "0x..."
}
```
---
>[!WARNING]
>Les clés privées ne doivent jamais être versionnées. Utiliser exclusivement des variables d’environnement.

## Use cases

>!NOTE]
>Chaque tournoi validé génère un snapshot hashé.

>[!IMPORTANT]
>Le hash est enregistré on-chain via un smart contract Avalanche.

>[!TIP]
>La vérification consiste à recalculer le hash off-chain et à le comparer à celui stocké sur la blockchain.

>[!CAUTION]
>Toute modification des données locales invalide immédiatement la preuve blockchain.
---

## Do’s & Don’ts
|✅ Do | ❌ Don’t|
-- | --
Hasher les données avant écriture | Stocker des données brutes on-chain
Utiliser les events Solidity | Utiliser la blockchain comme DB
Séparer off-chain / on-chain | Commit une clé privée
Déployer en testnet | Déployer sans contrôle
---
## Ressources

| Type | Ressource                                                      | Notes                              |
| :--: | :------------------------------------------------------------- | :--------------------------------- |
|  📄  | [https://docs.avax.network/](https://docs.avax.network)         | Documentation officielle Avalanche |
|  📄  | [https://docs.soliditylang.org/](https://docs.soliditylang.org) | Documentation Solidity             |
|  🎥  | Avalanche in 100 Seconds                                       | Introduction rapide                |
|  💻  | [https://github.com/ava-labs](https://github.com/ava-labs)     | Écosystème Avalanche               |
|  💡  | Smart Contracts & EVM                                          | Concepts fondamentaux              |