<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/vocalpsy-logo-resonance-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/vocalpsy-logo-resonance.png">
  <img alt="VocalPsy" src="docs/assets/vocalpsy-logo-resonance.png" width="320">
</picture>

### Explainable Acoustic Vocal Biomarkers · Local-First Clinical Software · Swiss Zero-Knowledge Privacy

**Projet de recherche clinique en santé mentale — ALRpsy Sàrl · [`cppg@hin.ch`](mailto:cppg@hin.ch) · Bulle, Suisse**

[![IP Status](https://img.shields.io/badge/DSP%20Engine-100%25%20Clean%20IP-1D4ED8?style=flat-square)](#architecture--4-briques-fondamentales)
[![Privacy](https://img.shields.io/badge/Privacy-Swiss%20Zero--Knowledge%20E2EE-059669?style=flat-square)](#souverainet%C3%A9-suisse--conformit%C3%A9)
[![Tests](https://img.shields.io/badge/Automated%20Tests-166%20Passing-0D9488?style=flat-square)](#%C3%A9tat-davancement-du-projet--project-status)
[![Clinical Stage](https://img.shields.io/badge/Clinical%20Phase-Phase%202%20BASEC%20Submitted-059669?style=flat-square)](STATUS.md)
[![Regulatory](https://img.shields.io/badge/Status-Research%20Only%20%28Non--Diagnostic%29-475569?style=flat-square)](#avertissement-r%C3%A9glementaire--regulatory-notice)

[Français](#pr%C3%A9sentation-du-projet) · [English Summary](#english-overview) · [Fil de suivi (`PROJECT_TRACKER.md`)](PROJECT_TRACKER.md) · [État d'avancement (`STATUS.md`)](STATUS.md) · [Présentation FR (8 slides `.pptx`)](presentations/VocalPsy_Public_Overview_2026_FR.pptx) · [Presentation EN (8 slides `.pptx`)](presentations/VocalPsy_Public_Overview_2026_EN.pptx)

</div>

---

> **Avertissement réglementaire / Regulatory Notice :**  
> **VocalPsy** est un logiciel de **recherche clinique exploratoire et non diagnostique** faisant l'objet d'une demande d'autorisation observationnelle (**ORH Chap. 2, Catégorie A**, Suisse — **déposée sur BASEC / CER-VD le 23.12.2026**). Il ne constitue **pas** un dispositif médical certifié CE / ODim et ne doit pas être utilisé pour poser un diagnostic ni guider une décision thérapeutique.  
> *Ce dépôt public présente la vision scientifique, l'architecture générale et l'état d'avancement du projet. Le code source propriétaire et les dossiers cliniques complets sont maintenus dans des dépôts privés distincts.*

---

## Présentation du projet

**VocalPsy** (`VocalPsyDesktop`, branche `v6-proprietary`) est un logiciel clinique et de recherche **100 % Local-First** (Windows 11 & macOS) conçu par des psychiatres FMH en Suisse pour explorer la valeur des **biomarqueurs acoustiques vocaux explicables** dans le suivi longitudinal des troubles dépressifs et anxieux.

Contrairement aux solutions cloud reposant sur des réseaux profonds « boîtes noires » ou la transcription de la parole, VocalPsy repose sur trois principes fondateurs :

1. **Chaque patient est son propre témoin :** suivi longitudinal intra-sujet mesurant l'évolution acoustique par rapport à la *baseline* individuelle, couplé aux échelles cliniques de référence (MADRS, PHQ-9, GAD-7, CGI-S).
2. **Explicabilité complète (*glass-box*) & zéro transcription :** le moteur propriétaire **`VocalPsy-DSP v1`** extrait **26 indicateurs physiques auditables** (stabilité F0, rythme, énergie, prosodie) sans jamais transcrire ni analyser le contenu verbal du discours.
3. **Souveraineté médicale suisse (*Privacy by Design*) :** traitement acoustique 100 % local hors ligne, pseudonymisation stricte (`SUBJ-xxx`), partage fédéré optionnel des poids de modèles uniquement (`.vpk.json`, zéro donnée patient) et synchronisation chiffrée de bout en bout **Zero-Knowledge** hébergée exclusivement en Suisse.

---

## Architecture : 4 briques fondamentales

```mermaid
flowchart LR
    A["1. Capture locale<br/>.wav pseudonymisé<br/>(SUBJ-xxx · 0 nom)"] --> B["2. VocalPsy-DSP v1<br/>26 biomarqueurs physiques<br/>NumPy/SciPy pur · 0 STT"]
    B --> C["3. IA Explicable θ / ζ<br/>Régression logistique L2<br/>Mode aveugle CER"]
    C --> D["4. Stockage Local-First<br/>SQLite + Rapports HTML/SVG<br/>Windows 11 & macOS"]
    D -. "Poids seuls (.vpk.json)<br/>0 donnée patient" .-> E["Réseau Fédéré<br/>Multi-sites"]
    D <-->|"AES-256-GCM Zero-Knowledge<br/>Hors US CLOUD Act"| F["Relais chiffré<br/>100 % Suisse"]
```

| Brique | Rôle (expliqué simplement) | Garanties clés |
| :--- | :--- | :--- |
| **1. Cœur DSP & IA Explicable** | *Le « microscope acoustique »* (`VocalPsy-DSP v1`) + modélisation logistique transparente $\theta$ (dépression) / $\zeta$ (anxiété) | 100 % Clean IP (0 `openSMILE`, 0 licence NC) · Validation croisée anti-fuite (`StratifiedGroupKFold`) · Mode aveugle CER |
| **2. Interface Locale & Stockage** | *Un « mini-site privé » hors ligne* en 6 onglets + base SQLite pseudonymisée + rapports HTML/SVG | Fonctionne sans Internet · Deltas vs baseline · Export recherche `CSV` · Zéro transcription du discours |
| **3. Packaging Natif & Qualité** | *Logiciel autonome prêt à lancer* sur Windows 11 et macOS + vérifications automatisées | **156 tests `pytest`** + **10/10 tests cryptographiques** · Séparation stricte hors autres applications du cabinet |
| **4. Synchronisation E2EE Suisse** | *La « valise blindée »* synchronisant les postes du cabinet via un relais suisse opaque | **Scrypt + AES-256-GCM** côté client · Hébergement 100 % droit suisse · Conforme nLPD & art. 321 CP (FMH 2025) |

---

## État d'avancement du projet / Project Status

*Suivi complet des jalons disponible dans [`PROJECT_TRACKER.md`](PROJECT_TRACKER.md) & [`STATUS.md`](STATUS.md) — Dernière mise à jour : **23 décembre 2026**.*

| Phase | Jalons clés | Statut |
| :--- | :--- | :---: |
| **Phase 1 — Ingénierie & Preuve technique** | Moteur 100 % Clean IP `VocalPsy-DSP v1` (26 biomarqueurs), interface 6 onglets dont $\theta$/$\zeta$ & **Mode aveugle CER**, exécutables Windows 11 & macOS, **156 tests `pytest`** + **10/10 tests E2EE**, relais suisse Zero-Knowledge en production. | **Terminée ✓** |
| **Phase 2 — Étude observationnelle `VOCALPSY-P2` (ORH Cat. A)** | Dossier complet **BASEC / CER-VD** **officiellement soumis le 23.12.2026** (Protocole Swissethics + Guide IA avril 2025 + PPIE, Synopsis, Consentements, SOP/CRF, AIPD nLPD & Notice IA). Cohorte : $N_{\max} = 100$ (cible 80), 24 semaines, co-critère primaire $\text{ICC} \ge 0,75$. | **Déposée CER-VD ✓** |
| **Partenariats R&D suisses (Innosuisse)** | Ouverture à des collaborations académiques suisses (départements de psychiatrie, unités CTU, laboratoires de traitement de la parole — ex. CHUV, HUG, Idiap). | **Ouvert aux échanges ▸** |
| **Phase 3 — Dispositif médical & eCOA (Horizon 18–36 m)** | Système qualité **ISO 13485 / IEC 62304 / ISO 14971**, investigation clinique multicentrique **OClin-Dim / Swissmedic** et certification **CE / ODim Classe IIa** *(conditionnée aux résultats Phase 2)*. | **Planifiée ○** |

---

## Présentations publiques (version minimaliste · 8 diapositives)

- **Français :** [`presentations/VocalPsy_Public_Overview_2026_FR.pptx`](presentations/VocalPsy_Public_Overview_2026_FR.pptx) *(8 diapositives 16:9 — contexte clinique, 4 briques expliquées simplement, méthodologie, conformité suisse, état d'avancement, protocole Phase 2 et contact)*
- **English :** [`presentations/VocalPsy_Public_Overview_2026_EN.pptx`](presentations/VocalPsy_Public_Overview_2026_EN.pptx) *(8 widescreen 16:9 slides — clinical rationale, plain-language architecture, methodology, Swiss privacy, current status, Phase 2 study design, collaboration)*

---

## Souveraineté suisse & Conformité

- **nLPD suisse (RS 235.1) & RGPD :** *Privacy by Design & Default*, pseudonymisation stricte, minimisation maximale, archivage légal de recherche 10 ans (art. 23a ORH révisée).
- **Secret médical (art. 321 CP) & recommandations FMH (août 2025) :** double verrou combinant hébergement exclusivement sous droit suisse (hors US CLOUD Act) et chiffrement de bout en bout Zero-Knowledge.
- **Éthique de l'IA (Guide Swissethics du 17 avril 2025 & EU AI Act art. 5(1)(f)) :** transparence complète envers les participants, explicabilité *glass-box*, audit des biais démographiques/acoustiques, et ancrage exclusif en recherche médicale (exclusion catégorique de tout usage RH ou éducatif).
- **Indépendance scientifique :** étude Phase 2 entièrement initiée par les investigateurs, sans financement pharmaceutique ni conflit d'intérêts.

---

## English Overview

**VocalPsy** is a Swiss **Local-First** clinical research platform (Windows 11 & macOS) investigating explainable acoustic vocal biomarkers for longitudinal monitoring of depressive and anxiety disorders.

- **100% Clean IP DSP (`VocalPsy-DSP v1`):** extracts 26 auditable physical vocal indicators locally in pure NumPy/SciPy — zero speech-to-text transcription and zero encumbered third-party models.
- **Glass-Box Clinical AI (`θ` / `ζ`):** L2 logistic probabilities evaluated with leak-free `StratifiedGroupKFold`, built-in **CER Blind Mode** for observational research, and privacy-preserving federated weight sharing (`.vpk.json`, zero patient data).
- **Swiss Zero-Knowledge Privacy:** client-side `Scrypt + AES-256-GCM` encryption over a Swiss-hosted relay outside the US CLOUD Act, compliant with Swiss nFADP (SR 235.1) and Art. 321 SCC.
- **Current Milestone (Dec. 23, 2026):** Phase 1 engineering & verification completed (**156 `pytest` + 10 E2EE tests passing**); Phase 2 prospective observational study dossier (**`VOCALPSY-P2`**, Swiss HRO Chapter 2 Category A, $N_{\max} = 100$, target $\text{ICC} \ge 0.75$) **officially submitted on BASEC to CER-VD**.

---

## Références scientifiques clés (2024–2026)

- *JMIR Mental Health* (Oct. 2025, PMC12590051) — Systematic review & meta-analysis of speech biomarkers in mental health (105 studies).
- *Life* (Sept. 2026, PMC13608756) — Scoping review of vocal biomarkers in depression/anxiety (34 studies; median AUC 0.861; 9% prospective longitudinal).
- DMHS Study (2025, >4,000 subjects) — Concordance between self-reported PHQ-9 and clinician-rated MADRS ($r = 0.42\text{–}0.69$).
- NIH **Bridge2AI-Voice** v4.0.0 (Oct. 2026, 48,226 recordings, 1,370 participants) & **VOCAL Consensus** (*Digital Biomarkers*, July 2026).
- **VOICE-DEP** (*PLOS ONE*, Sept. 2026) — Prospective longitudinal acoustic drift monitoring.
- Swissethics Guidance on Artificial Intelligence in Human Research (April 17, 2025) & ICH GCP E6(R3) (Switzerland, Aug. 2025).

---

## Équipe clinique & Collaborations

- **Dr méd. Alexandre CHANACHEV** — Psychiatre et psychothérapeute FMH *(Investigateur principal, ALRpsy Sàrl, Bulle, Suisse)*
- **Dre méd. Rayna Aleksandrova DABNISHKA-CHANACHEVA** — Psychiatre et psychothérapeute *(Co-investigatrice, ALRpsy Sàrl, Bulle, Suisse)*
- **Contact sécurisé (HIN) :** [`cppg@hin.ch`](mailto:cppg@hin.ch)

*Nous accueillons avec intérêt les prises de contact de partenaires académiques suisses (psychiatrie universitaire, unités CTU, laboratoires de traitement du signal vocal et biostatisticiens) dans le cadre de la validation Phase 2 et de projets R&D Innosuisse.*
