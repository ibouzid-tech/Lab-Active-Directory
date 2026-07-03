# Lab-Active-Directory
Lab Active Directory sécurisé avec GPO

🎯 Objectif

Mettre en place un environnement Active Directory simulant un contexte d’entreprise, avec application de mesures de sécurité sur un poste client.

---

🛠️ Environnement

- Windows Server 2022 (Contrôleur de domaine)
- Windows 11 (poste client)
- VirtualBox
- Réseau en mode bridge (accès par pont)

Le mode bridge permet de placer les machines virtuelles sur le même réseau que l’hôte, simulant ainsi un environnement réseau réel.

---

⚙️ Mise en place

- Installation du rôle Active Directory Domain Services (AD DS)
- Promotion du serveur en contrôleur de domaine
- Création du domaine
- Création d’Unités d’Organisation (OU) et d’utilisateurs
- Intégration d’un poste client Windows 11 au domaine

---

🔐 Mesures de sécurité

- Mise en place d’une politique de mot de passe renforcée
- Désactivation de l’invite de commande (cmd) via GPO
- Blocage de l’accès au panneau de configuration
- Restriction des droits utilisateurs

---

🧪 Vérifications

- Application des stratégies avec "gpupdate /force"
- Vérification avec "gpresult"
- Tests réalisés sur le poste client pour valider les restrictions

---

⚠️ Points d’attention

- Vérification de l’application correcte des GPO
- Contrôle des restrictions sur le poste client
- Validation du bon fonctionnement après intégration au domaine

---

📸 Screenshots

Création du domaine

(insérer image)

Organisation des utilisateurs (OU)

(insérer image)

Configuration des GPO

(insérer image)

Vérification des stratégies

(insérer image)

Résultat sur le poste client

(insérer image)

---

✅ Résultat

Environnement Active Directory fonctionnel avec un poste client intégré au domaine et des politiques de sécurité appliquées et vérifiées.
