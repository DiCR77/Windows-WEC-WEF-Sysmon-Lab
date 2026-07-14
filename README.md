# 🖥️ Windows Event Forwarding (WEF) & Sysmon Detection Lab

Mise en place complète d'une infrastructure Active Directory dédiée à la collecte centralisée de logs de sécurité (WEC/WEF) et à la détection d'activités suspectes sur un poste de travail Windows 11 à l'aide de Microsoft Sysmon.

---

## 🛠️ Architecture du Lab

* **Hyperviseur :** VMware Workstation / VirtualBox (Réseau privé NAT/LAN)
* **Contrôleur de Domaine & Collecteur (WEC) :**
  * **OS :** Windows Server
  * **Rôles :** AD DS, DNS, Windows Event Collector (WEC)
  * **Nom d'hôte :** AD-SERVER-1
  * **Domaine :** lab.local
* **Poste Client (Source WEF) :**
  * **OS :** Windows 11 Enterprise (joint au domaine)
  * **Nom d'hôte :** eliot
  * **Agent de détection :** SwiftOnSecurity Sysmon v15+

---

## 🚀 Guide de Déploiement Étape par Étape

### Étape 1 : Préparation de l'Infrastructure AD
1. Promotion du contrôleur de domaine : Installation du rôle AD DS sur le Windows Server et création de la forêt lab.local.
2. Jonction du client : Configuration de la carte réseau du Windows 11 (DNS pointant vers le DC) et intégration au domaine Active Directory.
3. Création du groupe de sécurité : Création d'un groupe de sécurité (ex: Domain Computers) contenant le compte de l'ordinateur client afin de l'autoriser à distance.

### Étape 2 : Configuration et Déploiement de Sysmon (Client)
1. Téléchargement de l'utilitaire Sysmon (Sysinternals) sur le poste Windows 11.
2. Installation de l'agent en ligne de commande pour enregistrer le service de surveillance des processus :
   Commande : sysmon64.exe -i -n /accepteula

### Étape 3 : Configuration du Flux WinRM & GPO (WEF)
Afin de permettre l'envoi sécurisé des logs via Kerberos du client vers le serveur :
1. Activation de WinRM sur le client : Configuration du service Windows Remote Management (WS-Management).
2. Création d'une GPO (Group Policy Object) :
   * Stratégie de transfert d'événements : Configuration de l'adresse du serveur collecteur via le paramètre Configure target Subscription Manager :
     Server=[http://AD-SERVER-1.lab.local:5985/wsman/SubscriptionManager/Wec,Refresh=60](http://AD-SERVER-1.lab.local:5985/wsman/SubscriptionManager/Wec,Refresh=60)
   * Accès aux journaux de sécurité : Ajout du compte de service Network Service au groupe local Event Log Readers sur le client pour lui permettre de lire et transférer les journaux Sysmon.

### Étape 4 : Création de la Souscription (Serveur)
1. Démarrage du service de collecte sur le Windows Server :
   Commande : wecutil qc
2. Création d'une souscription Source-Initiated (initiée par le client) nommée Collecte-Sysmon ciblant le canal Microsoft-Windows-Sysmon/Operational.
3. Ajout du groupe d'ordinateurs autorisés à envoyer des logs (Domain Computers).

---

## 🛠️ Phase de Troubleshooting (Résolution de Problèmes)
Durant la mise en place, plusieurs obstacles techniques ont été identifiés et résolus :
* Problème de délai de transmission : Le client mettait trop de temps à transmettre. Forçage du vidage du cache de l'agent via la base de registre (SubscriptionManager configuré sur un Refresh=60 secondes) et redémarrage du service WinRM (net stop WinRM && net start WinRM).
* Erreur d'affichage XML du serveur : Le serveur n'arrivait pas à décoder les descriptions des ID d'événements Sysmon car le manifeste n'y était pas enregistré. Résolu en important la structure de Sysmon sur le serveur de collecte.

---

## 🛡️ Proof of Concept & Détection d'Attaque

Pour valider le pipeline complet de détection du SOC, une simulation d'attaque par exécution de script masqué a été lancée depuis le poste client Windows 11.

### 1. Déclenchement de la menace (Poste client Windows 11)
Commande : powershell -NoProfile -ExecutionPolicy Bypass -Command "Write-Host 'ALERTE_SOC_DETECTED'"
(Cette commande simule un contournement de politique d'exécution de script couramment utilisé par les attaquants).

**Preuve d'exécution locale :**
![Exécution Attaque](<img width="1020" height="308" alt="image" src="https://github.com/user-attachments/assets/1ccdabdf-1fba-4abb-9e06-2c39a27da984" />
)

---

### 2. Validation de l'architecture de collecte (Windows Server)
L'abonnement configuré sur le collecteur montre un statut parfaitement vert et actif, confirmant la bonne liaison réseau et l'authentification Kerberos fonctionnelle.

**Statut de la souscription WEC :**
![Statut Souscription](<img width="962" height="349" alt="image" src="https://github.com/user-attachments/assets/7bc3abac-e421-47b3-a011-5016a18f3710" />
)

---

### 3. Log de détection reçu par le SOC (Windows Server)
Le log Sysmon de l'attaque a bien été intercepté, transféré en quasi temps réel, et stocké dans le journal centralisé Forwarded Events du serveur. On y retrouve l'intégralité des indicateurs de compromission (IoC) : l'utilisateur, le binaire (powershell.exe), le processus parent (cmd.exe), et l'argument d'exécution exact.

**Détails de l'alerte Sysmon (Vue XML) :**
![Log Détection XML](<img width="801" height="974" alt="image" src="https://github.com/user-attachments/assets/9a93d453-1f8f-4248-a3b0-b4e441f9f9fc" />
)

---

## 🎓 Compétences Validées
* Administration Active Directory (GPO, Groupes de sécurité, DNS)
* Durcissement système et gestion des journaux d'événements Windows
* Architecture de détection SOC (SIEM-ready via WEC/WEF)
* Ingestion et analyse de télémétrie Sysmon (Event ID 1 - Process Creation)
* Troubleshooting réseau et protocoles Windows (WinRM, Kerberos, XML Queries)
