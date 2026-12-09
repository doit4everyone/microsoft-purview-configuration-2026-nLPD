---
title: "Partie 3 : Auto-labelling (étiquetage automatique) | Configuration Microsoft Purview 2026"
description: "Configurer l’étiquetage automatique des données sensibles (AVS, IBAN, données médicales) dans Microsoft Purview : politique d’auto-labelling, mode simulation et vérification des résultats."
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

# Partie 3 : Auto-labelling (étiquetage automatique)

## 3.1 Comprendre l’auto-labelling

L’auto-labelling analyse les contenus de manière asynchrone en arrière-plan dans SharePoint, OneDrive et Exchange. Cette analyse dépend des capacités du service et peut prendre un certain temps ; elle n’est ni immédiate ni garantie à un instant donné. Si Purview détecte un numéro AVS correspondant aux conditions configurées (type d’information, niveau de confiance, seuil), il peut appliquer automatiquement l’étiquette 4 - RH-Confidentiel. Après évaluation par le service, la couverture doit être vérifiée via le mode simulation avant activation.

| **Type** | **Comment ça marche** | **Avec Purview Suite** |
| --- | --- | --- |
| Auto-labelling client | Appliqué quand l’utilisateur modifie le document dans Word, Excel ou Outlook | ✅ Configuré en section 2.4 (étiquette 4, étapes 12 à 16) |
| Auto-labelling service (côté serveur) | Purview analyse automatiquement les fichiers SharePoint et OneDrive de manière asynchrone, selon les capacités du service et les emplacements configurés. Cette analyse n’est ni instantanée ni garantie exhaustive à un instant donné. | ✅ C’est l’objet de cette partie |

## 3.2 Créer la politique d’auto-labelling

Vous allez créer deux stratégies distinctes, une par étiquette cible, car l’interface Purview associe un label unique à chaque stratégie.
Accès : Purview → Protection des données → Stratégies → Stratégies d’étiquetage automatique → + Créer une stratégie d’étiquetage automatique.

**⚠️ Séquence recommandée :** les SIT personnalisés **AVS-Suisse** et **Medical-RH-Suisse** créés en section 2.3bis sont utilisés directement ci-dessous. Attendez la propagation (15 à 30 minutes) avant de continuer.

Stratégie 1 : Détection AVS et données médicales → 4 - RH-Confidentiel

**Étape 1 : Choisissez les informations à protéger**

Faites défiler la liste des catégories → sélectionnez Personnaliser → Suivant.

**Étape 2 : Nommer votre stratégie**

Nom : **Auto-Label-RH-Sensible** | Description : Détecte automatiquement les numéros AVS et données médicales dans SharePoint (sauf Finances, Direction et Transmission externe), OneDrive et Exchange. → **Suivant**

**Étape 3 : Choisir une étiquette à appliquer automatiquement**

Cliquez sur Choisir une étiquette → sélectionnez 4 - RH-Confidentiel → Appliquer → **Suivant.** ⚠️ Étape critique : l’étiquette choisie ici s’appliquera à tout document détecté par les règles de cette stratégie.

**Étape 4 : Unités d’administration**

Laissez sur Répertoire complet → **Suivant**

**Étape 5 : Choisir les emplacements**

Activez les trois emplacements : Courrier Exchange (Tous utilisateurs et groupes), Sites SharePoint : Modifier → Exclure → saisir https://demo.sharepoint.com/sites/Finances → + → saisir https://demo.sharepoint.com/sites/Transmissionexterne → + → saisir https://demo.sharepoint.com/sites/direction → + → Terminé, Comptes OneDrive (Tous utilisateurs et groupes). Le site Transmission externe est exclu parce qu’il est géré par une DLP dédiée : l’étiquette 4 - RH-Confidentiel ne doit pas s’y appliquer automatiquement. Le site Finances est exclu parce qu’il est traité par la stratégie 2 (voir l’encadré « Pourquoi cloisonner les stratégies par site » ci-dessous). Le site Direction est exclu parce que ses documents relèvent de l’étiquette 3b, appliquée manuellement (encadré « Périmètre Direction », section 2.1) : un document Direction resté sans étiquette ne doit pas recevoir l’étiquette 4, qui le rendrait lisible par le groupe RH hors du site. Azure Storage : laisser désactivé. Cliquez sur **Suivant**

**Étape 6 : Configurer des règles**

Sélectionnez Règles communes → **Suivant**

**Étape 7 : Définir des règles**

Créez deux règles avec + Nouvelle règle.

*Règle 1 : AVS suisse.* Nom : **Règle-AVS-Suisse** | Le contenu contient → Nom du groupe : Règle-AVS-Suisse → + Ajouter → Types d’infos confidentielles → tapez AVS-Suisse → sélectionnez AVS-Suisse | Confiance moyenne | Nombre d’instances min : 1 → **Enregistrer**.

*Règle 2 : Médical.* Nom : **Règle-Medical** → Le contenu contient → Nom du groupe : Règle-Medical | Opérateur du groupe : N’importe lequel de ces éléments (OU).

**Condition unique :** + Ajouter → Types d’infos confidentielles → tapez et sélectionnez : **Medical-RH-Suisse** | Confiance : Moyenne | min : 2. → **Enregistrer**.

→ Logique globale : la Règle 1 détecte les documents contenant un numéro AVS (min 1). La Règle 2 détecte les documents contenant des termes médicaux RH (min 2), même sans numéro AVS. Les deux règles fonctionnent indépendamment : un document déclenchant l’une ou l’autre reçoit l’étiquette 4 - RH-Confidentiel.

Une fois les 2 règles créées, cliquez sur Suivant.

**Étape 8 : Paramètres d’étiquette supplémentaires**

Laissez tout décoché : Tous les emplacements (préversion), Emails uniquement et Appliquer le chiffrement aux e-mails reçus en dehors de votre organisation. Cliquez sur Suivant.

> ⚠️ **POURQUOI NE PAS COCHER « TOUS LES EMPLACEMENTS » :** ce réglage permet à la stratégie de remplacer une étiquette appliquée manuellement si l’étiquette de la stratégie a une priorité supérieure, pour les e-mails et pour les fichiers SharePoint et OneDrive. Avec lui, un document ou un e-mail étiqueté 3b par un membre de la Direction, et contenant un numéro AVS, recevrait l’étiquette 4 dans son OneDrive ou dans Exchange, et deviendrait lisible par le groupe RH. Laissé décoché, il garantit qu’une étiquette posée à la main n’est jamais remplacée. L’étiquette par défaut 2 - Interne et les étiquettes appliquées automatiquement restent, elles, remplacées par une étiquette de priorité supérieure. Contrepartie : un document qu’un utilisateur a lui-même étiqueté 1, 2 ou 6 malgré un numéro AVS n’est pas réétiqueté automatiquement. Hors du site Transmission externe, la politique DLP principale bloque sa sortie, avec remplacement justifié possible. Sur le site Transmission externe, la politique dédiée surveille et alerte sans bloquer le partage (section 4.3) : vérifier le contenu et l’étiquette avant de partager reste indispensable. Source : [Microsoft Learn, appliquer automatiquement une étiquette de sensibilité](https://learn.microsoft.com/purview/apply-sensitivity-label-automatically).

**Étape 9 : Mode de la stratégie**

Sélectionnez Exécuter la stratégie en mode de simulation. Laissez décoché : Activez automatiquement la stratégie si elle n’est pas modifiée après 7 jours. Cliquez sur Suivant.

**Étape 10 : Finaliser**

Vérifiez le résumé et cliquez sur Créer une stratégie.

Stratégie 2 : Détection IBAN → 5 - Finances-Confidentiel

Créez une nouvelle stratégie (étape 1 identique : Personnaliser → Suivant), puis configurez-la ainsi. Ne recopiez pas les emplacements de la stratégie 1 : ils sont différents.

**Étape 2 : Nommer votre stratégie**

Nom : **Auto-Label-Finances-IBAN** | Description : Détecte automatiquement les IBAN dans les documents du site Finances. → **Suivant**

**Étape 3 : Choisir une étiquette à appliquer automatiquement**

Cliquez sur Choisir une étiquette → sélectionnez 5 - Finances-Confidentiel → Appliquer → **Suivant**.

**Étape 4 : Unités d’administration**

Laissez sur Répertoire complet → **Suivant**.

**Étape 5 : Choisir les emplacements**

Activez uniquement **Sites SharePoint** : Modifier → Inclure → saisir https://demo.sharepoint.com/sites/Finances → + → Terminé. Laissez **désactivés** Courrier Exchange, Comptes OneDrive et Azure Storage. → **Suivant**

**Étape 6 : Configurer des règles**

Sélectionnez Règles communes → **Suivant**.

**Étape 7 : Définir des règles**

Une seule règle : Nom : **Règle-IBAN** | Le contenu contient → Nom du groupe : Règle-IBAN → + Ajouter → Types d’infos confidentielles → **International Banking Account Number (IBAN)** | Confiance élevée | Nombre d’instances min : 1 → **Enregistrer** → **Suivant**.

**Étapes 8 à 10 :** identiques à la stratégie 1 (tous les paramètres d’étiquette supplémentaires décochés, mode simulation, Créer une stratégie).

> ℹ️ **POURQUOI CLOISONNER LES STRATÉGIES PAR SITE :** si deux stratégies d’étiquetage automatique détectent le même document, Purview applique l’étiquette de priorité la plus élevée, et une étiquette appliquée automatiquement peut être remplacée par une étiquette de priorité supérieure. Ici, l’étiquette 5 - Finances-Confidentiel (ordre 7) est au-dessus de l’étiquette 4 - RH-Confidentiel (ordre 6). Sans cloisonnement, le registre du personnel du site RH (fichier 14 : numéros AVS et IBAN) recevrait l’étiquette Finances, et les membres RH ne pourraient plus l’ouvrir. Le cloisonnement limite l’endroit où chaque stratégie regarde ; à l’intérieur de ce périmètre, ce sont toujours les SIT qui décident : un document du site RH sans AVS ni donnée médicale ne reçoit aucune étiquette automatique. Répartition retenue :
>
> | **Stratégie** | **SharePoint** | **Exchange / OneDrive** |
> | --- | --- | --- |
> | Auto-Label-RH-Sensible (AVS, médical → 4) | Tous les sites sauf Finances, Direction et Transmission externe | Tous |
> | Auto-Label-Finances-IBAN (IBAN → 5) | Site Finances uniquement | Désactivés |
>
> La stratégie RH reste ainsi un filet de sécurité : un document contenant des numéros AVS déposé par erreur sur l’Intranet ou le site Communication reçoit l’étiquette 4.
>
> ⚠️ **Le cloisonnement ne concerne que les stratégies côté service.** Les conditions d’auto-étiquetage configurées directement dans l’étiquette 4 (Partie 2, étapes 12 à 16) s’appliquent dans Word, Excel et Outlook, quel que soit le site. Un document sans étiquette du site Finances ou Direction contenant un numéro AVS peut donc recevoir l’étiquette 4 lors de son édition : les membres Finances perdraient alors l’accès à ce document ; la Direction le conserve, puisqu’elle figure dans l’étiquette 4. Un document déjà étiqueté à la main (par exemple 3b) garde son étiquette : l’étiquetage automatique ne remplace pas une étiquette appliquée manuellement, et ce guide laisse décoché le réglage qui le permettrait côté service (étape 8). Vérifiez ce cas lors des tests, et placez les documents contenant des numéros AVS dans le site RH.
>
> ⚠️ **Risque résiduel assumé :** un IBAN hors du site Finances ne reçoit pas d’étiquette automatique. La politique DLP de la section 4.2 (règle Bloquer-IBAN-Externe) le bloque néanmoins lors d’un envoi ou d’un partage externe depuis Exchange, SharePoint, OneDrive ou Teams ; sur le site Transmission externe, il est surveillé sans blocage (section 4.3). En revanche, un IBAN déposé sur l’Intranet reste lisible par les collaborateurs internes, sans chiffrement. Ce compromis est volontaire : un IBAN seul est moins sensible qu’un numéro AVS ou une donnée médicale.

> 🚨 **IMPORTANT :** démarrez toujours en mode simulation. Vérifiez les résultats dans l’onglet Éléments correspondants de chaque stratégie avant d’activer. Les délais d’analyse varient de quelques heures à plusieurs jours selon la taille du tenant.

## 3.3 Vérifier les résultats de simulation

Une fois la simulation terminée (délai variable selon le tenant), voici comment vérifier :

1. Purview → Protection des données → Stratégies → Stratégie d’étiquetage automatique → cliquez sur votre stratégie Auto-Label-RH-Sensible ou Auto-Label-Finances-IBAN.

2. Vous voyez le statut : En cours de simulation ou Simulation terminée.

3. Cliquez sur Afficher les résultats de simulation : vous voyez la liste des fichiers qui auraient reçu une étiquette.

4. Vérifiez la répartition attendue : Auto-Label-RH-Sensible doit lister les documents RH 11 à 16, y compris le fichier 14 (AVS et IBAN). Auto-Label-Finances-IBAN doit lister les fichiers 17 et 18, et **ne doit pas** lister le fichier 14 : c’est la preuve que le cloisonnement par site fonctionne.

5. Si un fichier attendu manque → vérifiez qu’il est bien uploadé dans SharePoint et que le site est inclus dans les emplacements de la stratégie.

6. Si des fichiers inattendus apparaissent → augmentez le niveau de confiance (de moyen à élevé) dans les règles.

7. Une fois satisfait → cliquez sur Activer la stratégie.

> ✅ **CONSEIL :** dans votre lab, les fichiers 11_Contrat_Travail, 13_Fiches_Salaire, 14_Registre_Personnel, 17_Grand_Livre doivent obligatoirement apparaître dans les résultats. S’ils manquent, ils ne sont probablement pas encore uploadés dans SharePoint.

---

[← Partie 2 : Les étiquettes de sensibilité (labels)](03-etiquettes-sensibilite.html) | [Partie 4 : Politiques DLP (Data Loss Prevention) →](05-politiques-dlp.html)
