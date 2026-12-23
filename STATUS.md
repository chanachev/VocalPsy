# VocalPsy — État d'Avancement & Feuille de Route / Project Status

> **Dernière mise à jour :** 23 décembre 2026  
> **Porteur de projet :** ALRpsy Sàrl (Bulle, Suisse · `cppg@hin.ch`) — Dr méd. Alexandre CHANACHEV (PI) & Dre méd. Rayna Aleksandrova DABNISHKA-CHANACHEVA (Co-investigatrice)  
> **Statut réglementaire actuel :** Logiciel de recherche exploratoire non diagnostique (préparation étude observationnelle **ORH Chap. 2, Catégorie A** — Suisse)

---

## Vue synthétique de progression

| Domaine | Avancement | Statut |
| :--- | :--- | :--- |
| **Moteur acoustique propriétaire (`VocalPsy-DSP v1`)** | 26 biomarqueurs physiques auditables en NumPy/SciPy pur (100 % Clean IP, zéro `openSMILE`, zéro transcription) | **Terminé ✓** |
| **Modélisation explicable (`θ` / `ζ` & Mode aveugle CER)** | Régression logistique L2 + validation croisée `StratifiedGroupKFold` + masquage complet en Mode aveugle CER | **Terminé ✓** |
| **Application desktop native (Windows 11 & macOS)** | Exécutables autonomes hors ligne, interface 6 onglets, rapports HTML/SVG, deltas baseline, export `CSV` | **Terminé ✓** |
| **Qualité & Vérification automatisée** | **156 tests `pytest`** (app & DSP) + **10/10 tests `unittest`** (cryptographie & synchro E2EE) | **Terminé ✓** |
| **Synchronisation Zero-Knowledge suisse** | Protocole `Scrypt + AES-256-GCM + AAD`, relais 100 % droit suisse hors CLOUD Act validé en production | **Opérationnel ✓** |
| **Dossier éthique Phase 2 (`VOCALPSY-P2` · `BASEC 2026-02873`)** | Protocole ORH Cat. A, Synopsis FR/EN, Consentements patient (Principal + ORH Chap. 3), SOP/CRF, AIPD nLPD/DMP & Notice IA Swissethics **soumis sur BASEC le 23.12.2026 (CER-VD)** | **Déposé CER-VD ✓** |
| **Inclusions cliniques Phase 2 ($N = 60\text{–}100$)** | Recrutement prospectif sur 24 semaines (FPI cible : 31.03.2027 · LPLV : 30.09.2028) + test-retest ($n \ge 35$, cible $\text{ICC} \ge 0,75$) après autorisation CER-VD | **En attente CER ○** |
| **Collaborations académiques suisses & Innosuisse** | Ouvert aux partenariats (CHUV, HUG, Idiap, CTU suisses) pour R&D fédérée, Chèque Innosuisse et publication STROBE / TRIPOD+AI | **En discussion ▸** |
| **Phase 3 — Certification dispositif médical (CE / ODim IIa)** | SMQ ISO 13485 / IEC 62304 / ISO 14971 et investigation clinique multicentrique OClin-Dim *(conditionnée aux résultats Phase 2)* | **Horizon 18–36 mois ○** |

---

## Journal des jalons récents (Changelog public)

### Décembre 2026 — Finalisation Phase 1 & Dépôt Officiel BASEC / CER-VD
- **23 décembre 2026 — Soumission officielle `VOCALPSY-P2` (`BASEC 2026-02873`, CER-VD) :** dépôt de la demande d'autorisation **ORH Chap. 2, Catégorie A** alignée sur la révision ORH (RO 2024 321, art. 23a ORH), ICH GCP E6(R3) et le Guide IA Swissethics (17 avril 2025).
- **Release `v6-proprietary` (100 % Clean IP) :** remplacement complet des extracteurs tiers par `VocalPsy-DSP v1` propriétaire et déterministe.
- **Onglet 6 ($\theta$ / $\zeta$) & Garde-fou réglementaire :** ajout du moteur logistique explicable et du **Mode aveugle protocole CER** empêchant tout biais d'ancrage durant le recueil observationnel.
- **Apprentissage fédéré (`.vpk.json`) :** validation de l'échange de poids de modèles entre postes sans aucune donnée patient.
- **Infrastructure suisse Zero-Knowledge :** mise en production du relais E2EE 100 % suisse conforme nLPD et recommandations FMH (août 2025).

### Prochaines étapes (2027–2028)
- **T1 2027 :** Examen du dossier par la **CER-VD** (réouverture 4 janvier 2027), consultation patients-partenaires (PPIE), qualification acoustique finale du site `S1-BULLE` et échanges partenaires académiques (Innosuisse).
- **31.03.2027 → 30.09.2028 :** Recrutement et suivi longitudinal de la cohorte prospective ($N_{\max} = 100$, cible 80) + sous-cohorte test-retest ($\text{ICC} \ge 0,75$).
- **Fin 2028 :** Gel de base horodaté SHA-256, analyse statistique finale reproductible (sous la responsabilité du Dr méd. Alexandre CHANACHEV, avec relecture académique externe optionnelle) et soumission d'un manuscrit scientifique (*Open Access*, guidelines STROBE & TRIPOD+AI).

---

*Voir aussi le fil de suivi détaillé prêt pour suivi automatisé (Gemini / NotebookLM) : [`PROJECT_TRACKER.md`](PROJECT_TRACKER.md).*
