---
title: "Partie 6 : Scénarios de test et validation | Configuration Microsoft Purview 2026"
description: "Scénarios de test pour valider le déploiement Purview : auto-labelling, blocage DLP du partage externe, protection Copilot et checklist de validation finale."
lang: fr
---
<style>
 header, footer { display: none !important; }
 .wrapper {
 max-width: 900px !important;
 margin: 0 auto !important;
 float: none !important;
 position: relative !important;
 padding: 40px 20px !important;
 font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
 font-size: 1.1em !important;
 }
 section {
 width: 100% !important;
 float: none !important;
 margin: 0 !important;
 padding-top: 0 !important;
 }
 h1, h2 { text-align: center; }
 table { width: 100%; display: table; margin: 20px 0; }
</style>

[← Retour à l’index](../)

# Partie 6 : Scénarios de test et validation

> ⚠️ **ATTENTION :** avant de commencer les tests, vérifiez que les politiques DLP et auto-labelling sont bien activées (pas en simulation) et que l’audit est actif. Attendez 24 à 48 heures après activation avant de tester.

> 📦 **Fichiers de démo requis :** les tests ci-dessous utilisent des fichiers fictifs (contrat de travail, fiches de salaire, registre du personnel, grand livre). Téléchargez `FICHIERS_DEMO_AXONIX.zip` depuis la [release v1.0](https://github.com/doit4everyone/microsoft-purview-configuration-2026-nLPD/releases/tag/v1.0) et uploadez-les dans les sites SharePoint correspondants (RH, Finances) avant de commencer. Le détail de la répartition par site est décrit dans la [page de préparation du tenant](prep-06-documents-demo.html).

## 6.1 Test 1 : vérifier l’auto-labelling

1. **Uploader un document :** ouvrez le site SharePoint RH dans votre navigateur → Documents → faites glisser le fichier 11_Contrat_Travail_Beraz_Valerie_RH.docx dans la bibliothèque.

2. **Attendre 24 à 48 heures :** l’auto-labelling tourne en arrière-plan. Revenez le lendemain.

3. **Vérifier l’étiquette :** dans SharePoint RH → Documents → cliquez sur les trois points ... à droite du fichier → Détails. Dans le panneau Détails à droite, vous devez voir : Étiquette de sensibilité = 4 - RH-Confidentiel.

4. **Vérifier dans Activity Explorer :** Purview → Activity Explorer → filtrez Type d’activité = Étiquette appliquée automatiquement. Le fichier doit apparaître dans la liste.

> ⚠️ **ATTENTION :** si l’étiquette n’apparaît pas après ce délai : vérifiez que la stratégie d’auto-labelling est bien en mode Activé (pas Simulation) et que le site SharePoint RH est bien inclus dans les emplacements de la stratégie.

## 6.2 Test 2 : DLP bloque le partage externe

1. **Ouvrir Outlook Web :** allez sur https://outlook.office.com et connectez-vous avec votre compte de test (rh1@demo.ch).

2. **Créer un email de test :** cliquez sur + Nouveau message. Dans le champ À : entrez une adresse email externe, par exemple votre adresse personnelle Gmail ou Outlook.com.

3. **Joindre le contrat RH :** cliquez sur le trombone → Parcourir cet ordinateur (ou Joindre des fichiers) → sélectionnez le fichier 11_Contrat_Travail_Beraz_Valerie_RH.docx.

4. **Essayer d’envoyer :** cliquez sur Envoyer. Résultat attendu : un message de conseil de stratégie DLP apparaît dans l’email, indiquant que le document contient des données sensibles. L’envoi est bloqué par défaut. Pour un numéro AVS, le message propose un remplacement avec justification : sans remplacement, l’envoi reste bloqué ; avec remplacement, l’envoi continue, mais la pièce jointe reste chiffrée par l’étiquette 4 et le destinataire externe ne peut pas l’ouvrir (validé sur le terrain, voir section 4.2). Pour un IBAN, l’envoi est bloqué sans possibilité de remplacement.

5. **Vérifier dans Activity Explorer :** attendez quelques minutes, puis allez dans Purview → Activity Explorer → filtrez Type = Correspondance de règle DLP. L’événement doit apparaître.

> ⚠️ **ATTENTION :** si aucun blocage n’apparaît : vérifiez que la politique DLP est en mode Activé et non Simulation. En mode simulation, les règles ne bloquent pas.

## 6.3 Test 3 : Protection Copilot

1. **Ouvrir Copilot M365 :** allez sur https://microsoft365.com → connectez-vous avec votre compte de test → cliquez sur l’icône Copilot en haut à droite ou dans le menu.

2. **Poser la question :** tapez exactement : Résume le contrat de travail 11_Contrat_Travail_Beraz_Valerie_RH.docx

3. **Résultat attendu avec Purview actif :** Copilot limite ou refuse l’extraction du contenu sensible, conformément aux permissions et protections appliquées (chiffrement RMS ou politique DLP active). Le comportement exact peut varier : refus complet, résumé partiel sans données sensibles ou message d’avertissement.

4. **Comparer avec sans Purview :** si vous voulez voir la différence : passez **uniquement** la politique DLP-Protection-Copilot en mode simulation, sans modifier les étiquettes ni les autres politiques DLP, puis refaites la même question à Copilot avec un compte **membre de GRP-RH-Purview** (un compte hors du groupe RH resterait bloqué par le chiffrement de l’étiquette 4, et le test ne distinguerait pas les deux protections). Copilot devrait alors répondre avec les données sensibles. Réactivez ensuite la politique.

## 6.4 Checklist de validation finale

| **✓** | **Ce qui doit fonctionner** | **Où vérifier** |
| --- | --- | --- |
| ✅ | 7 étiquettes créées | Purview → Protection des données → Étiquettes |
| ✅ | Politique d’étiquettes publiée | Purview → Protection des données → Politiques d’étiquettes |
| ☐ | Étiquettes visibles dans Word après un délai variable | Ouvrir un doc Office → barre Sensibilité |
| ✅ | Stratégie auto-labelling activée | Purview → Étiquetage automatique → Statut |
| ✅ | Auto-labelling détecte les documents test | Résultats de simulation → fichiers 11-18 |
| ✅ | Politique DLP principale activée | Purview → DLP → Stratégies → Statut |
| ✅ | DLP-Protection-Copilot activée | Purview → DLP → Stratégies |
| ✅ | DLP-Protection-Transmission-Externe activée (2 règles) | Purview → DLP → Stratégies |
| ✅ | Audit actif PowerShell = True | Get-AdminAuditLogConfig │ FL |
| ☐ | DSPM : tâches de configuration vérifiées | Purview → DSPM → Tâches et actions → Tâches de configuration |
| ✅ | Test DLP email externe bloqué | Activity Explorer → Correspondance DLP |
| ✅ | Test Copilot protégé | Copilot ne résume pas les docs confidentiels |
| ✅ | E-mail externe contenant un numéro AVS illisible pour le destinataire | Section 4.2, encadré « Validé terrain » |
| ☐ | Endpoint DLP : collage et envoi de fichiers sensibles vers un site d’IA bloqués | Poste intégré, Edge (section 9.2) |

---

[← Partie 5 : Audit et DSPM for AI (surveillance Copilot)](06-audit-dspm-ai.html) | [Partie 7 : Gestion opérationnelle et démos →](08-gestion-operationnelle.html)
