---
title: "Annexes | Configuration Microsoft Purview 2026"
description: "Annexes du guide Microsoft Purview 2026 : glossaire, articles nLPD, SIT personnalisés suisses (AVS, données médicales), différences POC vs Production, RACI et escalade, levée d’anonymat IRM, gestion des comptes et rôles, registre des activités de traitement (art. 12 nLPD)."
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

# Annexes

## Annexe A : Glossaire Purview

| **Terme** | **Définition en langage simple** |
| --- | --- |
| Étiquette de sensibilité | Marqueur attaché à un document qui définit son niveau de confidentialité et les protections associées (chiffrement, filigrane, restrictions d’accès) |
| Auto-labelling service | Purview analyse automatiquement les fichiers SharePoint et OneDrive de manière asynchrone, selon les capacités du service et les emplacements configurés, et applique les étiquettes selon les règles configurées, sans qu’aucun utilisateur n’ouvre le fichier. Cette analyse n’est ni instantanée ni garantie exhaustive. |
| DLP | Data Loss Prevention : règles qui bloquent ou avertissent quand des données sensibles risquent de fuir en dehors du périmètre autorisé |
| Activity Explorer | Tableau de bord Purview qui affiche toutes les activités liées aux données sensibles : étiquettes appliquées, règles DLP déclenchées, accès Copilot |
| Content Explorer | Vue globale de tous les fichiers classifiés dans votre tenant ; permet de voir quels fichiers contiennent des AVS ou IBAN |
| DSPM for AI | Data Security Posture Management : surveillance spécifique des interactions avec Copilot M365, Copilot Studio et Azure AI Foundry |
| Mode simulation | Mode d’une politique DLP ou auto-labelling où les règles s’évaluent sans bloquer ni modifier quoi que ce soit. Pour tester avant d’activer |
| Conseil de stratégie | Message d’avertissement visible par l’utilisateur dans Word ou Outlook quand une règle DLP est déclenchée, sans bloquer |
| Purview RBAC | Système de rôles propre à Purview, distinct des rôles Entra ID. Donne accès aux différentes sections du portail Purview. |
| Compliance Management | Groupe de rôles Exchange Online qui contient le rôle Audit Logs, nécessaire pour activer l’audit via PowerShell. Organization Management le contient aussi, mais avec des droits Exchange beaucoup plus larges |
| nLPD art. 8 | Obligation légale suisse de mettre en place des mesures techniques et organisationnelles pour protéger les données personnelles |

## Annexe B : Articles nLPD et Purview

| **Article nLPD** | **Obligation** | **Fonctionnalité Purview qui y répond** |
| --- | --- | --- |
| Art. 6 al. 3 : Finalité | Données utilisées uniquement pour la finalité prévue | DLP + étiquettes contribuent à limiter l’utilisation non prévue |
| Art. 6 al. 2 : Proportionnalité | Pas plus de données que nécessaire | DLP complète les mécanismes de protection en auditant et restreignant certains usages Copilot (partage, exfiltration), sans en être le contrôle principal. Ordre de priorité : (1) permissions M365 : un utilisateur n’accède qu’à ce qu’il est autorisé à voir ; (2) chiffrement RMS : protection intrinsèque du document ; (3) DLP Copilot : complète en bloquant certaines actions. Un utilisateur autorisé par RMS peut toujours interroger le contenu via Copilot : la DLP réduit le risque résiduel mais ne le supprime pas |
| Art. 6 al. 4 : Destruction | Détruire ou anonymiser les données qui ne sont plus nécessaires | Politiques de rétention avec suppression automatique (section 8.1) |
| Art. 8 : Sécurité | Mesures techniques et organisationnelles appropriées au risque | Chiffrement + DLP + Audit contribuent aux mesures techniques, à compléter par des mesures organisationnelles |
| Art. 7 : Protection dès la conception et par défaut | Protection intégrée dès la conception | L’auto-labelling contribue à classifier et protéger automatiquement les fichiers correspondant aux règles configurées, après leur analyse asynchrone par le service |
| Art. 24 : Annonce au PFPDT | Annoncer dans les meilleurs délais une violation de la sécurité des données entraînant vraisemblablement un risque élevé | Audit logs = preuves et chronologie |
| Art. 5 let. c : Données sensibles | Notamment données sur la santé, la sphère intime, l’origine raciale ou ethnique, données biométriques, opinions religieuses ou politiques. Le numéro AVS n’est pas une donnée sensible au sens de cet article, mais il justifie une protection élevée | Étiquettes confidentielles + DLP sur les types sensibles suisses |
| Art. 62 : Devoir de discrétion | Divulgation intentionnelle de données personnelles secrètes apprises dans l’exercice d’une profession, punissable sur plainte | Pas de réponse technique directe : DSPM et les journaux d’audit aident à détecter et à tracer les accès aux données, y compris via Copilot |

Les mesures mises en place visent à réduire les usages non autorisés, dissuader les comportements à risque et assurer la traçabilité des accès. Aucune solution technique ne permet d’empêcher de manière absolue la reproduction visuelle d’une information par un utilisateur autorisé.

## Annexe C : SIT personnalisé AVS-Suisse

Le type d’information sensible (SIT) natif de Microsoft « Swiss Social Security Number AHV » valide le checksum EAN-13 en confiance élevée et exige des mots-clés de proximité. Dans un tenant PME suisse avec des documents en plusieurs langues, cette contrainte provoque des non-détections. Le SIT personnalisé AVS-Suisse utilise un regex direct sur le format suisse et des mots-clés dans les 4 langues nationales plus l’anglais, sans dépendance au checksum.

### C.1 : Regex et configuration du modèle

**Expression régulière (regex) :** `756\.\d{4}\.\d{4}\.\d{2}`

Ce regex détecte exactement le format suisse avec points obligatoires : 756.XXXX.XXXX.XX. Le préfixe 756 est le code pays suisse. Les points échappés (`\.`) forcent le séparateur point ; une séquence de chiffres collés comme 7561234567890 n’est pas détectée.

**Paramètres du modèle Purview :** Type de correspondance = Correspondance de chaîne | Niveau de confiance = Moyen | Nombre d’instances min = 1.

### C.2 : Mots-clés multilingues (4 langues nationales + anglais)

Ces mots-clés sont des éléments de soutien : ils augmentent le niveau de confiance de la détection quand ils apparaissent dans une fenêtre de 300 caractères autour du numéro détecté. Ils ne ralentissent pas l’analyse et n’affectent pas les performances des politiques DLP ou d’auto-labelling.

ℹ️ **Astuce copier-coller :** copiez les mots-clés d’une ligne du tableau ci-dessous dans un document Word vierge, puis faites Ctrl+H (Remplacer) : dans Rechercher saisissez « / » (espace-slash-espace), dans Remplacer par saisissez « ^p » (caret-p, qui représente un saut de paragraphe dans Word), puis cliquez sur Tout remplacer. Vous obtenez la liste prête à coller directement dans l’interface Purview, un mot-clé par ligne.

⚠️ Notepad++ : activez le mode Expression régulière et utilisez \\n dans le champ Remplacer par au lieu de Ctrl+Entrée.

| **Langue** | **Mots-clés (un par ligne dans Purview)** |
| --- | --- |
| **Français** | AVS / numéro AVS / No. AVS / N° AVS / assurance vieillesse / assurance sociale / numéro d’assurance |
| **Allemand** | AHV / AHV-Nummer / AHV-Nr / Altersvorsorge / Sozialversicherung / Versicherungsausweis / AHV-Ausweis |
| **Italien** | AVS / numero AVS / No. AVS / assicurazione vecchiaia / assicurazione sociale / numero d’assicurazione |
| **Romanche** | numer AVS / AVS / assicuranza da vegliadetgna / assicuranza sociala / document d’assicuranza / attest d’assicuranza |
| **Anglais** | AHV number / AVS number / Swiss social security / social security number CH / Swiss insurance number |

### C.3 : Procédure de création dans Purview

1. Purview → Protection des données → Classifieurs → Types d’informations sensibles → + Créer un type d’informations sensibles.

2. Nom : AVS-Suisse | Description : Détection du numéro AVS suisse format 756.XXXX.XXXX.XX, 4 langues nationales + anglais. → Suivant.

3. + Ajouter un modèle → Niveau de confiance : Moyen → + Ajouter un élément principal → Expression régulière → ID : regex-AVS-Suisse → collez le regex :

```text
756\.\d{4}\.\d{4}\.\d{2}
```

Sélectionnez Correspondance de chaîne (pas Correspondance de mot). Cliquez sur Terminé.

4. Dans le même modèle → + Ajouter des éléments de soutien → Liste de mots-clés → ID : recherche-AVS-Suisse → Groupe de mots-clés #1 (Ne respecte pas la casse) → saisissez un mot-clé par ligne en reprenant la liste du tableau C.2 ci-dessus pour toutes les langues. Cliquez sur Terminé.

5. Cliquez sur Suivant → testez avec un numéro de votre choix au format 756.XXXX.XXXX.XX → vérifiez que la correspondance est détectée → Suivant → Créer.

### C.4 : Remplacement dans les politiques existantes

Cette section concerne uniquement la migration d’anciennes politiques qui utilisaient encore le SIT natif Swiss Social Security Number AHV seul. Une fois le SIT AVS-Suisse créé, remplacez le SIT natif par AVS-Suisse dans les 3 emplacements suivants :

1. Auto-labelling Auto-Label-RH-Sensible → Règle-AVS-Suisse → remplacez le SIT natif par AVS-Suisse.

2. DLP DLP-Protection-nLPD-demo → règle Bloquer-AVS-Externe → condition Le contenu inclut → remplacez le SIT natif par AVS-Suisse.

3. DLP DLP-Protection-nLPD-demo → règle Avertir-Donnees-Sensibles-Interne → condition Le contenu inclut → remplacez le SIT natif par AVS-Suisse.

La règle Règle-Medical de l’auto-labelling n’est pas concernée : elle utilise le SIT Medical-RH-Suisse (section C.5). Ne supprimez pas non plus le SIT natif Swiss Social Security Number AHV des politiques Insider Risk Management et Endpoint DLP : il y complète volontairement AVS-Suisse.

**ℹ️ INFO :** après remplacement, relancez la simulation des politiques d’auto-labelling et vérifiez dans l’onglet Éléments correspondants que vos fichiers de test apparaissent. Le SIT personnalisé détecte tout numéro au format 756.XXXX.XXXX.XX indépendamment de la validité du checksum.

### C.5 : SIT personnalisé Medical-RH-Suisse

Le SIT natif Microsoft « All Medical Terms And Conditions » est trop large pour un contexte RH suisse : il détecte des termes médicaux génériques sans contexte nominatif, générant des faux positifs sur des documents qui ne contiennent pas de données personnelles de santé. Le SIT personnalisé Medical-RH-Suisse se limite aux termes directement liés aux arrêts maladie, incapacité de travail et certificats médicaux dans le contexte RH suisse, en 4 langues nationales.

#### C.5.1 : Mots-clés RH médicaux (4 langues nationales)

Ces mots-clés ciblent les documents RH contenant des informations médicales nominatives. Ils ne déclenchent pas sur des termes médicaux génériques ou scientifiques. Saisissez un mot-clé par ligne dans Purview.

ℹ️ **Astuce copier-coller :** copiez les mots-clés d’une ligne du tableau ci-dessous dans un document Word vierge, puis faites Ctrl+H (Remplacer) : dans Rechercher saisissez « / » (espace-slash-espace), dans Remplacer par saisissez « ^p » (caret-p, qui représente un saut de paragraphe dans Word), puis cliquez sur Tout remplacer. Vous obtenez la liste prête à coller directement dans l’interface Purview, un mot-clé par ligne.

⚠️ Notepad++ : activez le mode Expression régulière et utilisez \\n dans le champ Remplacer par au lieu de Ctrl+Entrée.

| **Langue** | **Mots-clés (un par ligne dans Purview)** |
| --- | --- |
| **Français** | arrêt maladie / certificat médical / incapacité de travail / congé maladie / aptitude au travail / inapte au travail / convalescence / accident de travail / maladie professionnelle |
| **Allemand** | Krankmeldung / ärztliches Zeugnis / Arbeitsunfähigkeit / Krankheitsfall / Arbeitsunfähigkeitszeugnis / Genesungsurlaub / Berufsunfall / Berufskrankheit / arbeitsunfähig |
| **Italien** | certificato medico / incapacità lavorativa / congedo malattia / idoneità al lavoro / inidoneità al lavoro / convalescenza / infortunio professionale / malattia professionale |
| **Anglais** | sick leave / medical certificate / incapacity to work / fit for work / unfit for work / occupational accident / occupational disease / sick note / medical leave |
| **Romanche** | annunzia da malsogna / certificat medical / incapacità da lavurar / congedi da malsogna / abilita da lavurar / nun abel da lavurar / convalescenza / accident da lavur / malsogna professiunala |

#### C.5.2 : Procédure de création dans Purview

1. Purview → Protection des données → Classifieurs → Types d’informations sensibles → **+ Créer un type d’informations sensibles**.

2. Nom : **Medical-RH-Suisse** | Description : Détection des données médicales RH (arrêts maladie, certificats, incapacité de travail), 4 langues nationales + anglais. | Suivant.

3. **+ Ajouter un modèle** → Niveau de confiance : **Moyen** → **+ Ajouter un élément principal** → **Liste de mots-clés** → ID : **medical-rh-suisse** → Groupe de mots-clés 1 (Ne respecte pas la casse) → saisissez un mot-clé par ligne en reprenant la liste du tableau C.5.1 ci-dessus pour toutes les langues → Cliquez sur Terminé.

4. Cliquez sur Suivant → testez avec un terme de la liste (ex : « arrêt maladie ») → vérifiez que la correspondance est détectée → Suivant → **Créer**.

5. Une fois créé, remplacez *All Medical Terms And Conditions* par **Medical-RH-Suisse** dans les emplacements suivants : Auto-labelling **Auto-Label-RH-Sensible** → Règle-Medical → Condition unique → remplacez *All Medical Terms And Conditions* par Medical-RH-Suisse.

Communication Compliance et IRM : les règles qui référencent Medical-RH-Suisse sont déjà correctement configurées si vous avez créé ce SIT avant de configurer ces sections. Si vous l’avez créé après, vérifiez que le SIT apparaît dans les conditions de chaque règle concernée.

## Annexe E : Différences entre POC et production

Ce guide est conçu pour un environnement POC / LAB avec Microsoft 365 Business Premium + Purview Suite. Avant tout déploiement en production, appliquez les ajustements suivants. Toute déviation non documentée constitue un risque d’audit nLPD.

| **Point** | **Configuration POC (ce guide)** | **Configuration Production obligatoire** |
| --- | --- | --- |
| **Admin dans étiquettes chiffrées** | admin@demo.ch ajouté aux autorisations des étiquettes 3b, 4 et 5 pour faciliter les tests | **Supprimer admin des autorisations. Accès via Super User RMS (section 2.6) uniquement, sur demande justifiée et tracée.** |
| **Politiques DLP en simulation** | Mode simulation recommandé 1 semaine | **Minimum 2 semaines de simulation avec revue métier (sponsor désigné) avant activation. Documenter les exceptions acceptées.** |
| **Endpoint DLP / Edge IA** | Auditer 1 à 2 semaines (Phase 1), puis bloquer | **Minimum 2 à 4 semaines audit-only. Désigner un sponsor métier. Documenter les usages légitimes à exclure avant blocage.** |
| **Power Platform DLP** | Blocage connecteurs sans procédure rollback | **Exporter tous les flux Power Automate avant activation. Définir point de restauration. Tester sur environnement de développement avant prod.** |
| Classifieurs entraînables (Trainable Classifiers) | Non utilisés. Visibles dans le portail du tenant de test ; droits de licence pour Purview Suite for Business Premium non confirmés par la description de service (section 2.7) | Privilégier les SIT personnalisés (Annexe C). Faire confirmer les droits par le revendeur avant tout usage. |
| Restriction du remplacement DLP par groupe (règle 1) | Remplacement avec justification ouvert à tous les utilisateurs, sur les quatre emplacements (Exchange, SharePoint, OneDrive, Teams). Pour les fichiers du site RH, les permissions SharePoint limitent en pratique le remplacement à RH et Direction ; pour Exchange, OneDrive et Teams, tout utilisateur bloqué peut l’utiliser. Lors de la rédaction, la condition « L’expéditeur est membre de » n’était pas disponible en Business Premium. Règle d’usage : le site Transmission externe pour les envois prévus, le remplacement pour les cas ponctuels (section 4.2). | **Vérifier que les permissions SharePoint RH sont strictement limitées à RH + Direction (principe du moindre privilège Partie 11). Si évolution vers M365 E3/E5 : créer groupe DLP-Exceptions et utiliser la condition « L’expéditeur est membre de » pour une architecture à deux règles (1 : blocage strict pour tous ; 1b : remplacement pour le groupe autorisé).** |

## Annexe F : RUN & Responsabilités (PME suisse)

**Responsabilité nominative (bonne pratique de gouvernance)**

Pour assurer une responsabilité opérationnelle claire, il est recommandé d’associer chaque rôle de cette annexe (**Admin IT**, **Direction**, **Juridique/DPO**) à une personne physique identifiée (Nom/Prénom). Si l’organisation tient un registre des activités de traitement (art. 12 nLPD, voir l’exemption des PME en Annexe I), les responsables opérationnels peuvent y être documentés. Cette formalisation constitue une bonne pratique de gouvernance, indépendamment de l’obligation légale de tenir un registre.

Sans organisation associée aux mesures techniques, Purview devient une boîte noire que personne ne surveille. Cette annexe définit le minimum opérationnel requis pour une PME suisse sous nLPD. En cas de contrôle, le PFPDT peut demander comment les mesures de sécurité sont effectivement appliquées (art. 8 nLPD) : un RACI tenu à jour permet de le démontrer.

### F.1 : RACI Purview PME

| **Tâche** | **Responsable** | **Fréquence** | **Action si problème** |
| --- | --- | --- | --- |
| Vérifier Activity Explorer : alertes DLP non traitées | Admin IT (personne nommée) | Hebdomadaire | Traiter dans les 48 heures, escalade Direction si violation nLPD |
| Vérifier Content Explorer : documents non étiquetés | Admin IT | Mensuel | Campagne d’étiquetage manuel (section 2.7) |
| Vérifier simulation auto-labelling : dérives détectées | Admin IT | Mensuel | Corriger la règle concernée dans Purview |
| Auditer les accès Super User RMS : utilisation Break-glass | Direction + Admin IT | Chaque activation | Tracer dans le registre interne des incidents |
| Revoir configuration après changement (nouveau site SP, agent Copilot, flux PP) | Admin IT + responsable concerné | Systématique | Vérifier impact sur auto-labelling et DLP (section 7.3) |

### F.2 : Escalade et incidents nLPD

**Annonce au PFPDT :** dans les meilleurs délais lorsque l’analyse conclut que la violation de la sécurité des données entraîne vraisemblablement un risque élevé pour la personnalité ou les droits fondamentaux des personnes concernées (art. 24 al. 1 nLPD). Toute violation n’entraîne donc pas automatiquement une annonce.

**Déclencheur interne :** toute alerte DLP de gravité élevée non résolue dans les 48 heures déclenche une analyse d’incident. Ce délai est une règle interne d’escalade, pas un délai légal d’annonce.

**Chaîne d’escalade :** Alerte Purview → Admin IT (48 heures) → Direction (si violation confirmée) → Conseil juridique (évaluation du risque élevé) → PFPDT (dans les meilleurs délais si l’annonce est requise, art. 24 al. 1 nLPD).

**ℹ️ INFO :** si l’organisation tient un registre des activités de traitement (art. 12 nLPD, voir Annexe I pour l’exemption des PME), intégrez-y ce tableau RACI. Nommez une personne physique responsable pour chaque ligne. « Admin IT » seul ne suffit pas en audit PFPDT.

## Annexe G : Procédure de levée d’anonymat IRM (règle de gouvernance interne)

L’Insider Risk Management de Purview anonymise les utilisateurs par défaut dans les alertes et rapports. La levée d’anonymat (identification de l’utilisateur concerné) est une action irréversible qui doit être encadrée par un processus écrit. Ce processus n’est pas imposé par la loi, mais il aide à démontrer la proportionnalité du dispositif (voir le cadre de la section 8.2). Ce document constitue la procédure interne de l’organisation fictive Axonix SA.

Prérequis : information préalable des employés (art. 19 nLPD)

Avant toute activation des stratégies IRM, les employés concernés doivent être informés de l’existence du système de détection, de sa finalité (prévention des fuites de données), des types de signaux collectés, et des droits d’accès à leurs propres données. Cette information figure de préférence dans le règlement du personnel ou la charte informatique, signée par chaque employé. Cette information est nécessaire mais ne suffit pas (voir section 8.2).

Processus de traitement d’une alerte IRM

| **Étape** | **Action** | **Responsable** | **Trace requise** |
| --- | --- | --- | --- |
| **1** | Détection automatique : Purview génère une alerte anonymisée | Automatique (Purview) | Alerte enregistrée dans Activity Explorer |
| **2** | Analyse anonymisée : Admin IT ou Responsable Sécurité évalue la gravité sans lever l’anonymat | Admin IT / Resp. Sécurité | Note d’analyse datée et signée |
| **3** | Qualification : l’alerte est-elle un faux positif ? un incident mineur ? un incident grave ? | Admin IT + Direction | Décision documentée avec justification |
| **4** | Décision de levée d’anonymat : uniquement si l’incident est qualifié grave et que la levée est **réellement nécessaire** pour l’investigation | Direction + Conseil juridique | Autorisation écrite signée Direction + date |
| **5** | Levée d’anonymat dans Purview : Gestion des risques internes → Alertes → sélectionner l’alerte → action Afficher l’identité | Admin IRM (rôle Insider Risk Management Investigators, voir section 8.2) | Action enregistrée automatiquement dans le journal d’audit Purview |
| **6** | Clôture : archivage du dossier complet (alerte, analyse, décision, levée d’anonymat si effectuée) | Admin IT + Direction | Dossier archivé pendant une durée définie et documentée (par exemple 5 ans), proportionnée à sa finalité, puis détruit (art. 6 al. 4 nLPD) |

Principe fondamental

**La levée d’anonymat est l’exception, pas la règle.** La grande majorité des alertes IRM doit pouvoir être qualifiée et clôturée sans levée d’anonymat : faux positif, formation utilisateur, correction technique. La levée d’anonymat n’est justifiée que si (a) l’incident est confirmé grave, (b) l’identification est indispensable à l’investigation, et (c) une décision écrite de la Direction est obtenue préalablement. La validation écrite préalable n’est pas une séquence imposée par l’art. 26 OLT 3, mais une règle interne recommandée : une levée d’anonymat non encadrée affaiblit la démonstration de proportionnalité et peut porter atteinte à la personnalité du collaborateur (art. 328 et 328b CO).

## Annexe H : Gestion des comptes et rôles Purview

Un auditeur PFPDT attend : (1) séparation des rôles critiques, (2) traçabilité des actions sensibles, (3) accès limité par fonction, (4) absence de compte fourre-tout. Ce modèle répond à l’art. 8 nLPD et à l’art. 26 OLT 3 avec 4 comptes couvrant 100 % des besoins Purview.

### Compte 1 : Admin IT Purview (exploitation quotidienne)

Compte : **admin-it@demo.ch** | État : Actif | MFA : Obligatoire | Licence : Business Premium + Purview Suite.

**Rôles Entra ID :** Administrateur de mise en conformité, Administrateur de la sécurité, Administrateur IA (si DSPM/Copilot).

**Rôles Purview RBAC :** Compliance Administrator, Data Security AI Admins, Data Security Viewers, eDiscovery Manager (Gestionnaire + Administrateur), Communication Compliance Admin, Insider Risk Management Analysts.

**Exchange Online :** Compliance Management (rôle Audit Logs, moindre privilège). **❌ Pas de Super User RMS. ❌ Pas de Global Admin (sauf POC).**

### Compte 2 : Break-glass Chiffrement RMS (urgence uniquement)

Compte : **rms-breakglass@demo.ch** | Type : cloud-only, non nominatif | État : **❌ Désactivé sauf incident** | MFA : FIDO2 ou TOTP offline | Licence : aucune.

**Rôle unique :** Super User RMS (via PowerShell uniquement). **❌ Aucun rôle Entra ID administratif. ❌ Aucun rôle Purview. ❌ Aucun accès SharePoint.**

Activation temporaire uniquement, désactivation immédiate après usage. Chaque activation est tracée dans les journaux d’audit Entra ID (Journaux d’audit → Gestion des utilisateurs).

### Compte 3 : Audit / Lecture conformité (optionnel)

Compte : **audit-purview@demo.ch** | État : Actif | MFA : Obligatoire | Licence : Business Premium + Purview Suite.

**Rôles Purview RBAC :** Data Security Viewers, Content Explorer List Viewer.

⚠️ Ne pas attribuer **Content Explorer Content Viewer** : son absence permet l’audit sans accès au contenu des fichiers (proportionnalité nLPD art. 6).

### Compte 4 : Direction / Responsable traitement (lecture exécutive)

Compte : membre de **GRP-Direction-Purview** | État : Actif | MFA : Obligatoire | Licence : Business Premium + Purview Suite.

**Rôle unique :** Data Security Viewers. **❌ Pas d’administration. ❌ Pas d’accès au contenu dans Content Explorer.** Séparation des tâches (mesure organisationnelle, art. 8 nLPD) : le responsable supervise sans opérer.

### Transition depuis admin@demo.ch : procédure de désactivation sécurisée

Le compte admin@demo.ch utilisé pendant le POC cumule tous les rôles. Ce modèle est acceptable en phase de test mais doit être séparé avant mise en production.

**Étape 1 : Créer et valider admin-it@demo.ch :** attribuer tous les rôles du tableau Compte 1. Tester intégralement toutes les configurations Purview avec ce nouveau compte avant de continuer.

**Étape 2 : Transférer la licence et retirer les rôles Purview :** désattribuer la licence Business Premium + Purview Suite de admin@demo.ch et l’attribuer à admin-it@demo.ch. **⚠️ Important :** les rôles Purview survivent à la désactivation du compte : retirez manuellement les rôles Purview de admin@demo.ch après le transfert.

**Étape 3 : Bloquer la connexion (ne pas supprimer) :** Entra ID → Utilisateurs → admin@demo.ch → Modifier → **Bloquer la connexion** → Enregistrer. Le compte reste présent avec Global Admin conservé comme break-glass de dernier recours. En cas d’urgence absolue : réactiver temporairement → effectuer l’action → désactiver immédiatement. Chaque réactivation est tracée automatiquement dans les journaux d’audit Entra ID.

### Synthèse : lecture d’un auditeur PFPDT par compte

**admin-it@demo.ch :** configuré ✔ | voit contenu ✔ (si assigné) | casse chiffrement ❌ → « Compte clairement identifié comme opérateur technique. OK. »

**rms-breakglass@demo.ch :** configuré ❌ | voit contenu ✔ (exception) | casse chiffrement ✔ → « Séparation des tâches respectée. Usage exceptionnel et traçable. »

**audit-purview@demo.ch :** configuré ❌ | voit contenu ❌ | casse chiffrement ❌ → « Audit sans sur-accès aux données. Très bien. »

**direction-purview@demo.ch :** configuré ❌ | voit contenu ❌ | casse chiffrement ❌ → « Responsable supervise sans opérer. Séparation des tâches respectée. »

**admin@demo.ch (après transition) :** connexion bloquée ❌ | Global Admin conservé ✔ | break-glass de dernier recours uniquement → « Compte historique sécurisé. Traçabilité garantie. Acceptable en petite structure. »

## Annexe I : Modèle de registre des activités de traitement (art. 12 nLPD)

L’art. 12 nLPD impose en principe aux responsables du traitement de tenir un registre des activités de traitement. L’art. 12 al. 5 nLPD et l’art. 24 OPDo prévoient toutefois une exemption pour les entreprises qui emploient moins de 250 collaborateurs au 1er janvier d’une année, sauf si elles traitent des données sensibles à grande échelle ou effectuent un profilage à risque élevé. Dans ce cas, le registre n’est obligatoire que pour les traitements concernés.

Pour une PME exemptée, le registre reste un outil de gouvernance **fortement recommandé** : il structure la réflexion sur les finalités et les durées de conservation, et facilite le respect du devoir d’informer (art. 19 nLPD) et la réponse aux demandes d’accès. Vérifiez votre situation avant de le présenter comme une obligation légale. Le modèle ci-dessous est minimal et adapté à une PME suisse utilisant Microsoft 365 avec Purview.

### I.0 : Vérifier la localisation des données du tenant

Les champs « Destinataires » et « Transfert hors Suisse » ci-dessous dépendent de la localisation réelle des données de votre tenant, qui varie selon le tenant et les services souscrits. Ne la supposez pas : vérifiez-la dans le Centre d’administration Microsoft 365, rubrique Paramètres de l’organisation, onglet Profil de l’organisation, élément Data location (libellés de l’interface anglaise : Settings → Org settings → Organization profile → Data location). Documentez le résultat, puis complétez les champs concernés. La localisation des données au repos ne décrit pas tous les flux : documentez aussi les accès possibles depuis l’étranger (support Microsoft, sous-traitants ultérieurs) selon les engagements contractuels applicables.

### I.1 : Informations générales de l’organisation

| **Champ** | **À compléter par l’organisation** |
| --- | --- |
| **Raison sociale** | [Nom de la société] |
| **Responsable du traitement (art. 5 let. j nLPD)** | [Nom, Prénom, Fonction] |
| **DPO / Conseiller en protection des données** | [Nom, Prénom ou Externe / Pas de DPO désigné] |
| **Date de dernière mise à jour** | [JJ/MM/AAAA] |

### I.2 : Activités de traitement (une ligne par activité)

Activité 1 : Gestion des ressources humaines et de la paie

| **Champ** | **Valeur : Axonix SA** |
| --- | --- |
| **Désignation de l’activité** | Gestion des ressources humaines et de la paie |
| **Finalité du traitement (art. 6 nLPD)** | Administrer les contrats de travail, calculer et verser les salaires, gérer les absences, les congés et les évaluations. |
| **Personnes concernées** | Employés actifs et anciens employés. |
| **Catégories de données traitées** | Numéro AVS, coordonnées personnelles, salaire, évaluations, données médicales (certificats médicaux, arrêts maladie), données bancaires (IBAN). |
| **Destinataires des données** | Service RH interne, fiduciaire / comptabilité externe, caisse AVS, assureur accident LAA, assureur maladie collective, Microsoft (sous-traitant, infrastructure M365, localisation des données selon la vérification I.0). |
| **Transfert hors Suisse (art. 16 nLPD)** | À compléter selon la vérification I.0. Si les données sont hébergées dans un État de l’UE ou de l’EEE, ces États figurent sur la liste des États assurant un niveau de protection adéquat (annexe 1 OPDo). Documenter également les accès possibles depuis d’autres pays et les garanties contractuelles Microsoft (DPA). |
| **Durée de conservation** | À définir par catégorie de document, sans durée unique pour tout le dossier. Exemples : pièces comptables salariales 10 ans à compter de la fin de l’exercice (art. 958f CO), créances de salaire prescrites par 5 ans (art. 128 ch. 3 CO), droit au certificat de travail prescrit par 10 ans après la fin des rapports de travail (art. 127 CO), dossiers de candidature non retenue supprimés rapidement. POC : politique Retention-RH-10ans, comptée à partir de la dernière modification du fichier. Les fichiers supprimés avant l’échéance restent conservés dans la bibliothèque de conservation du site jusqu’au terme (voir les limites en section 8.1). |
| **Base légale (art. 31 nLPD)** | Exécution du contrat de travail (art. 31 al. 2 let. a nLPD). Art. 328b CO : l’employeur ne peut traiter des données concernant le travailleur que dans la mesure où elles portent sur ses aptitudes à remplir son emploi ou sont nécessaires à l’exécution du contrat de travail. Pour les données de santé (données sensibles) : limiter le traitement à ce qui est nécessaire à la gestion du contrat, par exemple la durée d’une incapacité de travail figurant sur un certificat médical, sans conserver de détails médicaux superflus. |
| **Mesures de sécurité (art. 8 nLPD)** | Étiquette 4 - RH-Confidentiel (chiffrement AES-256, Azure RMS). Accès restreint : GRP-RH-Purview + GRP-Direction-Purview. Politique DLP-Protection-nLPD-demo (blocage partage externe AVS/IBAN). Rétention automatique 10 ans. MFA administrateurs actif. |

Activité 2 : Comptabilité et gestion financière

| **Champ** | **Valeur : Axonix SA** |
| --- | --- |
| **Désignation de l’activité** | Comptabilité générale, gestion des paiements fournisseurs et des encaissements clients. |
| **Finalité du traitement (art. 6 nLPD)** | Tenir la comptabilité légale, établir les états financiers, gérer les flux de trésorerie et satisfaire aux obligations fiscales. |
| **Personnes concernées** | Fournisseurs, clients (contacts de facturation), employés (notes de frais). |
| **Catégories de données traitées** | IBAN, coordonnées de facturation, montants des transactions, références de contrats. |
| **Destinataires des données** | Fiduciaire externe, banque, Administration fédérale des contributions (AFC), administrations fiscales cantonales, Microsoft Corporation (sous-traitant). |
| **Transfert hors Suisse (art. 16 nLPD)** | À compléter selon la vérification I.0. Si les données sont hébergées dans un État de l’UE ou de l’EEE, ces États figurent sur la liste des États assurant un niveau de protection adéquat (annexe 1 OPDo). Documenter également les accès possibles depuis d’autres pays et les garanties contractuelles Microsoft (DPA). |
| **Durée de conservation** | 10 ans à compter de la fin de l’exercice (art. 958f CO, délai légal comptable). POC : politique Retention-Finances-10ans, comptée à partir de la dernière modification du fichier, ce qui peut différer de la fin de l’exercice (voir section 8.1). |
| **Base légale (art. 31 nLPD)** | Obligation légale (art. 957 ss CO, droit comptable suisse). |
| **Mesures de sécurité (art. 8 nLPD)** | Étiquette 5 - Finances-Confidentiel (chiffrement AES-256, Azure RMS). Accès restreint : GRP-Finances-Purview + GRP-Direction-Purview. Règle DLP Bloquer-IBAN-Externe (blocage strict sans remplacement possible). Rétention automatique 10 ans. |

Activité 3 : Gestion de la relation client

| **Champ** | **Valeur : Axonix SA** |
| --- | --- |
| **Désignation de l’activité** | Gestion des contrats clients, suivi commercial et facturation. |
| **Finalité du traitement (art. 6 nLPD)** | Exécuter les contrats de prestation, assurer le suivi commercial, établir la facturation et répondre aux demandes clients. |
| **Personnes concernées** | Contacts clients (personnes physiques, contexte B2B principalement). |
| **Catégories de données traitées** | Nom, prénom, coordonnées professionnelles (email, téléphone, adresse), historique des commandes et contrats. |
| **Destinataires des données** | Aucun destinataire externe sauf instruction explicite du client ou obligation légale. Microsoft Corporation (sous-traitant). |
| **Transfert hors Suisse (art. 16 nLPD)** | À compléter selon la vérification I.0. Si les données sont hébergées dans un État de l’UE ou de l’EEE, ces États figurent sur la liste des États assurant un niveau de protection adéquat (annexe 1 OPDo). Documenter également les accès possibles depuis d’autres pays et les garanties contractuelles Microsoft (DPA). |
| **Durée de conservation** | Durée du contrat + 10 ans : prescription générale des créances (art. 127 CO) et conservation des pièces comptables comme les factures (art. 958f CO). Certaines créances se prescrivent par 5 ans (art. 128 CO : redevances périodiques, travail des artisans, ventes au détail, soins médicaux, services d’avocats et de notaires) : adaptez si l’activité en relève. Ne conservez au-delà du contrat que ce qui est nécessaire à ces fins (art. 6 al. 4 nLPD). |
| **Base légale (art. 31 nLPD)** | Exécution du contrat (art. 31 al. 2 let. a nLPD). |
| **Mesures de sécurité (art. 8 nLPD)** | Étiquette 2 - Interne. Accès restreint par site SharePoint (permissions spécifiques). Politique DLP-Protection-nLPD-demo (surveillance partages externes). |

Activité 4 : Surveillance IT et journaux d’audit (Purview / IRM)

| **Champ** | **Valeur : Axonix SA** |
| --- | --- |
| **Désignation de l’activité** | Surveillance des comportements à risque, traçabilité des accès aux données sensibles, constitution de preuves en cas d’incident nLPD. |
| **Finalité du traitement (art. 6 nLPD)** | Détecter les tentatives d’exfiltration de données, surveiller les violations des politiques de sécurité et constituer des traces utiles à l’analyse des incidents et, le cas échéant, à l’évaluation de l’obligation d’annonce prévue à l’art. 24 nLPD. Lorsque les conditions de l’art. 4 OPDo sont réunies (traitement automatisé de données sensibles à grande échelle ou profilage à risque élevé, mesures préventives insuffisantes), la journalisation devient une obligation légale : les journaux sont conservés au moins un an, séparément du système dans lequel les données personnelles sont traitées (art. 4 al. 5 OPDo). Cette séparation est à vérifier lors de l’analyse de production, l’audit Microsoft 365 étant hébergé dans le même tenant que les données. Ces traitements ne sont pas utilisés à des fins de surveillance systématique du rendement ou du comportement individuel. |
| **Personnes concernées** | Périmètre différent selon le dispositif (principe de proportionnalité, art. 6 al. 2 nLPD). Insider Risk Management : membres des groupes GRP-RH-Purview, GRP-Finances-Purview et GRP-Direction-Purview uniquement. Politiques DLP Microsoft 365 : l’ensemble des utilisateurs du tenant (15 comptes dans le POC). Communication Compliance : l’ensemble des utilisateurs dans le POC, périmètre à réduire en production (section 8.4). Journaux d’audit Microsoft 365 : l’ensemble du tenant. |
| **Catégories de données traitées** | Journaux d’accès aux fichiers, alertes DLP (déclenchements de règles), comportements d’exfiltration détectés (téléchargements massifs, partages externes), interactions Copilot M365 avec des données sensibles. |
| **Destinataires des données** | Administrateur IT Purview uniquement. Identités anonymisées par défaut dans l’IRM, levée d’anonymat encadrée (voir Annexe G). |
| **Transfert hors Suisse (art. 16 nLPD)** | À compléter selon la vérification I.0. Si les données sont hébergées dans un État de l’UE ou de l’EEE, ces États figurent sur la liste des États assurant un niveau de protection adéquat (annexe 1 OPDo). Documenter également les accès possibles depuis d’autres pays et les garanties contractuelles Microsoft (DPA). |
| **Durée de conservation** | Journaux d’audit : 1 an par défaut pour Entra ID, Exchange, OneDrive et SharePoint, 180 jours pour les autres activités (Audit Premium), sauf politique de rétention d’audit. Suppression automatique à échéance par Microsoft. Durée de conservation des alertes et dossiers IRM à définir et documenter. |
| **Base légale (art. 31 nLPD)** | Intérêt prépondérant de l’entreprise à la sécurité des données (art. 31 al. 1 nLPD). Information préalable des employés (art. 19 nLPD). Conditions de l’art. 26 OLT 3 : voir le cadre de la section 8.2 (but de sécurité, périmètre limité, anonymisation par défaut, participation des travailleurs, Annexe G). |
| **Mesures de sécurité (art. 8 nLPD)** | Stratégies IRM-Fuites-Données-PME et IRM-Violations-Sécurité (section 8.2). Anonymisation activée par défaut. Procédure de levée d’anonymat documentée (Annexe G). Accès aux alertes limité au rôle Insider Risk Management Analysts. |

Activité 5 : Transmission externe de documents

| **Champ** | **Valeur : Axonix SA** |
| --- | --- |
| **Désignation de l’activité** | Transmission de documents à des partenaires externes autorisés via le site SharePoint Transmission externe. |
| **Finalité du traitement (art. 6 nLPD)** | Permettre le partage ponctuel et contrôlé de documents avec des destinataires externes dans le cadre d’une relation contractuelle ou d’une obligation légale. |
| **Personnes concernées** | Selon le document : employés, anciens employés, clients, contacts professionnels, fournisseurs ou autres personnes physiques dont les données figurent dans le fichier transmis. |
| **Catégories de données traitées** | Variable selon le document transmis. Peut inclure des données personnelles (contrats, avenants, correspondances RH) ou des données financières. |
| **Destinataires des données** | Partenaires externes identifiés au cas par cas (avocats, experts, clients, fournisseurs). Microsoft Corporation (sous-traitant). |
| **Transfert hors Suisse (art. 16 nLPD)** | Possible selon l’identité du destinataire externe, à vérifier au cas par cas. Infrastructure Microsoft : selon la vérification I.0. |
| **Durée de conservation** | Rétention configurée de 2 jours sur le site Transmission externe (politique Retention-TransmissionExterne-2jours, suppression différée par SharePoint, voir section 8.1). Original conservé dans le site source, selon la politique de rétention applicable et les durées documentaires retenues par l’organisation (activités 1 et 2). |
| **Base légale (art. 31 nLPD)** | À déterminer selon les personnes concernées, la nature des données et la finalité de la transmission. L’art. 31 al. 2 let. a nLPD peut être invoqué lorsque les données concernent le cocontractant et que le traitement est directement lié à la conclusion ou à l’exécution du contrat. Une transmission imposée par la loi (fiduciaire pour les assurances sociales, autorité fiscale) repose sur l’obligation légale correspondante. Les autres situations s’examinent au regard du motif justificatif applicable (art. 31 al. 1 nLPD), le consentement n’étant invoqué que subsidiairement. |
| **Mesures de sécurité (art. 8 nLPD)** | Étiquette 6 - Transmission-Externe (marquages visuels, impression autorisée pour le destinataire). Politique DLP-Protection-Transmission-Externe (détection des données sensibles partagées, alerte admin). Application manuelle de l’étiquette 6 par l’utilisateur, qui matérialise la décision de transmettre. Permissions propres à chaque bibliothèque. Rétention de 2 jours avec suppression différée, complétée par la suppression manuelle de la copie dès la réception confirmée. Journal d’audit Microsoft 365 pour la traçabilité de tous les partages. |

**Note pratique :** ce registre doit être tenu à jour à chaque modification significative des traitements (nouvel outil, nouveau prestataire, nouvelle catégorie de données). Il n’existe pas de formulaire officiel PFPDT ; ce modèle est conforme aux exigences minimales de l’art. 12 nLPD. Conservez-le dans un emplacement contrôlé (ex. : site SharePoint Direction, accès restreint à Direction + DPO).

## Annexe J : Matrice de comportement par scénario

Ce tableau résume le résultat attendu de la configuration du guide pour des documents types du jeu de démonstration Axonix. Il montre comment les mécanismes se combinent : SIT, auto-étiquetage, chiffrement, DLP et rétention. ✅ = validé sur le terrain ; les autres lignes décrivent le comportement attendu de la configuration.

| **Document** | **Site** | **SIT détectés** | **Étiquette finale** | **Qui peut ouvrir** | **Envoi ou partage externe** | **Rétention** |
| --- | --- | --- | --- | --- | --- | --- |
| 11 Contrat de travail | RH | AVS-Suisse | 4 (automatique) | RH, Direction, admin | Bloqué, remplacement avec justification possible ; un e-mail chiffré par l’étiquette 4 reste illisible pour un externe (validé sur le terrain) | Retention-RH-10ans |
| 14 Registre du personnel | RH | AVS-Suisse, IBAN | 4 (stratégie RH seule, cloisonnement) | RH, Direction, admin | Bloqué sans remplacement (IBAN) | Retention-RH-10ans |
| 17 Grand livre | Finances | IBAN | 5 (automatique) | Finances, Direction, admin | Bloqué sans remplacement (IBAN) | Retention-Finances-10ans |
| 08 CR Comité de direction | Direction | Aucun | 3b (manuelle) | Direction, admin | Pas de règle SIT ; document chiffré, illisible pour un externe | Aucune politique dédiée |
| 03 Règlement intérieur | Communication | Aucun | 1 ou 2 (manuelle) | Selon les permissions du site | Pas de blocage DLP | Aucune politique dédiée |
| Copie du 11 pour un fiduciaire ✅ | Transmission externe (bibliothèque RH) | AVS-Suisse | 6 (manuelle, déclassement avec justification, niveau Copropriétaire requis) | Destinataire du lien nominatif | Partage autorisé, alerte DLP sans blocage | Retention-TransmissionExterne-2jours (suppression différée) |
| Document AVS déposé par erreur | Intranet | AVS-Suisse | 4 (filet de sécurité de la stratégie RH) | RH, Direction, admin | Bloqué, remplacement possible ; le chiffrement de l’étiquette 4 reste, le document est illisible pour un externe | Aucune politique dédiée |
| Document étiqueté 3b contenant un numéro AVS | Site Direction | AVS-Suisse | 3b conservée (site exclu de la stratégie RH, étiquette manuelle jamais remplacée) | Direction, admin | Bloqué, remplacement possible ; le chiffrement de l’étiquette 3b reste | Aucune politique dédiée |
| Document étiqueté 3b contenant un numéro AVS | OneDrive d’un directeur | AVS-Suisse | 3b conservée (étiquette manuelle jamais remplacée, « Tous les emplacements » décoché) | Direction, admin | Bloqué, remplacement possible ; le chiffrement de l’étiquette 3b reste | Aucune politique dédiée |
| E-mail étiqueté 3b par un directeur, contenant un numéro AVS | Outlook | AVS-Suisse | 3b conservée (même raison) | Direction, admin | Bloqué, remplacement possible ; le message reste chiffré | Non traitée dans ce tableau |
| Document avec IBAN seul | Intranet | IBAN | Aucune (stratégie IBAN limitée au site Finances) | Tous les employés (risque résiduel assumé) | Bloqué sans remplacement | Aucune politique dédiée |
| Numéro AVS collé dans ChatGPT ✅ | Poste Windows (Edge) | AVS-Suisse | Sans objet | Sans objet | Collage bloqué par l’Endpoint DLP | Sans objet |
| E-mail externe contenant un numéro AVS ✅ | Outlook | AVS-Suisse | 4 (automatique, Outlook et stratégie RH sur Exchange) | RH, Direction, admin | Message chiffré, illisible pour le destinataire externe ; le remplacement DLP ne lève pas le chiffrement | Non traitée dans ce tableau |
| Fichier étiqueté 4 ou contenant un numéro AVS, chargé vers un site d’IA ✅ | Poste Windows (Edge) | AVS-Suisse ou étiquette 4 | Sans objet | Sans objet | Chargement bloqué par l’Endpoint DLP | Sans objet |

## Annexe K : Soutien au travail de documentation

Ce document est mis à disposition gratuitement.

Il est le fruit de plusieurs semaines de travail, incluant :

- des tests techniques terrain sur Microsoft 365 / Purview ;

- une validation méthodologique orientée PME ;

- une relecture avec prise en compte des exigences de la nLPD (Suisse).

Aucune contrepartie financière n’est requise pour l’utilisation de ce contenu.

À titre strictement optionnel, les personnes ou organisations souhaitant soutenir la maintenance de cette documentation et ses évolutions futures peuvent le faire via la plateforme Ko-fi :

👉 https://ko-fi.com/doit4everyone

**Ce soutien n’implique aucune obligation, aucun service associé et aucune différence de traitement dans l’accès au contenu.**

---

[← Partie 11 : Gouvernance des accès SharePoint](12-sharepoint.html) | [Retour à l’index →](../)
