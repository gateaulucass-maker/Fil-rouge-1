
## 2026-11-19 · Onglets S2 corrigés
- Fichiers prêts à coller dans _corrections-s2/ (xlsx + 2 TSV). Le Sheet n a pas été modifié : connecteur Google Sheets absent.
- Hypothèse prudente : les appels R01-R21 datent tous du 13/11, rien n a été rejoué.
- À vérifier : codes exacts de X04 et X07 (Camille), doublons D113-D120 dans Inventaire.

## 2026-11-19 · Cartographie Phase 6
- HTML 8 pages + PDF local (interne/lucas/6-1-cartographie-donnees-simulateur), vérifié page par page en rendu PNG.
- Hypothèses (propositions, à valider en S2) : durée 90 jours pour gestes et alertes, EXIF retiré, relance du second aidant à 2 h.
- À vérifier : webhooks WhatsApp et Prodigi, envoi réel Web Push signé VAPID.

## 2026-11-19 · Listes cartographie
- Sheet « TP API cours » non modifié : aucun outil d écriture Google Sheets dans la session.
- Livré : _corrections-s2/listes-cartographie.xlsx + 4 TSV (données, API, webhooks, risques), à importer par Lucas.
- Hypothèse prudente : 21 données détaillées, « * » = proposition à valider.

- 2026-12-09 : point critique du CDC V2 de Camille écrit dans docs/briefs/point-cdc-2026-12-09.md. Prochaine étape : reporter le parcours d achat de ma V2 du 3/12, puis PS5, PS6.

- 2026-12-09 : audit présenté à Lucas. Reprise ce soir ou demain : voir section 7 de docs/briefs/point-cdc-2026-12-09.md. Rien commité, branche feat/cdc-v2-lucas.

- 2026-12-09 : mission de Camille (remise à plat des fonctionnalités, MVP appli et tablette, soirée jeudi ou vendredi). Récap et avis dans docs/briefs/mvp-fonctionnalites-2026-12-09.md.

## 2026-12-10 : reprise du CDC selon la trame du prof (branche feat/cdc-v2-lucas)
- Plan : copie de travail interne/lucas/5-4-cdc-v2-v2.html. Fait : PS1 achat, PS5 contrôle senior, PS6 panne (tableaux d'étapes), CA-01/02 et CA-67 à CA-72, RG-A1 à RG-A11, US-A1 redéfini. Reste : stacks, exigences, faisabilité, risques, annexes A à D, page de garde, longueur, PDF.
- Hypothèses : accord avant photos renommé RG-A10 et retour 30 j RG-A11 (conflit de numéros RG19/RG20 avec Camille) ; US-A2 (installation par code) non repris, couvert par US-N11 en PS2 ; PS1 s'arrête au colis, PS2 prend la mise en service ; pas de persona acheteur : l'acheteuse est Sandrine.
- Faisabilité (ressources, calendrier, budget) : aucune source dans le repo, à demander à Camille et Clément.

- 2026-12-10 : MoSCoW + RICE v2 (retour de Lucas : sans achat ni site, sans vidéo ni caméra, Won't réaliste, cadre d'abord) dans docs/briefs/moscow-rice-fonctionnalites-2026-12-10.md (+ .tsv) : 47 lignes, 17 Must (52 j-p), 16 Should, 14 Could, 15 Won't. Hypothèses prudentes : R, I, C, E sont de moi, effort à valider par Clément ; seuil Should = score 40 ; alerte 48 h promue en Must ; BeReal sorti du produit ; PS1 Achat du CDC non touché (décision à demander). Rien commité.
- 2026-12-10 : Jira lu sur capture (16 tickets : 10 stories, 6 bleus dont SCRUM-20 qui n'est pas une table). Croisé avec le MoSCoW v2 dans docs/briefs/jira-vs-moscow-2026-12-10.md. Hypothèses : SCRUM-9 = le senior voit défiler les photos (ENV2) ; SCRUM-19 = toucher ou réaction sur photo ; 9 Must sans story, ~10 tables nécessaires contre 5. Rien commité.
- 2026-12-10 : tableau Jira contre MoSCoW créé dans le FigJam fil-rouge-B2, page KPI produit (table native 675:4922, titre 675:5043), modifiable cellule par cellule. Source = capture Jira seulement. Rien commité.

## 2026-12-10 : CDC final V2 (Lucas)
- Livré en local : S1-2026-2027/04-cahier-des-charges/interne/lucas/5-5-cdc-final-v2.html (+ PDF local, 16 p dont 10 hors annexes). Base : 5-4 de Camille, inchangé.
- Hypothèses prudentes : rappel 48 h ; panne 30 min (le blueprint de Clément dit 24 h) ; Hugo 16 ans ; acheteuse = Sandrine sans persona ICP ; notification du jour à tour de rôle (RG8) ; alerte 48 h en Must ; BeReal sorti ; RG11 absente ; RG9b = 24/48/72 h ; seuil de notification 60 s.
- À valider par Camille : objectifs O1 à O4, sources des besoins B1 à B4, contributions nominatives (annexe B question 1).
- PDF non commité (hook : PDF hors rendus/ interdit). Placement en rendus/ après accord de l'équipe.
- 2026-12-10 : tableau MoSCoW v2 des 61 fonctionnalités (17 Must, 16 Should, 14 Could, 15 Won't) créé dans le FigJam fil-rouge-B2, page KPI produit, à droite du tableau Jira (table native 680:4402, titre 680:4547, note 680:4548). Libellés raccourcis depuis docs/briefs/moscow-rice-fonctionnalites-2026-12-10.tsv. Rien commité.
- 2026-12-10 : proposition d'epics V2 (10 epics) dans le FigJam fil-rouge-B2, page KPI produit, à droite des epics existants (aucun sticky existant modifié). Version 2 sans répétition (retour de Lucas) : section 704:5132, chaque ticket SCRUM (16) et chaque code MoSCoW (47) une seule fois, contrôlé par script avant création. Epics 4 à 6 = technique seul ([Tech] sans code MoSCoW). Hypothèses : SCRUM-9 en epic Cadre, FAM2+FAM3 sous SCRUM-11, ENV6 et CON4 en epic App, INS6 en epic Cadre. Ancienne section 699:5110 supprimée par le script (non revérifié : limite d'appels Figma Starter atteinte, à contrôler à l'ouverture). Epics existants à remplacer sur go de Lucas. À trancher : SCRUM-8 vs 16, SCRUM-19, SCRUM-7, SCRUM-9, « wattsAPP », SCRUM-21.

## 2026-12-10 CDC 5-5
- Annexe A1 complétée (PS3-8, PS4-10, PS4-11 + liens manquants) : tous les CA, US et RG présents. Compteur 44 étapes.
- Hypothèse : retour de Camille identique à 5-4 (md5), rien de neuf à intégrer. RG11 inexistante (question B10).
- PDF regénéré à côté du HTML (non commité : hors rendus/). Doublon PS2-1 / PS1 à trancher.

- 2026-12-10 : 6 décisions appliquées dans 5-5 (30 min, rappel 48 h, tour de rôle, vidéo hors V1, Hugo 18 ans). Annexe B : 6 questions restantes. PDF non régénéré.

- 2026-12-10 : PS1 renforcé (étape suivi de livraison, CA-73 à CA-75, 44 étapes, 75 critères). Hypothèse prudente : suivi colis et correction d'adresse avant expédition faisables via Sendcloud, à confirmer. PDF non régénéré.
- 2026-12-10 : CDC aligné sur le PDF du prof, CA-76 à CA-81 (critères alternatifs), hypothèses prudentes CA-76 et CA-79 à confirmer.
- 2026-12-10 : points de Clément appliqués (sections 5 à 9), RK-11, RK-12, H7 ajoutés, hypothèses prix Supabase et calendrier V1 à vérifier.
- 2026-12-10 : section 5 revue : 7 critères rendus vérifiables (CA-12, 20, 25, 26, 33, 41, 59), faute « que un/une » corrigée (8), étiquette C remise à la demande de Lucas (CA-23, CA-26, CA-39, usage interne d organisation), 8 critères replacés dans la bonne colonne, RG9a alignée sur RG9b, règles en tableau. CA-20 réécrit plutôt que supprimé pour ne pas renuméroter. CA-06 (hauteur des yeux) à vérifier.
- 2026-12-10 : fin section 5 : afin de US-A1 simplifié, CA-06 sans hauteur des yeux (non vérifiable), CA-18 petit-enfant au lieu de Hugo, légende N/A/C ajoutée en A2 (sens de C déduit de Lucas : critère, à confirmer).
- 2026-12-10 : section 5 (fonctionnalités par besoin) VALIDÉE par Lucas. Hugo reste à 18 ans. Légende C et CA-06 acceptés tels quels (hypothèses).
- 2026-12-10 : section 6 : délai notification 9 sur 10 sous 60 s, alerte à l'échéance choisie (24/48/72 h), disponibilité en hypothèse à tester, ajout exigence Compréhension sans consigne (3 seniors, hypothèse).
- 2026-12-10 (soir) : sections 5 et 6 validées par Lucas. Section 6 : 4 propositions NON appliquées, en attente de go (retirer « 9 tests au benchmark », Android récent à fixer, test de ton à 3 seniors, ajout cadre injoignable 30 min à Fiabilité). Reprise : section 7, puis chiffres, longueur PDF, récap md. Rien commité.
- 2026-12-11 : section 6 délai de notification : objectif 5 s (demande Lucas), repli 60 s si la mesure dépasse, 9 sur 10 sous 5 s. Chiffre non mesuré, H1.
- 2026-12-11 : section 6 : sécurité sans chiffre benchmark, Android = tablette Samsung, risque notification aligné (5 s, repli 60 s). Test de ton à 3 seniors et cadre injoignable : non retenus (laisser comme avant).
- 2026-12-11 : Android reste « récent » (Lucas) ; vérification = iPhone + tablette Samsung.
- 2026-12-11 : section 6, test de ton et test sans consigne passés à 3 seniors (Lucas). Section 6 terminée.

- 2026-12-11 : challenge MoSCoW v2 contre Jira écrit dans docs/briefs/backlog-challenge-2026-12-11.md. Hypothèses : Warm = Should, Cold = Could ; "table famille X4" lu comme "famille x cadre" ; détail Scrum 1-11 de Lucas pas encore reçu. Écart FigJam : ALE1 en Should alors que Must, comptes des en-têtes faux (16 lignes Must, 17 Should). Rien commité.
- 2026-12-14 : sections 4, 5, 6 de notre version fusionnées dans interne/camille/5-4-cdc-v2.html (style de Camille gardé, reste intact). Non commité, non poussé. Annexe A de Camille (66 critères) ne colle plus aux 81 critères : à décider avec Lucas.
2026-12-14 : annexe B de camille/5-4-cdc-v2.html : 5 points décidés (48 h, tour de rôle, vidéo hors V1, Hugo 18 ans, panne 30 min). Hypothèse prudente pt46 (cadre débranché = absence de signe de vie 30 min, RG14b), à confirmer.
2026-12-14 : décision Lucas : camille/5-4-cdc-v2.html remis à l'original (intact). Version avec nos sections 4-6 et décisions annexe B : lucas/5-4-cdc-v2-avec-sections-4-5-6.html (le 5-4-cdc-v2-v2.html déjà commité reste intact), pour comparaison par Clément. Non commité.
- 2026-12-14 : sections 4, 5, 6 de Lucas intégrées dans clement/5-5-cdc-final-soly.html (accord de Lucas) : règles renumérotées sur celles de Clément (60 règles), ancres psN-k, ca-NN, us-xx, annexe A régénérée (44 étapes), CA-02 de s8 devenu CA-16. Testé : balises, liens, 81 CA. Non commité.
