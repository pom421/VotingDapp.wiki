# Voting dApp

Deadline Lundi 20/03/2023 à 23:59.

## Attendus

- [ ] lien GitHub
- [ ] lien vers vidéo présentant les fonctionnalités
- [ ] lien vers déploiement de la dApp
- [ ] code: correction faille, commentaire
- [ ] code: dapp appelant les fonctions web3
- [ ] code: dapp appelant les events
- [ ] code: dapp affichage du compte utlisé et des proposals
- [ ] dapp: déploiement sur un serveur vercel
- [ ] dapp: affichage conditionnel en fonction du compte connecté
- [ ] dapp: front travaillé
- [ ] vidéo
- [ ] README: installation
- [ ] README: paragraphe sur la sécurisation/optimisation (parler de la version sans tally vote avec array, sans tally vote avec mapping, citer le cas où on supprimer certains statut)
- [ ] README: 

## Features

- [ ]  l’enregistrement d’une liste blanche d'électeurs.
- [ ]  à l'administrateur de commencer la session d'enregistrement de la proposition.
- [ ]  aux électeurs inscrits d’enregistrer leurs propositions.
- [ ]  à l'administrateur de mettre fin à la session d'enregistrement des propositions.
- [ ]  à l'administrateur de commencer la session de vote.
- [ ]  aux électeurs inscrits de voter pour leurs propositions préférées.
- [ ]  à l'administrateur de mettre fin à la session de vote.
- [ ]  à l'administrateur de comptabiliser les votes.
- [ ]  à tout le monde de consulter le résultat.

## Requirements

- Votre code doit être optimal. ⇒ cours sur les bonnes pratiques
- Votre dApp doit être sécurisée. ⇒ cours sur la sécurité
- Vous devez utiliser la box react de Truffle.

---

## Todo list

### Conception

- [ ]  Maquettes figma
- [ ]  Décider du nom des URL pour chacune des features

### Configuration

- [ ]  Création d’une dApp avec la truffle box React
- [ ]  Configuration de la dApp (eslint, prettier, vscode)
- [ ]  Test développement local: Ganache, truffle, app React avec web3.js
- [ ]  .env + tester déploiement sur Goerli
- [ ]  Installation Chakra UI, tremor (lib de composants UI React)

### Développement

- [ ]  Documenter le contrat Voting.sol en NatSpec
- [ ]  Optimiser tallyVote au niveau du tableau
- [ ]  Sécuriser chacune des fonctions