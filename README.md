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

<img width="1035" height="778" alt="Capture d&#39;écran 2026-07-02 072918" src="https://github.com/user-attachments/assets/54e80cb8-2964-4692-aac8-0104e3e58beb" />


Organisation des utilisateurs (OU)

<img width="753" height="528" alt="Capture d&#39;écran 2026-07-02 103637" src="https://github.com/user-attachments/assets/d1a034db-4b9a-4a4c-80ad-a53a2a51df70" />


Configuration des GPO

<img width="1028" height="771" alt="Capture d&#39;écran 2026-07-02 104709" src="https://github.com/user-attachments/assets/b17d4ab1-ed3c-4ac9-834c-099a9f5dd320" />


Vérification des stratégies

<img width="977" height="500" alt="Capture d&#39;écran 2026-07-02 104814" src="https://github.com/user-attachments/assets/78550ecb-9c89-4890-8bd1-00c0886fd852" />


Résultat sur le poste client

<img width="983" height="512" alt="Capture d&#39;écran 2026-07-02 105315" src="https://github.com/user-attachments/assets/8bb78697-6c04-4e9d-867d-f6cea43e831f" />

<img width="705" height="190" alt="Capture d&#39;écran 2026-07-02 105332" src="https://github.com/user-attachments/assets/a3bd70e0-e179-4999-9e16-7b2a30eff3ac" />

---

✅ Résultat

Environnement Active Directory fonctionnel avec un poste client intégré au domaine et des politiques de sécurité appliquées et vérifiées.
