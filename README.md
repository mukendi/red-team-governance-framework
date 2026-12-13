# red-team-governan# Standard Red Team Governance Framework

Un cadre méthodologique générique, pragmatique et **multi-juridiction** pour structurer, encadrer et piloter des opérations **Red Team** et **Purple Team**[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).

Conçu pour être adaptable à tout secteur d'activité et à toute juridiction sans ancrage réglementaire rigide par défaut, ce framework met l'accent sur la maîtrise du risque opérationnel, la sécurité opérationnelle (*OpSec*) et l'évaluation réelle de la résilience[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

---

## Contenu du dépôt

| Document | Format Word / Docs | Format Markdown | Objectif |
| :--- | :--- | :--- | :--- |
| **1. Charte Red Team** | [Télécharger (.docx)](docs/01-Charte-Red-Team.docx) | [Lire (.md)](markdown/01-Charte-Red-Team.md) | Définit la gouvernance, le positionnement, la *White Team*, l'escalade urgente (`< 30 min`) et la grille d'évaluation sur 6 dimensions[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span). |
| **2. Matrice RACI** | [Télécharger (.docx)](docs/02-Matrice-RACI-Red-Team.docx) | [Lire (.md)](markdown/02-Matrice-RACI-Red-Team.md) | Clarifie les responsabilités (`R`, `A`, `C`, `I`) sur 6 phases opérationnelles et les activités transverses, avec protection du *need-to-know* en mode *Blind / Double-Blind*[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span). |
| **3. Rules of Engagement (RoE)** | [Télécharger (.docx)](docs/03-Rules-of-Engagement-RoE.docx) | [Lire (.md)](markdown/03-Rules-of-Engagement-RoE.md) | Encadre le périmètre, les techniques autorisées/interdites, la gestion des données sensibles, l'intégrité probatoire (SHA-256) et la décision *Go/No-Go*[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span). |

---

## Principes clés du framework

* **Neutralité réglementaire et multi-juridiction** : Adaptable aux réglementations locales, normes sectorielles (PCI-DSS, ISO 27001) ou exigences spécifiques de tests guidés par la menace (TLPT) lorsqu'elles s'appliquent[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
* **Un seul décideur (`A`) par activité** : Élimine les zones grises lors des arbitrages critiques et des bascules en gestion de crise[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).
* **Protection du *need-to-know*** : Préserve la confidentialité des exercices *Blind* et *Double-Blind* pour garantir un test réaliste des capacités de détection et de réponse[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span).
* **Escalade urgente en `< 30 minutes`** : Arrêt immédiat et contact téléphonique direct en cas d'impact imprévu ou de détection d'un incident réel[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span).
* **Évaluation sur 6 dimensions** : Dépasse la lecture binaire « compromis / non compromis » en mesurant **Prévention, Détection, Investigation, Réponse, Containment et Résilience**[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span).

---

## Utilisation et personnalisation

1. Téléchargez les modèles depuis le dossier `docs/` (ou clonez le dépôt).
2. Remplacez les champs `[À compléter]` selon votre organisation, votre périmètre technique et le cadre légal applicable[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span).
3. Validez les scénarios et les mesures de mitigation avant le *Go/No-Go*[span_28](start_span)[span_28](end_span)[span_29](start_span)[span_29](end_span).

---

## Avertissement & Licence

*Ces documents sont fournis à titre de modèles méthodologiques génériques. Ils doivent être revus et validés par vos équipes sécurité, juridiques et conformité avant toute utilisation opérationnelle.*

Distribué sous licence **MIT** ou **CC BY 4.0** (libre utilisation et adaptation avec mention de la source).
