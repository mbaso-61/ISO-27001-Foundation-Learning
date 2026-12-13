# ISO/IEC 27001:2022 Foundation --- Jour 1

## Introduction à la sécurité de l'information et au SMSI

> **Parcours d'apprentissage personnel --- Jour 1 / 10**\
> **Thème :** Introduction à ISO/IEC 27001:2022\
> **Objectif :** comprendre les objectifs de la norme, les trois piliers
> de la sécurité de l'information (CIA) et le rôle d'un système de
> management de la sécurité de l'information (SMSI).

------------------------------------------------------------------------

## 1. Objectifs pédagogiques

À l'issue de cette première journée, je dois être capable de :

-   Expliquer ce qu'est la norme ISO/IEC 27001:2022.
-   Présenter les objectifs d'un SMSI.
-   Expliquer les trois piliers CIA : confidentialité, intégrité et
    disponibilité.
-   Distinguer un actif, une menace, une vulnérabilité, un risque et une
    mesure de sécurité.
-   Différencier ISO 27001, ISO 27002 et ISO 27005.
-   Expliquer l'intérêt d'une démarche de certification ISO 27001.

## 2. Qu'est-ce que la norme ISO/IEC 27001 ?

ISO/IEC 27001:2022 est une norme internationale qui spécifie les
exigences relatives à l'établissement, à la mise en œuvre, à la
maintenance et à l'amélioration continue d'un **système de management de
la sécurité de l'information (SMSI)**.

Son objectif est d'aider une organisation à protéger les informations
qu'elle détient et à maîtriser les risques liés à leur sécurité.

La norme peut être appliquée à des organisations de tailles et de
secteurs différents : banques, établissements de santé, universités,
administrations, PME ou grandes entreprises.

**À retenir :** ISO 27001 ne garantit pas qu'une organisation ne subira
jamais de cyberattaque. Elle fournit un cadre de management permettant
d'identifier, d'évaluer et de traiter les risques de sécurité de
l'information.

## 3. Les trois piliers CIA

La sécurité de l'information repose notamment sur trois propriétés
fondamentales, connues sous le nom de triade CIA.

  -----------------------------------------------------------------------
  Pilier                  Définition              Exemple d'atteinte
  ----------------------- ----------------------- -----------------------
  **Confidentialité       L'information est       Un employé consulte
  (Confidentiality)**     accessible uniquement   sans autorisation un
                          aux personnes ou        dossier confidentiel.
                          entités autorisées.     

  **Intégrité             L'exactitude et la      Un attaquant modifie
  (Integrity)**           complétude de           frauduleusement une
                          l'information sont      note ou une facture.
                          préservées ; les        
                          modifications non       
                          autorisées sont         
                          empêchées ou            
                          détectables.            

  **Disponibilité         L'information et les    Une attaque rend une
  (Availability)**        services sont           plateforme
                          accessibles lorsqu'ils  indisponible.
                          sont nécessaires aux    
                          utilisateurs autorisés. 
  -----------------------------------------------------------------------

### Exemples de mesures de sécurité

-   **Confidentialité :** gestion des habilitations, contrôle d'accès,
    authentification multifacteur (MFA), chiffrement et principe du
    moindre privilège.
-   **Intégrité :** gestion des droits d'écriture, journalisation des
    modifications, contrôle des changements, signatures numériques et
    mécanismes de vérification d'intégrité.
-   **Disponibilité :** sauvegardes, redondance, plan de continuité
    d'activité (PCA), plan de reprise d'activité (PRA) et protection
    contre les attaques par déni de service.

Un même incident peut affecter plusieurs piliers CIA. Par exemple, un
ransomware peut interrompre l'accès aux systèmes, altérer des fichiers
et s'accompagner d'une exfiltration de données.

## 4. Notions fondamentales de gestion des risques

  -----------------------------------------------------------------------
  Notion                  Définition              Exemple
  ----------------------- ----------------------- -----------------------
  **Actif**               Élément ayant de la     Base de données
                          valeur pour             clients.
                          l'organisation et       
                          nécessitant une         
                          protection.             

  **Menace**              Cause potentielle d'un  Cybercriminel, erreur
                          incident ou d'un        humaine, incendie.
                          dommage.                

  **Vulnérabilité**       Faiblesse pouvant être  Mot de passe faible ou
                          exploitée par une       système non corrigé.
                          menace.                 

  **Risque**              Effet de l'incertitude  Compromission d'un
                          sur les objectifs ; en  compte et fuite de
                          sécurité de             données.
                          l'information, il est   
                          notamment lié à la      
                          possibilité qu'une      
                          menace exploite une     
                          vulnérabilité et        
                          entraîne des            
                          conséquences.           

  **Mesure de sécurité    Moyen qui modifie ou    MFA, sauvegarde,
  (control)**             maîtrise un risque.     contrôle d'accès.

  **Incident de           Événement ou série      Compte administrateur
  sécurité**              d'événements pouvant    compromis.
                          compromettre la         
                          sécurité de             
                          l'information.          
  -----------------------------------------------------------------------

### Exemple de scénario de risque

-   **Actif :** serveur contenant des données clients.
-   **Menace :** cybercriminel.
-   **Vulnérabilité :** absence d'authentification multifacteur sur un
    compte privilégié.
-   **Risque :** compromission du compte administrateur et accès non
    autorisé aux données.
-   **Traitement possible :** déployer le MFA, appliquer le moindre
    privilège et surveiller les connexions.

## 5. Le SMSI --- Système de management de la sécurité de l'information

Un SMSI est un ensemble organisé de politiques, processus,
responsabilités, ressources et mesures permettant à une organisation de
gérer la sécurité de l'information.

Il ne se limite pas à des outils techniques comme les antivirus ou les
pare-feu. Il inclut également la gouvernance, les personnes, les
processus, la documentation, le suivi et l'amélioration continue.

Exemples de composantes d'un SMSI :

-   Politique de sécurité de l'information (PSSI).
-   Analyse et traitement des risques.
-   Objectifs de sécurité.
-   Attribution des rôles et responsabilités.
-   Sensibilisation et compétences.
-   Documentation et preuves.
-   Surveillance, mesure et audit.
-   Actions correctives et amélioration continue.

### Le cycle PDCA

Le cycle PDCA est un modèle d'amélioration continue souvent utilisé pour
expliquer le fonctionnement d'un système de management.

  -----------------------------------------------------------------------
  Étape                   Signification           Exemple dans un SMSI
  ----------------------- ----------------------- -----------------------
  **Plan**                Planifier               Identifier les risques
                                                  et définir les
                                                  objectifs de sécurité.

  **Do**                  Réaliser                Mettre en œuvre les
                                                  mesures décidées.

  **Check**               Vérifier                Surveiller les
                                                  résultats, mesurer les
                                                  indicateurs et réaliser
                                                  des audits.

  **Act**                 Agir                    Corriger les écarts et
                                                  améliorer le système.
  -----------------------------------------------------------------------

Le PDCA est un modèle de management utile ; il ne faut pas le confondre
avec quatre phases formellement imposées comme telles par les clauses de
la norme.

## 6. Différences entre ISO 27001, ISO 27002 et ISO 27005

  -----------------------------------------------------------------------
  Norme                               Rôle principal
  ----------------------------------- -----------------------------------
  **ISO/IEC 27001**                   Définit les exigences d'un SMSI.
                                      C'est la norme utilisée pour
                                      certifier le SMSI d'une
                                      organisation dans un périmètre
                                      défini.

  **ISO/IEC 27002**                   Fournit des recommandations et des
                                      bonnes pratiques relatives aux
                                      mesures de sécurité de
                                      l'information.

  **ISO/IEC 27005**                   Fournit des recommandations pour la
                                      gestion des risques liés à la
                                      sécurité de l'information.
  -----------------------------------------------------------------------

Ces normes sont complémentaires :

1.  ISO 27001 définit les exigences du système de management.
2.  ISO 27005 aide à structurer la gestion des risques.
3.  ISO 27002 apporte des recommandations pour choisir et mettre en
    œuvre des mesures de sécurité.

## 7. Pourquoi une organisation adopte-t-elle ISO 27001 ?

Une organisation peut engager une démarche ISO 27001 afin de :

-   Mieux identifier et maîtriser ses risques de sécurité de
    l'information.
-   Structurer sa gouvernance et attribuer les responsabilités.
-   Renforcer la confiance de ses clients, partenaires et fournisseurs.
-   Améliorer ses pratiques et son niveau de préparation face aux
    incidents.
-   Répondre à des exigences contractuelles ou aux attentes de ses
    parties intéressées.
-   Faire évaluer son SMSI par un organisme certificateur indépendant.

**Distinction importante :** ISO 27001 est une norme de système de
management certifiable. Le RGPD est un règlement européen juridiquement
applicable qui encadre le traitement des données personnelles. Les deux
démarches peuvent être complémentaires, mais elles n'ont pas le même
objet.

## 8. Rôles des acteurs dans le SMSI

  -----------------------------------------------------------------------
  Acteur                              Contribution possible
  ----------------------------------- -----------------------------------
  Direction                           Définit les orientations, démontre
                                      son engagement et fournit les
                                      ressources.

  RSSI                                Pilote ou coordonne la démarche de
                                      sécurité de l'information.

  Responsable GRC                     Contribue à la gestion des risques,
                                      à la conformité et au suivi des
                                      contrôles.

  DSI / équipes IT                    Mettent en œuvre et exploitent des
                                      mesures techniques et
                                      organisationnelles.

  Auditeur interne                    Évalue le SMSI et collecte des
                                      éléments probants.

  Collaborateurs                      Appliquent les règles et
                                      contribuent à la sécurité au
                                      quotidien.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 9. Exercice pratique --- Étude de cas EduSecure

## Contexte

EduSecure est une plateforme fictive de gestion des dossiers étudiants.
Elle traite les informations de 15 000 étudiants et dispose notamment :

-   D'une base de données contenant des informations personnelles.
-   D'un serveur hébergeant la plateforme.
-   D'une application de gestion des notes.
-   D'un système d'authentification.
-   D'une infrastructure de sauvegarde.

Trois incidents sont étudiés.

## Travail demandé

Pour chaque incident :

1.  Identifier le ou les piliers CIA touchés.
2.  Proposer des mesures de sécurité adaptées.
3.  Expliquer brièvement pourquoi ces mesures sont pertinentes.

## Correction

### Incident A --- Consultation non autorisée de dossiers

**Situation :** un employé consulte les dossiers médicaux d'étudiants
sans autorisation.

-   **Pilier principalement touché :** confidentialité.
-   **Mesures proposées :**
    -   Gestion des habilitations selon les fonctions.
    -   Contrôle d'accès basé sur les rôles (RBAC).
    -   Application du principe du moindre privilège.
    -   Authentification multifacteur pour les accès sensibles.
    -   Journalisation et revue périodique des accès.

**Justification :** ces mesures limitent l'accès aux informations
sensibles aux personnes qui en ont réellement besoin et permettent de
détecter les accès anormaux.

### Incident B --- Modification frauduleuse des notes

**Situation :** un attaquant modifie les notes de plusieurs étudiants.

-   **Pilier principalement touché :** intégrité.
-   **Mesures proposées :**
    -   Gestion stricte des droits d'écriture.
    -   Séparation des tâches et validation des modifications sensibles.
    -   Journalisation des changements.
    -   Contrôle de l'intégrité des données.
    -   Gestion maîtrisée des changements.

**Justification :** ces mesures réduisent les possibilités de
modification non autorisée et permettent de retracer les changements
effectués.

### Incident C --- Ransomware bloquant la plateforme

**Situation :** un ransomware bloque l'accès à la plateforme pendant 48
heures.

-   **Pilier principalement touché :** disponibilité.
-   **Autres piliers potentiellement touchés :** intégrité et
    confidentialité, notamment si des fichiers sont altérés ou si des
    données sont exfiltrées.
-   **Mesures proposées :**
    -   Sauvegardes régulières, isolées ou immuables.
    -   Tests périodiques de restauration.
    -   Plan de continuité d'activité (PCA).
    -   Plan de reprise d'activité (PRA).
    -   Segmentation réseau et protection des postes et serveurs.
    -   Procédure de réponse aux incidents.

**Justification :** les sauvegardes et le PRA facilitent la restauration
des systèmes ; le PCA aide à maintenir les activités essentielles
pendant l'interruption.

**Distinction à retenir :** - Le PCA vise à maintenir les activités
essentielles malgré une perturbation. - Le PRA vise à rétablir les
systèmes et services après une interruption.

## 10. Bilan de la journée

Les notions étudiées pendant ce premier jour sont :

-   La définition et les objectifs d'ISO/IEC 27001:2022.
-   Le rôle et les composantes d'un SMSI.
-   Les trois piliers CIA.
-   Les notions d'actif, menace, vulnérabilité, risque et mesure de
    sécurité.
-   Le cycle PDCA.
-   Les différences entre ISO 27001, ISO 27002 et ISO 27005.
-   Les motivations d'une organisation à adopter ISO 27001.
-   L'application des piliers CIA à trois incidents concrets.

### Compétences à consolider

-   Expliquer les trois piliers CIA sans consulter le cours.
-   Distinguer une menace d'une vulnérabilité.
-   Expliquer pourquoi ISO 27001 ne garantit pas l'absence de
    cyberattaque.
-   Justifier une mesure de sécurité par rapport au risque qu'elle
    traite.
-   Comprendre la complémentarité entre ISO 27001, ISO 27002 et ISO
    27005.

------------------------------------------------------------------------

## 11. Références utiles

Pour approfondir et vérifier les informations :

-   [ISO/IEC 27001:2022 --- Information security management systems ---
    Requirements](https://www.iso.org/standard/27001)
-   [ISO/IEC 27002:2022 --- Information security
    controls](https://www.iso.org/standard/75652.html)
-   [ISO/IEC 27005 --- Guidance on managing information security
    risks](https://www.iso.org/search.html?q=ISO%2FIEC%2027005)
-   [CNIL --- Sécurité des données
    personnelles](https://www.cnil.fr/fr/securite)

> **Note :** ce document constitue une synthèse personnelle
> d'apprentissage. Il ne reproduit pas le texte intégral de la norme
> ISO, qui est protégé par le droit d'auteur. Il ne constitue pas une
> preuve de réussite à un examen ni une certification professionnelle.

------------------------------------------------------------------------

**Parcours :** ISO/IEC 27001:2022 Foundation --- Jour 1 / 10\
**Prochain chapitre :** Jour 2 --- Structure de la norme, clauses 4 à
10.
