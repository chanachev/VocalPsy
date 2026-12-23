# VocalPsy — Fil de Suivi du Projet (Gemini / NotebookLM Tracker)

> **Dernière mise à jour :** 2026-12-23  
> **Porteur de projet :** ALRpsy Sàrl (Bulle, Suisse · `cppg@hin.ch`)  
> **Équipe clinique :** Dr méd. Alexandre CHANACHEV (PI, Responsable sécurité des données & analyse statistique) · Dre méd. Rayna Aleksandrova DABNISHKA-CHANACHEVA (Co-investigatrice)  
> **Statut global :** Phase 1 technique **terminée (100 %)** · Dossier éthique Phase 2 (`VOCALPSY-P2`, ORH Chap. 2 Catégorie A — CER-VD) **prêt pour dépôt (90 %)**  
> **Source publique canonique :** `https://github.com/chanachev/VocalPsy/blob/main/PROJECT_TRACKER.md`  
> **Version texte brut (Raw — idéale pour lecture automatique Gemini) :** `https://raw.githubusercontent.com/chanachev/VocalPsy/main/PROJECT_TRACKER.md`

---

## 1. Tableau de bord synthétique

| Axe de travail | Phase | Avancement | Statut | Prochaine action clé |
| :--- | :--- | :---: | :--- | :--- |
| **A. Logiciel `VocalPsyDesktop` (`v6-proprietary`)** | Phase 1 | 100 % | Terminé ✓ | Gel de version `v6-proprietary` pour Phase 2 (156 tests `pytest` OK) |
| **B. Moteur DSP propriétaire (`VocalPsy-DSP v1`)** | Phase 1 | 100 % | Terminé ✓ | 26 biomarqueurs auditables, 100 % Clean IP, zéro transcription |
| **C. Module exploratoire $\theta$ / $\zeta$ & Mode aveugle CER** | Phase 1 | 100 % | Terminé ✓ | Vérification systématique Mode aveugle sur chaque visite Phase 2 |
| **D. Synchronisation E2EE suisse (Zero-Knowledge)** | Phase 1 | 85 % | En cours ▸ | Finaliser l'appairage du poste macOS (Windows 11 validé en prod) |
| **E. Dossier éthique BASEC / CER-VD (`VOCALPSY-P2`)** | Phase 2 | 90 % | Prêt au dépôt ▸ | Ouvrir le brouillon BASEC, compléter les 4 champs admin, déposer PDF |
| **F. Préparation opérationnelle du site (`S1-BULLE`)** | Phase 2 | 50 % | En cours ▸ | Qualification acoustique ($< 45\text{ dBA}$), micro USB fixe, PPIE (2–3 patients) |
| **G. Partenariats académiques & Innosuisse** | Phase 2 | 15 % | À lancer ○ | Prises de contact CHUV / HUG / Idiap Martigny (Chèque 15 kCHF) |
| **H. Recrutement cohorte ($N = 60\text{–}100$, 24 sem.)** | Phase 2 | 0 % | Bloqué par CER ○ | Démarre uniquement après autorisation écrite CER-VD (cible T2 2027) |
| **I. Certification dispositif médical (CE / ODim IIa)** | Phase 3 | 0 % | Planifié ○ | Conditionné aux résultats métrologiques Phase 2 ($\text{ICC} \ge 0,75$) |

---

## 2. Dates clés & échéances à surveiller

| Date cible | Jalon / Échéance | Impact | Statut |
| :--- | :--- | :--- | :--- |
| **2026-12-24 → 2027-01-03** | Fermeture annuelle du secrétariat CER-VD *(portail BASEC ouvert 24h/24)* | Possibilité de créer le brouillon et téléverser les PDF dès maintenant | En cours |
| **2026-12-24 (ou prochain jour ouvré)** | Configuration & première synchro E2EE sur le poste **macOS** | Achève la parité multi-OS Windows 11 ↔ macOS | À faire |
| **2027-01-04** | **Réouverture officielle CER-VD** — prise en charge des nouveaux dossiers BASEC | Fenêtre idéale pour le dépôt officiel `VOCALPSY-P2` | Prioritaire |
| **2027-01-15** | Consultation **PPIE** (2–3 patients-partenaires sur la Feuille d'information) | Recommandation Swissethics 2025–2026 avant inclusion | Planifié |
| **2027-01-31** | Qualification finale poste/micro `S1-BULLE` + verrouillage Go/No-Go AIPD | Prérequis obligatoire avant premier patient inclus (FPI) | Planifié |
| **2027-02 / 2027-03** | Réponse CER-VD (délai légal 30–60 j) & premier contact **Innosuisse / CHUV / HUG / Idiap** | Déclenchement des inclusions Phase 2 & co-financement R&D | À venir |
| **2027-T2 → 2027-T4** | Inclusions prospectives ($N = 60\text{–}100$, cible $80$) + sous-cohorte test-retest ($n \ge 35$) | Validation $\text{ICC} \ge 0,75$ et suivi longitudinal intra-sujet | À venir |

---

## 3. Liste des tâches actives (Check-list suivie)

### Priorité 1 — Court terme (Décembre 2026 – Janvier 2027)
- [x] Finaliser `VocalPsyDesktop v6-proprietary` (100 % Clean IP, 156 tests `pytest`, Onglet 6 $\theta$/$\zeta$ + Mode aveugle CER)
- [x] Déployer le relais E2EE Zero-Knowledge en Suisse (AES-256-GCM + Scrypt, 10/10 tests) et synchroniser le poste Windows 11
- [x] Rédiger l'intégralité du dossier BASEC / CER-VD (8 pièces : Lettre, Protocole ORH Cat. A, Consentements, SOP/CRF, AIPD/DMP, Cadrage Innosuisse, Notice IA, Attestation site `S1-BULLE`)
- [x] Harmoniser la gouvernance : ALRpsy Sàrl (Bulle uniquement), absence de conflit d'intérêts, Dr méd. Alexandre CHANACHEV responsable sécurité des données & analyse statistique
- [x] Publier la vitrine publique du projet et les présentations minimalistes FR/EN (8 diapositives)
- [ ] **Poste macOS :** sauvegarder `data/` & `VocalPsyData`, dériver la clé locale Scrypt, synchroniser le poste macOS avec Windows 11 et installer le lanceur 1-clic
- [ ] **Brouillon BASEC :** ouvrir le dossier `VOCALPSY-P2` sur `submissions.swissethics.ch` (CER-VD) pour obtenir le numéro BASEC (`2027-00XXX`)
- [ ] **4 champs administratifs BASEC :** insérer dans les documents finaux (1) N° BASEC, (2) date/organisme du certificat GCP (ICH E6(R3)) + CV datés/signés, (3) assureur & police RC pro ALRpsy Sàrl, (4) modèle exact du microphone USB cardioïde (`SOP-01`)
- [ ] **Export PDF & dépôt BASEC :** signer les pièces `00`, `01`, `04`, `06`, `07`, exporter en PDF propres et soumettre à la CER-VD dès le 4 janvier 2027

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

- **2026-12-23 :** Création du fil de suivi automatisable (`PROJECT_TRACKER.md`) pour suivi périodique Gemini / NotebookLM. Validation complète de la gouvernance `VOCALPSY-P2` : ALRpsy Sàrl (Bulle `S1-BULLE` uniquement), absence de conflit d'intérêts, Dr méd. Alexandre CHANACHEV désigné Responsable sécurité des données & analyse statistique, 8 pièces BASEC/CER-VD finalisées (Word `.docx` & Markdown) et synchronisées.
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
