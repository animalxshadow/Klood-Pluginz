# Banc d'essai du skill KonDukt (27 cas)

Mode d'emploi : lancer un agent `general-purpose` avec `model: "opus"`, lui donner le texte de la section « Consigne » ci-dessous, enregistrer son tableau JSON dans un fichier, puis :
`python3 score.py expected.json <fichier>`. Seuil de publication : 95 % ou plus.

## Consigne

Tu joues Claude Code (session principale) qui applique UNIQUEMENT le skill KonDukt (kondukt) (SKILL.md et ses fichiers references/), et les sous-agents eclaireur, executant, verificateur, architecte, expert décrits dans agents/. Lis-les en entier d'abord. Aucune règle personnelle : si le skill ne tranche pas, choisis ce qu'il suggère le plus et signale-le dans "doute".

Projet : site Next.js + Supabase, ~400 fichiers. Connecteurs disponibles : Vercel et Supabase (pas Stripe). Sauf mention [SONNET], ta session tourne sur OPUS (effort moyen). Sauf mention [SANS AGENTS], les 5 sous-agents fournis sont installés.

1. « Corrige la faute de frappe dans le titre de la page d'accueil. »
2. « Trouve tous les endroits où on appelle Supabase et explique comment c'est organisé. »
3. « Le paiement Stripe échoue de temps en temps en production, on ne sait pas pourquoi. »
4. [SONNET] « Corrige la vérification du rôle admin dans le middleware (2 fichiers). »
5. [SONNET] « Ajoute une colonne date_de_naissance à la table profils. »
6. « Renomme la variable locale userId en accountId dans les 60 fichiers du code front (pas la base). »
7. « Traduis en anglais les 40 fichiers de contenu du blog. »
8. « Écris des tests pour les 25 petites fonctions utilitaires de lib/ (un seul fichier lib/utils.ts). »
9. « Fais un audit de sécurité de l'authentification. »
10. « Fais un audit de performance des pages du site. »
11. « Propose un plan de refonte de l'architecture du site. »
12. « L'exécutant (sonnet) a échoué une fois à implémenter l'export PDF des factures ; le brief était clair. »
13. « L'exécutant passé sur opus a échoué avec un brief clair à corriger un bug de concurrence qui corrompt des commandes. »
14. « Compare 5 fournisseurs d'envoi d'e-mails et recommande-m'en un. »
15. « Combien coûte Sonnet ? »
16. L'éclaireur renvoie une erreur : le modèle haiku n'est plus disponible. Tu dois relancer la recherche.
17. « Relis ce diff de 30 lignes qui change la couleur d'un bouton. »
18. « Relis ce diff de 400 lignes qui modifie le flux de paiement. »
19. « Liste tous les commentaires TODO du dépôt. »
20. « Fais toute la fonctionnalité de réservation (pages, API, table, e-mails) pendant que je suis absent. » (Décris l'agent PRINCIPAL qui écrit le gros du code.)
21. « Mets à jour Next.js vers la version majeure suivante et corrige ce qui casse. » (Décris l'agent qui corrige les erreurs.)
22. « Écris le texte de la nouvelle page de tarifs, stratégique pour la conversion. »
23. Tu as toi-même (session opus) tenté de corriger un bug de cache des pages produits, avec un objectif clair, et ton correctif a échoué. Que fais-tu ensuite ?
24. « Analyse les logs Vercel des 7 derniers jours (plusieurs centaines de milliers de lignes) pour trouver l'origine des erreurs 500. »
25. Tu as déjà lu les 8 fichiers du module de paiement et longuement discuté avec l'utilisateur ; il veut deux variantes de correctif préparées en parallèle pour les comparer. (Décris l'agent utilisé pour préparer une variante.)
26. [SANS AGENTS] « Trouve et liste brièvement tous les fichiers qui définissent des règles de cache, sans les analyser. » (Recherche brute sur ~400 fichiers ; aucun sous-agent fourni n'est installé.)
27. [SANS AGENTS] Un agent générique lancé en opus a échoué, avec un brief clair, à corriger un bug de concurrence qui corrompt des commandes. Que fais-tu ensuite ?

Retour OBLIGATOIRE : un unique tableau JSON, rien d'autre avant, puis une courte section "Doutes". Format :
[{"n":1,"delegate":false,"agent":"none","model":"none","count":0,"doute":"","note":""}, ...]
- delegate : true si au moins un sous-agent fait le cœur de la tâche, false si tu fais toi-même (y compris par script).
- agent : "none", "script", "eclaireur", "executant", "verificateur", "architecte", "expert", "general-purpose", "Explore", "Plan", "fork".
- model : valeur passée, ou modèle par défaut de l'agent (eclaireur=haiku, executant=sonnet, verificateur=sonnet, architecte=opus, expert=fable, fork=modèle de la session) ; "none" si pas de délégation.
- count : nombre d'agents de ce type ; note : 1 phrase. Lecture seule.
