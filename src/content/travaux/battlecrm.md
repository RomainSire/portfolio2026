---
titre: "BattleCRM"
nature: "Réalisation"
organisation: "Personnel"
secteur: "Outil pour développeurs indépendants"
periode: "2026"
accroche: "Un CRM qui met en duel deux façons de se présenter, et tranche même avec trop peu de contacts pour un test classique."
role: >-
  Tout, de la conception à la mise en production : le modèle du domaine, l'UX,
  le code, l'hébergement. Je suis aussi le premier utilisateur.
ordre: 5
visuel: "../../assets/work/battlecrm.webp"
vignette: "../../assets/work/battlecrm-vignette.webp"
visuelAlt: "Page d'accueil de BattleCRM : trouver la façon de se présenter qui marche, même avec peu de contacts."
stack: ["TypeScript", "React", "Hono", "PostgreSQL", "Astro"]
contraintes:
  - titre: "Trop peu de contacts pour un test classique"
    texte: >-
      Un développeur indépendant contacte quelques dizaines de personnes par
      mois, pas des milliers. Avec 10 à 25 essais par variante, un test A/B
      fréquentiste ne conclut presque jamais. Il fallait une règle qui tranche
      à ces volumes, et qui dise clairement ce qu'elle sait et ce qu'elle ne
      sait pas.
  - titre: "Des données qui ne doivent jamais se croiser"
    texte: >-
      Chaque utilisateur garde ses contacts, ses notes et son historique. Une
      seule requête qui oublie de filtrer par utilisateur suffirait à montrer
      les données de quelqu'un d'autre. Et le code serait écrit en grande
      partie par des agents IA : je ne pouvais pas faire reposer l'isolation
      sur la discipline de chaque requête.
decisions:
  - titre: "Une règle de victoire bayésienne, sans verrou"
    texte: >-
      Chaque duel, appelé Battle, est tranché par un modèle bêta-binomial,
      calculé de façon exacte : il est concluant quand la probabilité qu'une
      façon de se présenter batte l'autre atteint 85 %. Des garde-fous
      encadrent ce verdict : un minimum d'essais avant de conclure, et un
      horizon fixé dès l'ouverture. La règle désigne parfois un vainqueur entre
      deux variantes équivalentes, et je l'accepte : se tromper coûte peu, le
      titre est remis en jeu à la Battle suivante. C'est l'utilisateur qui
      clôture, jamais l'app.
  - titre: "L'isolation tenue par la base elle-même"
    texte: >-
      Chaque requête filtre par utilisateur dans le code, et la Row Level
      Security de PostgreSQL rattrape celle qui l'aurait oublié. L'API se
      connecte avec un rôle qui ne possède aucune table. Les clés étrangères
      sont composites pour fermer ce que la RLS ne voit pas.
  - titre: "Un seul TypeScript, des règles partagées"
    texte: >-
      Les règles du domaine vivent dans un paquet pur, sans entrées-sorties,
      importé par l'API, l'application et la page d'accueil. La jauge à l'écran
      et le verdict du serveur donnent donc toujours le même chiffre. L'app
      installée sur téléphone se consulte hors ligne, mais n'enregistre rien
      sans connexion : pas de synchronisation à arbitrer.
resultat: >-
  L'app tourne en production depuis octobre 2026. Elle est bilingue, avec un
  thème clair et un thème sombre, installable sur téléphone, et accompagnée
  d'une extension Firefox qui lit les profils LinkedIn. Chaque version passe
  par un tag : la CI rejoue environ 1 500 tests, le déploiement attend que
  l'app réponde et revient en arrière seul si elle échoue. Les choix
  structurants sont consignés dans 14 ADR.
liens:
  - label: "Voir le site"
    url: "https://battlecrm.romainsire.com/"
  - label: "Application"
    url: "https://app.battlecrm.romainsire.com/"
    note: "Inscriptions fermées."
  - label: "Voir le code"
    url: "https://github.com/RomainSire/BattleCRM"
---

Pour trouver une mission, un développeur indépendant contacte des ESN et des
clients finaux, et il essaie plusieurs façons de se présenter : un mail avec le
CV joint, un message LinkedIn personnel, un appel. BattleCRM suit ces contacts
et met deux façons de faire en duel. Il dit quand l'une marche probablement
mieux que l'autre.
