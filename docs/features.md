# Fonctionnalités — EBMS Connector

## Facturation électronique

### Transmission des factures
- Envoi automatisé des factures clients vers le système eBM de l'OBR
- Support des types de documents : Facture Normale (FN), Facture d'Avoir (FA), Remboursement de Caution (RC)
- Génération d'un identifiant unique de facture conforme aux spécifications OBR
- Envoi en temps réel avec accusé de réception

### Accusé de réception et signature électronique
- Réception automatique de l'accusé d'enregistrement de l'OBR
- Stockage de la signature électronique (RSA-SHA256) sur chaque facture
- Vérification de l'intégrité et de l'authenticité des accusés de réception
- Preuve de conformité opposable conservée dans Odoo

### Suivi des statuts
- Visualisation claire du statut EBMS de chaque facture (brouillon, envoyé, erreur)
- Indicateurs visuels dans la liste et le formulaire des factures
- Filtres de recherche par statut EBMS
- Messages d'erreur détaillés en cas d'échec de transmission

### Gestion des avoirs et annulations
- Support des factures d'avoir (notes de crédit) avec motif
- Annulation des factures côté eBM via l'API dédiée
- Traçabilité complète des opérations d'annulation

## Vérification NIF

- Contrôle de validité des Numéros d'Identification Fiscale des clients
- Appel à l'API checkTIN de l'OBR
- Vérification avant émission de la facture
- Notification du résultat à l'utilisateur

## Gestion des mouvements de stock

- Transmission des entrées et sorties de stock vers l'OBR
- Support de tous les types de mouvements selon la nomenclature OBR :
  - Entrées : Normales (EN), Retour (ER), Inventaire (EI), Ajustement (EAJ), Transfert (ET), Autres (EAU)
  - Sorties : Normales (SN), Perte (SP), Vol (SV), Désuétude (SD), Casse (SC), Ajustement (SAJ), Transfert (ST), Autres (SAU)
- Envoi avec les informations obligatoires (code article, désignation, quantité, unité, prix de revient)

## Consultation des factures

- Récupération des détails d'une facture depuis le système eBM
- Affichage des informations d'enregistrement (numéro, date)
- Consultation à tout moment pour vérification

## Configuration et administration

- Interface de paramétrage intégrée dans les paramètres Odoo
- Configuration des endpoints API (envoi, annulation, vérification NIF, login, consultation)
- Gestion sécurisée des identifiants de connexion
- Paramétrage des données fiscales du contribuable
- Configuration de la clé publique OBR pour la vérification des signatures

## Sécurité

- Authentification par Bearer Token avec renouvellement automatique
- Chiffrement des communications via HTTPS
- Signature électronique RSA-SHA256 pour l'intégrité des données
- Stockage sécurisé des paramètres sensibles dans Odoo
- Journalisation des opérations pour audit

## Compatibilité

- Odoo 17
- Module complémentaire au module `account` d'Odoo
- Architecture non intrusive utilisant l'héritage Odoo standard