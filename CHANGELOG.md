# Changelog

Modifications notables du thème Shopify TURLUTTE (dépôt subwheat).
Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Fuseau Europe/Paris.

## [Non publié]

### Ajouté
- Accueil, bloc newsletter (Julien, 01/12) : le visuel 16:9 « Fond éditorial : filet et liège » remplace la case vide. Jour : filet crème et flotteurs en liège sur le parapet d'un petit port, soleil du matin. Nuit : le même filet à 2 h au flash, bouchons de champagne pris dans les mailles et coupe vide renversée. Assets `newsletter-filet-liege-jour.jpg` et `-nuit.jpg` (ChatGPT), nouveaux réglages `asset_jour`, `asset_nuit`, `alt_jour`, `alt_nuit` de la section Newsletter (pris si aucune image n'est choisie dans l'éditeur).

### Corrigé
- Boutique et vestiaires, menu de tri (Julien, 01/12) : « Notre sélection » n’ouvre plus le menu du système (bleu macOS) mais un menu maison aux couleurs du site : Caslon, panneau crème le jour et marine la nuit, choix en cours en italique avec un point (phosphore la nuit), clavier (flèches, Entrée, Échap). Sans JavaScript, l’ancien menu natif reste. « Meilleures ventes » a maintenant un nom français fixe.
- Boutique et vestiaires, barre des filtres collante (Julien, 01/12) : elle se colle pile sous l’en-tête (hauteur de l’en-tête mesurée en direct, `--hauteur-entete`) au lieu d’un écart fixe de 3,75rem qui laissait voir les photos entre les deux. Sur ordinateur, elle laisse à droite la place du fil, qui ne passe plus sur le tri.

### Modifié
- Accueil, défileuse (Julien, 01/12) : nouvelles étiquettes en surimpression sur les photos. Trend « C'est un complot ! » (au lieu de « Le père Noël n’existe pas. »), La Base « Beau gosse ! » (au lieu de « Le polo écru »), La Vertu « Encore un ! » (au lieu de « Héritier de mes efforts »), L'Insolence « ça fait combien en grammes ? » (au lieu de « Alcoolique reconnu »). Réglage `etiquette` des diapos dans `templates/index.json` ; les notes sous les diapos, les textes alternatifs et les fiches produits ne changent pas.
- Accueil (Julien, 01/12) : moins de vide entre les rubriques (vestiaires, Les pièces, La fabrication, maxime, newsletter). Marge haute et basse de chaque section ramenée de 6rem à 3rem sur ordinateur (environ 96 px entre deux rubriques au lieu de 192), et de 2,5rem à 1,5rem sur téléphone. Les autres pages ne changent pas.
- Vestiaire La Vertu, accroche de nuit (Julien, 01/12) : la nuit, « Les valeurs sont solides. Le patrimoine aussi » devient « Le futur est annulé. Rendez-vous à l’abribus. » Le jour ne change pas (accroche de la fiche collection). Nouveau réglage `vertu_accroche_nuit` de la section Boutique et vestiaire.

### Ajouté
- Vestiaire L’Insolence, bandeaux jour et nuit (Julien, 01/12) : les cases vides deviennent deux photos à l’appareil jetable de la même bande, devant le bar de la tuile de l’accueil, faites par ChatGPT. Jour, « midi, le lendemain » : ils n’ont pas dormi mais tiennent debout en terrasse, hoodie noir « rentre sans moi. » au café serré, tee noir « Excellente oralité. » au spritz, le serveur prend la commande (`insolence-bandeau-jour.jpg`, object-position 50% 15%). Nuit, « au petit matin » : devant le rideau de fer, l’un dort sur le tabouret, la fille mange un croissant, le troisième lève le pouce par terre et l’agent de propreté les arrose au jet (`insolence-bandeau-nuit.jpg`, 50% 30%). Julien a trouvé cette scène trop trash pour le jour, d’où l’inversion. Nouveaux réglages `insolence_jour`, `insolence_nuit`, `insolence_alt_jour` et `insolence_alt_nuit` de la section Boutique et vestiaire (utilisés tant que la collection n’a pas d’image).
- Vestiaire La Vertu, bandeau de nuit (Julien, 01/12) : la relève Gen Alpha sous un abribus parisien, la nuit, sous la pluie, à l’appareil jetable. Lui en sweat « 6 » sable, boucles et masque chirurgical sur le nez ; elle en sweat « 7 » marine, cheveux roses, étoiles maquillées façon manga, masque sous le menton. Même geste du 6/7 que les papys du jour. Fait par ChatGPT, asset `vertu-bandeau-nuit-67.jpg` (object-position 50% 30%), nouveaux réglages `vertu_nuit` et `vertu_alt_nuit` (utilisés tant que la collection n’a pas d’image de nuit).
- Vestiaire La Vertu, bandeau de jour (Julien, 01/12) : la case vide « Bandeau du vestiaire, jour » devient une photo de famille à l’appareil jetable, cadrage débullé, dans un salon haussmannien : un couple de 90 ans en sweats, lui « 6 » sable, elle « 7 » marine (couleurs du catalogue), qui fait le geste du 6/7 (aura farming). Fait par ChatGPT, asset `vertu-bandeau-jour-67.jpg`, cadré sur les têtes (object-position 50% 20%), nouveaux réglages `vertu_jour` et `vertu_alt_jour` de la section Boutique et vestiaire (utilisés tant que la collection n’a pas d’image). Une première piste (salon du matin, sans personne) a été écartée par Julien, qui la trouvait trop fake.
- Nouvelles pièces La Vertu, sweats « 6 » et « 7 » (Julien, 01/12) : le chiffre seul en Caslon Display au centre de la poitrine, noir sur sable, crème sur marine, 129 €. Packshots composés par script à partir du packshot « Héritier de mes efforts » (`packshot-sweat-6|7-sable|marine.jpg`), portés tirés du bandeau des papys (`porte-sweat-6|7.jpg`). Fichiers dans `livrables/2026-12-01_sweats-6-7/`.
- Accueil, bloc « Une maxime » (Julien, 01/12) : il explique maintenant comment on devient membre du Vice. Surtitre fourche « Le Vice · 18+ · Sur invitation », « Réservé aux membres. » avec la chute de nuit « Toutes tailles acceptées. », texte sur le tirage limité, trois étapes (demander, on vous fait signe, entrer), bouton « Rejoindre la liste » (en capitales, comme sur la défileuse) et lien « Déjà membre ? Se connecter ». Visuel 4:5 de la porte du Vice, jour (fermée) et nuit (entrouverte au flash), fait par ChatGPT : assets `maxime-vice-porte-jour|nuit.jpg`. La section `maxime` reçoit des réglages facultatifs (surtitre, icône, texte, visuels, étapes en blocs, bouton, connexion) ; vides, elle garde son ancien rendu. La maxime XI part de l’accueil (elle reste sur La Maison).
- Accueil, rubrique La fabrication (Julien, 30/11) : trois gros plans 4:5 faits par ChatGPT à la place des emplacements vides : la broderie (« Mon psy connaît ton prénom. » fil crème sur polo marine), le grain du coton bio écru, la griffe tissée hameçon cousue à l’encolure. Assets `fabrication-broderie|coton|griffe.jpg`, nouveaux réglages `asset` et `alt` du bloc (utilisés tant qu’aucune image n’est choisie dans l’éditeur).
- En-tête (Julien, 30/11) : l’hameçon officiel (logo du dossier Marque, vectorisé) devant le mot TURLUTTE, en haut à gauche. En couleur de texte : marine le jour, crème la nuit. Snippet `hamecon-logo`. Sur téléphone, le nom est un peu réduit pour que Panier tienne sur la ligne.
- Fiche produit (Julien, 30/11) : photo « Porté » sur les 7 fiches qui n’en avaient pas (Héritier de mes efforts, Turlutte de Noël, Alcoolique reconnu, rentre sans moi., Fille de bonne famille, Égalité. Fraternité. Résidence secondaire., C’est papa qui paie), faites par ChatGPT avec l’accroche identique au packshot. Assets `porte-<handle>.jpg`, en 3e case seulement si la fiche n’a pas de média à cette place.
- Nouvelle pièce de Noël « On avait dit pas de cadeau. » (Julien, 30/11) : tee imprimé Casual / Comfort, noir, marine, écru, accroche petite au milieu du torse (même taille et même place que « Le père Noël n’existe pas. »). Sur la page Le Réveillon après « Cadeaux pourris. » (porté ChatGPT, minuit, le gros paquet). Assets `casual-`, `packshot-`, `gros-plan-`, `trend-` et `produit-on-avait-dit-pas-de-cadeau*.jpg` ; handle ajouté à la liste des gros plans.
- Fiche produit (Julien, 30/11) : gros plans de l’inscription sur les 22 fiches où la 4e photo était vide (recadrages des packshots en ligne, accroche intacte ; hameçon réduit sur La Base). Assets `gros-plan-<handle>.jpg`. Un média produit dont le fichier contient « gros-plan » va toujours en 4e case, même sans porté.

### Modifié
- Page Boutique, bandeau de nuit (Julien, 30/11) : l’image de Julien « Paysage nocturne aux sweats suspendus » remplace le portant v3 de nuit. Asset `boutique-bandeau-nuit-sweats.jpg`, réglage `boutique_nuit`. Le bandeau de jour ne change pas.
- Page Boutique, bandeau de jour (Julien, 30/11) : l’image de Julien « Messages discrets dans les plis » remplace le portant v3 (accroches sur les six pièces, dont « Fille de bonne famille » et « Le père Noël n’existe pas. »). Asset `boutique-bandeau-jour-plis.jpg`, réglage `boutique_jour`. Le bandeau de nuit ne change pas.
- La Maison : sous la photo des alter ego, « Agnès Endoume × Julien Belleville (Dropshippers IA) » (Julien, 30/11).
- La Maison (Julien, 30/11) : les 12 maximes du Manuel deviennent 12 affiches (cadre double, grand numéro, règle le jour avec pointillés « La suite à la nuit tombée », chute en phosphore la nuit). Réglages `affiches` et `sous_titre` sur la section `manuel`. Texte de la page ramené à la taille des autres pages.

### Modifié
- La Maison, bloc Endoume × Belleville (Julien, 30/11) : les deux mannequins La Base sont remplacés par les alter ego de la maison, Agnès Endoume et Julien Belleville. Une photo de jour (salon haussmannien décrépi, on se tient) et une de nuit (fin de fête chic, on ne se tient plus). Assets maison-alter-ego-jour.jpg et maison-alter-ego-nuit.jpg, réglages asset_jour / asset_nuit du bloc duo. Les portraits Endoume et Belleville restent dans le thème.
- La page Le Manuel devient La Maison (Julien, 30/11) : l’héritage de la gouaille, sans drapeau. Chapitres L’héritage, Nos maîtres de langue, Endoume × Belleville, Le degré de lecture, Le leurre, puis les 12 maximes du Manuel et la chute. Nouvelle section `maison`, réglage `en_chapitre` sur la section `manuel`. Menu de repli et bloc maxime de l’accueil pointent vers /pages/la-maison (« Entrer dans la Maison »).

### Corrigé
- Fiche produit (Julien, 30/11) : sur les pièces sans option Coupe (La Base, hoodies et sweats du Réveillon, Héritier, C’est papa qui paie…), changer de couleur ne changeait pas la première photo. Elle prend maintenant le packshot de la variante choisie, aussi à l’ouverture d’un lien `?variant=`. Les photos de shooting (porté) ne bougent pas.
- Fiche produit : sans packshot de nuit, la première photo restait vide la nuit (case « Visuel à venir »). Elle garde maintenant la photo du jour, qui suit la coupe et la couleur (ex. Excellente oralité, Julien 30/11).

### Ajouté
- Page Le Réveillon (Julien, 30/11) : Père Noël « Le rouge en guise d’hommage, il paraît que c’est complotiste ! » ; hoodie « Hoodie. Le texte sous les cordons (c’est plus facile pour chatgpt). »
- Page de la trend : le packshot de chaque pièce suit la coupe (Casual / Comfort) et la couleur, comme sur la fiche (snippet `photos-coupe`).
- Page Le Réveillon : « Impression rouge » remplace « Sérigraphie rouge » (Père Noël). Même correction dans l'admin sur 8 descriptions produit. Le mot « DTG » reste dans les docs, jamais sur le site (Julien, 30/11).
- Fiche produit : la première photo suit la coupe et la couleur choisies. Casual = visuel Creator 2.0 (assets `casual-<pièce>-<couleur>.jpg`, 13 tees, 37 fichiers), Comfort = packshot Freestyler de la couleur.
- Fiche produit : option « Coupe » en cartes (nom, matière, prix dès), prix « À partir de » quand les variantes ont des prix différents, valeurs impossibles grisées (ex. coloris absent d'une coupe).
- Connexion (appli OTP+, Google / Apple / e-mail) aux couleurs de TURLUTTE, jour et nuit, angles droits, « Un vote, une personne. », faux bouton FranceConnect « (on rigole) » sans action. Polices du site rétablies (OTP+ imposait Inter).
- Carrousel d'accueil : slide L'Insolence entre La Vertu et Le Vice (hoodie « Alcoolique reconnu », « Mal élevé, mais bien habillé. »), cornes actives.
- Carrousel : pictos à côté du surtitre, celui du vestiaire de la diapo en laiton, les autres en écru.
- Slide trend : « Pas d'idée ? Cadeaux poliment subversifs. », bouton « Offrez une Turlutte ».
- Accueil : sélection libre des pièces (réglage « Sélection de pièces »), 8 pièces variées, 2 par vestiaire public.
- Pictos des vestiaires en laiton doux (#B09260, #C8AA78 la nuit et sur Le Vice), un peu plus petits.
- Accueil : natures mortes sans mannequin sur les tuiles des vestiaires (assets accueil-tuile-*.jpg), la page Les vestiaires garde les photos portées.
- Accueil : les tuiles des vestiaires (mêmes que /collections, icônes, défilement vers Le Vice) juste sous le carrousel, à la place de l'ancien bloc.
- Icônes des vestiaires (flocon, hameçon, auréole, cornes, fourche) après le nom sur les tuiles et dans le menu déroulant « Les vestiaires ».
- Page Les vestiaires : 4 tuiles visibles sur ordinateur (2 sur tablette, 1 sur téléphone) ; Le Vice apparaît en faisant défiler, avec l'indice « Faites défiler → ».
- Page Les vestiaires : la trend (Le Réveillon) devient le premier vestiaire, avec la photo de la femme en tee « Pervers narcissique », vers /pages/le-reveillon ; grille en 5 colonnes sur ordinateur.
- Le Vice : nouveau visuel « Karma éthylique » (backroom rouge, flash de jetable) sur la slide 4 de l'accueil et la tuile de la page Les vestiaires.
- La Base : shots portés Belleville (un par référence) et Endoume (tee, tee souple) en assets `base-<ref>-<couleur>-porte-<lieu>.jpg`.
- Page Les vestiaires : un visuel par vestiaire (polo de La Base, Vertu et Vice du carrousel, hoodie « Alcoolique reconnu » pour L'Insolence), une accroche par tuile, et la tuile du Vice (sur invitation · 18+) vers la page Le Vice.
- Page La Base : gabarit `collection.base` avec une entrée de vestiaire (photo du polo écru, panneau bleu profond, hameçon brodé écru, accroche « Nos basiques, si tu n'as rien à prouver. »), puis la grille des pièces. La section « Boutique et vestiaire » peut masquer son titre.
- Carrousel d'accueil : la slide La Base montre le polo écru refait, petit hameçon marine brodé côté cœur.
- Page de la trend : photos validées (tags verts de Julien) et packshots par couleur pour neuf pièces (Réveillon, Noël, Projet X). Le packshot change avec la couleur choisie.
- Page de la trend : « Karma éthylique », pièce de lancement du Vice, montrée sans prix ni panier avec la mention « Réservé aux membres du vestiaire Le Vice » et un lien vers la demande d'invitation. Les blocs « Pièce à composer » gagnent l'option « Réservée au Vice » et un champ « Vestiaire ».
- Le Vice, majeurs uniquement (D-014) : confirmation d'âge à l'entrée des pages du Vice (page, collection, fiches taguées `vice`) et case obligatoire « J'ai 18 ans ou plus » dans les formulaires de liste d'attente (page Le Vice et slide 4 de l'accueil). Les inscrits reçoivent les tags `vice-attente` et `majeur-declare`. Accès aux pièces : tag client `vice-invite` (inchangé).
- `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md` : instructions et journal du thème.
- `.githooks/commit-msg` : Conventional Commits + trailer `Agent:`.
- `.claude/` : hooks de protection (écriture dans `.git/`, commandes git dangereuses).
- `shopify-theme` (branche publiée) protégée comme `main` par `git-guard.sh`.

### Modifié
- Vestiaires (D-014) : quatre vestiaires dans l'ordre La Base, La Vertu, L'Insolence (public), Le Vice (sur invitation). La page « Les vestiaires » suit cet ordre ; Le Vice y figure en dernier, sur invitation, et mène à la page d'invitation (demande de Julien, 30/11).
