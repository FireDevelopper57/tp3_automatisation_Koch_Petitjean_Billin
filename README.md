# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

## Équipe

| Nom               | Rôle         |
| ----------------- | ------------ |
| Koch Léa          | développeur  |
| Petitjean Gabriel | développeur  |
| Billin Jimmy      | Propriétaire |

## Production

URL : <https://github.com/FireDevelopper57/tp3_automatisation_Koch_Petitjean_Billin>

## Lancer le projet en local

commandes Podman :

```bach
  podman exec -i excuses-db psql -U excuses -d excuses -c "SELECT id, categorie, votes, texte FROM excuse;"

 id | categorie | votes |                            texte                            
----+-----------+-------+-------------------------------------------------------------
  1 | PROD      |    12 | Ça marchait sur ma machine.
  2 | PROD      |     9 | C'est un problème de cache, videz-le et réessayez.
  3 | TESTS     |     7 | Le test est instable, il passe une fois sur deux.
  4 | GIT       |    15 | J'ai fait un git push --force sans le faire exprès.
  5 | GIT       |     3 | Il y avait un conflit de merge invisible dans le lockfile.
  6 | REUNION   |     5 | Je n'avais pas reçu l'invitation à la réunion.
  7 | CLIENT    |     9 | Le client a changé le besoin hier soir, après la livraison.
  8 | MATERIEL  |     0 | Mon ordinateur a redémarré tout seul pour une mise à jour.
(8 rows)
```

```bach
podman ps

CONTAINER ID  IMAGE                          COMMAND     CREATED         STATUS         PORTS                   NAMES
c849fcb749d3  docker.io/library/postgres:16  postgres    22 seconds ago  Up 23 seconds  0.0.0.0:5432->5432/tcp  excuses-db
```

```bach
podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql
podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql

CREATE TABLE
INSERT 0 8
```

***

`npm install` :

```bach
npm warn deprecated eslint@9.39.5: This version is no longer supported. Please see <https://eslint.org/version-support> for other options.

added 407 packages, and audited 408 packages in 35s

155 packages are looking for funding
run `npm fund` for details

found 0 vulnerabilities
```

`npm run dev` :

```bach
> boite-a-excuses\@1.0.0 dev
> next dev

▲ Next.js 16.5.1 (Turbopack)

* Local:         <http://localhost:3000>

* Network:       <http://10.255.255.254:3000>

* Environments: .env.local
  ✓ Ready in 553ms
  ✓ Running next.config.ts took 101ms
  Attention: Next.js now collects completely anonymous telemetry regarding usage.
  This information is used to shape Next.js' roadmap and prioritize features.
  You can learn more, including how to opt-out if you'd not like to participate in this anonymous program, by visiting the following URL:
  <https://nextjs.org/telemetry>

✓ Generated AGENTS.md for AI agents. Set `agentRules: false` in next.config to disable.
✓ Generated upgrade instructions in AGENTS.md. Set `experimental.agentUpgrade: false` in next.config to disable.
GET / 200 in 976ms (next.js: 383ms, application-code: 593ms)
```

`.env.local`:

```env
DATABASE_URL=postgresql://excuses:excuses@localhost:5432/excuses
```

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité             | Local  | Production |
| -------------------------- | ------ | ---------- |
| F1 — Lister les excuses    | conforme<br /> | conforme<br />     |
| F2 — Ajouter une excuse    | conforme<br /> | conforme<br />     |
| F3 — Voter                 | conforme<br /> | conforme<br />     |
| F5 — Dégainer une excuse   | conforme<br /> | conforme<br />     |
| F6 — Filtrer par catégorie | conforme<br /> | conforme<br />     |
| F7 — Point de santé        | conforme<br /> | conforme<br />     |

## Réponses aux questions de la partie 1

**Q1 :** Supprimez le conteneur (podman rm -f excuses-db), puis recréez-le avec la même commande. Les excuses sont-elles toujours là ? Pourquoi ?

***les excuses ne sont plus là après la suppression du conteneur car c'est dans celui ci qu'on a la base de données et donc qu'on peut voir les données comme les excuses***

**Q2 :** Le fichier .env.local n'apparaît pas dans git status. Pourquoi ? Quel fichier est commité à la place, et à quoi sert-il ?

***le fichier .env.local est un fichier sensible avec des mots de passe et login pour la base de données. il n'est donc pas affiché sur git ou dans le*** `git status` ***grâce au .gitignore qui permet d'inscrir des nom de fichiers et dossiers qui vont être ignoré par git pour éviter qu'ils ne soient publiés sur le dépôt git pour ne pas le surchargé ou évité les failles de sécurité.***

## Capture : fusion bloquée par la CI

[https://github.com/FireDevelopper57/tp3_automatisation_Koch_Petitjean_Billin/pull/3#issuecomment-7915365418](https://github.com/FireDevelopper57/tp3_automatisation_Koch_Petitjean_Billin/pull/3#issuecomment-7915365418)
