## Android Root Detection Bypass Lab

### 1. Introduction
Ce projet démontre l'utilisation de **Frida** pour contourner les mécanismes de détection de root sur une application Android (OWASP UnCrackable Level 1) au sein d'un environnement émulé.

### 2. Installation et Preuves 
Avant de commencer, nous vérifions que les outils de base sont opérationnels.

![preparation](labsec11/preparation.png)
![lancement](labsec11/lancement.png)

---

### 3. Déploiement et Reconnaissance 
Le serveur Frida doit être lancé avec les privilèges root sur l'émulateur pour permettre l'injection de code.

**Commandes de lancement du serveur :**
```powershell
adb root
adb shell /data/local/tmp/frida-server -l 0.0.0.0
```
![frida](labsec11/frida.png)

**Identification du package cible :**
Nous listons les applications installées pour obtenir l'identifiant exact : `owasp.mstg.uncrackable1`.

![identification](labsec11/2.png)

---

### 4. Bypass Java 
**État Initial** : L'application détecte le root et refuse de se lancer.

![root detected](labsec11/3.png)

**Application du script `bypass_root.js`** :
Nous injectons le script pour neutraliser les vérifications Java (RootBeer, File checks, Runtime exec).

![bypass_root](labsec11/4.png)

---

### 5. Bypass Natif et Validation Finale 
Pour les applications utilisant des vérifications en code natif (C/C++), nous combinons les deux scripts.

![bypass_native](labsec11/5.png)

**Succès Final** : L'application s'ouvre normalement, permettant l'accès à l'interface de saisie, prouvant que toutes les barrières de sécurité "Root Check" ont été franchies.

![succes](labsec11/6.png)

---

### 6. Conclusion
Le lab démontre que la sécurité côté client (Root Detection) ne peut pas être considérée comme une défense absolue, car l'instrumentation dynamique permet de modifier le comportement de l'application en temps réel.
