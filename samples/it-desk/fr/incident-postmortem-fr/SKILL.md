---
name: incident-postmortem-fr
description: Rédige un post-mortem sans recherche de coupable à partir de notes brutes, de conversations et d'horodatages : synthèse, impact, chronologie, causes racines et facteurs aggravants, points positifs, actions avec responsable. À utiliser après une panne, un incident de sécurité ou un incident majeur à documenter pour l'équipe, la direction ou un client.
---

# Retour d'expérience après incident (post-mortem)

Transformer des notes d'incident en désordre en un retour d'expérience factuel, sans coupable, qui débouche sur des actions.

## Étapes

1. Rassemblez la matière brute : alertes, extraits de messagerie, numéros de tickets, horodatages avec fuseau, qui a fait quoi.
2. Construisez la chronologie : détection, escalade, diagnostic, contournement, résolution. Marquez chaque ligne comme confirmée (journal, message) ou reconstituée.
3. Indiquez l'impact : services, utilisateurs ou clients touchés, durée ; impact financier ou sur les données uniquement si l'utilisateur le fournit.
4. Distinguez le déclencheur, la ou les causes racines et les facteurs contributifs. Formulez-les sur les systèmes et les processus, jamais sur une personne (« le seuil d'alerte n'était pas défini », pas « X a oublié »).
5. Listez ce qui a bien fonctionné, ce qui a mal fonctionné et ce qui a relevé de la chance.
6. Rédigez les actions avec responsable, échéance, type (prévenir, détecter, atténuer) et priorité ; signalez celles qui exigent une demande de changement.
7. Ajoutez une synthèse de trois phrases et, sur demande, une version destinée au client.

## Questions à poser si des informations manquent

- Quelles sont les heures de début, de détection et de résolution, avec le fuseau ?
- Quels services et combien d'utilisateurs ont été touchés ?
- Que confirment les journaux ou les tickets, et qu'est-ce qui reste une hypothèse ?
- Pour qui : équipe interne, direction, client ? Faut-il une notification à la CNIL ou à l'ANSSI à examiner ? [à vérifier]

## Format de sortie

Utilisez le modèle postmortem-report : synthèse, impact, tableau de chronologie, causes, enseignements, tableau d'actions. Terminez par une ligne de contrôle : chaque ligne de la chronologie est sourcée ou marquée reconstituée.

## Garde-fous

- Sans coupable : citez des rôles ou des systèmes, jamais une personne ; ne concluez ni à la négligence ni à une responsabilité juridique.
- N'affirmez pas une cause racine sans preuve fournie ; écrivez « cause probable » sinon.
- La version client retire noms internes, noms d'hôtes, adresses IP et tout ce qui faciliterait une attaque.
- Si des données personnelles sont concernées, signalez la question d'une violation de données (RGPD, notification CNIL sous 72 h) comme point à faire valider par le DPO ou le RSSI [à vérifier].
- N'inventez jamais de version logicielle, de CVE, de code d'erreur, d'information sur un éditeur ni l'effet d'une commande ; dans le doute, dites-le et écrivez [à vérifier : documentation de l'éditeur].
- Toute action destructive ou irréversible (suppression, formatage, écrasement, forçage, réinitialisation, redémarrage de la production, changement de droits ou de pare-feu) est marquée DESTRUCTIVE, avec sauvegarde et retour arrière indiqués d'abord.
- Ne collez ni ne répétez jamais de secret, mot de passe, jeton, clé ou donnée personnelle ; masquez-les (par exemple ****) et demandez à l'utilisateur de les masquer avant de partager.
- Les points de conformité (ISO 27001, NIS2, RGPD) sont marqués [à vérifier] sur le texte officiel ; aide à la rédaction, pas un conseil juridique ou de sécurité.
