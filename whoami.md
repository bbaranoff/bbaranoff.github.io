# À propos

> Bastien Baranoff — cybersécurité en radio logicielle (SDR). Parcours, expérience,
> quotes et contributions open-source. Le labo et les cours sont sur la
> [page d'accueil](index.md).

## Profil

| | |
|---|---|
| **Nom** | Bastien Baranoff |
| **Spécialité** | Cybersécurité en radio logicielle (SDR) |
| **Localisation** | Paris, France |
| **E-mail** | [bastienbaranoff@gmail.com](mailto:bastienbaranoff@gmail.com) |
| **GitHub** | [bbaranoff](https://github.com/bbaranoff) |
| **LinkedIn** | Bastien Baranoff |
| **Site** | [bbaranoff.github.io](https://bbaranoff.github.io/) |
| **Langues** | Français (langue maternelle) · Anglais (professionnel) |

## Parcours

Physique → électronique → informatique → embarqué → **radio logicielle**.

## Expérience

| Poste | Organisation | Année | Détail |
|-------|--------------|-------|--------|
| Recherche en cybersécurité | [Penthertz](https://penthertz.com/) | 2024 | |
| Enseignant vacataire | [Université de Perpignan Via Domitia](https://univ-perp.fr/) | 2024 | |
| Développeur | [PROMES-CNRS](https://www.promes.cnrs.fr/) | 2021 | Tests de connexion LoRa(WAN) |
| Développeur | [Tata Advanced Systems](https://www.tataadvancedsystems.com/) | 2020 | Évaluation de sécurité mobile |
| Enseignant | Lycée Déodat de Séverac | 2017 | Éducation nationale |
| Génie électrique | [PROMES-CNRS](https://www.promes.cnrs.fr/) | 2013 | Recherche (junior) |

<p class="logos">
  <a href="https://penthertz.com/"><img src="assets/Penthertz_logo.png" alt="Penthertz"></a>
  <a href="https://univ-perp.fr/"><img src="assets/upvd.png" alt="Université de Perpignan Via Domitia"></a>
  <a href="https://www.promes.cnrs.fr/"><img src="assets/cropped-PROMES-LONG-petit-pour-web.jpg" alt="PROMES-CNRS"></a>
  <a href="https://www.tataadvancedsystems.com/"><img src="assets/tata.png" alt="Tata Advanced Systems"></a>
</p>

## Formation

| Diplôme | Établissement | Années |
|---------|---------------|--------|
| Licence, Informatique | Université de Perpignan Via Domitia | 2020–2021 |
| Master, Électronique et informatique | Université de Perpignan Via Domitia | 2011–2013 |

## Quotes

- **40C3 — Chaos Communication Congress** (30 décembre 2026) —
  [*Emulating the baseband*](https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/emulating-the-baseband) :
  faire tourner, sans modification, la ROM du DSP d'un vrai téléphone GSM sur un
  PC (voir [QEMU-Calypso](projects/qemu-calypso.md)).
- **Gdańsk University of Technology** (2021) — M. Gronau, A. Bysewski,
  K. Kobierzyński, A. Trzebiatowski, J. Filipiak,
  [*« Evaluation of 4G-LTE security and realization of a test stand for redirection attack »*](https://projektgrupowy.eti.pg.gda.pl/editions/16/projects/4170/presentations/109),
  Dept. of Radio Communication Systems and Networks : l'équipe a utilisé mon
  image Docker et mes outils pour l'attaque de redirection LTE, et cite mon
  GitHub en référence **[29]**.
- **MyriadRF** — [OTA: OpenBSC Setup Scripts, 80MSPS from a LimeSDR Mini, a Satellite Hunt, and More](https://myriadrf.org/stories/ota-openbsc-setup-scripts-80msps-from-a-limesdr-mini-a-satellite-hunt-and-more/)
- **MyriadRF** — [OTA: LimeNET Micro, OpenAirInterface, OsmoCon 2018 Videos, and More](https://myriadrf.org/stories/ota-limenet-micro-openairinterface-osmocon-2018-videos-and-more/)

## Ailleurs sur le web

- **Forum Osmocom** — [Porting QEMU to Layer1 highram ELF in a no-RF Osmocom Network-in-the-Box](https://discourse.osmocom.org/t/porting-qemu-to-layer1-highram-elf-in-a-no-rf-osmocom-network-in-the-box-environment/)
- **X / Twitter** — [une démonstration en vidéo](https://x.com/i/status/1763577169865826734)

## Contributions open-source

Une sélection de mes dépôts publics, classés par domaine. Liste complète sur
[github.com/bbaranoff](https://github.com/bbaranoff) — projets détaillés dans la
[section Projets](projects/).

### LTE / 5G — downgrade et redirection

| Projet | Description |
|---------|-------------|
| [LTE-Redirection_Attack](https://github.com/bbaranoff/LTE-Redirection_Attack) | Force un mobile cible vers un réseau non sûr (cité en recherche académique, voir plus haut). |
| [openlte](https://github.com/bbaranoff/openlte) | Pile OpenLTE servant de base aux recherches sur la redirection. |
| [srslte_to_gsm](https://github.com/bbaranoff/srslte_to_gsm) | Repli d'un réseau LTE srsLTE vers le GSM. |
| [openLTE2GSM](https://github.com/bbaranoff/openLTE2GSM) | Chaîne de redirection LTE → GSM. |
| [redir5Gted2Gsm](https://github.com/bbaranoff/redir5Gted2Gsm) | Redirection de la 5G-NSA vers le GSM. |
| [redirect0r](https://github.com/bbaranoff/redirect0r) | Redirection LTE/5G-NSA → EDGE/GSM, conteneurisée. |
| [NSA_LTE_redirect_to_EDGE](https://github.com/bbaranoff/NSA_LTE_redirect_to_EDGE) | Chaîne complète 5G-NSA → EDGE. |
| [LTE-Cell-ScannerBladeRF2](https://github.com/bbaranoff/LTE-Cell-ScannerBladeRF2) | Scanner de cellules LTE pour BladeRF 2.0. |

### 2G / GSM — Osmocom, BTS et baseband

| Projet | Description |
|---------|-------------|
| [qemu-calypso](https://github.com/bbaranoff/qemu-calypso) | Émulation QEMU du baseband TI Calypso (ARM + DSP). |
| [osmo_egprs](https://github.com/bbaranoff/osmo_egprs) | Réseau GSM multi-opérateur sur SS7/IP, conteneurisé. |
| [telco_install_sh](https://github.com/bbaranoff/telco_install_sh) | Scripts d'installation d'un network-in-the-box 2G complet. |
| [srsran_4G_RTE](https://github.com/bbaranoff/srsran_4G_RTE) | IMSI catcher, nouvelle version. |
| [osmo-GUI](https://github.com/bbaranoff/osmo-GUI) | Interface web pour un network-in-the-box Osmocom. |
| [osmocombb-ansible](https://github.com/bbaranoff/osmocombb-ansible) | Automatisation Ansible pour OsmocomBB / CalypsoBTS. |
| [HeArTbReAkEr](https://github.com/bbaranoff/HeArTbReAkEr) | Usurpation d'abonné avec Osmocom. |
| [calypsogprs](https://github.com/bbaranoff/calypsogprs) | Fichiers de support GPRS pour CalypsoBTS. |
| [OpBTS-LimeMini](https://github.com/bbaranoff/OpBTS-LimeMini) | OpenBTS sur LimeSDR Mini. |

### Cryptanalyse

| Projet | Description |
|---------|-------------|
| [a51_tools](https://github.com/bbaranoff/a51_tools) | Attaque A5/1 à clair connu + tables arc-en-ciel (Kraken/deka). |
| [A53](https://github.com/bbaranoff/A53) | Casseur A5/3 (KASUMI) accéléré par CUDA. |
| [tea1-cracker](https://github.com/bbaranoff/tea1-cracker) | Force brute OpenCL du chiffrement TETRA TEA1. |
| [dst80_reversing](https://github.com/bbaranoff/dst80_reversing) | Rétro-ingénierie du chiffrement DST80 des clés automobiles (ex-[dst80](https://github.com/bbaranoff/dst80)). |

### Recherche de vulnérabilités

| Projet | Description |
|---------|-------------|
| [CVE-2022-0847](https://github.com/bbaranoff/CVE-2022-0847) | PoC « Dirty Pipe » : élévation locale de privilèges sous Linux. |
| [CVE-2023-4863](https://github.com/bbaranoff/CVE-2023-4863) | PoC du dépassement de tas dans libwebp. |
| [brute_ubuntu_lpe](https://github.com/bbaranoff/brute_ubuntu_lpe) | Élévation locale de privilèges sous Ubuntu par force brute. |

### Signalisation et fraude

| Projet | Description |
|---------|-------------|
| [callerid_spoofing](https://github.com/bbaranoff/callerid_spoofing) | Méthode d'usurpation du numéro appelant. |
| [2RFA](https://github.com/bbaranoff/2RFA) | Interception de codes 2FA par radio (PoC). |

### SDR, IoT et divers

| Projet | Description |
|---------|-------------|
| [software-defined-radio](https://github.com/bbaranoff/software-defined-radio) | Sources de software-defined-radio.com. |
| [ttn-gps](https://github.com/bbaranoff/ttn-gps) | Traqueur GPS LoRaWAN / The Things Network. |
| [llm-bridge](https://github.com/bbaranoff/llm-bridge) | Passerelle entre les outils télécom et un LLM local (Ollama). |
| [telco_story](https://github.com/bbaranoff/telco_story) | Le récit écrit de ce parcours dans les télécoms. |
