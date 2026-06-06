# LAB 16 — Inspection HTTPS Android : désactivation du SSL Pinning avec Objection + Burp Suite

## 1. Présentation du lab

Ce lab a pour objectif de mettre en place un environnement d’analyse HTTPS Android afin d’intercepter le trafic réseau d’une application qui utilise le **SSL Pinning**.

Le but n’est pas de compromettre une application réelle, mais de comprendre, dans un cadre pédagogique, comment un auditeur mobile peut observer les requêtes HTTPS d’une application de test après instrumentation dynamique.

Dans ce travail, j’ai utilisé :

* Windows PowerShell comme terminal principal ;
* ADB via une variable PowerShell `$ADB` ;
* Frida `17.10.1` côté PC ;
* `frida-server 17.10.1` côté Android ;
* Objection `1.12.5` comme surcouche de Frida ;
* Burp Suite comme proxy d’interception ;
* Android 11 sur émulateur ;
* l’application cible **SSL Pinning Demo** ;
* le package Android `tech.httptoolkit.pinning_demo`.

> Ce lab a été réalisé uniquement dans un environnement contrôlé, sur une application de démonstration prévue pour tester le SSL Pinning.

---

## 2. Environnement utilisé

| Élément              | Valeur utilisée                 |
| -------------------- | ------------------------------- |
| Système PC           | Windows avec PowerShell         |
| Dossier de travail   | `C:\LAB16---sec`                |
| Outil Android        | ADB / Android Platform Tools    |
| Architecture Android | `x86_64`                        |
| Version Frida PC     | `17.10.1`                       |
| Version Frida Python | `17.10.1`                       |
| Version Objection    | `1.12.5`                        |
| Application cible    | SSL Pinning Demo                |
| Package cible        | `tech.httptoolkit.pinning_demo` |
| Proxy Burp           | `127.0.0.1:8080` côté PC        |
| Proxy émulateur      | `10.0.2.2:8080`                 |

---

## 3. Vérification des outils côté PC

Avant de commencer l’instrumentation, j’ai vérifié que Frida et Objection étaient bien installés.

```powershell
python -m pip show objection
frida --version
python -c "import frida; print(frida.__version__)"
```

Résultat obtenu :

```text
objection 1.12.5
frida 17.10.1
frida Python 17.10.1
```

Cette vérification est importante, car la version de Frida installée sur le PC doit correspondre à la version de `frida-server` exécutée sur Android.

---

## 4. Définition de la variable ADB

Au début du lab, la commande `adb` n’était pas reconnue directement dans PowerShell.
Pour éviter ce problème, j’ai utilisé une variable PowerShell pointant vers `adb.exe`.

```powershell
$ADB = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
```

Ensuite, toutes les commandes ADB ont été exécutées sous cette forme :

```powershell
& $ADB devices
& $ADB shell getprop ro.product.cpu.abi
```

Cette méthode évite les erreurs liées au PATH Windows, surtout lorsque le nom du dossier utilisateur contient un espace.

---

## 5. Identification de l’architecture Android

La première vérification effectuée côté Android a été l’architecture CPU :

```powershell
& $ADB shell getprop ro.product.cpu.abi
```

Résultat :

```text
x86_64
```

![Architecture Android x86\_64](captures/001.png)

Cette information m’a permis de choisir le bon binaire `frida-server` pour Android :

```text
frida-server-17.10.1-android-x86_64
```

---

## 6. Lancement de frida-server sur Android

Après avoir copié `frida-server` dans `/data/local/tmp`, je l’ai lancé avec :

```powershell
& $ADB shell "/data/local/tmp/frida-server &"
```

![Lancement frida-server](captures/002.png)

Lors de certains essais, le message suivant est apparu :

```text
Unable to start: Error binding to address 127.0.0.1:27042: Address already in use
```

Ce message signifie que `frida-server` était déjà en cours d’exécution.
La vérification du processus a confirmé sa présence :

```powershell
& $ADB shell "ps -A | grep frida"
```

Dans mon cas, le processus `frida-server` tournait déjà avec les droits `root`. Cette étape était donc validée.

---

## 7. Vérification de la connexion Frida

Après le démarrage de `frida-server`, j’ai vérifié la connexion avec :

```powershell
frida-ps -Uai
```

![Liste des applications avec frida-ps](captures/003.png)

La liste des applications Android est bien affichée.
Cela confirme que :

* l’émulateur est détecté ;
* `frida-server` fonctionne ;
* Frida côté PC communique correctement avec Android.

---

## 8. Configuration de Burp Suite

Dans Burp Suite, j’ai vérifié que le proxy était actif dans :

```text
Settings > Tools > Proxy > Proxy listeners
```

Le listener était configuré sur :

```text
127.0.0.1:8080
```

![Listener Burp actif](captures/004.png)

Comme l’application tourne dans un émulateur Android, l’adresse du PC vue depuis l’émulateur est :

```text
10.0.2.2
```

J’ai donc configuré le proxy global Android avec :

```powershell
& $ADB shell settings put global http_proxy 10.0.2.2:8080
```

![Configuration proxy Android](captures/005.png)

---

## 9. Téléchargement et installation du certificat Burp

Pour intercepter correctement le trafic HTTPS, j’ai ouvert dans Chrome Android :

```text
http://burp
```

Cela m’a permis de télécharger le certificat de Burp :

```text
cacert.der
```

![Téléchargement du certificat Burp](captures/006.png)

Ensuite, depuis Android, j’ai choisi l’installation d’un certificat de type :

```text
CA certificate
```

![Installation certificat CA](captures/007.png)

Comme Android n’acceptait pas facilement le fichier `.der`, je l’ai renommé en `.cer` :

```powershell
& $ADB shell "mv '/sdcard/Download/cacert (1).der' '/sdcard/Download/burp.cer'"
```

Puis j’ai vérifié sa présence :

```powershell
& $ADB shell ls -la /sdcard/Download
```

Résultat :

```text
burp.cer
```

![Certificat renommé en burp.cer](captures/008.png)

Le fichier apparaît ensuite dans le dossier Downloads de l’émulateur :

![Certificat dans Downloads](captures/009.png)

---

## 10. Test du proxy avec le navigateur

Avant de tester l’application cible, j’ai vérifié que Burp capturait déjà le trafic HTTPS du navigateur Android.

Dans Chrome, j’ai ouvert :

```text
https://example.com
```

Dans Burp, la requête apparaît avec un code `200`.

![Test HTTPS navigateur dans Burp](captures/010.png)

Cette étape confirme que :

* le proxy Android est bien configuré ;
* Burp reçoit le trafic ;
* le certificat CA est fonctionnel pour le navigateur.

---

## 11. Installation de l’application SSL Pinning Demo

L’application utilisée pour ce lab est :

```text
SSL Pinning Demo
```

Je l’ai installée avec :

```powershell
& $ADB install -r .\pinning-demo.apk
```

Résultat :

```text
Performing Streamed Install
Success
```

![Installation APK cible](captures/011.png)

Ensuite, j’ai recherché le package avec :

```powershell
frida-ps -Uai | Select-String -Pattern "pinning|httptoolkit|ssl"
```

Résultat :

```text
SSL Pinning Demo    tech.httptoolkit.pinning_demo
```

![Détection du package cible](captures/012.png)

Le package utilisé pour Objection est donc :

```powershell
$PKG = "tech.httptoolkit.pinning_demo"
```

---

## 12. Ouverture de l’application cible

Après installation, l’application **SSL Pinning Demo** affiche plusieurs boutons de test.
Chaque bouton correspond à une méthode différente de requête HTTPS ou de pinning.

![Application SSL Pinning Demo](captures/013.png)

Les boutons les plus importants pour ce lab sont :

```text
CONFIG-PINNED REQUEST
CONTEXT-PINNED REQUEST
OKHTTP PINNED REQUEST
VOLLEY PINNED REQUEST
TRUSTKIT PINNED REQUEST
```

---

## 13. Première validation du trafic dans Burp

Après les premiers tests, Burp a commencé à afficher des requêtes vers :

```text
https://amiusing.httptoolkit.tech
```

![Première requête application dans Burp](captures/014.png)

Puis plusieurs requêtes HTTPS sont apparues, notamment vers :

```text
https://sha256.badssl.com
https://ecc384.badssl.com
```

![Requêtes HTTPS visibles dans Burp](captures/015.png)

Les codes de réponse sont `200`, ce qui montre que les requêtes ont bien été transmises et que Burp a pu les observer.

---

## 14. Désactivation du SSL Pinning avec Objection

J’ai lancé Objection sur l’application cible avec :

```powershell
objection -n $PKG start
```

Dans la console Objection, j’ai d’abord listé les activités :

```text
android hooking list activities
```

Résultat :

```text
tech.httptoolkit.pinning_demo.MainActivity
```

Ensuite, j’ai exécuté la commande principale du lab :

```text
android sslpinning disable
```

![Objection SSL pinning disable](captures/018.png)

Objection a installé plusieurs hooks importants :

```text
Custom TrustManager ready, overriding SSLContext.init()
Found okhttp3.CertificatePinner, overriding CertificatePinner.check()
Found com.android.org.conscrypt.TrustManagerImpl, overriding TrustManagerImpl.verifyChain()
Found com.android.org.conscrypt.TrustManagerImpl, overriding TrustManagerImpl.checkTrustedRecursive()
Registering job ... android-sslpinning-disable
```

Cette sortie confirme que Objection a tenté de neutraliser plusieurs mécanismes de vérification TLS :

* le `TrustManager` Android ;
* le `SSLContext` ;
* le `CertificatePinner` d’OkHttp ;
* les vérifications Conscrypt utilisées par Android.

---

## 15. Résultat final dans l’application

Après exécution de la commande `android sslpinning disable`, plusieurs tests qui reposent sur le pinning sont passés en vert.

![Tests SSL Pinning réussis](captures/016.png)

Les tests validés sont :

```text
UNPINNED REQUEST
CONFIG-PINNED REQUEST
CONTEXT-PINNED REQUEST
OKHTTP PINNED REQUEST
VOLLEY PINNED REQUEST
TRUSTKIT PINNED REQUEST
```

Le point le plus important est que `OKHTTP PINNED REQUEST` est passé en vert après relance du hook.
Cela prouve que le hook Objection sur `okhttp3.CertificatePinner` a bien fonctionné dans cette exécution.

---

## 16. Validation finale dans Burp

Après les tests réussis dans l’application, Burp affiche plusieurs requêtes HTTPS interceptées :

```text
https://amiusing.httptoolkit.tech
https://sha256.badssl.com
https://ecc384.badssl.com
```

![Historique final Burp](captures/017.png)

Chaque requête est de type `GET` avec un code de réponse `200`.
Cela confirme que le trafic HTTPS de l’application a été visible dans Burp après la désactivation du SSL Pinning.

---

## 17. Problèmes rencontrés et solutions appliquées

### Problème 1 : `adb` n’est pas reconnu

Erreur rencontrée :

```text
adb : Le terme « adb » n'est pas reconnu
```

Solution :

```powershell
$ADB = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
```

Puis utilisation de :

```powershell
& $ADB shell ...
```

---

### Problème 2 : `adb remount` échoue

Lors du lab, la commande `adb remount` a affiché des erreurs liées à `vbmeta`, `overlayfs` et au système en lecture seule.

Cette erreur n’a pas bloqué le lab, car `frida-server` a été placé dans :

```text
/data/local/tmp/
```

Il n’était donc pas nécessaire de modifier `/system`.

---

### Problème 3 : port Frida déjà utilisé

Erreur rencontrée :

```text
Unable to start: Error binding to address 127.0.0.1:27042: Address already in use
```

Analyse :

Cette erreur signifie que `frida-server` était déjà lancé.

Vérification :

```powershell
& $ADB shell "ps -A | grep frida"
```

Solution :

Ne pas relancer `frida-server` si le processus existe déjà.
Si nécessaire, tuer l’ancien processus avec :

```powershell
& $ADB shell kill <PID>
```

---

### Problème 4 : Objection ne trouve pas l’application

Erreur rencontrée :

```text
Unable to find target application
```

Cause probable :

L’application était arrêtée après un `force-stop` ou le package n’était pas encore visible.

Solution :

Ouvrir l’application avant l’attachement :

```powershell
& $ADB shell monkey -p tech.httptoolkit.pinning_demo -c android.intent.category.LAUNCHER 1
```

Puis lancer :

```powershell
objection -n tech.httptoolkit.pinning_demo start
```

---

### Problème 5 : fichier certificat difficile à sélectionner

Le fichier téléchargé était :

```text
cacert.der
```

Sur Android, il n’était pas facilement sélectionnable.
Je l’ai renommé en :

```text
burp.cer
```

Commande utilisée :

```powershell
& $ADB shell "mv '/sdcard/Download/cacert (1).der' '/sdcard/Download/burp.cer'"
```

---

### Problème 6 : OKHTTP d’abord en rouge

Au début, `OKHTTP PINNED REQUEST` est resté rouge.
Après relance de la commande :

```text
android sslpinning disable
```

et nouveau clic sur le bouton, le test est passé en vert.
Cela montre que certains hooks doivent parfois être relancés après chargement complet des classes réseau.

---

## 18. Commandes principales utilisées

```powershell
$ADB = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"

& $ADB devices
& $ADB shell getprop ro.product.cpu.abi

& $ADB push .\frida-server /data/local/tmp/frida-server
& $ADB shell chmod 755 /data/local/tmp/frida-server
& $ADB shell "/data/local/tmp/frida-server &"

frida-ps -Uai

& $ADB shell settings put global http_proxy 10.0.2.2:8080
& $ADB shell settings get global http_proxy

& $ADB install -r .\pinning-demo.apk

$PKG = "tech.httptoolkit.pinning_demo"

frida-ps -Uai | Select-String -Pattern "pinning|httptoolkit|ssl"

objection -n $PKG start
```

Commandes exécutées dans Objection :

```text
android hooking list activities
android sslpinning disable
```

Commande de nettoyage :

```powershell
& $ADB shell settings put global http_proxy :0
```

---

## 19. Interprétation sécurité

Le SSL Pinning permet à une application de vérifier que le certificat présenté par le serveur correspond à un certificat ou à une clé attendue.
Même si l’utilisateur installe une autorité de certification comme celle de Burp, une application avec pinning peut refuser la connexion.

Dans ce lab, Objection a utilisé Frida pour modifier dynamiquement le comportement de l’application au moment de l’exécution.
Les hooks ont neutralisé certaines vérifications TLS, ce qui a permis à Burp d’intercepter les requêtes HTTPS.

Ce test montre que :

* le SSL Pinning améliore la sécurité contre les interceptions simples ;
* une application de test peut être contournée par instrumentation dynamique ;
* un audit mobile doit vérifier les protections contre Frida, Objection, l’environnement rooté et les hooks dynamiques ;
* le résultat dépend du framework réseau utilisé par l’application, par exemple OkHttp, Volley, TrustKit ou Conscrypt.

---

## 20. Conclusion

Ce lab a été réalisé avec succès.
L’environnement Frida/Objection a été configuré correctement, le proxy Burp a été mis en place, le certificat CA a été installé sur l’émulateur, puis l’application SSL Pinning Demo a été instrumentée.

La commande :

```text
android sslpinning disable
```

a permis de désactiver plusieurs mécanismes de pinning.
Les tests `CONFIG-PINNED`, `CONTEXT-PINNED`, `OKHTTP PINNED`, `VOLLEY PINNED` et `TRUSTKIT PINNED` sont passés en vert dans l’application.

Enfin, Burp Suite a capturé plusieurs requêtes HTTPS vers :

```text
amiusing.httptoolkit.tech
sha256.badssl.com
ecc384.badssl.com
```

avec des réponses `200`.
Cela valide l’objectif principal du lab : inspecter du trafic HTTPS Android après désactivation du SSL Pinning dans un environnement contrôlé.

---

## 21. Avertissement éthique

Ce travail a été effectué uniquement dans un cadre pédagogique et sur une application de démonstration.
Les techniques présentées doivent être utilisées uniquement sur des applications personnelles, des environnements de lab ou dans le cadre d’un audit explicitement autorisé.
::: 
