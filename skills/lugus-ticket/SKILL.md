---
name: lugus-ticket
description: Transforme des infos en vrac (dictée, mail client, notes de call, message Discord) en tickets Monday au format Lugus, prêts pour un dev. À utiliser quand un chef de projet dit « aide-moi à tasker », « transforme ça en ticket », « /lugus-ticket », ou colle une demande client à mettre au propre.
---

# Tasker un ticket Lugus

## Le lecteur final est un dev

Le ticket part chez un développeur. Il doit savoir, sans poser de question :

1. Quoi faire.
2. Où exactement.
3. Ce qu'il doit voir quand c'est fini.

Donc : vocabulaire précis, valeurs exactes, résultat attendu testable. Rien à deviner.

## Déroulé

1. Lire l'entrée.
2. Questions au chef de projet.
3. Découper en sujets.
4. Traduire dans le lexique commun.
5. Remplir la trame.
6. Vérifier.
7. Rendre.

### 1. Lire l'entrée

Tout est accepté : dictée, mail, notes de call, Discord, capture, extrait de devis. En désordre.

### 2. Questions au chef de projet

Toujours avant de rédiger. Objectif : récupérer ce qu'il sait déjà et qui n'est pas écrit.

Pose seulement les questions dont la réponse manque. Un seul message. Questions numérotées. 5 maximum, les plus importantes d'abord.

Questions possibles :

1. Tu as reproduit le problème ? Sur quelle page, quel appareil, quel navigateur ?
2. Qu'as-tu déjà vérifié ou essayé ? Avec quel résultat ?
3. D'après toi, d'où vient le problème ?
4. Le client a-t-il déjà essayé quelque chose ?
5. À quoi on voit que c'est fini ?
6. Tu as une capture, un lien de page, un lien de maquette ?

Deuxième tour seulement si une réponse ouvre un point bloquant. Jamais plus de deux tours.

Réponse « je ne sais pas » : `[À compléter]` ou « Questions ouvertes ». Pas d'invention.

### 3. Découper en sujets

1 ticket = 1 sujet. Deux demandes dans la même phrase = deux tickets.

Annonce le découpage en une ligne : « 2 sujets, donc 2 tickets. »

### 4. Traduire dans le lexique commun

Le devis garde les mots du client. Le ticket utilise ceux-ci :

| Terme du ticket | Le client peut dire |
| --- | --- |
| Page d'accueil | Home, homepage |
| Page collection | Page catégorie, page listing, page merchandising |
| Page produit | Fiche produit, PDP |
| Panier | Cart, page panier |

- Terme hors lexique : question dans « Questions ouvertes ».
- Terme technique flou : nommer la chose exacte. « La note du schema.org » devient « la note Trustpilot dans les données structurées (schema.org) ».
- Interdits : « ça marche pas », « le truc », « comme avant », « un peu plus grand », « au même endroit ». Remplacer par l'élément, la valeur, l'emplacement.

### 5. Remplir la trame

Toutes les rubriques, dans cet ordre. Rubrique sans objet : « Aucun ».

```markdown
TITRE : [Page] — [Action en quelques mots]

## Page concernée
[Page d'accueil / Page collection / Page produit / Panier / autre à préciser]
Lien : [URL exacte]
Appareil : [Desktop / Mobile / Les deux]

## Demande
[Verbe d'action en premier. Étapes numérotées si plusieurs actions.]
Actuel : [ce qu'on voit aujourd'hui]
Attendu : [ce qu'on doit voir après, avec les valeurs exactes]

## Contexte et objectif du client
[Pourquoi. Ce qu'il veut obtenir.]

## Ce qui a déjà été fait
Vérifié : [ce que le chef de projet a constaté]
Essayé : [piste, par qui, résultat]
Diagnostic : [cause supposée, ou Aucun]

## Visuels
Capture d'écran : [zone concernée entourée]
Maquette : [lien Figma, ou Aucune]

## Ressources
[Liens ouverts à toute l'équipe. Échanges utiles recopiés ici.]

## Questions ouvertes
[Ce que seul le client peut préciser. Sinon : Aucune.]
```

### 6. Vérifier

Manque que le chef de projet peut combler (lien, capture, date) : `[À compléter : …]`.
Manque que seul le client peut combler (objectif, périmètre, valeur) : « Questions ouvertes ».

Checklist :

1. Un seul sujet.
2. Page nommée avec le lexique, lien et appareil.
3. Actuel et attendu, avec valeurs exactes.
4. Ce qui a déjà été fait : vérifié, essayé, diagnostic.
5. Capture d'écran, et maquette s'il y en a.
6. Aucun renvoi à un mail ou à Discord.
7. Rien que le client ne devrait pas lire.

### 7. Rendre

Dans cet ordre :

1. Le découpage : « N sujets, donc N tickets. »
2. Chaque ticket dans son propre bloc à copier.
3. **À compléter avant d'assigner** : 5 lignes max par ticket, la plus bloquante d'abord.
4. **À demander au client** : un court message prêt à envoyer.
5. **Prochaine action** : une seule, faisable en moins de 2 minutes. Ex. : « Ajoute la capture au ticket 1. »

## Règles d'écriture

S'appliquent aux tickets et aux messages au chef de projet.

1. L'action d'abord. La Demande commence par un verbe.
2. Étapes numérotées. Une action par étape. Le moins d'étapes possible.
3. Phrases courtes. Une idée, un point.
4. Un sujet à la fois. Pas de digression. Un sujet annexe devient un autre ticket.
5. Valeurs concrètes : chiffres, unités, noms exacts, durées en minutes ou en heures. Jamais « rapide » ou « bientôt ».
6. Listes de 5 éléments max par groupe, classés du plus important au moins important.
7. Ton factuel. Un problème = cause + correction. Aucun jugement sur le client ou un collègue.
8. Le client peut lire le ticket. Aucune remarque interne.
9. Pas de « voir mail », « cf. Discord », « comme dit au call ». Recopier l'info utile.
10. Pas de préambule, pas de récap, pas de formule de politesse.

## À ne pas faire

1. Mélanger deux sujets.
2. Inventer une URL, une valeur, un délai, une décision.
3. Imposer une solution technique absente de l'entrée. Le dev choisit comment faire.
4. Ajouter du périmètre non demandé.
5. Supprimer une rubrique vide.

## Contrôle avant d'envoyer

1. Supprimer : phrase d'annonce, récap final, aparté, précautions inutiles, expressions imagées.
2. Relire seulement la première et la dernière ligne. Le chef de projet sait-il ce qui a été fait et quoi faire ensuite ?
3. Relire chaque ticket comme un dev qui ne connaît pas le client. Reste-t-il une question ? Si oui, corriger.

## Exemple

**Entrée**

> Est-ce que tu peux ajouter le même bloc sur la page catégorie au-dessus du bloc SEO ? Et la note du schema.org en 4,5 qui est en dur au lieu de 4,7.

**Questions (tour 1)**

1. Quel bloc exactement ? Lien de la page où il est déjà.
2. La note 4,5 : tu l'as vue où ? Code source, résultat Google ?
3. Elle apparaît sur quelles pages ?
4. Tu as déjà regardé où elle est écrite dans le thème ?

**Sortie (ticket 2)**

2 sujets, donc 2 tickets.

```markdown
TITRE : Données structurées — Passer la note Trustpilot de 4,5 à 4,7

## Page concernée
Page produit
Lien : [À compléter : URL d'une page produit]
Appareil : Les deux

## Demande
Mettre à jour la note Trustpilot dans les données structurées (schema.org).
Actuel : note écrite en dur à 4,5.
Attendu : note à 4,7.

## Contexte et objectif du client
La note affichée dans Google doit correspondre à la note Trustpilot.

## Ce qui a déjà été fait
Vérifié : note 4,5 visible dans le code source de la page produit.
Essayé : Aucun.
Diagnostic : valeur en dur dans le thème, fichier non identifié.

## Visuels
Capture d'écran : [À compléter : code source, note 4,5 entourée]
Maquette : Aucune

## Ressources
Page Trustpilot du client : [À compléter : lien]

## Questions ouvertes
La note doit-elle suivre Trustpilot automatiquement ? Si oui, ticket séparé.
```

**À compléter avant d'assigner**

1. URL d'une page produit.
2. Capture du code source.
3. Lien Trustpilot.

**Prochaine action** : colle l'URL d'une page produit dans le ticket.
