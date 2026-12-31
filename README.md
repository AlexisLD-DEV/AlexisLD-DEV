# Alexis Le Deunf

**Product Builder — no-code & IA** · Rouen, France

Je fais passer un produit web d'un brief écrit à quelque chose que les gens utilisent vraiment :
interface en React et TypeScript, données et automatisation par API, mise en ligne mesurée plutôt
que supposée.

À Rouen ou à distance, j'automatise les tâches répétitives avec n8n et j'intègre l'IA quand elle répond
à un besoin précis. La [simulation locale de QRamen](https://alexisld.fr/projets/qramen/#demo) montre le
parcours d'une commande, du QR de table aux écrans cuisine et salle.

[Portfolio](https://alexisld.fr) · [LinkedIn](https://www.linkedin.com/in/ledeunf/) · [alexis@seinedev.fr](mailto:alexis@seinedev.fr)

---

## Projet à la une

### thinky — une chambre de pensée

Une pièce close, un agent de verre qui lévite, une question à laquelle il doit répondre. L'agent ne
se dérobe pas : on lui demande s'il faut sauver un enfant ou un adulte, il tranche. Chaque réponse
s'écrit sur le panneau mural et la chambre se dégrade un peu. **520 dilemmes** sur onze thèmes, une
humeur qui oriente réellement la réponse, un historique public filtrable.

La page est **un seul fichier HTML** de 1,24 Mo : scène three.js (8 draw calls, 328 triangles, trois
post-passes), avatar de verre, panneau mural 3D, atlas de 97 glyphes dessiné pour l'occasion. Le
relais est un serveur Python sans dépendance, rotation de modèles et quota mesurés.

[Découvrir Thinky](https://thinky.pages.dev/)

[![Thinky — la chambre de pensée et son agent de verre](screenshots/thinky-chambre.png)](https://thinky.pages.dev/)

---

## Autres projets

### Echo Show Hub — un Echo Show 5 transformé en tableau de bord
Un écran tactile de 5 pouces détourné de son usage d'enceinte : un kiosque maison affiche 25
applications — suivi des agents en direct, pilotage du PC, promenade 3D dans les rues de Rouen,
douze scènes pixel art — pilotées par Telegram et par un pont Python sans aucune dépendance.
Aucun port ouvert sur l'appareil, un état persistant en JSON, et 33 500 lignes documentées de bout
en bout.

[Dépôt](https://github.com/AlexisLD-DEV/echo-show) · [Documentation](https://github.com/AlexisLD-DEV/echo-show/tree/main/docs)

![Le menu d'accueil](https://raw.githubusercontent.com/AlexisLD-DEV/echo-show/main/docs/screenshots/launcher.png)

### EasyPZ — plateforme de quiz d'anglais pour les classes
Catalogue, mode entraînement, espace enseignant et sessions en direct avec correction immédiate.
React 19 et TypeScript en mode strict, Cloudflare Workers avec D1 et R2, tests de bout en bout avec
Playwright.

[Dépôt](https://github.com/AlexisLD-DEV/easypz) · [Site](https://easypz.fr) · [Fiche projet](https://alexisld.fr/projets/easypz/)

![Catalogue de quiz EasyPZ](https://raw.githubusercontent.com/AlexisLD-DEV/easypz/main/docs/screenshots/gallery-desktop.png)

### Écho Avis — veille d'avis clients pour les commerces
Collecte les avis des commerces de Rouen, les analyse et rédige des brouillons de réponse qu'un
humain peut envoyer. Une page publique et une API qui traite le formulaire de contact.

[Fiche projet](https://alexisld.fr/projets/echo/)

### PokeRush — idle RPG en pixel art
Prototype jouable dans le navigateur, construit pour éprouver les boucles de jeu et les systèmes de
progression en React et TypeScript.

[Fiche projet](https://alexisld.fr/projets/pokerush/)

---

## Ma façon de travailler

- **Le brief d'abord.** Un produit commence par un brief écrit : le public, le périmètre, et ce que
  veut dire « terminé ».
- **Livrer par petites pièces**, chacune vérifiable et relisible toute seule.
- **Mesurer, pas supposer.** Performance, accessibilité et SEO sont mesurés avec de vrais outils,
  et les pistes écartées sont documentées avec la mesure qui les a écartées.
- **La sécurité par défaut** : Content Security Policy stricte, aucun secret dans le dépôt, aucune
  donnée client dans le front.

## Outils du quotidien

`React` `TypeScript` `Vite` `Node.js` `three.js` `Cloudflare Workers / Pages / D1 / R2` `Python`
`Webflow` `Airtable` `Make` `API REST` `Playwright` `GitHub Actions` `Lighthouse`

---

## Contact

[alexis@seinedev.fr](mailto:alexis@seinedev.fr) · [alexisld.fr](https://alexisld.fr) · Rouen, France

---

<details>
<summary>English summary</summary>

I take web products from a written brief to something people actually use: React and TypeScript
interfaces, data and automation through APIs, deployment measured rather than assumed.

Featured: [thinky](https://thinky.pages.dev/) — a thinking chamber where a glass agent
answers 520 moral dilemmas, built as a single-file three.js page served by a dependency-free Python
relay. Public repositories also include [Echo Show Hub](https://github.com/AlexisLD-DEV/echo-show),
an Echo Show 5 turned into a self-hosted dashboard with 25 apps and no inbound port, and
[EasyPZ](https://github.com/AlexisLD-DEV/easypz), an English quiz platform for schools.

</details>
