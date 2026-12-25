# VocalPsy — Fil de Suivi du Projet (Gemini / NotebookLM Tracker)

> **Dernière mise à jour :** 2026-12-25  
> **Porteur de projet :** ALRpsy Sàrl (Bulle, Suisse · `cppg@hin.ch`)  
> **Équipe clinique :** Dr méd. Alexandre CHANACHEV (PI, Responsable sécurité des données & analyse statistique) · Dre méd. Rayna Aleksandrova DABNISHKA-CHANACHEVA (Co-investigatrice)  
> **Statut global :** Phase 1 technique **terminée (100 %)** (Win 11 + macOS `v6-theta-zeta` + relais E2EE suisse validés) · Dossier éthique Phase 2 (`VOCALPSY-P2`, ORH Chap. 2 Catégorie A) **officiellement déposé sur BASEC (`BASEC 2026-02873`) auprès de la CER-VD le 23.12.2026 ✓** · **Domaine `vocalpsy.ch` enregistré & marque suisse combinée `VocalPsy` (Logo « Résonance », Classes 9/42/44) déposée à l'IPI le 25.12.2026 (`réf. 386735`, examen anticipé 6 j) ✓**  
> **Source publique canonique :** `https://github.com/chanachev/VocalPsy/blob/main/PROJECT_TRACKER.md`  
> **Version texte brut (Raw — idéale pour lecture automatique Gemini) :** `https://raw.githubusercontent.com/chanachev/VocalPsy/main/PROJECT_TRACKER.md`

---

## 1. Tableau de bord synthétique

| Axe de travail | Phase | Avancement | Statut | Prochaine action clé |
| :--- | :--- | :---: | :--- | :--- |
| **A. Logiciel `VocalPsyDesktop` (`v6-proprietary`)** | Phase 1 | 100 % | Terminé ✓ | Parité complète Win 11 `.exe` + macOS `.app` (`v6-theta-zeta`, 156 tests `pytest` OK) |
| **B. Moteur DSP propriétaire (`VocalPsy-DSP v1`)** | Phase 1 | 100 % | Terminé ✓ | 26 biomarqueurs auditables, 100 % Clean IP, zéro transcription |
| **C. Module exploratoire $\theta$ / $\zeta$ & Mode aveugle CER** | Phase 1 | 100 % | Terminé ✓ | Vérification systématique Mode aveugle sur chaque visite Phase 2 |
| **D. Synchronisation E2EE suisse (Zero-Knowledge)** | Phase 1 | 100 % | **Terminé ✓** | Parité bidirectionnelle complète Windows 11 ↔ macOS validée (0 conflit, lanceurs 1-clic sur les deux OS) |
| **E. Dossier éthique BASEC / CER-VD (`2026-02873`)** | Phase 2 | 100 % | **Déposé CER-VD ✓** | Archiver le PDF-summary `2026-02873` ; suivi contrôle formel dès le 04.01.2027 |
| **E bis. Marque suisse IPI & Identité (`VocalPsy`)** | Phase 2 | 85 % | **Déposé IPI ✓** | `vocalpsy.ch` + marque suisse combinée (Classes 9, 42, 44, `réf. IPI 386735`, examen anticipé 6 j) ; régler taxe IPI & sceller *Background IP* |
| **F. Préparation opérationnelle du site (`S1-BULLE`)** | Phase 2 | 55 % | En cours ▸ | Qualification acoustique ($< 45\text{ dBA}$), micro USB fixe, PPIE (2–3 patients) |
| **G. Partenariats académiques & Innosuisse** | Phase 2 | 15 % | À lancer ○ | Prises de contact CHUV / HUG / Idiap Martigny (Chèque 15 kCHF) |
| **H. Recrutement cohorte ($N = 60\text{–}100$, 24 sem.)** | Phase 2 | 0 % | En attente décision CER ○ | Début prévisionnel (FPI) : **31.03.2027** · Fin suivi (LPLV) : **30.09.2028** |
| **I. Certification dispositif médical (CE / ODim IIa)** | Phase 3 | 0 % | Planifié ○ | Conditionné aux résultats métrologiques Phase 2 ($\text{ICC} \ge 0,75$) |

---

## 2. Dates clés & échéances à surveiller

| Date cible | Jalon / Échéance | Impact | Statut |
| :--- | :--- | :--- | :--- |
| **2026-12-23** | **Soumission officielle `VOCALPSY-P2` sur BASEC — `BASEC 2026-02873` (CER-VD)** | Dossier ORH Chap. 2 Cat. A enregistré avec accusé de réception | **Réalisé ✓** |
| **2026-12-24** | **Parité complète macOS ↔ Windows 11 (`v6-theta-zeta` + E2EE suisse bidirectionnel)** | Base unifiée synchronisée sur les deux OS (0 conflit) + lanceurs 1-clic opérationnels | **Réalisé ✓** |
| **2026-12-25** | **Domaine `vocalpsy.ch` + Dépôt marque suisse IPI `VocalPsy` (`réf. 386735`, Cl. 9/42/44)** | Identité « Résonance » déployée ; liste 100 % concordante → examen anticipé gratuit (6 j ouvrables dès paiement taxe IPI) | **Réalisé ✓** |
| **2026-12-24 → 2027-01-03** | Fermeture annuelle du secrétariat CER-VD | Dossier `2026-02873` déjà en file d'attente pour réouverture | En cours |
| **2027-01-04** | **Réouverture officielle CER-VD** — contrôle formel (`2026-02873`, ~7 j ouvrables) | Préparer d'éventuelles réponses rapides (dont titre complet 250 car. si réouvert) | Prioritaire |
| **2027-01-15** | Consultation **PPIE** (2–3 patients-partenaires sur la Feuille d'information) | Recommandation Swissethics 2025–2026 avant inclusion | Planifié |
| **2027-01-31** | Qualification finale poste/micro `S1-BULLE` + verrouillage Go/No-Go AIPD | Prérequis obligatoire avant premier patient inclus (FPI) | Planifié |
| **2027-02 / 2027-03** | Décision éthique CER-VD (délai légal 30–60 j) & contacts **Innosuisse / CHUV / HUG / Idiap** | Déclenchement des inclusions Phase 2 & co-financement R&D | À venir |
| **2027-03-31 → 2028-09-30** | Inclusions & suivi longitudinal ($N_{\max} = 100$, cible 80) + test-retest ($n \ge 35$) | Validation $\text{ICC} \ge 0,75$ et suivi longitudinal intra-sujet | Planifié |

---

## 3. Liste des tâches actives (Check-list suivie)

### Priorité 1 — Court terme (Décembre 2026 – Janvier 2027)
- [x] Finaliser `VocalPsyDesktop v6-proprietary` (100 % Clean IP, 156 tests `pytest`, Onglet 6 $\theta$/$\zeta$ + Mode aveugle CER) sur Windows 11 et macOS
- [x] Déployer le relais E2EE Zero-Knowledge en Suisse (AES-256-GCM + Scrypt, 10/10 tests) et valider la **synchronisation bidirectionnelle complète Windows 11 ↔ macOS** (0 conflit, lanceurs 1-clic opérationnels)
- [x] Rédiger l'intégralité du dossier BASEC / CER-VD (Protocole ORH Cat. A, Synopsis FR/EN, Consentements, SOP/CRF, AIPD/DMP, Notice IA, Attestation site `S1-BULLE`)
- [x] Harmoniser la gouvernance : ALRpsy Sàrl (Bulle uniquement), absence de conflit d'intérêts, Dr méd. Alexandre CHANACHEV responsable sécurité des données & analyse statistique
- [x] Publier la vitrine publique du projet (identifiée avec le logo officiel **« Résonance »**) et les présentations minimalistes FR/EN (8 diapositives)
- [x] **Soumettre officiellement le dossier `VOCALPSY-P2` sur BASEC (CER-VD) — `ProjectID : 2026-02873`** (23.12.2026)
- [x] **Enregistrer `vocalpsy.ch` et déposer la marque suisse combinée `VocalPsy` auprès de l'IPI (Classes 9, 42, 44 · `réf. 386735` · examen anticipé 6 j)** (25.12.2026)
- [ ] **Régler la facture officielle de taxe de dépôt IPI** à réception pour finaliser l'enregistrement suisse + horodater la *Background IP* logicielle (`v6-theta-zeta`)
- [ ] **Archiver le PDF-summary officiel `BASEC 2026-02873`** (*My Account → Manage my applications → View*) dans le classeur d'étude (TMF/ISF)
- [ ] **Suivi CER-VD `2026-02873` (dès le 04.01.2027) :** répondre rapidement à toute éventuelle question du contrôle formel ou de la commission (format *track-changes* + *clean*)

### Priorité 2 — Pré-inclusion (Janvier – Mars 2027, Go/No-Go AIPD)
- [ ] Vérifier le chiffrement disque complet (BitLocker Windows 11 + FileVault macOS) et consigner dans le *Site Qualification Log*
- [ ] Archiver le contrat de sous-traitance (DPA) de l'hébergeur suisse + clause auxiliaire art. 321 CP dans le TMF/ISF
- [ ] Mettre en coffre scellé la sauvegarde hors ligne de la phrase secrète E2EE + réussir un test de restauration à blanc
- [ ] Réaliser la relecture **PPIE** de la Feuille d'information patient par 2–3 patients-partenaires
- [ ] Implémenter le chiffrement applicatif au repos (**SQLCipher**) pour `sessions.db` et nettoyer définitivement l'ancien environnement cloud de test (en pause)

### Priorité 3 — Partenariats & Financement R&D (T1–T2 2027)
- [ ] Initier les prises de contact académiques suisses (**CHUV**, **HUG**, **Idiap Martigny**) avec la fiche projet et la présentation
- [ ] Préparer la demande de **Chèque d'innovation Innosuisse (15 kCHF)** en préservant la *Background IP* `VocalPsy-DSP v1`
- [ ] Après autorisation CER-VD : enregistrer publiquement le protocole (RAPS / OSF) et lancer les inclusions Phase 2 (FPI)

---

## 4. Journal de bord daté (Changelog de suivi)

- **2026-12-25 — Identité & Propriété Intellectuelle suisse ✓ :** Enregistrement du domaine **`vocalpsy.ch`** (hébergeur suisse), déploiement de la nouvelle identité visuelle **« Résonance »** sur la vitrine publique, et **dépôt officiel de la marque suisse combinée `VocalPsy` auprès de l'IPI (`réf. en ligne 386735`, Classes 9, 42, 44 — liste 100 % concordante éligible à l'examen anticipé gratuit en 6 jours ouvrables)**.
- **2026-12-24 — Parité complète macOS ↔ Windows 11 validée (100 %) ✓ :** Compilation & signature de **`VocalPsyDesktop.app` (`v6-theta-zeta`)** sur macOS Intel, vérification bout-en-bout du déchiffrement AES-256-GCM / Scrypt, unification des bases entre les deux postes (0 conflit), synchronisation E2EE suisse bidirectionnelle et lanceurs 1-clic actifs sur les deux systèmes.
- **2026-12-23 (soir) — JALON MAJEUR ✓ :** **Soumission officielle du dossier `VOCALPSY-P2` (ORH Chap. 2, Catégorie A) sur BASEC auprès de la CER-VD — enregistré sous `BASEC ProjectID 2026-02873`** (effectif plafond $N = 100$, FPI prévisionnel `31.03.2027`, LPLV `30.09.2028`).
- **2026-12-23 (soir) — Communication scientifique :** Publication de l'annonce académique & R&D sur LinkedIn (`https://lnkd.in/p/ebkWsHY8`) ouvrant les échanges avec les partenaires suisses (CHUV / HUG / Idiap / Health Valley / Innosuisse).
- **2026-12-23 :** Création du fil de suivi automatisable (`PROJECT_TRACKER.md`) pour suivi périodique Gemini / NotebookLM. Validation complète de la gouvernance `VOCALPSY-P2` : ALRpsy Sàrl (Bulle `S1-BULLE` uniquement), absence de conflit d'intérêts, Dr méd. Alexandre CHANACHEV désigné Responsable sécurité des données & analyse statistique.
- **2026-12-23 :** Publication du dépôt public [`chanachev/VocalPsy`](https://github.com/chanachev/VocalPsy), de la vitrine GitHub Pages (`https://chanachev.github.io/VocalPsy/`) et des présentations minimalistes FR/EN (8 slides).
- **2026-12-22 – 2026-12-23 :** Mise en production du relais E2EE Zero-Knowledge 100 % suisse (Genève), validation de la synchronisation initiale depuis Windows 11 (0 conflit, 0 erreur) et mise en pause définitive du prototype cloud précédent.
- **2026-12 :** Release **`VocalPsyDesktop v6-proprietary`** (100 % Clean IP, 26 biomarqueurs `VocalPsy-DSP v1`, 156 tests `pytest`, Onglet 6 $\theta$/$\zeta$ & Mode aveugle CER, apprentissage fédéré `.vpk.json`).

---

## 5. Décisions d'architecture & règles immuables

1. **Positionnement réglementaire Phase 2 :** recherche observationnelle **ORH Chap. 2, Catégorie A** (hors OClin-Dim grâce au **Mode aveugle protocole CER** ; logiciel non diagnostique).
2. **Souveraineté & secret médical :** 100 % Local-First + relais E2EE Zero-Knowledge sous droit suisse (hors US CLOUD Act), conforme nLPD, art. 321 CP et recommandations FMH (août 2025).
3. **Explicabilité & Clean IP :** zéro transcription (*Speech-to-Text*), zéro dépendance `openSMILE` / `audresample` / CC-BY-NC-SA ; archivage légal de recherche 10 ans (**art. 23a ORH**, RO 2024 321).
4. **Isolation stricte :** `VocalPsy` est maintenu strictement séparé de toute autre application du cabinet.
5. **Confidentialité du tracker public :** ce fichier ne contient jamais de données patient, d'identifiants techniques sensibles, de secrets ni de données financières confidentielles.

---

## 6. Protocole de lecture pour tâche planifiée Gemini (*Scheduled Action*)

Lors de chaque exécution planifiée, l'assistant Gemini est invité à :
1. Lire la version à jour de ce fichier (`PROJECT_TRACKER.md`) et repérer la date de dernière mise à jour.
2. Comparer la date du jour aux échéances de la **Section 2** et signaler tout jalon approchant sous 14 jours ou dépassé.
3. Lister les **3 actions prioritaires immédiates** parmi les cases non cochées `- [ ]` de la **Section 3** (en commençant par la Priorité 1).
4. Produire un **brief exécutif concis en français (max. 15 lignes)** : *Statut global · Alertes calendrier · Top 3 prochaines actions · Point de vigilance réglementaire*.
