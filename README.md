# SOC open source autour de Wazuh

**Projet de fin d'études** (ESEO Angers, 5ᵉ année Cloud, Systèmes & Sécurité, 2026-2027). Équipe de cinq.
**Mon rôle : chef de projet, responsable du socle technique et de toute la chaîne de riposte et de réponse aux incidents.**

![Statut](https://img.shields.io/badge/statut-en_cours-f59e0b?style=flat-square) ![Wazuh](https://img.shields.io/badge/Wazuh-4.14.8-2B2A38?style=flat-square) ![TheHive](https://img.shields.io/badge/TheHive-5.2-2B2A38?style=flat-square) ![Cortex](https://img.shields.io/badge/Cortex-2B2A38?style=flat-square) ![Docker](https://img.shields.io/badge/Docker_%2F_Portainer-2B2A38?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2B2A38?style=flat-square)

[![Démo interactive](https://img.shields.io/badge/D%C3%A9mo_interactive-ouvrir-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://as-haend.github.io/pfe-soc-wazuh/)

> Ce dépôt est une **vitrine** du projet. Le code est dans le dépôt privé de l'équipe. Soutenance prévue fin janvier 2027.

## En chiffres

| Mesure | Résultat |
|---|---|
| Temps de détection moyen (6 scénarios) | **1,7 s** |
| De l'attaque au blocage de l'attaquant | **2 s** |
| Règles avec riposte automatique | **9** |
| Score de conformité CIS des cibles (SCA Wazuh) | **55 % → 80 %** |
| Tests automatiques | **11** (déploiement) · **10** (règles, à chaque PR) · **26** (intégration TheHive et analyseur Cortex) |

Les temps sont lus dans `alerts.json` et `active-responses.log` du manager, pas chronométrés à la main.

## Architecture

![Architecture](docs/architecture.png)

- **SOC** sur un serveur Docker géré par Portainer : stack `wazuh` (manager, indexer, dashboard 4.14.8), stack `soc-response` (TheHive, Elasticsearch, Cassandra), stack `soc-cortex`.
- **Parc** : une stack par scénario (cible SSH, cible d'élévation de privilèges, DVWA, poste Windows avec Sysmon), chacune avec son agent Wazuh.
- **Attaquant** : VM Kali en bridge sur le réseau de la salle, avec un pare-feu sortant `iptables` (service systemd) qui n'autorise que les deux cibles exposées.

## Socle (lot 1)

- Déploiement de Wazuh single-node sous Portainer : certificats générés par `generate-indexer-certs.yml`, chemins absolus dans le compose, **Custom Template** pour redéployer en un clic.
- Migration du SOC du poste de TP vers le serveur, puis réenregistrement des agents.
- Mots de passe par défaut remplacés (`admin`, `kibanaserver` via `hash.sh` + `securityadmin.sh`, `wazuh-wui` côté API et dashboard) ; dans le compose, ils sont remplacés par des **variables Portainer** : aucun secret dans le dépôt.
- Script de 11 tests de déploiement : conteneurs, Indexer, API, Dashboard, ports des agents, agents actifs.

## Détection

- `local_rules.xml` **versionné et monté** dans le manager : la même empreinte SHA-256 dans le dépôt, sur le serveur et dans le conteneur.
- **CI GitHub Actions** : à chaque pull request, un manager Wazuh 4.14.8 temporaire charge nos règles et rejoue 10 cas dans `wazuh-logtest`. Preuve : une PR qui remettait une ancienne règle fautive est passée au rouge et n'a pas été fusionnée.
- Règles maison : élévation de privilèges par `sudo` (100100, MITRE `T1548.003`), injection SQL, webshell et XSS sur DVWA (100102 à 100104), **leurres** (100110 compte piège, 100111 dossier appât surveillé en temps réel, 100112 faux script de sauvegarde).
- 100102 réécrite : une injection SQL envoyée par un navigateur encode l'espace en `+` et passait inaperçue ; le cas réel a été ajouté aux tests.
- Moins de bruit : les règles 5551 et 2502 sont redéfinies au niveau 8, donc un brute force ne crée plus qu'**un** ticket au lieu de 2 à 4.
- **Croisement KEV** : un script croise les vulnérabilités détectées par Wazuh avec le catalogue *Known Exploited Vulnerabilities* de la CISA, avec un compte de l'indexeur en lecture seule (`kev-lecture`, accès refusé aux alertes).

## Riposte automatique (lot 4)

Riposte graduée en trois paliers : journaliser, bloquer, isoler.

| Règle | Attaque | Riposte | Durée |
|---|---|---|---|
| 5763 | brute force SSH | blocage de l'IP (`firewall-drop`) | 10 min |
| 40112 | intrusion SSH après brute force | verrouillage du compte + blocage de l'IP | 10 min |
| 100100 | shell root via `sudo` | verrouillage du compte qui a lancé `sudo` | 10 min |
| 100102 / 100103 | injection SQL / webshell sur DVWA | **isolement** de DVWA : elle ne parle plus qu'au manager | levée manuelle |
| 100104 | XSS sur DVWA | blocage de l'IP | 10 min |
| 100110 | connexion au compte piège | blocage de l'IP | 10 min |
| 100111 | fichier appât touché | expulsion des sessions utilisateurs | 1 min |
| 100112 | faux script lancé | verrouillage de son auteur | 10 min |

- **Scripts de riposte écrits pour le projet** :
  - `verrou-compte` (Python) : `usermod -L -e 1` puis `pkill -KILL -u` ; jamais `root`, ni un compte système (uid < 1000) ; respecte le protocole `check_keys` de Wazuh 4.x ; déverrouillage automatique en fin de délai.
  - `isolement-dvwa` et `firewall-drop-dvwa` : l'agent de DVWA est un conteneur séparé, donc la riposte est lancée **par le manager**, qui pose les règles `iptables` dans le conteneur cible via l'API Docker.
- Liste blanche du réseau de test interne, pour que les tests automatiques ne déclenchent pas de riposte.
- Chaque choix de riposte est justifié : bloquer l'IP d'un attaquant extérieur, verrouiller le compte quand l'intrus est déjà entré, ne verrouiller personne quand on ne sait pas qui a touché le leurre.

## Réponse de l'analyste

- **Intégration Wazuh → TheHive** (`custom-thehive.py`, v2) : une alerte TheHive par attaque, avec observables `ip`, `hostname` et compte visé, et déduplication par `sourceRef` (règle + agent + IP sur 10 minutes). 16 tests avec un faux TheHive.
- Compte de service TheHive au profil `analyst` : il a seulement les droits nécessaires.
- **Cortex** :
  - analyseur maison **LocalisationParc**, qui situe une IP dans le plan d'adressage du labo et pose une taxonomie sur l'observable (10 tests) ;
  - analyseurs lancés dans le conteneur (`job.runner = [process]`), sans socket Docker.
- **Responder BannirParc** : depuis TheHive, l'analyste bannit l'attaquant sur tout le parc en un clic. Cortex appelle l'API Wazuh avec un compte `cortex-riposte` limité à cette seule action.

## Conformité

Script de sécurisation CIS lancé à la construction des images des cibles, en complétant le travail d'une coéquipière :
- `/tmp` et `/var/tmp` en tmpfs `nodev,nosuid,noexec` ;
- `su` réservé à un groupe vide ;
- pare-feu « tout refusé par défaut » au démarrage ;
- droits des fichiers d'audit, AIDE, journal `sudo`.

Résultat : **55 % → 80 %** au SCA de Wazuh, et la configuration tient quand les conteneurs sont recréés. Les contrôles restés en échec sont justifiés un par un.

## Problèmes résolus

| Symptôme | Cause trouvée | Solution |
|---|---|---|
| Le brute force SSH n'apparaissait plus | Une règle ajoutée à la main remplaçait l'alerte 5763 | Règle retirée, règles versionnées et testées en CI |
| Aucune alerte n'arrivait dans TheHive (`No route to host`) | Manager et TheHive sur des réseaux Docker sans route commune (macvlan) | Relais `socat` sur un réseau bridge partagé |
| TheHive tombait toutes les 4 heures | Conflit d'IP : une VM VMware de l'école répondait sur la même adresse que notre Elasticsearch (adresse MAC comparée) | Elasticsearch et Cassandra déplacés sur un réseau interne |
| Les ripostes disparaissaient | La configuration montée n'est pas recopiée à la recréation du conteneur | Configuration appliquée côté serveur **et** côté conteneur |
| Une riposte sur plusieurs règles ne partait jamais | `rules_id` n'accepte pas une liste séparée par des virgules | Un bloc `<active-response>` par règle |
| Agent refusé après recréation (`Duplicate agent name`) | L'ancien enregistrement existait encore | `manage_agents -r` juste après chaque redéploiement |

## Gestion de projet

- Organisation GitHub : tickets, jalons, étiquettes par lot. Je relis et je fusionne chaque pull request.
- Dossier de cadrage, avec un journal des écarts justifiés ; réunions avec le client et l'encadrante ; états d'avancement.
- **Wiki de 9 guides** (prérequis, déploiement de Wazuh, du parc, d'une stack de scénario, de Kali, dépannage) pour que n'importe qui puisse redéployer le SOC.

## La suite, d'ici la soutenance (fin janvier 2027)

Le projet continue en équipe réduite, avec un plan par axes. La règle : un livrable ne compte que s'il est testé sur un scénario réel, mesuré et documenté.

**Ce que je porte**
- **Réponse à incident** : un playbook par scénario, des modèles de case TheHive avec leurs tâches, et le MTTD et le MTTR (temps moyens de détection et de résolution) mesurés sur une série de rejeux.
- **Prévention prouvée** :
  - une faille corrigée puis rescannée, avec l'avant/après chiffré ;
  - la courbe du score CIS ;
  - le poste Windows intégré au contrôle de conformité et aux vulnérabilités, avec **Sysmon**.
- **MITRE ATT&CK Navigator** : une carte de couverture générée automatiquement à partir des identifiants MITRE de nos règles.
- **IA locale** (Ollama, modèle ouvert, sans accès à Internet) :
  - un copilote SOC qui répond en citant nos procédures ;
  - un classement des vulnérabilités par priorité.

  L'IA explique et propose, mais n'agit jamais. Elle est testée contre l'injection de prompt, avec une alerte piégée.

**Le reste de l'équipe**
- Enquête forensic avec **Velociraptor**, et rapport d'enquête.
- Une faille de l'actualité (CERT-FR, KEV) transformée en scénario complet.
- BannirParc étendu à DVWA.
- Réinstallation complète du SOC en suivant seulement la documentation.

**Choix assumés** : MISP et Shuffle ne sont pas intégrés. Le catalogue KEV couvre le besoin de renseignement sur les menaces, et la chaîne Wazuh → TheHive → Cortex automatise déjà la réponse.

## Ce que l'équipe a fait

Les stacks des cibles, le poste Windows avec Sysmon, la première version du script CIS et les supports de présentation ont été réalisés par les autres membres de l'équipe.
