---
title: Bastien Baranoff
description: >-
  Labo public de cybersécurité en radio logicielle (SDR) : cours, projets et
  outils, du GSM au baseband émulé, de la cryptanalyse à la LoRa.
---

<section class="hero">
  <p class="hero-kicker">Bastien Baranoff · SDR · GSM · Cryptanalyse</p>
  <h1>Labo public de cybersécurité en radio logicielle</h1>
  <p class="hero-lead">Cours, projets et outils — du <strong>GSM</strong> au <strong>baseband émulé</strong>, de la <strong>cryptanalyse</strong> à la <strong>LoRa</strong>. Tout est reproductible ; le code vit sur GitHub.</p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="cours/telco/3-GSM-etape-par-etape.html">Commencer par le cours GSM</a>
    <a class="btn" href="projects/">Voir les projets</a>
    <a class="btn" href="https://github.com/bbaranoff">github.com/bbaranoff</a>
  </div>
  <ol class="tdma" aria-hidden="true">
    <li>TS0</li><li>TS1</li><li class="is-on">TS2</li><li>TS3</li><li>TS4</li><li>TS5</li><li>TS6</li><li>TS7</li>
  </ol>
  <p class="tdma-caption">« The quieter you become, the more you are able to hear »</p>
</section>

<section class="home-section">
  <p class="eyebrow">À la une</p>
  <h2 class="section-title" id="a-la-une">GSM de A à Z, sans matériel</h2>
  <p>Deux projets open-source qui, ensemble, montent <strong>un réseau GSM complet</strong> et <strong>émulent le baseband d'un vrai téléphone</strong> — puis un cours qui déroule chaque étape.</p>
  <div class="cards">
    <a class="card" href="https://github.com/bbaranoff/qemu-calypso">
      <span class="card-tag">Baseband émulé</span>
      <span class="card-title"><code>qemu-calypso</code></span>
      <span class="card-text">Émule le baseband <strong>TI Calypso</strong> (Motorola C1xx / Compal E88) dans QEMU : un <strong>ARM</strong> exécute le firmware osmocom-bb <em>non patché</em> et un <strong>DSP TMS320C54x</strong> exécute la <em>vraie mask-ROM TI</em>, reliés par la mailbox <code>0xFFD00000</code>.</span>
    </a>
    <a class="card" href="https://github.com/bbaranoff/osmo_egprs">
      <span class="card-tag">Réseau GSM</span>
      <span class="card-title"><code>osmo_egprs</code></span>
      <span class="card-text">Un réseau GSM <strong>multi-opérateur</strong> interconnecté en <strong>SS7/IP</strong>, entièrement conteneurisé (« un DHCP pour SS7 »).</span>
    </a>
    <a class="card" href="cours/telco/3-GSM-etape-par-etape.html">
      <span class="card-tag">Cours</span>
      <span class="card-title">GSM étape par étape</span>
      <span class="card-text">L'attachement d'un mobile, de la <strong>synchro radio</strong> au <strong>premier appel voix</strong>, mesuré sur le banc.</span>
    </a>
  </div>
</section>

```note

**Point d'avancement (2026-08-24).** En mode `shunt_legit`, la pile GSM tourne **de bout en bout** — camp, Location Update, auth COMP128v1, **A5/1**, SMS et **appel voix avec audio**. En mode `native`, **le Frequency Burst est désormais acquis par le vrai DSP** (437 transitions mesurées, sans injection) ; le mur suivant est le décodage du SCH.

```

<section class="home-section">
  <p class="eyebrow">Plan du site</p>
  <h2 class="section-title" id="plan-du-site">Cours et projets</h2>
  <div class="columns">
    <div>
      <h3><a href="cours/">Cours</a></h3>
      <ul class="link-list">
        <li><a href="cours/methodes/"><strong>Méthodes</strong><span>Agile · UML · Git</span></a></li>
        <li><a href="cours/telco/1-Lab-GSM-multiPLMN.html"><strong>Lab GSM multi-opérateur</strong><span>Monter le réseau avec <code>osmo_egprs</code></span></a></li>
        <li><a href="cours/telco/2-QEMU-Calypso.html"><strong>Baseband Calypso</strong><span>Émuler un vrai téléphone dans QEMU</span></a></li>
        <li><a href="cours/telco/3-GSM-etape-par-etape.html"><strong>GSM étape par étape</strong><span>De la synchro au premier appel</span></a></li>
        <li><a href="cours/telco/4-A5-1-cracking.html"><strong>Casser A5/1</strong><span>Cryptanalyse du chiffrement GSM</span></a></li>
      </ul>
    </div>
    <div>
      <h3><a href="projects/">Projets</a></h3>
      <ul class="link-list">
        <li><a href="projects/0-abstract_radio.html"><strong>Attaques radio</strong><span>Le panorama d'ensemble</span></a></li>
        <li><a href="projects/telco.html"><strong>Telco Stuff</strong><span>Redirection LTE/5G-NSA → 2G · impersonation</span></a></li>
        <li><a href="projects/radio_stuff.html"><strong>Radio Stuff</strong><span>LoRa (traqueur GPS) · ADS-B</span></a></li>
        <li><a href="projects/cryptanalyse.html"><strong>Cryptanalyse</strong><span>TEA1 · DST80</span></a></li>
        <li><a href="projects/qemu-calypso.html"><strong>QEMU-Calypso</strong><span>Émulation du baseband GSM</span></a></li>
      </ul>
    </div>
  </div>
</section>

<section class="home-section">
  <p class="eyebrow">Conférence, recherche et presse</p>
  <h2 class="section-title" id="quotes">Quotes</h2>
  <ul class="link-list">
    <li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/emulating-the-baseband"><strong>40C3 — conférence</strong><span><em>Emulating the baseband</em>, Chaos Communication Congress, 30 décembre 2026</span></a></li>
    <li><a href="https://projektgrupowy.eti.pg.gda.pl/editions/16/projects/4170/presentations/109"><strong>Gdańsk University of Technology</strong><span>Mon travail sur la redirection LTE est cité en référence [29] d'une publication de 2021, qui a utilisé mon image Docker</span></a></li>
    <li><a href="https://myriadrf.org/stories/ota-openbsc-setup-scripts-80msps-from-a-limesdr-mini-a-satellite-hunt-and-more/"><strong>MyriadRF</strong><span>OTA: OpenBSC Setup Scripts, 80MSPS from a LimeSDR Mini, a Satellite Hunt, and More</span></a></li>
    <li><a href="https://myriadrf.org/stories/ota-limenet-micro-openairinterface-osmocon-2018-videos-and-more/"><strong>MyriadRF</strong><span>OTA: LimeNET Micro, OpenAirInterface, OsmoCon 2018 Videos, and More</span></a></li>
  </ul>
  <div class="hero-actions home-links">
    <a class="btn" href="whoami.html">À propos — parcours et contributions</a>
    <a class="btn" href="exemples/">Exemples</a>
    <a class="btn" href="archives/">Archives</a>
  </div>
</section>
