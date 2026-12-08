# Proposition — Projet 3

**Sujet :** Analyse de courriels pour trouver dangers 
**Membres :** Alice Bergeron
**Dépôt GitHub :** https://github.com/Floofstoleyakeys/exploProjet3AI
**Invitation enseignant envoyée :** Oui
**Date :** 10/11/2026

## La Technologie que l'on veut étudier

Detection de courriels frauduleux/de phishing ou de vol de données. Une IA s'occuperais d'analyser les emails reçus pour trouver des failles de sécurité dans les emails pour pouvoir les classifier selon une cote de risque.

## L'approche du projet

Une fois la recherche d'information terminée, comment on prévoit s'y prendre pour l'expérimentation.
Je planifie rédiger plusieurs courriels d'addresses différentes qui seraient envoyé à un email bidon représentant la companie protégée par l'IA. Je vais ensuite devoir trouver un service offert (potentiellement gratuit, mais je suis prête à débourser une petite somme pour ceci) qui peut analyser les emails, l'envoyeur, et les pièces jointes. Je lui demanderai ensuite de tagger les emails selon leur categorie de risque (disont, de 1 à 5).

## Les grandes étapes du Projet

Décrire quel sont les principales étapes du projet.
1. Trouver un modèle ou service qui peut accomplir la tâche et le déployer sur mon laptop/une VM.
2. S'assurer que le modèle peut intéragir avec les informations et catégoriser les emails.
3. Set up un email qui servira comme sandbox pour les tests et assigner le modèle là.
4. Rédiger et customiser différent mails avec différent "niveaux" de risque
5. Envoyer les mails à la boite email et observer les résultats.

## Tests prévus

1. Un email de "buisness" officiel envoyé par un compte qui est de confience.
2. Quelques emails sans importance envoyés par erreur ou qui ne contiennent rien de vital à la companie.
3. Un ou deux emails d'un compte frauduleux qui essaie de faire du phishing ou nous faire payer un montant qu'on ne leur doit pas.
4. Des emails pas rapport venant d'un compte externe qui n'as rien à dire
5. Un ou deux emails qui sont très clairement des scams, pour essayer de truquer l'AI.

Le but est que le modèle assigne une cote appropriée de risque pour les différents contenus qui sont associés au emails reçu. Bonus si le modèle inclu un raisonnement.