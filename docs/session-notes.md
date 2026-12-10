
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
