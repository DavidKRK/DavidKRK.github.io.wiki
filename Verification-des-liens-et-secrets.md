# Vérification des liens et des secrets

## Liens : Lychee

`.lychee.toml` configure le contrôle des liens. Il exclut volontairement des domaines qui bloquent les robots ou renvoient des erreurs non significatives : réseaux sociaux, boutiques, `mailto:`, `file://`, et les pages de statut de workflows GitHub.

Lors d'un ajout de domaine à cette liste, indiquer la raison dans le fichier.

## Secrets : Gitleaks

`.gitleaks.toml` étend la configuration par défaut. Il n'autorise que deux fichiers tiers WordPress, déclarés comme faux positifs.

## Règle

Ne jamais désactiver un contrôle pour faire passer une PR. Corriger le lien ou retirer le secret.
