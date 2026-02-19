# Avertissement juridique / Disclaimer & Legal Notice

> Version française ci-dessous, followed by the [English version](#english-version).

---

## Version française

### Absence de garantie

Ce logiciel est fourni **« en l'état »**, sans garantie d'aucune sorte, expresse ou implicite, y compris, sans s'y limiter, les garanties de qualité marchande, d'adéquation à un usage particulier et d'absence de contrefaçon. Voir la [licence AGPL-3.0](LICENSE) pour les conditions complètes.

### Pas un conseil comptable, fiscal ou juridique

Ce logiciel est une **interface technique** vers l'API Pennylane. Il ne constitue **en aucun cas** un conseil comptable, fiscal, juridique ou financier.

- Il ne **remplace pas** un expert-comptable inscrit à l'Ordre ou tout autre professionnel qualifié
- Il ne **garantit pas** l'exactitude, l'exhaustivité ou la conformité réglementaire des opérations effectuées
- Il ne **valide pas** la conformité des écritures comptables aux normes applicables (PCG, IFRS ou autres)

**Vous devez consulter un professionnel qualifié** pour toute décision comptable ou fiscale. Le(s) auteur(s) déclinent toute responsabilité quant à l'exactitude des opérations réalisées via cet outil.

### Limitation de responsabilité

Dans les limites autorisées par le droit applicable, le(s) auteur(s) et contributeurs ne pourront en aucun cas être tenus responsables de dommages directs, indirects, accessoires, spéciaux, exemplaires ou consécutifs (y compris, sans s'y limiter, perte de bénéfices, perte de données, interruption d'activité, pénalités financières, redressements fiscaux ou sanctions réglementaires) découlant de quelque manière que ce soit de l'utilisation de ce logiciel, même s'ils ont été informés de la possibilité de tels dommages.

### Responsabilité de l'utilisateur

En utilisant ce logiciel, vous reconnaissez et acceptez que **vous êtes seul responsable** de :

- **La vérification de toutes les opérations** avant et après exécution — le skill affiche les payloads avant les opérations d'écriture, mais la validation finale vous incombe
- **La conformité réglementaire** avec vos normes comptables locales, la réglementation fiscale et toute loi applicable
- **La sauvegarde** de vos données comptables
- **Le contrôle de l'accès** à votre clé API Pennylane et sa révocation en cas de compromission
- **L'évaluation de l'adéquation** de cet outil à votre cas d'usage spécifique

### Confidentialité des données et transit

**Vos données comptables sont sensibles.** En utilisant ce skill, prenez note de ce qui suit :

- **Données transmises aux fournisseurs de LLM** : lorsque ce skill est utilisé avec des modèles hébergés dans le cloud (ex. Claude d'Anthropic), vos données comptables — noms de clients, coordonnées fournisseurs, montants de factures, transactions bancaires, écritures comptables — sont transmises aux serveurs du fournisseur de LLM pour traitement. Ces données sont soumises aux conditions d'utilisation et à la politique de confidentialité du fournisseur.
- **Aucune donnée stockée par le skill** : ce skill ne stocke, ne met en cache et ne journalise aucune donnée comptable. En revanche, le fournisseur de LLM peut traiter et stocker temporairement les données selon ses propres politiques.
- **RGPD et protection des données** : si vos données comptables contiennent des données personnelles (noms, adresses, coordonnées, informations bancaires), leur envoi à un LLM hébergé dans le cloud peut constituer un transfert de données au sens du RGPD ou de réglementations équivalentes. **Il vous appartient** de vous assurer que ces transferts sont conformes aux lois applicables en matière de protection des données, y compris l'obtention des consentements nécessaires ou l'établissement des bases légales appropriées.
- **Recommandation** : pour les données comptables de production, nous recommandons fortement l'utilisation d'un **modèle local** (ex. via [Ollama](https://ollama.com)) afin de conserver toutes vos données sur votre machine. Voir le [README](README.md#data-privacy-use-local-models) pour les instructions d'installation.

### Pas un service comptable réglementé

Ce logiciel est un **outil open source auto-hébergé** que vous installez et exécutez sur votre propre machine. Il ne s'agit ni d'un service hébergé, ni d'une plateforme SaaS, ni d'une application comptable réglementée.

- Le(s) auteur(s) ne **fournissent pas** de prestations comptables, directement ou indirectement
- Le(s) auteur(s) n'**accèdent pas**, ne **traitent pas** et ne **stockent pas** vos données comptables
- Le(s) auteur(s) n'**agissent pas** en qualité de sous-traitant ou de responsable de traitement au sens du RGPD
- L'utilisation de cet outil pour effectuer des prestations comptables pour le compte de tiers peut être soumise à des réglementations professionnelles (en France, les travaux comptables pour autrui sont réglementés par l'Ordre des Experts-Comptables en vertu de l'Ordonnance n° 45-2138 du 19 septembre 1945). **Le respect de ces réglementations relève de votre seule responsabilité.**

### Limites des LLM

Ce skill repose sur un modèle de langage (LLM) pour interpréter vos instructions et générer des appels API. Les LLM peuvent :

- **Mal interpréter** des instructions ambiguës
- **Générer des payloads incorrects** malgré les vérifications de sécurité
- **Halluciner** des données qui n'existent pas dans votre compte Pennylane

Les mesures de sécurité intégrées (invites de confirmation, affichage des payloads, signalement des montants inhabituels) **réduisent mais n'éliminent pas** le risque d'erreurs. Vérifiez toujours le payload affiché avant de confirmer une opération d'écriture.

### Open source et responsabilité des tiers

Ce logiciel est distribué sous [licence AGPL-3.0](LICENSE). Des tiers peuvent le forker, le modifier et le redistribuer. Le(s) auteur(s) d'origine ne sont **pas responsables** :

- Des versions modifiées de ce logiciel
- Des intégrations ou plugins tiers
- De toute utilisation de ce logiciel contraire aux lois et réglementations applicables
- Des dommages causés par des modifications ou configurations tierces

### Juridiction

Le présent avertissement est régi par le droit français et interprété conformément à celui-ci. Tout litige découlant de l'utilisation de ce logiciel sera soumis à la compétence exclusive des tribunaux français compétents.

---

## English version

### No Warranty

This software is provided **"as is"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. See the [AGPL-3.0 license](LICENSE) for full terms.

### Not Accounting, Tax, or Legal Advice

This software is a **technical interface** to the Pennylane API. It does **not** constitute accounting, tax, legal, or financial advice of any kind.

- It does **not** replace a qualified accountant (expert-comptable, CPA, or equivalent)
- It does **not** guarantee the accuracy, completeness, or regulatory compliance of any operation
- It does **not** validate that accounting entries conform to applicable standards (PCG, IFRS, or other)

**You must consult a qualified professional** for all accounting and tax decisions. The author(s) assume no responsibility for the correctness of any operation performed through this tool.

### Limitation of Liability

To the maximum extent permitted by applicable law, in no event shall the author(s) or contributors be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, loss of profits, loss of data, business interruption, financial penalties, tax reassessments, or regulatory sanctions) arising in any way out of the use of this software, even if advised of the possibility of such damage.

### User Responsibility

By using this software, you acknowledge and agree that **you are solely responsible** for:

- **Verifying all operations** before and after execution — the skill shows payloads before write operations, but final validation is your responsibility
- **Ensuring regulatory compliance** with your local accounting standards, tax regulations, and any applicable laws
- **Maintaining proper backups** of your accounting data
- **Controlling access** to your Pennylane API key and revoking it if compromised
- **Assessing the suitability** of this tool for your specific use case

### Data Privacy & Data Transit

**Your accounting data is sensitive.** When using this skill, be aware of the following:

- **Data sent to LLM providers**: When used with cloud-hosted models (e.g. Anthropic's Claude), your accounting data — including customer names, supplier details, invoice amounts, bank transactions, and ledger entries — is transmitted to the LLM provider's servers for processing. This data is subject to the LLM provider's terms of service and privacy policy.
- **No data stored by the skill**: This skill does not store, cache, or log any accounting data. However, the LLM provider may process and temporarily store data according to their own policies.
- **GDPR and data protection**: If your accounting data contains personal data (names, addresses, contact details, bank information), sending it to a cloud-hosted LLM may constitute a data transfer under GDPR or equivalent regulations. **You are responsible** for ensuring such transfers comply with applicable data protection laws, including obtaining any necessary consents or establishing appropriate legal bases.
- **Recommendation**: For production accounting data, we strongly recommend using a **local model** (e.g. via [Ollama](https://ollama.com)) to keep all data on your machine. See the [README](README.md#data-privacy-use-local-models) for setup instructions.

### Not a Regulated Accounting Service

This software is a **self-hosted, open-source tool** that you install and run on your own machine. It is not a hosted service, a SaaS platform, or a regulated accounting application.

- The author(s) do **not** provide accounting services, directly or indirectly
- The author(s) do **not** access, process, or store your accounting data
- The author(s) do **not** act as data processors or data controllers under GDPR
- Using this tool to perform accounting services for third parties may be subject to professional regulations in your jurisdiction (e.g. in France, accounting services for third parties are regulated by the Ordre des Experts-Comptables under Ordonnance n° 45-2138). **Compliance with such regulations is your responsibility.**

### LLM Limitations

This skill relies on a Large Language Model (LLM) to interpret your instructions and generate API calls. LLMs can:

- **Misinterpret** ambiguous instructions
- **Generate incorrect** API payloads despite safety checks
- **Hallucinate** data that does not exist in your Pennylane account

The built-in safety measures (confirmation prompts, payload display, amount flagging) **reduce but do not eliminate** the risk of errors. Always review the displayed payload before confirming any write operation.

### Open Source & Third-Party Responsibility

This software is distributed under the [AGPL-3.0 license](LICENSE). Third parties may fork, modify, and redistribute it. The original author(s) are **not responsible** for:

- Modified versions of this software
- Third-party integrations or plugins
- Any use of this software that violates applicable laws or regulations
- Damages caused by third-party modifications or misconfigurations

### Jurisdiction

This disclaimer is governed by and construed in accordance with the laws of France. Any dispute arising from the use of this software shall be subject to the exclusive jurisdiction of the competent courts of France.

---

*Last updated: 2026-02-19 / Dernière mise à jour : 19/02/2026*
