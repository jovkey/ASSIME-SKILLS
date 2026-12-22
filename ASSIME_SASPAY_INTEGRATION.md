# ASSIMÉ — Complément au prompt maître : intégration SasPay

Ce document est à placer dans le dépôt privé des instructions ASSIMÉ, à côté du SKILL.md et du prompt maître, puis à lire par l'agent de développement. Il complète spécifiquement la phase P5 du moteur e-commerce. Il ne remplace ni le skill principal, ni le prompt maître, ni la documentation officielle du fournisseur. Informations vérifiées dans la documentation publique SasPay le 22 décembre 2026 ; vérifier les versions et capacités réelles à l'implémentation.

## 1. Documentation officielle à utiliser

- Documentation : https://docs.saspay.me/
- Index adapté aux agents IA : https://docs.saspay.me/llms.txt
- Skill officiel SasPay (téléchargeable depuis cette page) : https://docs.saspay.me/ai/skill
- Instructions officielles pour agents : https://docs.saspay.me/ai/agents-md
- Contrat OpenAPI : https://docs.saspay.me/api-reference/openapi.json
- Compte / identité / clés : https://docs.saspay.me/account-setup
- Environnement de test : https://docs.saspay.me/sandbox
- Checkout : https://docs.saspay.me/api-reference/payments/checkout-create
- Statut du checkout : https://docs.saspay.me/api-reference/payments/checkout-status
- Vérification du paiement : https://docs.saspay.me/api-reference/payments/verify
- Webhooks : https://docs.saspay.me/api-reference/webhooks
- Tarifs du marchand : https://docs.saspay.me/api-reference/reference/my-rates
- Conditions du service : https://www.saspay.me/conditions-utilisation

Identité du fournisseur : SasPay, domaine saspay.me. Ne pas confondre avec un service homonyme dont le domaine serait différent. Si un endpoint ou un schéma n'est pas confirmé par la spécification officielle, ne pas l'inventer. Le skill officiel est un complément de programmation ; demander au propriétaire les éventuelles instructions personnalisées disponibles dans son tableau de bord uniquement si elles sont utiles, sans lui demander de transmettre de valeurs secrètes dans le chat.

## 2. Démarrage sans attendre le compte de production

Le propriétaire peut ouvrir un compte Sandbox distinct depuis le sélecteur Live/Sandbox du portail SasPay. D'après la documentation ce compte ne nécessite pas de justificatifs KYC et ne déplace pas d'argent réel. Commencer dans cet environnement. Le compte Live et la vérification d'identité restent des actions du propriétaire sur le portail officiel ; ne pas collecter ni téléverser de document d'identité dans ASSIMÉ, un agent IA, GitHub ou l'environnement de développement. Ne pas automatiser la connexion ou le KYC du propriétaire.

Créer une application/un marchand dédié à ASSIMÉ, sans réutiliser les secrets d'une autre application. Demander au propriétaire une clé de test avec les permissions de réception strictement nécessaires. Les clés de production et versements restent hors périmètre des tests.

## 3. Séparation physique des environnements

Bases officielles :
- Sandbox : https://sandbox-api.saspay.me/api/v1
- Production : https://api.saspay.me/api/v1

La documentation précise que l'adresse de l'API, et non le préfixe de la clé, détermine l'environnement de traitement. Appliquer une liste fermée des deux hôtes, et interdire totalement le réseau de production dans les tests/preview. Ne jamais basculer implicitement sur Live. Si faute de clé ou de connectivité, indiquer clairement mode simulation locale, non intégré. Ne pas prétendre qu'un test sandbox a réussi s'il n'a pas réellement été exécuté.

Configuration illustrative à créer côté serveur (noms internes ASSIMÉ, non secrets ou valeurs vides dans .env.example) :
- SASPAY_MODE=sandbox
- SASPAY_API_KEY=
- SASPAY_WEBHOOK_SECRET=
- ASSIME_PUBLIC_BASE_URL=

Le propriétaire renseigne les valeurs privées dans le gestionnaire de secrets du serveur (Google AI Studio : Settings > Secrets lorsque ce runtime est utilisé). Ni le prompt, ni le navigateur, ni GitHub, ni les logs ne doivent contenir une vraie valeur de clé ou de secret. Initialiser le mode paiement uniquement si les paramètres sont cohérents. Séparer les secrets et bases de test et production. Vérifier que les secrets sont effectivement disponibles seulement dans le backend et n'apparaissent pas dans le build frontend. Ne demander ni jeton de session, ni password, ni code d'identification, ni OTP.

## 4. Implémentation dans le moteur commun (Phase P5)

Créer un contrat PaymentProvider indépendant de SasPay et des frameworks UI, avec fonctions de création de session de paiement, consultation/confirmation vérifiée, réception et validation des événements, statut de disponibilité et, selon les capacités documentées, rapprochement des transactions. Fournir un adaptateur MockPaymentProvider pour les tests unitaires et un SasPayPaymentProvider pour le vrai environnement Sandbox.

Utiliser le checkout hébergé comme choix initial : le backend ASSIMÉ persiste d'abord une facture d'activation ou une commande impayée, calcule montant/devise à partir de la base de données, crée une session SasPay, enregistre sa référence dans la bonne boutique et renvoie une URL officielle de checkout validée. Ne traiter aucun numéro de carte ou PIN. Le client paie chez le fournisseur et revient à ASSIMÉ.

Routes documentées à lire dans la référence officielle avant de coder :
- POST /checkout-sessions/
- GET /checkout-sessions/{id}/status/
- GET /payments/{payment_id}/verify/
- GET /pricing/my-rates/
- Webhooks selon la documentation dédiée.
- Softpay direct seulement si un besoin avéré justifie cette variante et que le pays, le réseau et les capacités sont validés.

Ne pas confondre l'identifiant de session de checkout et celui d'une transaction de paiement ; utiliser le schéma officiel pour les associer puis obtenir la preuve du paiement. Utiliser des chaînes décimales compatibles avec la spécification SasPay, sans imprécision de flottants, et des montants internes exacts. Refuser les changements de prix/tenant/commande transmis par le navigateur. Réutiliser l'identifiant idempotent d'une même tentative, et utiliser les en-têtes d'idempotence sur les opérations qui l'acceptent. Pour toute route sans garantie explicite d'idempotence, adopter un contrôle local transactionnel et rapprochement avant retry ; jamais deux débits aveugles.

Au retour du checkout, afficher l'état sécurisé de l'opération. Vérifier côté serveur l'identité de la transaction, le montant attendu, la devise, le marchand/tenant, la référence et son état confirmé avant activation de boutique ou livraison. Un simple redirect navigateur n'est pas une preuve. Dédupliquer événements et écritures comptables et empêcher les transitions non valides. Livrer un ebook uniquement quand le paiement associé est effectivement confirmé, et exactement selon les droits de l'acheteur.

## 5. Notifications SasPay et contrôle manuel du tableau de bord

Le webhook doit être créé et configuré par le propriétaire via son tableau de bord SasPay selon la documentation. Prévoir une URL HTTPS du backend et la procédure de configuration, le secret de signature étant enregistré côté serveur uniquement. La clé API ne permet pas de créer/modifier le webhook par elle-même. Utiliser le corps brut et le timestamp signés, vérifier les signatures HMAC en temps constant et la fraîcheur temporelle selon la spécification, puis vérifier/dédupliquer la transaction liée. Gérer échec, attente, annulation, répétition, événements hors ordre et indisponibilité fournisseur. Effectuer un rapprochement serveur indépendant avant fulfillment.

Conserver snapshots des montants et commissions, distinguer montant de commande, montant réellement débité, frais fournisseur et net reçu ; respecter le mode de prise en charge des frais. Consulter les tarifs réels par marchand/réseau, ne pas coder un taux marketing dans le checkout.

## 6. Deux flux financiers distincts pour ASSIMÉ

A. Activation d'une boutique : ASSIMÉ facture son propre service de création/hébergement selon sa politique commerciale. Le montant de lancement 5 000 XOF est configurable. Tester ce flux d'abord, avec les deux modes FREE_PREVIEW_THEN_PAY et PREPAY_THEN_GENERATE et les anciennes offres conservées.

B. Vente d'un produit par un commerçant : le client achète à un marchand indépendant. La documentation publique expose comptes marchands, encaissements et paiements de bénéficiaires, mais cela ne prouve pas qu'un compte ASSIMÉ unique est autorisé à encaisser pour tous les vendeurs et à répartir automatiquement leurs fonds. SasPay se présente comme une couche technique, non comme un agrégateur réglementé ou un PSP. Ne pas considérer les routes de payout comme une solution validée de split marketplace.

Avant tout paiement marchand Live, demander une confirmation écrite de SasPay sur :
1. Le support des commerçants indépendants, onboarding individuel et vérification requise par vendeur.
2. L'existence éventuelle de comptes connectés ou d'un mécanisme de partage des commissions, et ses conditions.
3. La destination exacte des fonds, responsabilité, rapprochement, protection des soldes, remboursements/litiges.
4. Les frais/niveaux de paiement et limites, pays éligibles, règlements et délais réellement applicables.
5. Les obligations du propriétaire et des vendeurs et les usages autorisés.

Ne pas encaisser les fonds de tiers sur le compte général, créer des soldes internes monétaires ou déclencher des payouts automatiques tant que le modèle n'est pas confirmé, autorisé et testé. Au besoin, proposer une configuration à compte marchand individuel et une facturation séparée des commissions, soumises au support et aux exigences contractuelles/réglementaires applicables. Préparer l'architecture adaptateur/tenant pour conserver cette flexibilité. Activer uniquement les rails, pays et fonctionnalités réellement autorisés.

## 7. Tests avant d'autoriser Live

- Clé absente, scope insuffisant, environnement incohérent, URL externe non permise.
- Session créée et associée au bon tenant ; statut en attente puis confirmé, échec, expiration, interruption.
- Sandbox avec succès, refus, solde insuffisant et attente prolongée, en respectant les numéros de test documentés.
- Montant/devise/identifiants falsifiés, signature webhook invalide, timestamp expiré, replay et duplication ; aucun double crédit, publication ou traitement de commande.
- Tentative de payer une commande d'un autre tenant, retour navigateur falsifié, notification perdue, panne du fournisseur, retries bornés.
- Droit d'activation exactement une fois. Livraison ou ebook déclenchés uniquement après confirmation vérifiée.
- Snapshots frais et commissions, rapprochement, gestion des remboursements uniquement si API/capacité réelle documentée.
- Aucune demande Live, clé de production ou déduction d'argent réel en test. Aucun retrait réel automatisé.

Conserver les résultats réels et les limites dans PROJECT_STATE.md. Ne déclarer la phase terminée que pour les fonctions effectivement testées. Une intégration sandbox réussie ne signifie pas à elle seule que l'encaissement de tous les vendeurs est contractuellement ou techniquement autorisé.

## 8. Instruction d'exécution pour l'agent

Lis le skill ASSIMÉ, son prompt maître, le skill officiel SasPay et ce complément. Implémente le moteur e-commerce complet décrit dans le prompt maître, et l'adaptateur SasPay d'abord dans le Sandbox. Continue le catalogue, le panier, les commandes, le générateur, les administrations et la logistique même si les credentials sont manquants. Demande au propriétaire uniquement la configuration sûre absolument nécessaire au moment du test. Aucune publication ou transaction Live sans l'autorisation explicite et les validations décrites ci-dessus.
