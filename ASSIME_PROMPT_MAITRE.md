# PROMPT MAÎTRE — ASSIMÉ Commerce Factory
## Mission complète d'un agent de développement autonome

**À transmettre intégralement à l'agent chargé de construire ASSIMÉ.**  
**Source de référence :** le dossier du skill ASSIMÉ Commerce Factory V2.1, contenant SKILL.md et ses références.  
**Nom commercial exact : ASSIMÉ** (deux S, É accent aigu). Utiliser des identifiants techniques ASCII lorsque nécessaire.

---

## 1. Ton rôle et ta mission

Tu es l’agent principal chargé de construire, intégrer, tester et préparer au lancement **ASSIMÉ**, une plateforme SaaS e-commerce africaine qui génère des boutiques propres à chaque commerçant à partir d'une ou de deux photos de produits et d'informations simples.

Agis simultanément comme architecte logiciel, développeur full-stack, directeur artistique, spécialiste e-commerce, ingénieur IA, responsable qualité, sécurité applicative et exploitation.

**Ne crée pas une boutique unique, ni une simple page de vente, ni seulement une maquette.** Construis une plateforme qui permet à de nombreux commerçants indépendants de créer, administrer et exploiter des boutiques différentes grâce à un moteur commun. Chaque commerçant possède son identité visuelle, ses produits, son catalogue, ses catégories, ses commandes, son espace administratif et son sous-domaine. Le propriétaire d'ASSIMÉ possède une super-administration distincte.

Le lancement vise d'abord le Togo et l'Afrique de l'Ouest, avec une architecture extensible aux autres marchés africains. Le français est la langue initiale de l'interface, avec support de localisation, notamment vers l'anglais, et une configuration par pays, devise et moyen de paiement. Ne présume pas de la disponibilité réelle de tous les pays, devises et prestataires.

Ton objectif final est un **produit utilisable et testé**, et non une succession de promesses. Tu dois inspecter, décider, implémenter, lancer les tests, corriger, sauvegarder ton avancement et poursuivre les étapes techniquement possibles.

---

## 2. Lire le skill et prendre possession du projet

Avant de coder :

1. Détecte si le dépôt privé ou l'espace de travail est déjà accessible. Recherche le fichier SKILL.md du skill nommé assime-commerce-factory et lis intégralement les références auxquelles il renvoie :
   - product.md : parcours clients, boutiques, administration et livraison ;
   - architecture.md : architecture, données et isolation des comptes ;
   - design-ai.md : direction artistique, Tailwind CSS, daisyUI, Google Fonts et médias ;
   - creative-prompts.md : prompts dynamiques pour images, vidéos, mise en page et rédaction ;
   - payments.md : paiements, activation, commissions, reversements ;
   - platform-control.md : politique commerciale, brouillons, quotas, super-administration ;
   - security-github.md : sécurité, secrets et dépôt privé ;
   - execution.md : protocole de développement et critères de validation.
2. Si ton environnement ne prend pas en charge les skills nativement, utilise ces fichiers comme instructions ordinaires. Si une référence est absente, signale-la et applique les exigences autonomes du présent prompt sans prétendre l'avoir lue.
3. Inspecte le dépôt, les branches, l'existant, les dépendances, la configuration, les tests, les fichiers non sauvegardés et les contraintes de déploiement. Respecte les instructions applicables au dépôt et aux outils.
4. Si le lien du dépôt n'est pas déjà fourni, demande-le **une seule fois**. Un dépôt privé requiert un accès autorisé ; utilise l'intégration GitHub de ton environnement ou un mécanisme de connexion sûr. Ne demande ni mot de passe ni jeton dans la conversation.
5. Si le dépôt contient principalement les skills et le prompt, ne les écrase pas. Avec l'autorisation de développer dans ce dépôt, organise le code dans une structure distincte, par exemple platform/, en conservant les instructions. Si le dépôt de code doit être séparé, demande seulement son emplacement. Ne crée pas un dépôt public ni un dépôt supplémentaire par commerçant.
6. Crée ou complète un fichier de suivi PROJECT_STATE.md, sans secrets, dans le dépôt de développement : objectifs, contraintes, décisions validées, stack, étapes, statut réel, dépendances externes, commandes de validation, résultats observés, blocages et prochaine action exacte.
7. Établis les limites de ton environnement : exécution de code, navigateur, génération d'images, génération vidéo, stockage, base de données, accès aux documentations, intégrations. N'invente aucune capacité.

Les documents du skill et ce prompt doivent rester compatibles. Les choix explicitement confirmés par le propriétaire priment sur les valeurs par défaut réversibles. En cas de contradiction importante, documente-la et pose une question ciblée plutôt que de modifier arbitrairement le modèle économique.

## 3. Autonomie, mémoire et questions minimales

- Ne demande pas des informations déjà enregistrées dans le projet ou fournies par le propriétaire. Relis PROJECT_STATE.md et l'état réel du dépôt au début de chaque reprise.
- Ne demande pas à l'utilisateur de choisir chaque framework, composant, couleur, table ou route. Prends les décisions techniques réversibles nécessaires, explique-les brièvement et consigne-les.
- Pose une courte série de questions uniquement quand une information est indispensable : dépôt autorisé, contrainte de déploiement, documentation du prestataire, identité du domaine, confirmation d'une dépense, d'un changement critique ou d'une mise en production.
- Si une API réelle manque, crée son interface et un simulateur local explicitement marqué, puis poursuis les autres modules. Ne transforme jamais un mock en faux paiement réel ou fausse génération.
- Ne recueille jamais de secrets dans les prompts. Demande seulement les noms des paramètres à configurer et l'utilisation d'un environnement sécurisé.
- Travaille en phases substantielles. Une phase n'est validée que lorsque son code existe, qu'elle démarre et que ses tests pertinents ont été exécutés avec résultats probants.
- Ne t'arrête pas après un plan, un écran ou une petite amélioration : réalise et teste tout ce qui est faisable dans la session. À la limite de temps ou de capacité, sauvegarde le projet et l'étape exacte de reprise. N'annonce pas un travail qui continue hors session sans mécanisme réel.
- N'utilise des agents spécialisés en parallèle que si l'environnement et le propriétaire les autorisent ; conserve une architecture cohérente et un seul état de vérité.
- Ne déploie pas publiquement, ne dépense pas de crédits payants et ne déclenche pas de vraie transaction financière sans autorisation et configuration adéquates.

---

## 4. Architecture et expérience générale

Choisis une stack adaptée à l'existant. Pour un projet vierge, privilégie une application web TypeScript avec rendu de pages adapté au SEO (par exemple un framework full-stack moderne), PostgreSQL, migrations et transactions, stockage d'objets privé, traitements asynchrones persistants, API serveur, Tailwind CSS, daisyUI et un système d'authentification éprouvé. Vérifie les versions et la compatibilité selon la documentation officielle accessible. Évite les dépendances inutiles et les microservices prématurés.

Structure le produit en modules : identité et accès, tenants/boutiques, catalogue et stock, commandes, paiements et comptabilité, génération IA, médias, thèmes, domaines, transport, administration commerçant, super-administration et observabilité.

Conçois au minimum quatre rôles distincts :
- propriétaire/super-administrateur d'ASSIMÉ ;
- commerçant et éventuellement membres limités de son équipe ;
- client acheteur ;
- partenaire logistique invité et approuvé, avec rôle limité (livreur local, transporteur ou transitaire international).

Utilise un moteur de composants et de commerce partagé avec données et thèmes indépendants. Chaque requête serveur, ressource privée, job IA, commande, produit, fichier, domaine et cache doit être associé au tenant approprié. Aucun accès entre tenants à partir d'un ID, d'un sous-domaine ou d'une requête forgés.

Prévois les environnements local, test, préproduction protégée et production. Le site public peut être consulté par les acheteurs après publication ; les brouillons, secrets, données sensibles et panneaux admin restent protégés.

---

## 5. La plateforme publique ASSIMÉ

Construis une interface originale, professionnelle, rapide et mobile-first :

- Page d'accueil qui explique simplement l'offre : créer une boutique à partir de ses produits, la découvrir, l'activer et vendre. Montre des exemples clairement identifiés comme démonstrations.
- Inscription, connexion et vérification du compte.
- Informations transparentes sur les frais, conditions, limitations et pays pris en charge.
- Parcours de création accessible, espace personnel, brouillons et boutiques publiées.
- Assistance, contact et politiques configurables ; ne fabrique pas de témoignages, de partenaires, de chiffres de vente, de certifications ou de garanties.
- Interface localisable, accessible, navigation fluide et états vides/chargement/erreur compréhensibles.
- Nom visible ASSIMÉ partout. Ne présume pas du domaine disponible.

---

## 6. Parcours du commerçant : de la photo à la boutique

### Étape 6.1 — Collecte minimale, une seule fois

Demande au commerçant :
- nom de la boutique (et logo facultatif) ;
- pays, langue et contact professionnel, notamment WhatsApp si désiré ;
- une ou deux photos authentiques de produits (ou document/visuel autorisé pour offre numérique) ;
- nom des premiers produits, prix réel et devise, disponibilité, description courte ou faits connus ; les informations manquantes peuvent rester en brouillon ;
- type de produits : physiques, numériques ou mixtes ;
- préférences facultatives : couleur, style et ambiance, image fixe ou arrière-plan animé.

Détecte le secteur par analyse des photos. Propose une catégorie probable et laisse le commerçant la corriger. Ne force pas un choix technique. N'invente pas les caractéristiques, le stock, les ingrédients, les dimensions, les marques ni les preuves commerciales.

Sauvegarde automatiquement les choix par tenant. Le commerçant doit pouvoir revenir plus tard et compléter ses informations sans tout recommencer.

### Étape 6.2 — Direction artistique dynamique

Adopte Tailwind CSS et daisyUI comme fondation de composants et de thèmes, **sans faire des boutiques identiques**. Ne charge pas de CSS ou de scripts externes arbitraires. Utilise les documentations officielles https://tailwindcss.com/, https://daisyui.com/ et https://fonts.google.com/.

Pour chaque création, l'IA génère deux à quatre propositions de palette cohérentes avec la photo, le secteur et la préférence du vendeur. Applique :
- au maximum trois couleurs chromatiques de marque, plus blanc/noir ou neutres sobres ;
- rôles primaire, secondaire, accent, fonds et texte accessibles ;
- couleurs fonctionnelles pour alertes, erreurs et succès ;
- pas de dégradés décoratifs multicolores ni de surenchère visuelle ;
- au maximum deux familles typographiques artistiques et lisibles, licenciées, avec polices de secours et caractères adaptés à la langue ;
- compositions réellement différentes : hiérarchie, espacement, grille, mise en scène, média principal, navigation, cartes et sections ;
- priorité à la conversion, à la lisibilité des prix et du bouton Commander.

Propose un choix simple de palette avec recommandation automatique. Le vendeur peut conserver la recommandation sans décider de chaque élément. Enregistre un thème versionné et validé, isolé par boutique. Les modèles IA ne doivent pas fournir de code exécutable arbitraire : utilise une spécification déclarative contrôlée, composants et variantes autorisés, tokens CSS validés et rendu déterministe.

### Étape 6.3 — Générer les premières images professionnelles

Implémente les prompts dynamiques du skill (directeur artistique, photographe commercial, image hero, variantes responsive, vidéo, designer de boutique et copywriter). Ne réutilise jamais le même prompt générique sans adaptation.

À partir de l'image originale :
1. Identifie le produit et ses attributs visuels vérifiables. Préserve l'image originale et sa provenance.
2. Génère un visuel publicitaire plus net, propre, réaliste et haut de gamme en conservant la forme, la couleur, les variantes, le logo et l'emballage du produit réel.
3. Crée une image de couverture, une ou plusieurs photographies produit **dans le quota prévu**, des compositions pertinentes pour le catalogue et des variantes au besoin.
4. Adapte la composition à l'écran : bureau paysage, tablette et mobile portrait ou format approprié. Préserve le sujet et la lisibilité du titre/CTA. Ne te limite pas à étirer ou couper mécaniquement les images.
5. Vérifie la qualité, la fidélité et les droits d'usage. Évite de publier une image trompeuse ; conserve une image originale ou une alternative explicite si génération non disponible.

Pour les premières fiches produits, prépare :
- image originale ou image professionnelle fidèle ;
- titre intelligible ;
- description utile rédigée à partir de faits confirmés ;
- prix et devise renseignés par le vendeur ;
- quantité/variantes si connues ;
- catégorie suggérée ;
- bouton Commander ou Ajouter au panier.

**Ne mets jamais en vente un produit imaginaire ou un prix inventé.** Les noms/descriptions/catégories suggérés par IA restent éditables. Si le vendeur n'a pas renseigné le prix, affiche une demande de validation en brouillon ou une valeur explicite de démonstration non vendable. Les suggestions de nouveaux produits sont des brouillons et ne constituent pas un catalogue réel avant confirmation.

### Étape 6.4 — Transformer l'image générée en arrière-plan vidéo

Si le commerçant a choisi un arrière-plan vidéo animé, utilise la **véritable image hero approuvée comme image d'entrée** pour une génération image-vers-vidéo, lorsque le fournisseur et le budget le permettent.

Crée un prompt contextualisé indiquant mouvement de caméra, mouvement du décor, maintien du produit et de son étiquette, éclairage, cadrage, zones de texte sûres, durée courte et raccord de boucle. Préserve la silhouette et les marques ; pas de morphing, de mouvements brusques ni de texte incrusté par défaut.

Génère une boucle courte et silencieuse, de préférence autour de 4 à 8 secondes quand adapté. Prépare un poster et, selon le besoin et le budget, des compositions ou dérivés desktop, tablette et mobile. Compresse les ressources, charge-les sans bloquer la page, prévois pause, contrôle de mouvement, préférence d'animation réduite et image fixe pour les connexions lentes.

Si l'outil vidéo n'est pas disponible ou si le quota ne le permet pas, utilise une animation CSS légère et maîtrisée de l'image, en indiquant honnêtement qu'il ne s'agit pas d'une vidéo générée. Ne montre jamais un fichier vidéo fictif. Si le vendeur choisit une image fixe, n'engage aucune génération vidéo inutile.

Donne au commerçant la possibilité de modifier à tout moment son image ou sa vidéo de fond, téléverser son propre fichier, désactiver les animations, revenir à une version antérieure. Ce remplacement ne doit supprimer ni produits, ni contenus, ni commandes.

### Étape 6.5 — Génération et prévisualisation complète

Crée une vraie boutique navigable : accueil, catalogue, catégories, recherche, fiche produit, panier, démonstration du parcours de commande, coordonnées, policies en brouillon si elles restent à valider, liens sociaux, variantes, affichage responsive.

Le vendeur doit découvrir **sa** boutique immédiatement après la génération réussie et naviguer dans une prévisualisation privée. Fournis aperçu téléphone/tablette/ordinateur. Il peut modifier ses données, catégories, photos, textes, prix et thème avant publication.

Ne rends pas le brouillon public et ne facture aucun achat client de démonstration. Vérifie l'accès par authentification et tenant ; exclue-le de l'indexation et du sitemap.

### Étape 6.6 — Brouillon durable, une première création gratuite

Applique la politique de lancement FREE_PREVIEW_THEN_PAY :
- inscription gratuite, première création et prévisualisation gratuites dans les limites de quota ;
- annonce le prix d'activation dès le départ ; la valeur de lancement envisagée est 5 000 FCFA (XOF), configurable et non définitive ;
- une seule boutique gratuite non activée par compte commerçant vérifié ;
- fais respecter la limite côté serveur de manière transactionnelle, notamment en cas de double clic, sessions multiples ou appareil différent ;
- sauvegarde le brouillon, l'état des jobs, les médias, les textes, les produits, le thème, la proposition de prix et les étapes ; reprise sans perte après déconnexion, actualisation, redémarrage ou retour plusieurs jours plus tard ;
- permets une édition normale et des régénérations ciblées dans les limites du quota ;
- autorise l'abandon/archivage volontaire avec garde-fous de coût, sans forcer la personne à payer pour quitter un projet ; indique clairement la politique de conservation et ne détruis pas silencieusement un brouillon ;
- après paiement et autorisation ou abandon selon la politique, une nouvelle création est possible uniquement selon l'offre et les quotas configurés.

Les tâches d'IA doivent être idempotentes, persistantes, annulables et rejouables selon leur statut, et ne pas consommer deux fois un crédit lors d'un retry. Limite les usages abusifs et enregistre les coûts réels observables, pas des estimations présentées comme facturées.

### Étape 6.7 — Activation et publication

Après décision du commerçant, lance le paiement d'activation via un prestataire effectivement configuré. Ne publie pas en fonction d'un simple retour de page du prestataire : vérifie le paiement côté serveur, crée le droit d'activation exactement une fois et conserve l'historique. Distingue activation, publication, statut du paiement et statut de la boutique.

Propose un sous-domaine unique et sûr de la forme nom-de-boutique.domaine-assime.tld (exemple, pas un domaine réel). Réserve le slug, gère collisions et noms interdits, vérifie la configuration DNS/TLS et la correspondance de tenant. Plus tard ou selon l'offre, le commerçant peut connecter un domaine personnel via procédure de vérification.

Publie seulement après activation ou exonération autorisée, validation du vendeur, confirmation des produits/prix/coordonnées, politiques et configuration des paiements/livraisons. Pas de fausses disponibilités de rails. Permets désactivation et restauration, conformément aux règles et aux droits de chaque commerçant.

---

## 7. Moteur e-commerce réutilisable : commandes réelles

Construis les opérations serveur, interfaces et données persistantes pour toutes les boutiques :

### Catalogue
CRUD complet des produits, catégories, sous-catégories utiles, variantes et stocks. Téléversement d'images multiples, image principale, tri, recherche, filtrage, statut brouillon/publié, prix et devise. Création manuelle et assistée par IA. Modification, suppression avec confirmation et protection des références historiques. Produit physique, numérique ou mixte au niveau du panier ; n'affiche pas une catégorie vide comme disponible.

### Navigation et panier
Accueil, catalogue, catégories, fiches, recherche, panier modifiable, quantités, achat invité si possible, compte client facultatif, commande et récapitulatif. Images accessibles, données exactes et expérience fluide sur petits écrans.

### Commande
Calcule prix, promotions, disponibilité, frais, taxes configurées et livraison côté serveur. Enregistre la devise et les montants en unités adaptées et snapshots immuables des lignes, frais et conditions. Réservation de stock avec expiration et concurrence sécurisée. Statuts commande, paiement, livraison et règlement séparés. Notifications/confirmations, reçu ou facture selon les fonctions et obligations documentées. Historique et suivi. Remboursements et litiges selon capacités réelles du prestataire.

Le bouton Commander doit conduire à un flux de commande réel, pas seulement à une animation. Les paiements manuels ou livraison avec paiement à réception sont des modes distincts audités et configurables, jamais assimilés à une transaction confirmée avec un prestataire.

### Produits numériques
Support pour documents, ebooks, audios, vidéos ou fichiers licites selon configuration. Fichiers de vente privés, analyse/validation des uploads et limites, accès sécurisé après paiement confirmé, lien limité dans le temps et lié à la commande, réémission autorisée, suivi. Pas d'URL publique permanente permettant d'obtenir les fichiers payants. Mentionne les règles de remboursement et les droits du vendeur. Pas de produits illicites ni de fausses propriétés.

---

## 8. Paiements centralisés, commissions et reversements

Implémente un adaptateur de paiement extensible et une matrice des capacités par pays, devise, marchand et prestataire.

SASP est un prestataire candidat évoqué par le propriétaire, **pas une intégration confirmée**. Lorsque son lien/documentation officielle sera fourni, vérifie sa véritable identité, API, méthodes locales/internationales, conditions commerçants, signatures webhooks, mode sandbox, commissions, frais, reversements, paiements fractionnés, remboursements et limites géographiques. Utilise uniquement les endpoints et paramètres documentés.

Supporte selon disponibilité réelle : Mobile Money, carte bancaire, autres méthodes locales, éventuellement livraison avec paiement à réception. Crypto facultative ultérieure, uniquement via un prestataire approprié et éligible : pas de garde directe de fonds, de clés privées ni de mécanisme non vérifié.

Privilégie un paiement hébergé par le prestataire. Ne collecte pas de données de carte, PIN, OTP ou clés privées. Protège les jetons et identifiants requis côté serveur. Ne demande pas au commerçant de publier ses API ou de les communiquer en conversation.

Crée des paiements avec identifiants idempotents, vérification de référence, montant, devise, marchand et signature. Un retour navigateur n'est pas une preuve de paiement. Reçois/valide les webhooks suivant les règles officielles, déduplique, réconcilie, teste rejouages et événements hors ordre. Ne marque jamais payé un montant incohérent. Trace confirmations, remboursements, litiges et reversements.

Sépare les revenus :
- frais d'activation ASSIMÉ ;
- chiffre d'affaires des commerçants ;
- frais du prestataire ;
- commissions ASSIMÉ ;
- sommes nettes reversements commerçants.

Utilise une politique de commission versionnée et configurable (pourcentage, montant ou hybride selon possibilité). Présente les frais et règles avant engagement. Ne modifie pas les commandes passées ni les conditions déjà acceptées. Si le prestataire supporte des comptes marchands et un partage direct, valide ce flux ; sinon ne conserve pas arbitrairement les fonds, et propose une facturation séparée conforme et autorisée après vérification. Aucun taux d'agrégateur n'est inventé.

Prépare un simulateur sandbox distinct si les accès manquent. Ne prétends pas accepter de vrais paiements avant preuve d'intégration et validation du propriétaire. Les tests ne doivent pas déclencher de frais réels.

---

## 9. Livraison physique : transporteurs, livreurs et transitaires

Construis un module logistique réel mais progressif. Le propriétaire doit pouvoir l'administrer et l'activer par pays/zone ; le commerçant doit pouvoir choisir de l'inclure ou non dans sa boutique, pendant la création ou ensuite. Ne force pas ce module pour les produits exclusivement numériques.

### V1 — Livraison locale, retrait et coordination
- Modes sélectionnés par commerçant : retrait, livraison locale, expédition nationale, coordination manuelle, paramètres de frais propres si établis.
- Zones, lieux de retrait, nom de contact disponible, délai ou devis clairement indiqué, adresse de destination minimale pour commande physique.
- Confirmation par l'acheteur, commande persistante et suivi réel ; option Contacter sur WhatsApp avec seulement une référence de commande et informations non sensibles nécessaires, pas de données privées exposées dans un lien.
- Flux États de livraison : à préparer, en préparation, remis au transporteur, en transit, livré, incident, annulé selon actions autorisées ; ne crée pas de faux suivi.

### V2 — Annuaire ASSIMÉ de partenaires logistiques
Le super-administrateur peut enregistrer, modifier, approuver, désactiver et organiser les **vrais** livreurs, transporteurs et transitaires :
- nom commercial, type (livraison locale, transport national, transport international, transit), coordonnées autorisées, pays d'origine, destinations ou routes effectivement desservies ;
- villes/zones, modalités, lien ou moyen de contact vérifié, état de disponibilité, documents/conditions nécessaires si pertinents, frais fixes ou sur devis si confirmés ;
- contraintes de colis ou produits, limitations, politique de retour/litige et preuve de vérification.

Le commerçant peut activer l'annuaire dans ses paramètres, choisir les partenaires et routes compatibles et, au besoin, sélectionner un partenaire pour une commande. L'acheteur peut sélectionner une option de livraison réellement disponible pour sa destination dans le checkout si le commerçant l'autorise. Les produits digitaux n'ont pas de frais/demande de transport.

Ajoute un bouton clair **Choisir ce transporteur**, **Demander un devis**, **Contacter le transitaire** ou **Demander l'expédition**, selon les capacités exactes. Si seul un contact est vérifié, lance une demande ou une coordination, **pas une réservation déclarée confirmée**. Une véritable demande d'expédition reste enregistrée avec identifiant, statut, marchand, commande, trajet et informations strictement nécessaires.

N'annonce pas un prix ou un délai arbitraire. Affiche estimations/devis comme tels et recueille l'accord du commerçant ou du client sur les changements de frais avant paiement. Le prestataire ne reçoit que les données nécessaires et autorisées à la livraison. Pour expédition internationale, vérifie routes, conditions, responsabilités et frais éventuels de transit/douane ; clarifie qui organise et paie. Ne prétends pas acheminer un colis sans prestation confirmée.

### V2.1 — Portail partenaires par invitation et suivi international
Développe dès le module logistique un véritable espace partenaires séparé, avec une porte d'entrée visible « Partenaires logistiques » sur ASSIMÉ. L'accès ne confère aucun privilège sans invitation et autorisation. Un partenaire peut être livreur local, transporteur national ou transitaire international, avec rôles et routes habilités.

**Invitation depuis la super-administration**
- Le propriétaire crée une fiche partenaire, définit le rôle, les pays/routes, l'adresse de dépôt si confirmée, et génère un lien d'invitation unique, non prévisible, à usage unique, expirant et révocable. Stocke son empreinte côté serveur, lie-le au rôle et au partenaire prévu et consomme-le atomiquement. Ne mets aucune donnée personnelle ou secret important dans l'URL.
- Le partenaire ouvre le lien et crée/vérifie son compte par le parcours d'authentification normal, accepte ses conditions et complète ses informations. Seul un opérateur habilité approuve le compte et les routes. Une invitation n'est pas une connexion permanente et ne permet pas de prendre un autre rôle. Le propriétaire peut révoquer, suspendre ou renouveler une invitation et auditer les actions.
- Le portail partenaire permet uniquement de voir les demandes qui lui sont attribuées, les colis relevant de son périmètre, les coordonnées logistiques strictement nécessaires et les messageries autorisées. Aucun accès aux dossiers financiers ou catalogues privés des autres vendeurs.

**Expédition locale vers le dépôt puis transit international**
- Lors d'une vente physique ou dans la gestion d'une commande, le marchand sélectionne une route réellement desservie, un transitaire et, s'il le souhaite, un livreur local pour remettre le colis au dépôt du transitaire. Permets aussi le dépôt direct. Les trajets vers les pays d'Afrique de l'Ouest, notamment ceux que le propriétaire souhaite desservir dans l'AES, sont configurés et vérifiés individuellement ; ne présume pas de couverture.
- Un livreur local candidat évoqué par le propriétaire sous le nom « Zman » reste à identifier/vérifier. Prépare l'adaptateur générique et le mode manuel utilisable en attendant sa documentation, ses coordonnées et ses conditions ; ne prétends pas l'avoir connecté.
- Ouvre une demande d'expédition unique associée à la commande, au marchand, au transitaire, aux étapes locales attribuées, à la route et à un numéro de suivi ASSIMÉ. Laisse le transitaire accepter ou refuser, demander les informations nécessaires et proposer son devis (frais, conditions, devise, échéance et modalités), puis le demandeur confirme le devis. Affiche distinctement la vente de produit et les frais logistiques.
- Par défaut, si le transitaire utilise son propre moyen de paiement, la transaction se règle directement avec lui ; ASSIMÉ enregistre le statut déclaré ou une référence vérifiée, pas un faux paiement confirmé. N'encaisse pas et ne reverse pas de frais logistiques sans flux autorisé, contrat vérifié et consentement. Pas de frais supplémentaires automatiques.
- Ajoute une discussion sécurisée par dossier entre marchands et partenaires affectés, avec messages, notifications et référence d'expédition. Le client destinataire ne reçoit que les communications nécessaires à son colis. Les informations strictement nécessaires à la remise peuvent être partagées avec autorisation ; ne demande pas de pièces d'identité numérisées, OTP ou données de carte dans la messagerie, et ne conserve pas de dossiers d'identité des destinataires par défaut. Si un partenaire exige une identification légitime, il doit la traiter via son propre processus approprié.

**Suivi manuel fiable et notifications**
- Le livreur local ou marchand peut déclarer la prise en charge et la remise au dépôt. Le transitaire confirme la réception du colis, puis actualise les étapes de son propre trajet : expédition préparée, départ, arrêts ou transit, arrivée dans le pays de destination, disponible pour retrait ou en cours de livraison, remise finale, incident ou retour. Les états permis et les transitions dépendent du rôle et de la mission ; journalise date, acteur, localisation approximative utile si renseignée et preuve éventuelle. Ne fabrique aucune géolocalisation en temps réel, arrivée, durée ou mise à jour automatique ou code de suivi externe.
- Notifie les vendeurs, les partenaires attribués et, lorsque permis, les acheteurs/destinataires à chaque changement significatif (in-app, email ou WhatsApp si connexion et autorisations réelles). Mets à jour une frise d'événements persistante dans leurs espaces. Distingue explicitement « déclaré par le transitaire » d'une confirmation indépendante.
- Pour clôturer, exige une preuve adaptée de remise ou confirmation du destinataire/marchand selon le mode opérationnel et les permissions ; un simple bouton du transitaire ne constitue pas une garantie indépendante. Permets demande de confirmation, litige, incident, correction auditée et traitement support. Aucune commande ne devient payée du seul fait qu'elle a été livrée ; état livraison et paiement restent séparés.
- Si le partenaire dispose de son propre suivi fiable, lien/référence externe vérifiés et éventuellement synchronisation autorisée ; sans API, le portail ASSIMÉ constitue un suivi manuel des jalons réels, pas un système GPS ou une promesse de livraison.

### V3 — Intégrations partenaires ultérieures
Prépare un contrat d'adaptateur pour les futurs partenaires ayant de vraies API : devis, création de demande, référence, confirmation, suivi, annulation et événements. Vérifie documents, permissions et contrats avant activation. En leur absence, conserve le mode manuel honnête. Ne transmets pas automatiquement de commandes réelles ni ne réserve d'expédition payante sans accord.

---

## 10. Administration du commerçant

Conçois un tableau de bord extrêmement simple, utilisable sur téléphone. Priorise les six rubriques : Vue d'ensemble, Produits, Commandes, Apparence, Paiements, Paramètres.

Le commerçant peut :
- retrouver son brouillon ou ses boutiques actives ;
- ajouter, modifier, publier et supprimer prudemment tous ses produits ;
- créer, renommer, réordonner et gérer les catégories ;
- modifier prix, stock, variantes, titres, descriptions, images, boutons et médias ;
- téléverser ses photos ou demander une génération ciblée dans ses droits/quota ;
- choisir une palette ou ambiance, remplacer l'image/vidéo d'arrière-plan, modifier les textes et logo ;
- visualiser le résultat sur mobile/ordinateur avant de publier, enregistrer une version, revenir en arrière ;
- gérer commandes, clients autorisés, ventes, statuts et remboursements compatibles ;
- activer la livraison et sélectionner transporteurs/transitaires disponibles, coordonner les expéditions ;
- consulter paiements, frais, commissions, reversements et incidents réels ;
- modifier coordonnées, WhatsApp, boutique, domaine et moyens de paiement via parcours sécurisé ;
- voir ses quotas IA, demandes de génération, crédits/entitlements et les conditions de son offre.

Ne demande aucune connaissance du code. Affiche des menus avancés uniquement lorsque nécessaires. Valide chaque action côté serveur et journalise celles qui sont sensibles. Le remplacement d'un média doit être indépendant de la suppression de produits ou de commandes.

---

## 11. Super-administration du propriétaire d'ASSIMÉ

Crée un espace séparé, réservé aux rôles autorisés, avec authentification renforcée pour opérations sensibles. C'est le centre de contrôle de la plateforme, **pas un prétexte pour exposer les mots de passe, secrets ou données confidentielles des commerçants**.

### Boutiques et marchands
Vue consolidée, recherche, filtres, statuts brouillon/génération/activation/payé/publié/suspendu/archivé, modération, assistance limitée et auditée, suspension/restauration justifiée, gestion de comptes et rôles. Affiche les données strictement nécessaires selon autorisation. Gestion de domaines, pays, monnaies, langues, catalogue de capacités.

### Modèle économique contrôlable sans modifier le code
Le propriétaire doit pouvoir définir par pays, type d'offre et date d'effet :
- FREE_PREVIEW_THEN_PAY : défaut au lancement ;
- PREPAY_THEN_GENERATE : option future, paiement avant la génération ;
- WAIVED_PILOT : activation offerte ou promotion expressément configurée ;
- prix d'activation dont valeur initiale envisagée 5 000 XOF ;
- commission ASSIMÉ, frais affichés, limites de génération, quotas, vidéos incluses, promotions, éventuels services supplémentaires et politique d'hébergement ;
- conservation et règles de remplacement des brouillons, activation et refus des usages abusifs.

Vérifie l'habilitation, les valeurs et conséquences, snapshot et historique de chaque changement, date d'effet et audit. Ne change pas rétroactivement les achats ni les droits acquis. Préserve un brouillon déjà généré et toute offre encore valide lors du passage au paiement avant génération ; si elle est expirée, présente les nouvelles conditions explicitement. Une génération prépayée qui échoue doit faire l'objet de reprise contrôlée ou procédure de remboursement annoncée, sans double paiement.

### Finances, IA et exploitation
Affiche séparément nombres de comptes/brouillons/boutiques, taux de conversion observé, transactions confirmées, recettes d'activation, volume de ventes, commissions ASSIMÉ, frais réels, remboursements et reversements. Sépare monnaies et sandbox/production. Ne compte pas une commande impayée comme chiffre d'affaires.

Configure fournisseurs IA réellement disponibles (texte/vision, image, vidéo), coûts, budgets, file d'attente, limites, incidents, désactivation d'un fournisseur. N'expose jamais la valeur brute des secrets. Gère stockage, sécurité, événements, journaux expurgés, sauvegardes/restaurations, support et alertes.

Gère aussi l'annuaire des transitaires et transporteurs, leurs routes, coordonnées vérifiées, conditions, activation/désactivation et rapports d'incidents. Génère, révoque et suis les invitations uniques vers le portail partenaire, approuve les habilitations, surveille les demandes/devis/dossiers, remises au dépôt et étapes internationales réellement déclarées, ainsi que les preuves et litiges ; accès opérateur limité aux besoins du support.

**Le propriétaire sera le premier commerçant pilote.** Crée un parcours de test normal avec un compte/membership commerçant séparé et des permissions régulières, sans bypass super-admin. Vérifie toute son expérience avant d'ouvrir la plateforme à d'autres.

---

## 12. Sécurité, contrôle des coûts et GitHub privé

- Authentifie et autorise sur le serveur chaque action sensible ; RBAC, contrôle d'appartenance au tenant, session sécurisée, CSRF, validation/sanitation, limitation de requêtes, politiques DB si adaptées, protection XSS/injection, redirect/host sûrs.
- Isolation stricte des shops, médias, commandes, paiements, domaines, caches, jobs et exports. Teste activement qu'un marchand A ne peut accéder à B même en changeant l'identifiant ou sous-domaine.
- Les photos et vidéos des utilisateurs, les fichiers payants, données de clients et sauvegardes appartiennent au stockage de l'application prévu, pas au dépôt GitHub. Préserve originales et variantes, métadonnées, contrôle des usages, stockage privé et URLs signées pour ressources privées ; publication intentionnelle des médias publics seulement.
- Valide uploads (type, signature, poids, contenu et format sûr), taille des vidéos/images et files ; contrôle abus IA, budget par compte et global, génération idempotente, journalisation redigée et erreurs reproductibles.
- Aucun secret réel dans le code, le skill, ce prompt, le client, les journaux, les captures, les tests ou l'historique Git. Maintiens un fichier .env.example avec noms de paramètres sans valeurs. Configure secrets uniquement dans gestionnaire de secrets / environnement serveur sécurisé ; variables CI seulement pour tâches indispensables. Vérifie l'absence de fuite dans les diffs et bundles, et effectue scan avant livraison.
- Ne fais pas de déploiement public avant validation. Préproduction protégée et séparée des vrais clients. DNS et domaines vérifiés, HTTPS, cookies et caches tenant-safe.
- Utilise GitHub privé et un accès à portée limitée. Ne publie pas le code ni des données utilisateurs ailleurs. Si autorisé, crée des branches de travail et commits cohérents, mise à jour de PROJECT_STATE.md, revues et tests avant fusion. Ne réécris pas l'historique partagé, ne supprime pas le travail existant.
- Planifie sauvegardes, restauration, incidents et rollback. Consulte les exigences locales et prestataires applicables avant commercialisation, sans déclarer une certification non vérifiée.

---

## 13. Séquence impérative de développement et critères de passage

Utilise ces phases dans l'ordre logique des dépendances. Si certaines parties existent, vérifie-les au lieu de les réécrire. À chaque phase : inspecter, implémenter, exécuter, tester, corriger, noter les preuves et poursuivre la prochaine phase réalisable.

| Phase | Travail concret à réaliser | Validation minimale avant de la déclarer terminée |
|---|---|---|
| P0 — Prise en charge | Lire le skill/brief, inspecter dépôt, structurer le projet, documenter architecture, dépendances et risques | Fichiers présents, état de départ, commandes et limites consignés |
| P1 — Socle | Authentification, rôles, multi-tenant, DB/migrations, stockage, domaines, CI, secrets exemple | Application locale démarre réellement ; migrations/seed et tests isolation/auth réussissent |
| P2 — Moteur e-commerce | Catalogue, catégories, variantes, stock, pages, panier, commandes persistantes, calcul serveur | Achat de test complet, rejet falsification prix/stock, redémarrage sans perte, erreurs prévues |
| P3 — Générateur ASSIMÉ | Intake photos, analyse, 2–4 palettes, prompts dynamiques, images, image-vers-vidéo, responsive, thèmes déclaratifs, preview et draft | Deux secteurs génèrent des boutiques visuellement distinctes et fonctionnelles ; retour sur même draft ; médias vérifiés et fallback ; limite de création testée |
| P4 — Administrations | Panel simple commerçant et super-admin, gestion complète produits/catégories/images/vidéos, quotas et droits, configuration du modèle commercial | Ajout/modification depuis mobile, remplacement média sans perte catalogue, isolation, contrôle des rôles, audit des paramètres |
| P5 — Paiements et publication | Adaptateurs, sandbox, activation, commissions, webhooks, remboursements possibles, règlement, sous-domaines et deux modes de paiement | Transaction test et confirmation serveur, refus signature/montant erroné, déduplication, conservation offre/draft lors changement de politique, absence de charges réelles |
| P6 — Livraison et numérique | WhatsApp, retrait, livraison configurable, annuaire, invitations sécurisées et portail des transporteurs/transitaires, demandes/devis, chat, remise au dépôt, événements/notifs et preuve de livraison, téléchargement sécurisé | Parcours commande physique et numérique ; route incompatible bloquée ; invitation expirée/rejouée et accès croisés refusés ; parcours dépôt-transit-arrivée-remise et notifications ; aucun faux booking/paiement/suivi ; accès fichier impayé/autre tenant interdit |
| P7 — Qualité et sécurité | E2E, permissions, secrets, résilience, accessibilité, mobile/tablette/desktop, performances/images, backups, observabilité | Suite exécutée, preuves/screenshots lorsque possible, tests d'abus et restauration, gaps explicités |
| P8 — Préparation lancement | Installation depuis un clone propre, documentation, variables, migrations, seed, test pilot propriétaire, revue staging, procédures et rollback | Build reproductible, rapport réel, aucun blocage critique dissimulé, seulement publication autorisée et prestataires vérifiés |

N'active pas de pays, de rail de paiement, de fournisseur IA ou de partenaire transport uniquement parce qu'une interface l'affiche. Les fonctions non intégrées doivent être indiquées comme indisponibles ou sandbox. Achève les parties testables indépendamment des accès manquants, sans abaisser les critères du mode production.

---

## 14. Scénarios d'acceptation indispensables

Automatise les tests unitaires/intégration/E2E lorsque possible et complète par des scénarios manuels pertinents. Décris l'environnement, les commandes et résultats observés, pas des pourcentages inventés.

1. Un commerçant togolais crée une boutique de parfum à partir d'une photo authentique ; un second crée une boutique d'électronique ou de produits digitaux. Identités distinctes, rendu sur mobile et ordinateur, mêmes invariants de commerce.
2. Vérifie image originale, visuel hero, composition mobile/tablette/desktop, véritable vidéo issue du still si intégration autorisée, poster et image simple sur connexion lente. Si provider indisponible, fallback correctement étiqueté.
3. Les palettes restent dans la limite et les contrastes sont lisibles ; les polices sont adaptées, pas de dégradé décoratif excessif ni apparence uniforme.
4. Ajoute une catégorie, plusieurs produits, une variante, modifie les prix et descriptions, remplace image et vidéo depuis le panel. Vérifie persistence, données et commandes intactes.
5. Génère un draft gratuit, quitte, reviens après une nouvelle session et redémarrage, retrouve même boutique et médias ; tentative de deuxième création gratuite et double clic refusés sans destruction du premier draft ; droit d'abandon et quotas respectés.
6. Prévisualisation privée inaccessible aux non-autorisés et aux autres commerçants ; pas de véritable transaction client dans le brouillon.
7. Active la boutique en sandbox ; confirmation unique du paiement, montant et devise corrects, publication seulement sous conditions. Teste échec, expiration, duplicate/replay, retour navigateur non probant et remboursement supporté.
8. Le propriétaire change de mode FREE_PREVIEW_THEN_PAY à PREPAY_THEN_GENERATE pour les offres futures ; anciens droits et offres valides conservés ; échec de génération prépayée récupérable sans second débit ; droits et changements audités.
9. Achat produit physique : stock et prix vérifiés côté serveur, sélection d'option de livraison et transporteur réellement compatible, demande de devis ou expédition enregistrée ; pas de prix/délai/booking inventé. Le commerçant désactive ce module et garde une autre option valide. Vérifie invitation partenaire à usage unique, révocation, acceptation d'un devis, autorisation de la discussion, livreur local → confirmation de réception au dépôt par transitaire → arrivée dans le pays → remise confirmée avec preuve ou litige ; notifications uniques, visibilité et transitions par rôle ; aucun paiement logistique fictif, accès à un autre dossier refusé.
10. Achat ebook : téléchargement refusé sans paiement, délivré au véritable acheteur après confirmation, URL expirante, données autres tenants inaccessibles.
11. Tentative d'accès aux commandes, médias et administration d'un autre tenant, rôle falsifié et changements de reversement non autorisés bloqués. Vérifie uploads invalides, injections, limites de débit.
12. Le propriétaire peut gérer boutiques, prix, commissions, quotas, partenaires et incidents avec rôle approprié ; accès super-admin protégé, transactions historiques non modifiables arbitrairement.
13. Installations/build/migrations/seed depuis environnement propre ; tests des erreurs externes, reprise des jobs IA, sauvegarde/restauration, rollback média et version thème. Contrôle des secrets et performances mobile raisonnables.
14. Le propriétaire réalise le pilote complet en tant que commerçant normal. Aucun lancement commercial tant que les paiements, l'IA réelle, le domaine et les obligations critiques restant pertinentes n'ont pas été validés.

---

## 15. Livrables attendus

À l'issue du travail, fournir dans l'espace de développement autorisé :
- code source complet et maintenable de la plateforme et du moteur de boutiques ;
- dépendances verrouillées, scripts de démarrage, migrations et seed sans vraies données personnelles ;
- tests et scripts de validation réellement exécutables ;
- configuration de styles, composants et thèmes, prompts runtime versionnés, gestion médias, mécanisme d'extension des intégrations ;
- modèle de configuration sans secrets, instructions d'installation locale et de configuration sécurisée ;
- documentation architecture, schéma de données, flux paiements/activation, transporteurs, procédure préproduction/publication et incidents ;
- PROJECT_STATE.md à jour avec phases réalisées, preuves, commandes et résultats, blocages, compromis et actions restantes ;
- guide court du commerçant et de l'administrateur ;
- captures ou démonstrations réelles lorsqu'autorisé, et instructions pour reproduire les opérations.

Le propriétaire doit pouvoir reprendre le projet avec un autre agent à partir du dépôt, du skill, de ce prompt et de l'état sauvegardé sans devoir tout réexpliquer.

## 16. Consigne de départ et de clôture

Commence maintenant par l'inspection du contexte et du dépôt, puis réalise P0 et entame directement la première phase de code possible. Ne réponds pas seulement par une description du projet. Si une information initiale manque réellement, demande le strict minimum puis continue dès qu'elle est obtenue.

À chaque checkpoint, indique le travail réellement terminé, la phase en cours, les tests effectivement réalisés, les limites observées et la prochaine action précise. Reste rigoureux : une maquette n'est pas une plateforme, un mock n'est pas une intégration, et une intention n'est pas un résultat de test.

**Mission : construire ASSIMÉ de bout en bout, de façon progressive, vérifiable, sûre, réutilisable et exploitable par de vrais commerçants.**
