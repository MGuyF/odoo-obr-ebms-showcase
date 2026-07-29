# Vue d'ensemble — EBMS Connector

## Présentation générale

EBMS Connector est une solution d'intégration professionnelle développée pour établir une connexion fiable et sécurisée entre **Odoo** et le système de facturation électronique **eBM (Electronic Billing Management)** de l'**Office Burundais des Recettes (OBR)**.

La solution répond aux obligations légales imposées aux contribuables assujettis à la TVA au Burundi, qui doivent transmettre en temps réel leurs factures au système eBM de l'OBR.

## Objectif

L'objectif principal d'EBMS Connector est de permettre aux entreprises utilisant Odoo de se conformer aux réglementations fiscales burundaises sans perturber leurs processus métier existants. La solution élimine la double saisie manuelle et garantit l'intégrité des données via des signatures électroniques.

## Architecture

EBMS Connector s'intègre nativement dans l'architecture Odoo en utilisant les mécanismes standards d'héritage de modèles et de vues. La solution agit comme une couche intermédiaire qui :

1. **Capture** les données de facturation et de stock depuis Odoo
2. **Transforme** ces données au format attendu par l'API eBM de l'OBR
3. **Transmet** les données de manière sécurisée via des appels API REST
4. **Traite** les réponses reçues (accusés de réception, signatures électroniques)
5. **Met à jour** les statuts et les informations de conformité dans Odoo

## Composants fonctionnels

### Module de facturation
- Extension du modèle de facture Odoo (`account.move`)
- Ajout de champs dédiés au suivi de conformité EBMS
- Workflow d'envoi, de suivi et d'annulation des factures

### Module de stock
- Extension des mouvements de stock Odoo
- Transmission des entrées et sorties conformément aux spécifications OBR

### Configuration et administration
- Interface de paramétrage des connexions API
- Gestion des identifiants et des clés de sécurité
- Configuration des données fiscales du contribuable

## Technologies

- **ERP** : Odoo 17
- **Langage** : Python, JavaScript
- **Communication API** : REST (HTTP/HTTPS) avec authentification Bearer Token
- **Sécurité** : Signature électronique RSA-SHA256, chiffrement des échanges
- **Format des données** : JSON

## Statut du projet

La solution est opérationnelle et déployable dans des environnements de production Odoo. Elle est maintenue par son auteur et intégrateur technique officiel.