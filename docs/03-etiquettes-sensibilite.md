---
title: "Partie 2 : Les étiquettes de sensibilité (labels) | Configuration Microsoft Purview 2026"
description: "Comprendre et créer les étiquettes de sensibilité Purview : groupes de sécurité mail-enabled, SIT personnalisés suisses, création des 7 étiquettes, chiffrement Azure RMS, publication, procédure Super User RMS (break-glass) et gestion du stock existant."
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

# Partie 2 : Les étiquettes de sensibilité (labels)

## 2.1 Comprendre les étiquettes

> 💡 **PÉRIMÈTRE DIRECTION : pas d’auto-labelling.** Les espaces Direction ne contiennent pas de types de données détectables de manière fiable (AVS, IBAN, données médicales). La sensibilité repose sur le contexte organisationnel (Direction / Board) et la nature stratégique des contenus. Aucune stratégie d’étiquetage automatique n’est créée pour ce périmètre, et le site Direction est exclu de la stratégie Auto-Label-RH-Sensible (section 3.2). Les stratégies côté service laissent décoché le réglage « Tous les emplacements » (section 3.2, étape 8) : une étiquette 3b posée à la main n’est donc jamais remplacée par l’étiquette 4, ni sur le site Direction, ni dans le OneDrive d’un directeur, ni dans un e-mail. Sans cette précaution, le groupe RH pourrait ouvrir un document Direction contenant un numéro AVS ou des termes médicaux. L’étiquette « 3a Direction Site » est appliquée manuellement lors de la création du site ; l’étiquette « 3b Direction Documents » est appliquée manuellement par les membres de la Direction. Un document Direction resté sans étiquette peut en revanche recevoir l’étiquette 4 : par l’étiquetage côté client dans Word, Excel ou Outlook (voir l’encadré « Le cloisonnement ne concerne que les stratégies côté service », section 3.2), ou par la stratégie RH s’il se trouve dans un OneDrive ou dans un e-mail. D’où l’importance d’appliquer l’étiquette 3b dès la création.

Une étiquette de sensibilité est un marqueur qui s’attache à un document ou un email et lui applique des règles de protection. Une fois appliquée, l’étiquette suit le document partout, même si l’utilisateur l’envoie par email ou le télécharge sur son PC.

> ✅ **CONSEIL :** les étiquettes de sensibilité permettent de définir des règles de protection. Lorsque le chiffrement est activé, il est assuré par Azure Rights Management (RMS). Un document ainsi protégé est illisible même si quelqu’un le vole physiquement. Les étiquettes configurent les politiques de protection, mais le chiffrement est réalisé par le service RMS sous-jacent.

## 2.2 Prérequis : Créer les groupes de sécurité mail-enabled

Deux méthodes coexistent selon votre contexte. **En environnement hybride (AD on-prem + Entra Connect) :** il faut créer les groupes mail-enabled dans l’Active Directory local, puis les synchroniser vers Entra ID via Entra Connect. **En tenant cloud-only (sans AD on-prem) :** créer les groupes mail-enabled directement dans Exchange Online via PowerShell. Le guide décrit les deux cas, utilisez uniquement la méthode correspondant à votre environnement.

Le moteur de chiffrement de Purview (Azure Rights Management) exige que les groupes assignés aux étiquettes aient une adresse email : on parle de groupes de sécurité mail-enabled. Vos groupes GRP-Direction, GRP-RH et GRP-Finances sont des groupes de sécurité simples sans adresse email : ils ne peuvent pas être utilisés pour le chiffrement des étiquettes 3, 4 et 5. Pour les étiquettes utilisant le chiffrement avec attribution explicite des autorisations, seuls les utilisateurs et les groupes disposant d’une adresse email (groupes mail-enabled) peuvent être utilisés. Cette contrainte est liée au fonctionnement d’Azure Rights Management.

> ⚠️ **ATTENTION :** en mode hybride, les groupes Entra ID existants ne peuvent pas être transformés en mail-enabled : il n’existe aucune commande de conversion. Les groupes doivent être créés dans l’Active Directory local, avec une adresse email, puis synchronisés par Entra Connect (section 2.2.1). La gestion des membres doit se faire exclusivement dans l’AD local, et non via Exchange Online ou Entra ID. ⚠️ Dans un tenant purement Microsoft 365, les manipulations suivantes peuvent être effectuées directement via le portail d’Exchange Online ou PowerShell.

| **Type de groupe** | **Mail-enabled** | **Chiffrement Purview** | **Remarque** |
| --- | --- | --- | --- |
| Groupe de sécurité simple (Entra ID) | ❌ Non | ❌ Non | Vos GRP-RH, GRP-Direction etc. |
| **Groupe sécurité mail-enabled (Exchange)** | ✅ Oui | ✅ Oui | Type MailUniversalSecurityGroup. Hybride : créé dans l’AD local avec une adresse email, synchronisé via Entra Connect. Cloud pur : créé dans Exchange Online |
| Groupe Microsoft 365 | ✅ Oui | ✅ Oui | Créé automatiquement avec SharePoint |

### 2.2.1 Créer les 3 groupes dans l’Active Directory local

La méthode dépend de la présence ou non d’Exchange dans votre Active Directory local. Remplacez demo.ch par votre domaine réel.

**Vérifier si le schéma Exchange est présent :**

```powershell
$schema = (Get-ADRootDSE).schemaNamingContext
Get-ADObject "CN=ms-Exch-Schema-Version-Pt,$schema" -Properties rangeUpper | Format-List Name, rangeUpper
```

*→ Erreur « Objet de l’annuaire non trouvé » : aucun Exchange n’a jamais été installé dans la forêt, c’est le cas le plus courant en PME passée directement à Exchange Online. Utilisez la méthode A. Une valeur rangeUpper s’affiche : le schéma Exchange est présent, utilisez la méthode B si un serveur Exchange hybride ou les outils de gestion Exchange sont disponibles, sinon la méthode A.*

#### Méthode A : sans Exchange local (validée sur le terrain)

Entra Connect synchronise un groupe AD comme groupe à extension messagerie lorsque son attribut proxyAddresses est vide et que son attribut mail est renseigné (documentation Microsoft « Microsoft Entra Connect Sync: Understanding Users, Groups, and Contacts »). Il suffit donc de renseigner l’attribut mail.

**Étape 1 : Créer le groupe de sécurité dans l’AD local :**

```powershell
New-ADGroup -Name "GRP-Direction-Purview" -GroupScope Universal -GroupCategory Security -Path "OU=Groupes,DC=demo,DC=ch"
```

*→ Adaptez le chemin OU à la structure de votre AD. Répétez la commande pour GRP-RH-Purview et GRP-Finances-Purview.*

**Étape 2 : Renseigner l’attribut mail sur chaque groupe :**

```powershell
Set-ADGroup -Identity "GRP-Direction-Purview" -Replace @{mail="grp-direction-purview@demo.ch"}
Set-ADGroup -Identity "GRP-RH-Purview" -Replace @{mail="grp-rh-purview@demo.ch"}
Set-ADGroup -Identity "GRP-Finances-Purview" -Replace @{mail="grp-finances-purview@demo.ch"}
```

*→ Résultat attendu après le prochain cycle de synchronisation Entra Connect (délai : 15 à 30 minutes) : dans Entra ID, les 3 groupes ont mailEnabled = True et une adresse principale SMTP ; dans Exchange Online, ils apparaissent comme groupes de type MailUniversalSecurityGroup. Vérification dans Exchange Online PowerShell : Get-Recipient -Identity "GRP-Direction-Purview" | FL RecipientTypeDetails,PrimarySmtpAddress. Aucun site SharePoint ni équipe Teams associé.*

#### Méthode B : avec un serveur Exchange hybride ou les outils de gestion Exchange

Si le schéma Exchange est présent et que vous gérez les destinataires depuis Exchange (Exchange Management Shell du serveur hybride, ou outils de gestion Exchange Server 2019 CU12 ou ultérieur chargés par Add-PSSnapin *RecipientManagement), rendez les groupes mail-enabled avec Exchange plutôt qu’avec Set-ADGroup : Exchange renseigne alors l’ensemble de ses attributs (alias, adresses proxy, type de destinataire). Créez le groupe comme à l’étape 1 de la méthode A (étendue Universal, requise par Exchange), puis :

```powershell
Enable-DistributionGroup -Identity "GRP-Direction-Purview" -Alias "grp-direction-purview" -PrimarySmtpAddress "grp-direction-purview@demo.ch"
Enable-DistributionGroup -Identity "GRP-RH-Purview" -Alias "grp-rh-purview" -PrimarySmtpAddress "grp-rh-purview@demo.ch"
Enable-DistributionGroup -Identity "GRP-Finances-Purview" -Alias "grp-finances-purview" -PrimarySmtpAddress "grp-finances-purview@demo.ch"
```

*→ Même résultat attendu que pour la méthode A après synchronisation : groupes de type MailUniversalSecurityGroup dans Exchange Online.*

### 2.2.2 Ajouter les membres et vérifier

La gestion des membres doit se faire exclusivement dans l’Active Directory local. Tout ajout ou retrait effectué dans l’AD sera synchronisé automatiquement vers Entra ID par Entra Connect au prochain cycle. Modifier les membres dans Exchange Online ou Entra ID provoquerait une erreur d’écriture ou une désynchronisation au prochain cycle de synchronisation.

> ℹ️ **PRÉREQUIS UTILISATEURS :** chaque employé devant accéder aux documents chiffrés (étiquettes 3, 4, 5) doit posséder l’attribut mail renseigné dans l’AD local : Set-ADUser -Identity "prenom.nom" -EmailAddress "prenom.nom@demo.ch". Azure RMS identifie les utilisateurs via leur adresse email ; sans cet attribut, l’utilisateur est invisible pour le moteur de chiffrement et ne pourra pas ouvrir les documents protégés, même s’il est membre du groupe de sécurité. Dans un tenant purement Microsoft 365 (sans AD on-prem), ce prérequis est automatiquement satisfait car chaque compte M365 possède nativement une adresse email.

```powershell
Add-ADGroupMember -Identity "GRP-Direction-Purview" -Members utilisateur
# Remplacez "utilisateur" par le sAMAccountName AD de la personne
# Répétez pour GRP-RH-Purview et GRP-Finances-Purview
```

**Vérification : si les membres apparaissent, Purview les reconnaîtra :**

```powershell
Get-ADGroupMember -Identity "GRP-Direction-Purview" | Select Name
```

*→ Résultat attendu : liste des membres avec leur nom. Vérifiez aussi dans le portail Entra ID → Groupes → GRP-Direction-Purview → Membres que la synchronisation est effective (délai : 15 à 30 minutes après un cycle Entra Connect).*

> ✅ **CONSEIL :** ces 3 groupes (GRP-Direction-Purview, GRP-RH-Purview, GRP-Finances-Purview), créés dans l’AD local et synchronisés via Entra Connect, sont ceux à utiliser à l’étape 6 de la section 2.4 lors de la configuration du chiffrement des étiquettes 3, 4 et 5. Les étiquettes 1 (Public), 2 (Interne) et 6 (Transmission-Externe) ne nécessitent pas de groupes mail-enabled car elles n’ont pas de chiffrement.

### 2.2.3 Alternative tenant cloud pur : créer les groupes via Entra ID / Exchange Online

Dans un tenant purement Microsoft 365 sans Active Directory on-prem, les groupes mail-enabled sont créés directement dans Exchange Online via PowerShell. Les noms de groupes sont identiques à ceux utilisés dans la procédure hybride (GRP-Direction-Purview, GRP-RH-Purview, GRP-Finances-Purview) pour assurer la cohérence de la configuration.

**Étape 1 : Se connecter à Exchange Online :**

```powershell
Connect-ExchangeOnline
```

*→ Une fenêtre de connexion Microsoft s’ouvre. Connectez-vous avec votre compte admin. La connexion peut prendre un peu de temps, c’est normal.*

**Étape 2 : Créer les 3 groupes mail-enabled :**

```powershell
New-DistributionGroup -Name "GRP-Direction-Purview" -Alias "grp-direction-purview" -Type Security -PrimarySmtpAddress "grp-direction-purview@demo.ch"
New-DistributionGroup -Name "GRP-RH-Purview" -Alias "grp-rh-purview" -Type Security -PrimarySmtpAddress "grp-rh-purview@demo.ch"
New-DistributionGroup -Name "GRP-Finances-Purview" -Alias "grp-finances-purview" -Type Security -PrimarySmtpAddress "grp-finances-purview@demo.ch"
```

*→ Résultat attendu : 3 groupes de type MailUniversalSecurityGroup immédiatement visibles dans Entra ID avec leur adresse email. Aucun cycle de synchronisation requis.*

**Étape 3 : Ajouter les membres :**

```powershell
Add-DistributionGroupMember -Identity "GRP-RH-Purview" -Member utilisateur@demo.ch
```

*→ Dans un tenant cloud pur, la gestion des membres se fait exclusivement via Exchange Online ou le portail d’administration Exchange. Remplacez l’identité du groupe et l’adresse du membre. Répétez pour chaque membre et chaque groupe.*

**Étape 4 : Vérification :**

```powershell
Get-DistributionGroupMember "GRP-RH-Purview"
```

*→ Les membres apparaissent. Purgez la session : `Disconnect-ExchangeOnline -Confirm:$false`. Utilisez ensuite ces groupes à l’étape 6 de la section 2.4.*

## 2.3 Accéder à la section Étiquettes

1. Allez sur https://purview.microsoft.com

2. Dans le menu de gauche, cherchez « Protection des données » et cliquez dessus.

3. Cliquez sur Étiquettes de confidentialité dans le sous-menu.

4. Vous voyez la liste vide des étiquettes (normal au départ).

> ⚠️ **ATTENTION :** si vous ne voyez pas « Protection des données » dans le menu gauche, votre rôle Compliance Administrator Purview n’est pas encore actif. Déconnectez-vous, reconnectez-vous, puis réessayez.

2.3bis : Créer les SIT personnalisés (à faire avant les étiquettes)

Les SIT (Sensitive Information Types) personnalisés définissent les motifs de détection utilisés par les étiquettes, les règles DLP et l’auto-labelling. Ils doivent être créés avant la configuration des étiquettes et des politiques, afin que les procédures suivantes puissent les référencer directement. La propagation après création peut prendre 15 à 30 minutes, attendez avant de configurer les règles qui les utilisent.

ℹ️ **Terminologie SIT :** dans ce guide, SIT (Sensitive Information Type) désigne ce que l’interface Purview appelle « Types d’infos confidentielles ». Le menu latéral affiche « Sensitive info types (classic) » en anglais. Quand le guide dit « sélectionnez AVS-Suisse dans les SIT », cherchez + Ajouter → Types d’infos confidentielles dans l’interface.

> ℹ️ **Migration des classifieurs en cours (2026) :** Microsoft unifie progressivement les classifieurs dans une nouvelle interface. Les sous-menus actuels portent le suffixe « (classic) » : Trainable classifiers (classic), Sensitive info types (classic), EDM classifiers (classic). Un bandeau dans le portail propose « Go to Classifiers (preview) ». Les procédures de ce guide restent fonctionnelles avec l’interface classique. Lorsque la migration sera achevée, les chemins de navigation pourront évoluer.

SIT 1 : AVS-Suisse

Détecte les numéros AVS suisses au format exact 756.XXXX.XXXX.XX en 4 langues nationales + anglais. Complémentaire au SIT natif Swiss Social Security Number AHV : AVS-Suisse ne valide pas le checksum EAN-13 et détecte les numéros AVS sur la base du format uniquement. Le SIT natif valide le checksum et rate donc les numéros dont le checksum est incorrect, ce qui peut arriver dans des documents de test ou des fichiers légèrement malformés. Les deux SIT sont complémentaires. Regex : 756\\\.\\d{4}\\\.\\d{4}\\\.\\d{2} | Niveau de confiance : Moyen | min : 1.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **Navigation** | Purview → Protection des données → Classifieurs → Types d’infos confidentielles → **+ Créer un type d’informations sensibles** |
| **2** | **Page 1 : Nommer** | Nom : **AVS-Suisse** │ Description : Détection numéro AVS suisse 756.XXXX.XXXX.XX, 4 langues nationales + anglais. → **Suivant** |
| **3** | **Page 2 : Définir les modèles** | + Ajouter un modèle → Niveau de confiance : **Moyen** → + Ajouter un élément principal → Expression régulière → ID : **regex-AVS-Suisse** → collez : **756\\.\\d{4}\\.\\d{4}\\.\\d{2}** → Correspondance de chaîne → **Terminé** |
| **4** | **Page 2 : Ajouter les mots-clés** | + Ajouter des éléments de soutien → Liste de mots-clés → ID : **recherche-AVS-Suisse** → saisissez un mot-clé par ligne (voir Annexe C pour la liste complète en 4 langues) → **Terminé** |
| **5** | **Page 3 : Tester et créer** | Suivant → testez avec un numéro format 756.XXXX.XXXX.XX → vérifiez la détection → Suivant → **Créer** |
| **⚠️** | **Propagation 15 à 30 minutes :** attendez avant de configurer les règles qui utilisent ce SIT. AVS-Suisse ne valide pas le checksum EAN-13 et détecte les numéros AVS par format uniquement. Le SIT natif Swiss Social Security Number AHV valide le checksum et rate les numéros dont le checksum est incorrect. Les deux sont complémentaires : conservez-les en configuration OU pendant la période de propagation. |

SIT 2 : Medical-RH-Suisse

Détecte les données médicales RH (arrêts maladie, certificats, incapacité de travail) en 4 langues nationales + anglais. Plus ciblé que All Medical Terms And Conditions qui génère des faux positifs sur des termes médicaux génériques sans contexte RH.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **Navigation** | Purview → Protection des données → Classifieurs → Types d’infos confidentielles → **+ Créer un type d’informations sensibles** |
| **2** | **Page 1 : Nommer** | Nom : **Medical-RH-Suisse** │ Description : Détection données médicales RH, 4 langues nationales + anglais. → **Suivant** |
| **3** | **Page 2 : Définir les modèles** | + Ajouter un modèle → Niveau de confiance : **Moyen** → + Ajouter un élément principal → Liste de mots-clés → ID : **medical-rh-suisse** → saisissez un mot-clé par ligne (voir Annexe C.5.1 pour la liste complète) → **Terminé** |
| **4** | **Page 3 : Tester et créer** | Suivant → testez avec « arrêt maladie » → vérifiez la détection → Suivant → **Créer** │ Attendez 15 à 30 minutes avant de configurer les règles des sections suivantes. |
| **ℹ️** | **Medical-RH-Suisse vs SIT natif :** Medical-RH-Suisse est ciblé sur le contexte RH suisse (arrêts maladie, certificats, incapacité de travail) en 4 langues nationales. Le SIT natif All Medical Terms And Conditions génère des faux positifs sur des termes médicaux génériques sans contexte RH. Ne pas substituer l’un à l’autre. |

## 2.4 Créer les 7 étiquettes de sensibilité

> ℹ️ **Modèle d’étiquette moderne (2026) :** un bandeau dans le portail indique « Vous avez été migré vers le modèle d’étiquette moderne ». Cette migration est transparente et n’affecte pas les procédures de ce guide. Les étiquettes existantes et nouvelles fonctionnent de la même manière.

Vous allez créer 7 étiquettes dans cet ordre exact, du moins sensible au plus sensible. Créez-les dans l’ordre 1 à 7.

| **Ordre** | **Nom étiquette** | **Couleur** | **Chiffrement** | **Destinée à (procédure interne)** | **Qui peut ouvrir le document** |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 - Public | Vert | Non | Tous | Toute personne qui y a accès |
| 2 | 2 - Interne | Bleu | Non | Tous | Classification indicative : sans chiffrement, l’étiquette n’empêche pas une personne qui obtient le fichier de l’ouvrir. L’accès dépend des permissions du site |
| 3 | 6 - Transmission-Externe | Gris anthracite (Charcoal) | Non | Membres RH, Finances ou Direction, appliquée manuellement sur le document à transmettre | Selon les permissions SharePoint et le lien nominatif du destinataire. Aucune restriction d’accès RMS |
| 4 | 3a - Direction - Site (conteneur) | Violet | Non : étiquette de conteneur, sans chiffrement possible. Elle applique des paramètres au site et au groupe (privé, pas d’invités, partage interne) | Site Direction uniquement | Selon les membres du site Direction |
| 5 | 3b - Direction - Documents (fichiers) | Violet | Oui | Membres de la Direction | GRP-Direction-Purview + Admin |
| 6 | 4 - RH-Confidentiel | Bordeaux | Oui | Membres RH et Direction (et auto-étiquetage, Partie 3) | GRP-RH-Purview + GRP-Direction-Purview + Admin |
| 7 | 5 - Finances-Confidentiel | Orange | Oui | Membres Finances et Direction (et auto-étiquetage, Partie 3) | GRP-Finances-Purview + GRP-Direction-Purview + Admin |

> ℹ️ **Publication, destination, ouverture :** la politique de publication de la section 2.5 publie les 7 étiquettes à tous les utilisateurs : techniquement, chacun peut appliquer n’importe quelle étiquette. La colonne « Destinée à » décrit l’usage prévu par la procédure interne, pas une restriction technique. Seul le chiffrement (étiquettes 3b, 4 et 5) limite réellement qui peut ouvrir le document.

Procédure détaillée : Créer l’étiquette RH-Confidentiel (étiquette 4)

Suivez ces étapes exactement. Pour les étiquettes 1 - Public, 2 - Interne et 5 - Finances-Confidentiel, suivez ensuite le tableau « Adapter la procédure aux étiquettes 1, 2 et 5 », placé après cette procédure. Les étiquettes 3a et 3b disposent d’une procédure détaillée aux sous-sections suivantes.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **Navigation** | Purview → Protection des données → Étiquettes de confidentialité → **+ Créer une étiquette** |
| **2** | **Page 1 : Nommer** | Nom : **4 - RH-Confidentiel** │ Description utilisateurs : Documents RH confidentiels, contrats, salaires, évaluations, données personnelles. │ Description admin : Étiquette RH avec chiffrement AES-256, accès restreint GRP-RH-Purview et GRP-Direction-Purview. │ Couleur : **Bordeaux** → **Suivant** |
| **3** | **Page 2 : Définir l’étendue** | Cochez les 3 cases : **Fichiers et autres ressources de données**, **Emails**, **Réunions** → **Suivant** |
| **4** | **Page 3 : Choisir la protection** | Sélectionnez **Contrôler l’accès** et **Appliquer le marquage de contenu** → **Suivant** |
| **5** | **Sous-page : Contrôle de l’accès** | Chiffrement : **Configurer les paramètres de contrôle d’accès** │ Attribuer : **Attribuer des autorisations maintenant** │ Expiration : **Jamais** │ Hors connexion : **Uniquement pendant un nombre de jours défini** → **7** │ Cliquez sur **+ Attribuer des autorisations** |
| **ℹ️** | **Pourquoi 7 jours hors connexion :** ce paramètre fixe la durée de la licence d’utilisation qu’un utilisateur reçoit en ouvrant le document. Pendant cette durée, il peut l’ouvrir sans connexion, et il n’est ni réauthentifié ni réautorisé : un retrait de groupe, une révocation ou une modification de l’étiquette ne s’appliquent à lui qu’à l’expiration de cette licence. Microsoft recommande 7 jours pour les données métier sensibles (contrats, prévisions, données de comptes clients), qu’il présente comme un compromis entre souplesse et sécurité, et « Jamais » pour les données très sensibles comme les informations sur les employés ou les résultats financiers non publiés. Ce guide retient 7 jours pour les étiquettes 3b, 4 et 5 : « Jamais » empêche d’ouvrir un document sans connexion (déplacement, panne réseau), ce qui est rarement tenable dans une PME. La valeur par défaut de 30 jours n’est pas une recommandation. Si votre organisation peut garantir un accès réseau permanent aux personnes concernées, choisissez « Jamais » pour l’étiquette 4. |
| **⚠️** | **RAPPEL POC :** l’ajout du compte admin aux autorisations est un choix de test (voir section 0.4). En production, limitez l’accès au rôle Super User de RMS, activé uniquement pour les urgences. |
| **6** | **Sous-page : Attribuer des autorisations** | Dans le panneau, cliquez **+ Ajouter des utilisateurs et des groupes** → sélectionnez : **GRP-RH-Purview**, **GRP-Direction-Purview**, **admin@demo.ch** (Azure RMS ne donne aucun accès implicite à l’admin ; sans cette étape, l’admin ne peut pas ouvrir les documents chiffrés). |
| **7** | **Sous-page : Niveau et enregistrement** | Niveau d’autorisation : **Propriétaire** (affiché « Co-Owner » dans le résumé, Copropriétaire). Il comprend le droit de retirer la protection, indispensable au parcours Transmission externe. Cliquez sur **Enregistrer** |
| **ℹ️** | **Pourquoi Copropriétaire et pas Éditeur (Co-auteur) :** | Pour envoyer un document par le site Transmission externe, l’utilisateur remplace l’étiquette 4 ou 5 de la copie par l’étiquette 6, sans chiffrement : il retire donc la protection. Le niveau Éditeur ne le permet pas (droits « Exporter le contenu » et « Contrôle total » non inclus). Testé sur le terrain le 08.12.2026 : un membre de GRP-RH-Purview en Éditeur, non propriétaire du document, obtient « Vous n’êtes pas autorisé à appliquer l’étiquette sélectionnée à ce fichier ». Avec Copropriétaire (test du 25.11.2026), le même parcours fonctionne. **Contrepartie assumée :** chaque membre des groupes peut retirer la protection d’un document et en modifier les droits. **Mesures compensatoires :** justification obligatoire au déclassement (section 2.5), enregistrée dans l’audit ; politiques DLP fondées sur le contenu (SIT), qui continuent d’agir sur un document sans étiquette ; revue des changements d’étiquette dans l’Explorateur d’activités lors du contrôle mensuel. **Variante plus stricte :** réserver Copropriétaire à un petit groupe d’habilités au déclassement (responsables RH et Finances) et laisser Éditeur aux autres membres. |
| **8** | **Sous-page : Vérifier le contrôle d’accès** | Le résumé affiche : **GRP-RH-Purview + GRP-Direction-Purview + admin@demo.ch**, niveau Co-Owner (Copropriétaire), 7 jours hors ligne. → **Suivant** |
| **9** | **Sous-page : Marquage, filigrane** | Activez le bouton **Marquage du contenu** │ Cochez **Ajouter un filigrane** → texte : « CONFIDENTIEL RH » → taille : 40 → diagonal → couleur : Rouge. |
| **10** | **Sous-page : Marquage, en-tête** | Cochez **Ajouter un en-tête** → texte : « RH CONFIDENTIEL, usage interne uniquement » → couleur : Rouge → taille : 11 → Centré. |
| **11** | **Sous-page : Marquage, pied de page** | Cochez **Ajouter un pied de page** → texte : « Document protégé nLPD, ne pas diffuser » → couleur : Rouge → taille : 11 → Centré. → **Suivant** |
| **12** | **Page 6 : Auto-labelling, activer** | Activez le toggle **Étiquetage automatique pour les fichiers et les e-mails** │ Cliquez sur **+ Ajouter une condition** |
| **13** | **Auto-labelling : créer le groupe** | Choisissez **Le contenu contient** │ Nom du groupe : **RH-Donnees-Sensibles** │ Opérateur : **N’importe lequel de ces éléments (OU)** : les deux conditions déclenchent indépendamment l’étiquette. |
| **14** | **Auto-labelling : Condition 1 (AVS)** | Cliquez **+ Ajouter → Types d’infos confidentielles** → tapez et sélectionnez **AVS-Suisse** → Confiance : Moyenne → min : 1. |
| **⚠️** | **SIT personnalisés :** AVS-Suisse ne valide pas le checksum EAN-13 et détecte les numéros AVS par format uniquement. Le SIT natif Swiss Social Security Number AHV valide le checksum et rate les numéros dont le checksum est incorrect. Les deux sont complémentaires : conservez-les en configuration OU pendant la période de propagation. Ne pas ajouter IBAN ici : l’IBAN déclenche l’étiquette 5 - Finances-Confidentiel (section 3.2). |
| **15** | **Auto-labelling : Condition 2 (Médical)** | Cliquez **+ Créer un groupe** → opérateur : OU │ Cliquez **+ Ajouter → Types d’infos confidentielles** → tapez et sélectionnez **Medical-RH-Suisse** → Confiance : Moyenne → min : 2. |
| **16** | **Auto-labelling : valider** | Vérifiez : **RH-Donnees-Sensibles** avec **AVS-Suisse (min 1) OU Medical-RH-Suisse (min 2)**, Confiance Moyenne. Cliquez sur **Ajouter**, puis **Suivant** |
| **17** | **Page 7 : Groupes et sites** | **Laissez la page telle quelle.** → **Suivant** |
| **18** | **Page 8 : Ressources** | **Laissez la page telle quelle.** → **Suivant** |
| **19** | **Page 9 : Créer et terminer** | Vérifiez le résumé : Chiffrement = Activé, Marquage = Activé. Cliquez sur **Créer une étiquette** │ Sélectionnez **Ne créez pas encore de stratégie** → **Terminer** |
| **ℹ️** | **INFO :** | Pour les étiquettes 1 - Public, 2 - Interne et 5 - Finances-Confidentiel, ne répétez pas les étapes 1 à 19 telles quelles : suivez le tableau « Adapter la procédure aux étiquettes 1, 2 et 5 » ci-dessous, étape par étape. Les étapes 12 à 16 (auto-étiquetage côté client RH) ne doivent être recopiées sur aucune autre étiquette. |

**Adapter la procédure aux étiquettes 1, 2 et 5**

| **Étapes** | **1 - Public** | **2 - Interne** | **5 - Finances-Confidentiel** |
| --- | --- | --- | --- |
| 2 (nom) | Nom et descriptions adaptés à l’étiquette | Nom et descriptions adaptés à l’étiquette | Nom : 5 - Finances-Confidentiel, descriptions adaptées |
| 3 (étendue) | Fichiers, Emails, Réunions | Fichiers, Emails, Réunions | Fichiers, Emails, Réunions |
| 4 (protection) | Aucune protection | Aucune protection | Contrôler l’accès + Appliquer le marquage de contenu |
| 5 à 8 (chiffrement) | Sans objet | Sans objet | Identiques à l’étiquette 4, avec GRP-Finances-Purview + GRP-Direction-Purview + admin@demo.ch, Propriétaire (Copropriétaire), 7 jours hors connexion |
| 9 à 11 (marquage) | Désactivé | Désactivé | En-tête « Finances - CONFIDENTIEL », pied de page « Document protégé nLPD, ne pas diffuser », filigrane « CONFIDENTIEL FINANCES » (taille 40, diagonal, rouge) |
| 12 à 16 (auto-étiquetage client) | **Désactivé** | **Désactivé** | **Désactivé** : la détection des IBAN est assurée par la stratégie côté service Auto-Label-Finances-IBAN (Partie 3, section 3.2) |
| 17 à 19 | Identiques | Identiques | Identiques |

Limitation Excel : les marquages visuels ne s’affichent pas dans les fichiers .xlsx ; le chiffrement RMS et la détection DLP restent actifs.

💡 **Logique de création des règles de conditions :** vous venez de configurer votre premier groupe de conditions avec l’opérateur OU et des SIT. Cette logique (groupe, opérateur, SIT, confiance, seuil minimum) est identique dans toutes les configurations suivantes de ce guide : stratégies d’auto-labelling (section 3.2), règles DLP (sections 4.2, 4.3, 4.4), Insider Risk Management (section 8.2) et Communication Compliance (section 8.4). Maîtrisez cette logique ici : elle sera votre référence pour tout le reste du guide.

Procédure détaillée : créer l’étiquette 3a - Direction - Site (conteneur)

Cette étiquette gouverne les conteneurs Direction (site SharePoint, équipe Teams, groupe Microsoft 365). Elle ne s’applique pas aux fichiers individuels. Son activation nécessite que la section 0.5 (EnableMIPLabels) ait été exécutée.

| **N°** | **Étape** | **Configuration exacte** |
| --- | --- | --- |
| **1** | **Lancer l’assistant** | Purview → Protection des données → Étiquettes de confidentialité → + Créer une étiquette |
| **2** | **Page 1 : Nommer** | Nom : 3a - Direction - Site │ Description utilisateur : Espace collaboratif strictement confidentiel réservé à la Direction (site SharePoint, Teams, groupe Microsoft 365). │ Description admin : Étiquette conteneur Direction - gouvernance accès et confidentialité. Aucun chiffrement fichier. → cliquer sur **Suivant.** |
| **3** | **Page 2 : Définir l’étendue** | **Cochez UNIQUEMENT : Groupes et sites.** Décochez : Fichiers et autres ressources de données, Courriers électroniques, Réunions. → cliquer sur **Suivant.** |
| **4** | **Page 3 : Éléments** | **Aucune action requise :** les options Contrôler l’accès et Appliquer le marquage de contenu sont grisées et non disponibles pour l’étendue Groupes et sites. Cliquez simplement sur **Suivant.** |
| **5** | **Page 4 : Groupes et sites** | **Cochez les 3 cases :** Confidentialité et accès des utilisateurs externes │ Partage externe et accès conditionnel │ Découvrabilité des équipes privées et paramètres des canaux partagés. │ Appliquer un libellé aux réunions de canal : Aucun. → cliquer sur **Suivant.** |
| **6** | **Sous-page : Confidentialité et accès** | Confidentialité : sélectionnez Privé (seuls les propriétaires et membres peuvent accéder, les propriétaires peuvent ajouter des membres). │ Accès utilisateur externe : décochez Autoriser les propriétaires de groupes Microsoft 365 à ajouter des personnes externes en tant qu’invités. → cliquer sur **Suivant.** |
| **7** | **Sous-page : Partage externe et accès conditionnel** | Contrôler le partage externe : cochez │ Contenu partagé avec : sélectionnez Uniquement les membres de votre organisation, aucun partage externe autorisé. │ Utiliser Accès conditionnel Microsoft Entra : cochez │ Option : Déterminer si les utilisateurs peuvent accéder depuis des appareils non gérés │ Accès : sélectionnez Autoriser un accès limité au web uniquement. → cliquer sur **Suivant.** |
| **8** | **Sous-page : Équipes privées et canaux partagés** | Détectabilité : décochez Autoriser les utilisateurs à découvrir les équipes privées : la Direction ne doit pas être découvrable dans les recherches. │ Canaux partagés Teams : cochez les 3 options : Interne uniquement + Même étiquette uniquement + Équipes privées uniquement. → cliquer sur **Suivant.** |
| **9** | **Enregistrer l’étiquette** | Vérifiez le résumé : Nom d’affichage = 3a - Direction - Site │ Portée = Site, UnifiedGroup │ Étiquetage automatique = Aucun │ Paramètres du groupe = Privé │ Paramètres du site = Accès limité au web + Membres org uniquement. │ Cliquez sur Enregistrer l’étiquette → Terminer. |

Procédure : Appliquer l’étiquette 3a au site SharePoint Direction existant

Une fois l’étiquette 3a créée et publiée, elle doit être appliquée manuellement au site SharePoint Direction existant. Trois méthodes sont disponibles selon votre contexte.

**Méthode 1 : Via le Centre d’administration SharePoint** (recommandée pour les administrateurs SharePoint) : admin.microsoft.com → Centres d’administration → SharePoint → Sites actifs → cliquez sur le site Direction → onglet Stratégies → Étiquette de confidentialité → Modifier → sélectionnez : 3a - Direction - Site → Enregistrer. Les paramètres de confidentialité et de partage externe sont appliqués immédiatement.

**Méthode 2 : Via le portail Microsoft Entra** (si le site est associé à un groupe Microsoft 365) : entra.microsoft.com → Groupes → Tous les groupes → cherchez le groupe lié au site Direction → Propriétés → Étiquette de confidentialité → sélectionnez : 3a - Direction - Site → Enregistrer. Elle produit le même résultat que la méthode 1.

**Méthode 3 : Via PowerShell** (pour plusieurs sites simultanément) :

```powershell
Connect-SPOService -Url https://demo-admin.sharepoint.com
# Récupérer l'ID de l'étiquette 3a depuis Purview
Set-SPOSite -Identity https://demo.sharepoint.com/sites/direction -SensitivityLabel "GUID-de-l-etiquette-3a"
```

**ℹ️ INFO :** le GUID de l’étiquette se trouve dans Purview → Protection des données → Étiquettes de confidentialité → cliquez sur : « 3a - Direction - Site » → onglet Propriétés → copiez l’ID de l’étiquette. Cette étiquette est réservée au site Direction : ne l’appliquez pas aux sites RH ou Finances. Une étiquette de conteneur applique ses paramètres au site, au groupe Microsoft 365 et à l’équipe Teams associés ; son nom et sa description doivent donc correspondre au site qui la porte. Si d’autres sites doivent recevoir des restrictions comparables, créez une étiquette de conteneur distincte, avec un nom et une description adaptés.

Procédure détaillée : créer l’étiquette 3b - Direction - Documents (fichiers)

Cette étiquette protège et marque visuellement les documents Direction lorsqu’ils sortent du site (partage externe, email, téléchargement). ⚠️ Application manuelle par les membres de la Direction uniquement : aucune détection automatique.

| **N°** | **Étape** | **Configuration exacte** |
| --- | --- | --- |
| **1** | **Lancer l’assistant** | Purview → Protection des données → Étiquettes de confidentialité → + Créer une étiquette |
| **2** | **Page 1 : Nommer** | Nom : 3b - Direction - Documents │ Description utilisateur : Document strictement confidentiel émanant de la Direction. Application manuelle. │ Description admin : Étiquette fichier Direction avec chiffrement AES-256, accès GRP-Direction-Purview. → cliquer sur **Suivant.** |
| **3** | **Page 2 : Définir l’étendue** | Cochez : Fichiers et autres ressources de données et Courriers. │ Décochez : Réunions et Groupes et sites. → **Suivant.** |
| **4** | **Page 3 : Choisir la protection** | Sélectionnez Contrôler l’accès et Appliquer le marquage de contenu. │ cliquer sur **Suivant.** |
| **5** | **Page 4 : Configurer le chiffrement** | Chiffrement : Configurer les paramètres de contrôle d’accès (chiffrement) │ Attribuer des autorisations maintenant │ Expiration : Jamais │ Accès hors connexion : 7 jours (voir l’encadré de l’étape 5, section 2.4) │ + Attribuer des autorisations → ajoutez GRP-Direction-Purview et admin@demo.ch │ Niveau : Propriétaire (Copropriétaire, voir l’encadré de l’étape 7, section 2.4) │ Enregistrer → cliquer sur **Suivant.** |
| **6** | **Page 5 : Marquage du contenu** | Activez Marquage du contenu. │ En-tête : « Direction - Strictement confidentiel » • Rouge • taille 11 • Centré. │ Pied de page : « Document interne - Diffusion interdite sans validation Direction » • Rouge • taille 11 • Centré. │ Filigrane : « CONFIDENTIEL DIRECTION » • taille 40 • diagonal • Rouge. → **Suivant.** |
| **7** | **Sous-page : Étiquetage automatique des fichiers et des courriers** | Laissez le bouton désactivé. Le périmètre Direction ne contient pas de données détectables automatiquement : application manuelle uniquement (voir section 3.1). → **Suivant.** |
| **8** | **Page 4 : Groupes et sites** | Aucune case à cocher. L’étiquette 3b étant de type Fichiers uniquement, les paramètres Groupes et sites ne s’appliquent pas. Laissez toutes les cases décochées et le libellé réunion de canal sur Aucun. → **Suivant.** |
| **9** | **Vérifier et créer** | Vérifiez le résumé : Nom = 3b - Direction - Documents │ Portée = Fichiers et autres ressources de données, E-mail │ Contrôle de l’accès = Activé (GRP-Direction-Purview + admin@demo.ch, Co-Owner, 7 jours hors ligne) │ Marquage = Activé (filigrane + en-tête + pied de page) │ Étiquetage automatique = Aucun. → Cliquez sur **Enregistrer l’étiquette.** |

Étiquette 6 : Transmission-Externe

Rôle : étiquette de transit sans chiffrement. Sa protection repose sur les marquages visuels, les permissions SharePoint du site Transmission externe, la politique DLP-Protection-Transmission-Externe et la rétention de 2 jours. Cette étiquette permet aux destinataires externes d’imprimer et de télécharger les documents.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **Navigation** | Purview → Protection des données → Étiquettes de confidentialité → **+ Créer une étiquette** |
| **2** | **Page 1 : Détails** | Nom : **6 - Transmission-Externe** │ Description utilisateurs : Document préparé pour transmission externe. En appliquant cette étiquette, vous confirmez être autorisé à transmettre ce document, après avoir vérifié son contenu et son destinataire. │ Description admin : Étiquette transit sans chiffrement, marquages visuels seuls. │ Couleur : **gris anthracite** (Charcoal dans le portail en anglais) → **Suivant** |
| **3** | **Page 2 : Portée** | Cochez **Fichiers et autres ressources de données** et **Groupes et sites** │ Décochez Courriers et Réunions → **Suivant** |
| **ℹ️** | **Groupes et sites :** cette portée sert uniquement à appliquer l’étiquette au site Transmission externe comme repère visuel (encadré « Marquer le site » ci-dessous). Sans elle, l’étiquette n’apparaît pas dans le Centre d’administration SharePoint. Elle n’a aucun effet sur les fichiers. |
| **4** | **Page 3 : Paramètres de protection** | Cochez uniquement **Appliquer le marquage de contenu** │ Ne cochez pas Contrôler l’accès (pas de chiffrement) → **Suivant** |
| **5** | **Sous-page : Marquage, filigrane** | Activez le bouton **Marquage du contenu** │ Cochez **Ajouter un filigrane** → texte : « TRANSMISSION EXTERNE » → taille : 40 → diagonal → couleur : Rouge. |
| **6** | **Sous-page : Marquage, en-tête** | Cochez **Ajouter un en-tête** → texte : « Axonix SA - Document transmis à titre confidentiel » → taille : 11 → couleur : Rouge → Centré. |
| **7** | **Sous-page : Marquage, pied de page** | Cochez **Ajouter un pied de page** → texte : « Usage restreint au destinataire désigné, nLPD art. 6 » → taille : 11 → couleur : Rouge → Centré. → **Suivant** |
| **8** | **Page 6 : Auto-labelling** | **Laissez le toggle désactivé.** L’étiquette 6 est appliquée manuellement par l’utilisateur (voir ci-dessous). → **Suivant** |
| **9** | **Page 7 : Groupes et sites** | Ne cochez rien. → **Suivant** |
| **10** | **Page 9 : Créer et terminer** | Cliquez sur **Créer une étiquette** │ Sélectionnez **Ne créez pas encore de stratégie** → **Terminé** │ L’étiquette sera incluse dans la politique de publication en section 2.5. |

Application de l’étiquette 6 : une décision manuelle de l’utilisateur

L’étiquette 6 n’est pas appliquée automatiquement. L’utilisateur RH, Finances ou Direction qui prépare un document pour l’extérieur l’applique lui-même dans Word, Excel ou PowerPoint (bouton Sensibilité), avant ou après le dépôt dans sa bibliothèque du site Transmission externe. Ce geste matérialise sa décision : il a vérifié le document et son destinataire, et se déclare autorisé à le transmettre. L’étiquette n’est pas un circuit d’approbation : si la Direction doit valider chaque transmission, cette validation se documente dans la procédure interne de l’entreprise. L’auto-labelling Purview, basé sur le contenu (AVS, IBAN), ne convient pas à cet usage, puisque c’est la décision de transmettre qui compte et non le contenu.

**ℹ️ Justification au remplacement d’une étiquette chiffrée :** la copie d’un document RH ou Finances porte encore l’étiquette 4 ou 5. L’étiquette 6 ayant une priorité inférieure (ordre 3), son application est un déclassement : Word affiche la fenêtre « Justification requise » (politique de publication, section 2.5). L’utilisateur choisit un motif, par exemple « Autre » avec une explication courte. Cette justification est enregistrée dans l’audit, mais elle ne remplace pas l’autorisation interne de transmettre le document.

> ✅ **VALIDÉ TERRAIN (Word pour le web) :** un membre de GRP-RH-Purview, non propriétaire du document, copie un fichier étiqueté 4 - RH-Confidentiel vers la bibliothèque RH du site Transmission externe, puis le passe en 6 - Transmission-Externe. La fenêtre « Justification requise » s’affiche dans tous les cas. **Avec le niveau Copropriétaire (25.11.2026)**, l’étiquette 6 remplace ensuite l’étiquette 4 : marquages de l’étiquette 6, document non chiffré. **Avec le niveau Éditeur (08.12.2026)**, Word refuse : « Vous n’êtes pas autorisé à appliquer l’étiquette sélectionnée à ce fichier », et l’étiquette 4 reste en place. D’où le choix du niveau Copropriétaire à l’étape 7. Non testé dans Word installé sur le poste.

**⚠️ Si l’utilisateur oublie l’étiquette :** deux cas se présentent. Si la copie a gardé l’étiquette 4 ou 5 du site d’origine, elle reste chiffrée et le destinataire externe ne peut pas l’ouvrir. Si le document n’avait pas d’étiquette, il part sans filigrane, en-tête ni pied de page. Dans les deux cas, la politique DLP-Protection-Transmission-Externe détecte encore les données sensibles grâce aux SIT et alerte l’administrateur, mais elle ne remplace pas l’étape de classification manuelle. Rappelez-la dans la procédure interne de transmission.

> ℹ️ **ALTERNATIVE NON UTILISÉE DANS CE GUIDE :** SharePoint permet de définir une étiquette par défaut sur une bibliothèque de documents (paramètres de la bibliothèque), appliquée automatiquement aux nouveaux fichiers sans étiquette. Ce guide ne l’utilise pas : l’application manuelle conserve le caractère volontaire de la décision de transmettre.

Marquer le site Transmission externe (facultatif)

Appliquer l’étiquette 6 au site lui-même sert de repère visuel dans le Centre d’administration SharePoint. L’étiquette n’ayant aucun paramètre de groupe ni de site, cette opération ne modifie ni le partage ni les permissions, et **ne se propage pas aux fichiers** du site. Elle apporte en revanche un garde-fou utile, décrit après le tableau.

**⚠️ Propagation pouvant atteindre 24 heures :** si l’étiquette n’apparaît pas dans le menu SharePoint Admin Center après 2 heures, vérifiez que la portée inclut bien Groupes et sites.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **SharePoint Admin Center** | https://demo-admin.sharepoint.com → Sites → Sites actifs → **Transmission externe** → onglet Paramètres → section Étiquette de confidentialité → sélectionnez **6 - Transmission-Externe** → **Enregistrer** |
| **✓** | La colonne Niveau de confidentialité de la liste Sites actifs affiche 6 - Transmission-Externe pour ce site. Les fichiers déposés ne reçoivent pas l’étiquette automatiquement. |

> ✅ **VALIDÉ TERRAIN (08.12.2026) : ALERTE EN CAS D’OUBLI DU DÉCLASSEMENT.** Une fois le site marqué, SharePoint compare l’étiquette de chaque fichier déposé à celle du site. Une copie restée en 4 - RH-Confidentiel dans le site Transmission externe a déclenché un e-mail au propriétaire du site : « Un fichier que [utilisateur] a récemment téléchargé ou modifié a une étiquette de confidentialité supérieure au niveau de votre site », avec le nom du fichier, son étiquette et celle du site. L’administrateur sait ainsi qu’une copie attend son déclassement en 6, ou qu’un document n’a rien à faire dans ce site. Ce contrôle ne bloque rien et ne modifie pas le fichier.

## 2.5 Publier les étiquettes

Créer les étiquettes ne suffit pas. Il faut les publier pour qu’elles apparaissent dans Word, Excel, Outlook, PowerPoint et SharePoint. Sans publication, les étiquettes sont invisibles pour les utilisateurs.

| **N°** | **Étape** | **Action** |
| --- | --- | --- |
| **1** | **Accès** | Purview → Protection des données → Stratégies → Stratégies de publication d’étiquettes → **+ Publier l’étiquette** |
| **2** | **Page 1 : Étiquettes à publier** | Cliquez sur Sélectionnez les étiquettes de confidentialité à publier → cochez les 7 étiquettes : **1 - Public, 2 - Interne, 6 - Transmission-Externe, 3a - Direction - Site, 3b - Direction - Documents, 4 - RH-Confidentiel, 5 - Finances-Confidentiel** → Ajouter → **Suivant** |
| **3** | **Page 2 : Unités d’administration** | Laissez sur **Répertoire complet** → **Suivant** (Unités d’administration = licence E5, hors périmètre POC.) |
| **4** | **Page 3 : Utilisateurs et groupes** | Laissez sur **Tous utilisateurs et groupes** → **Suivant** |
| **5** | **Page 4 : Paramètres de stratégie** | Cochez les 2 options obligatoires : (1) **Les utilisateurs doivent fournir une justification pour supprimer une étiquette ou abaisser son niveau de classification** │ (2) **Obliger les utilisateurs à appliquer une étiquette à leurs courriers et documents** │ Décochez : Demander aux utilisateurs d’appliquer une étiquette à leur contenu Power BI. → **Suivant** |
| **6** | **Page 5 : Documents** | Étiquette par défaut : **2 - Interne** → **Suivant** |
| **7** | **Page 6 : E-mails** | Étiquette par défaut : **2 - Interne** │ Cochez : **Obliger les utilisateurs à appliquer une étiquette à leurs e-mails** │ Cochez : **E-mail hérite de l’étiquette de priorité la plus élevée des pièces jointes** → Appliquer automatiquement l’étiquette. → **Suivant** |
| **8** | **Page 7 : Réunions** | Étiquette par défaut : Aucune (POC) │ Cochez : **Hériter de l’étiquette des fichiers partagés lors des réunions** → Appliquer automatiquement une étiquette de priorité supérieure. → **Suivant** |
| **9** | **Page 8 : Sites et groupes** | Étiquette par défaut : Aucune │ Laissez décoché : Obliger les utilisateurs à appliquer une étiquette à leurs groupes et aux sites. → **Suivant** |
| **10** | **Page 9 : Structure et Power BI** | Étiquette par défaut : Aucune. → **Suivant** |
| **11** | **Page 10 : Nom de la stratégie** | Nom : **Politique-Labels-demo** │ Description : optionnelle. → **Suivant** |
| **12** | **Page 11 : Examiner et finaliser** | Vérifiez le résumé : 7 étiquettes publiées, paramètres obligatoires actifs, étiquette par défaut documents et e-mails = 2 - Interne. Cliquez sur **Envoyer** |
| **⚠️** | **POINT DE VÉRIFICATION CRITIQUE :** après publication, le résumé peut afficher « Courrier Exchange : Tous comptes » dans la section Publier pour des utilisateurs et groupes. Il ne s’agit pas d’une restriction à Exchange uniquement, c’est la présentation de l’étendue de déploiement. Vérifiez immédiatement que les étiquettes apparaissent dans Word et SharePoint (délai de propagation jusqu’à 24 heures). Si après 24 heures les étiquettes sont absentes des applications Office, revenez à l’étape 4 et vérifiez la configuration Utilisateurs et groupes. |

## 2.6 Procédure de secours : Super User RMS (break-glass)

En cas d’urgence (départ conflictuel, perte d’accès aux groupes de sécurité, litige juridique ou corruption de la base des identités), l’administrateur doit pouvoir accéder au contenu chiffré sans passer par les autorisations standards des étiquettes. Le rôle Super User de RMS agit comme un passe-partout capable de lever le chiffrement de n’importe quel document du tenant, quelle que soit l’étiquette appliquée (3, 4 ou 5).

> ⚠️ **ATTENTION, PRÉCAUTIONS DE SÉCURITÉ (GOUVERNANCE) :** compte break-glass : utilisez un compte cloud-only (non synchronisé depuis l’AD local) pour éviter d’être bloqué par une panne d’Entra Connect. Protégez-le par une authentification MFA physique (FIDO2) et stockez les identifiants dans un coffre-fort physique. Toute activation du rôle Super User est enregistrée dans les journaux d’audit de Purview : la traçabilité est automatique. Désignez au minimum deux comptes Break-glass indépendants pour éviter le point de défaillance unique.

Procédure technique : activation via PowerShell

**Attention : ne fonctionne pas dans Cloud Shell. À exécuter sur un poste local, sous Windows PowerShell 5.1 uniquement. Prérequis : installer le module AIPService :**

```powershell
Install-Module -Name AIPService -Force
```

**Étape 1 : Se connecter au service de chiffrement :**

```powershell
Connect-AipService
```

*→ Connectez-vous avec votre compte administrateur global.*

**Étape 2 : Activer la fonctionnalité Super User (désactivée par défaut) :**

```powershell
Enable-AipServiceSuperUserFeature
```

**Étape 3 : Désigner le compte de secours :**

```powershell
Add-AipServiceSuperUser -EmailAddress admin-secours@demo.ch
```

**Étape 4 : Vérifier l’activation :**

```powershell
Get-AipServiceSuperUser
```

*→ Résultat attendu : le compte admin-secours@demo.ch apparaît dans la liste.*

**Étape 5 : Désactiver la fonctionnalité dès que l’urgence est résolue :**

```powershell
Disable-AipServiceSuperUserFeature
```

> ℹ️ **LIEN nLPD (art. 8) :** l’art. 8 nLPD impose des mesures techniques garantissant notamment la disponibilité des données. Chiffrer sans procédure de récupération expose l’organisation à une perte définitive d’accès à ses données en cas de corruption du tenant ou de départ d’un administrateur clé. La procédure Break-glass garantit que l’entreprise reste propriétaire et maîtresse de ses données dans les situations les plus critiques. **Toute utilisation du rôle Super User doit faire l’objet d’une trace dans le registre des incidents.**

## 2.7 Gérer le stock de documents existants

L’auto-labelling détecte les patterns techniques (AVS, IBAN) mais ne couvre pas les documents confidentiels sans données structurées : contrats commerciaux, rapports de direction, présentations stratégiques, correspondances juridiques. En entreprise, ces documents représentent souvent la majorité du stock sensible.

**Niveau 1 : étiquetage obligatoire (flux futur).** Déjà configuré.

Votre politique « Politique-Labels-demo » applique l’étiquette par défaut 2 - Interne aux nouveaux documents et e-mails, et oblige l’utilisateur à étiqueter tout document qui n’en porte pas. Le stock existant n’est pas couvert, mais tout document créé ou modifié après activation est maîtrisé immédiatement.

**Niveau 2 : Audit et campagne manuelle via Content Explorer**

Purview → Protection des données → Explorateurs → Explorateur de contenu. Affiche les contenus étiquetés et/ou détectés par les classifieurs Purview. Il permet d’analyser la couverture d’étiquetage et de cibler des campagnes de rattrapage. Pour identifier et piloter la dette de labellisation (fichiers sans étiquette de sensibilité), utilisez l’approche combinée décrite en section 7.5 : simulation d’auto-étiquetage, inventaires SharePoint/OneDrive et gouvernance par emplacement.

**⚠️ PRÉREQUIS : accès à Content Explorer bloqué par défaut.** Même un Global Admin ne peut pas voir le contenu de Content Explorer sans les deux rôles spécifiques ci-dessous. Sans ces rôles, un message « Autorisation requise » s’affiche et bloque tout accès. Ajoutez-les avant de continuer.

**Procédure : Ajouter les rôles Content Explorer :**

1. Purview → Paramètres (roue dentée en bas à gauche) → Rôles et étendues → Groupes de rôles.

2. Cherchez **Content Explorer List Viewer** (Afficheur de liste de l’Explorateur de contenus) → cliquez dessus → Modifier → Choisir des membres → ajoutez admin@demo.ch → **Enregistrer**. Ce rôle permet de voir la liste des fichiers et leur emplacement.

3. Revenez à la liste → cherchez **Content Explorer Content Viewer** (Visionneuse de contenu de l’Explorateur de contenus) → même procédure → ajoutez admin@demo.ch → **Enregistrer.** Ce rôle permet d’ouvrir et lire le contenu source de chaque fichier.

4. Attendez **15 à 30 minutes** avant de retourner dans Content Explorer : les rôles ne sont pas actifs immédiatement. Rafraîchissez la page après ce délai.

**ℹ️ INFO :** les deux rôles sont cumulatifs et indépendants : le premier donne accès à la liste, le second au contenu. Pour un auditeur externe qui doit vérifier les étiquettes sans voir le contenu des fichiers, assignez uniquement le premier rôle : c’est le principe du moindre privilège.

**Procédure d’audit recommandée :**

1. Purview → Protection des données → Explorateurs → Explorateur de contenu.

2. Filtrez par site SharePoint (Direction, RH, Finances) et repérez les fichiers détectés par les SIT qui ne portent pas d’étiquette. Les fichiers sans étiquette ni donnée sensible détectée n’apparaissent pas dans Content Explorer (voir la limitation décrite en section 5.3 et la démarche de la section 7.5).

3. Exportez la liste → transmettez au responsable de chaque département pour étiquetage manuel ciblé.

**⚠️ ATTENTION nLPD :** tout document contenant des données personnelles (nom + coordonnées + fonction) relève de la nLPD (art. 5 let. a), même sans AVS ni IBAN. Les contrats de prestation avec personnes physiques nominatives, les listes de clients, les correspondances juridiques entrent dans cette catégorie et doivent être étiquetés manuellement avec l’étiquette « 2 - Interne » au minimum. Si le document est à usage exclusif de la Direction, appliquez « 3b - Direction - Documents ».

**Niveau 3 : classifieurs entraînables (Trainable Classifiers), non utilisés dans ce guide**

> ℹ️ **LICENCE À VÉRIFIER :** la description de service Microsoft Purview rattache les classifieurs entraînables à Microsoft 365 E5 et à Microsoft Purview Suite, sans citer explicitement la déclinaison Purview Suite for Microsoft 365 Business Premium (qui n’y est pas non plus citée pour l’étiquetage automatique, pourtant utilisé dans ce guide). Dans le tenant de test, la page Classifieurs pouvant être formés affiche 114 classifieurs intégrés publiés et le bouton de création. Avant un usage en production, faites confirmer les droits par votre revendeur.

Microsoft propose des classifieurs entraînables capables de reconnaître des types de documents (contrats, factures, documents RH) sans pattern technique. Le modèle est entraîné sur 50 à 200 exemples de votre propre corpus documentaire. Une fois entraîné, il détecte et étiquette automatiquement les contrats de maintenance, les rapports de clôture, les évaluations, sans intervention humaine. C’est la solution industrielle pour les volumes importants (plusieurs milliers de documents).

**Approche recommandée pour une PME suisse**

| **Étape** | **Action** | **Délai estimé** |
| --- | --- | --- |
| Immédiat | Étiquetage obligatoire actif : flux futur maîtrisé | **✅ Fait** |
| Semaines 1-2 | Content Explorer → identifier les documents non étiquetés par site | 1 jour |
| Semaines 2-4 | Campagne manuelle ciblée par département sur le stock critique | 2-3 jours |
| Phase 2 | Classifieurs entraînables si volume > 5 000 documents (droits de licence à confirmer, voir ci-dessus) | 2 à 4 semaines |

**ℹ️ INFO :** pour le POC, concentrez-vous sur les sites Direction, RH et Finances. Un document mal placé dans SharePoint (ex : contrat commercial dans le site Finances) ne sera jamais auto-étiqueté correctement. Le bon emplacement SharePoint est le premier niveau de gouvernance documentaire. Le bon site avant la bonne étiquette.

---

[← Partie 1 : Introduction et concepts Purview](02-introduction-concepts.html) | [Partie 3 : Auto-labelling (étiquetage automatique) →](04-auto-labelling.html)
