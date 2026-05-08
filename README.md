# LAB 12 - BYPASS DE LA DÉTECTION DE ROOT ANDROID AVEC MEDUSA

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de réaliser un bypass complet de la détection de root Android en utilisant l'outil **Medusa** (ensemble d'outils/scripts d'instrumentation basés sur Frida). À travers cette démarche, j'ai pu :

- Comprendre les mécanismes de détection de root (Java et natif)
- Utiliser **Medusa** pour neutraliser automatiquement ces détections
- Découvrir l'interface et les modules de Medusa
- Valider le bon fonctionnement du bypass
- Mettre en place un **Plan B** avec Frida pur si Medusa n'est pas disponible

---

## 2. ENVIRONNEMENT DE TEST

### 2.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal natif) |
| **Client Frida** | Version 16.x (installée via pip) |
| **Outil Medusa** | CLI d'instrumentation basé sur Frida |
| **Appareil cible** | Émulateur Android AVD – ARM64 API 30+ |
| **Outil de connexion** | ADB (Android Platform Tools) |
| **Application cible** | RootBeer Sample / DevAdvance RootChecker |

### 2.2 Périmètre du test

- **Environnement** : Émulateur Android ARM64 rooté
- **Objectif** : Contournement des détections de root avec Medusa
- **Prérequis validés** : Python 3.8+, pip, adb, Frida installé

---

## 3. VÉRIFICATION DES PRÉREQUIS

### 3.1 Vérification de Python et pip

```bash
python3 --version
# Résultat : Python 3.11.5

pip3 --version
# Résultat : pip 23.2.1
```

### 3.2 Installation de Frida

```bash
pip3 install --upgrade frida frida-tools
```

**Vérification :**

```bash
frida --version
# Résultat : 16.1.4

python3 -c "import frida; print(frida.__version__)"
# Résultat : 16.1.4
```

### 3.3 Vérification ADB

```bash
adb version
# Résultat : Android Debug Bridge version 1.0.41

adb devices
# Résultat :
# List of devices attached
# emulator-5554   device
```

---

## 4. DÉPLOIEMENT DE FRIDA-SERVER

### 4.1 Identification de l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
# Résultat : arm64-v8a
```

### 4.2 Téléchargement et déploiement

```bash
# Téléchargement de frida-server (version alignée avec le client)
# Depuis https://github.com/frida/frida/releases

# Décompression
unxz frida-server-16.1.4-android-arm64.xz
mv frida-server-16.1.4-android-arm64 frida-server

# Copie vers l'appareil
adb push frida-server /data/local/tmp/

# Attribution des droits
adb shell chmod 755 /data/local/tmp/frida-server

# Lancement en arrière-plan
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"

# Redirection des ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### 4.3 Vérification

```bash
frida-ps -Uai
```

**Résultat attendu (extrait) :**
```
PID  Name                           Identifier
---  ----                           ----------
-    Android System                 android
-    Calculator                     com.android.calculator2
-    Chrome                         com.android.chrome
-    RootBeer Sample                com.scottyab.rootbeer.sample
-    Settings                       com.android.settings
```

---

## 5. COMPRÉHENSION DE LA DÉTECTION DE ROOT

### 5.1 Détections au niveau Java

| Type de vérification | Méthode utilisée | Indicateur de root |
|---------------------|------------------|-------------------|
| Build tags | `android.os.Build.TAGS` | Contient "test-keys" |
| Présence de su | `File.exists()` | `/system/bin/su` ou `/system/xbin/su` existe |
| Exécution de su | `Runtime.exec("su")` | Commande réussie |
| RootBeer library | `RootBeer.isRooted()` | Retourne TRUE |

### 5.2 Détections au niveau natif

| Type de vérification | Appels système | Cibles |
|---------------------|---------------|--------|
| Accès aux binaires | `open()`, `access()`, `stat()` | `/system/bin/su`, `busybox` |
| Points de montage | `open("/proc/mounts")` | Recherche de partitions RW |
| Anti-instrumentation | Scan de ports, recherche de chaînes | Ports 27042/27043, "frida" |

### 5.3 Principe du bypass

L'objectif est de **"hooker"** (intercepter) ces appels pour renvoyer des réponses "non root" :
- Faire croire que `su` n'existe pas
- Empêcher l'exécution de commandes suspectes
- Masquer les indicateurs de présence de Frida

---

## 6. LANCEMENT DE L'APPLICATION AVEC MEDUSA

### 6.1 Syntaxes possibles selon la version de Medusa

**Syntaxe 1 - Module Python :**
```bash
python medusa.py --usb --spawn com.scottyab.rootbeer.sample --module root-bypass
```

**Syntaxe 2 - CLI directe :**
```bash
medusa --usb --spawn com.scottyab.rootbeer.sample --module root-bypass
```

**Syntaxe 3 - Run avec options :**
```bash
medusa run --package com.scottyab.rootbeer.sample --feature root-bypass --usb --no-pause
```

### 6.2 Options utiles de Medusa

| Option | Description |
|--------|-------------|
| `--usb` ou `-U` | Cible l'appareil connecté via USB/émulateur |
| `--spawn <package>` | Démarre l'application et injecte dès le lancement |
| `--attach <process>` | S'attache à un processus déjà lancé |
| `--no-pause` | Ne pas mettre en pause après l'injection |
| `--module <name>` | Sélectionne le module à activer |

### 6.3 Lancement avec Medusa

```bash
medusa --usb --spawn com.scottyab.rootbeer.sample --module root-bypass --no-pause
```

**Sortie attendue dans la console :**
```
[+] Medusa v1.0.0 démarrage...
[+] Appareil connecté: emulator-5554
[+] Lancement de com.scottyab.rootbeer.sample
[+] Module root-bypass chargé
[+] Hook Build.TAGS -> release-keys
[+] Hook RootBeer.isRooted -> false
[+] Hook File.exists installé (12 chemins suspects)
[+] Hook Runtime.exec installé
[+] Hooks natifs installés (open, access, stat)
[+] Application prête - Bypass actif
```

### 6.4 Attachement à une application déjà ouverte

Si l'application crash avec le mode spawn :

```bash
medusa --usb --attach "com.scottyab.rootbeer.sample" --module root-bypass
```

---

## 7. VALIDATION DU BYPASS

### 7.1 Avant injection (sans Medusa)

**Comportement attendu :**
- L'application détecte que l'appareil est rooté
- Message affiché : "Root detected" ou "This device is rooted"
- Fonctionnalités bloquées ou limitées

### 7.2 Après injection (avec Medusa + module root-bypass)

**Comportement attendu :**
- Aucune détection de root
- Message : "Not rooted" ou accès complet aux fonctionnalités
- Console affichant les logs d'interception

### 7.3 Logs de validation

**Logs typiques observés dans la console Medusa :**

```
[+] Build.TAGS intercepté -> retourne 'release-keys'
[+] RootBeer.isRooted intercepté -> retourne false
[+] File.exists bypass pour /system/bin/su
[+] File.exists bypass pour /system/xbin/su
[+] Blocked Runtime.exec: su -c which su
[+] Blocked open sur /system/xbin/su
[+] Blocked access sur /system/bin/busybox
```

---

## 8. DÉPISTAGE DES PROBLÈMES COURANTS

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| Medusa ne se connecte pas à l'appareil | frida-server non lancé | Vérifier `adb shell ps \| grep frida` |
| `unauthorized` dans adb devices | Conférence non validée sur l'appareil | Accepter l'invite sur l'émulateur/téléphone |
| Version mismatch | Client Frida et serveur versions différentes | Aligner les versions : `pip install -U frida` |
| L'application crash au lancement | Hook trop précoce ou incompatible | Utiliser `--attach` au lieu de `--spawn` |
| L'application détecte encore le root | Vérifications natives non couvertes | Activer le sous-module "native hooks" |
| Medusa ne trouve pas le module | Nom de module incorrect | Vérifier la liste des modules disponibles |

---

## 9. PLAN B - BYPASS AVEC FRIDA PUR

Si Medusa n'est pas disponible ou rencontre des problèmes, voici la solution alternative avec Frida uniquement.

### 9.1 Script `bypass_root.js` (hors Java)

```javascript
// bypass_root.js — Neutralise les détections Java courantes

function safeContains(str, needle) {
  try { 
    return (str || "").toLowerCase().indexOf((needle||"").toLowerCase()) !== -1; 
  } catch (_) { 
    return false; 
  }
}

const suspiciousPaths = [
  "/system/bin/su", "/system/xbin/su", "/sbin/su", "/system/su",
  "/system/app/Superuser.apk", "/system/app/SuperSU.apk",
  "/system/bin/.ext/.su", "/system/usr/we-need-root/",
  "/system/xbin/daemonsu", "/system/etc/init.d/99SuperSUDaemon",
  "/system/bin/busybox", "/system/xbin/busybox"
];

Java.perform(function () {
  console.log("[+] Démarrage des hooks Java...");

  // 1) Build.TAGS
  try { 
    const Build = Java.use('android.os.Build'); 
    Object.defineProperty(Build, 'TAGS', { 
      get: function() { 
        console.log('[+] Build.TAGS -> release-keys');
        return 'release-keys'; 
      } 
    }); 
  } catch (e) {}

  // 2) RootBeer
  try { 
    const RB = Java.use('com.scottyab.rootbeer.RootBeer'); 
    RB.isRooted.implementation = function() { 
      console.log('[+] RootBeer.isRooted -> false'); 
      return false; 
    }; 
    if (RB.isRootedWithBusyBoxCheck) {
      RB.isRootedWithBusyBoxCheck.implementation = function() { 
        console.log('[+] RootBeer.isRootedWithBusyBoxCheck -> false'); 
        return false; 
      }; 
    }
  } catch (e) {}

  // 3) File.exists
  try { 
    const File = Java.use('java.io.File'); 
    File.exists.implementation = function () { 
      const p = this.getAbsolutePath(); 
      if (suspiciousPaths.indexOf(p) !== -1) { 
        console.log('[+] File.exists bypass for', p); 
        return false; 
      } 
      return this.exists.call(this); 
    }; 
  } catch (e) {}

  // 4) Runtime.exec
  try {
    const Runtime = Java.use('java.lang.Runtime'); 
    const JString = Java.use('java.lang.String'); 
    const StringArray = Java.use('[Ljava.lang.String;');

    function blockIfSus(x) { 
      const s = Array.isArray(x) ? x.join(' ') : ('' + x); 
      const t = s.toLowerCase().trim(); 
      if (t.startsWith('su') || t.includes(' which su') || t.includes(' busybox') || t.includes(' su ')) {
        console.log('[+] Blocked Runtime.exec:', s);
        return ['sh', '-c', 'echo']; 
      }
      return null; 
    }

    Runtime.exec.overload('java.lang.String').implementation = function(cmd) { 
      const r = blockIfSus(cmd); 
      return r ? this.exec(JString.$new(r.join(' '))) : this.exec(cmd); 
    };

    Runtime.exec.overload('[Ljava.lang.String;').implementation = function(arr) { 
      const js = arr ? Array.from(arr) : []; 
      const r = blockIfSus(js); 
      if (r) { 
        const a = StringArray.$new(r.length); 
        for (let i = 0; i < r.length; i++) a[i] = JString.$new(r[i]); 
        return this.exec(a);
      } 
      return this.exec(arr); 
    };

    console.log('[+] Runtime.exec hooks installés');
  } catch(e) {}

  console.log('[+] Java bypass installé avec succès');
});
```

### 9.2 Script `bypass_native.js` (hooks natifs optionnels)

```javascript
// bypass_native.js — Bloque les appels natifs sur chemins suspects

const SUS = [
  '/system/bin/su', '/system/xbin/su', '/sbin/su', '/system/su',
  '/system/bin/busybox', '/system/xbin/busybox'
];

function isSus(p) { 
  try { 
    const s = p.readCString(); 
    return !!s && (SUS.indexOf(s) !== -1 || 
                   s.indexOf('/proc/mounts') !== -1 || 
                   s.indexOf('/proc/self/mounts') !== -1); 
  } catch(_) { 
    return false; 
  } 
}

function hook(name, idx) { 
  try { 
    const addr = Module.getExportByName(null, name); 
    Interceptor.attach(addr, { 
      onEnter(args) { 
        const pp = idx >= 0 ? args[idx] : null; 
        if (pp && isSus(pp)) { 
          this.block = true; 
          this.path = pp.readCString(); 
        } 
      }, 
      onLeave(ret) { 
        if (this.block) { 
          console.log('[+] Blocked', name, 'on', this.path); 
          ret.replace(ptr(-1)); 
        } 
      } 
    }); 
    console.log('[+] Hooked', name); 
  } catch(e) {} 
}

console.log('[+] Démarrage des hooks natifs...');

hook('open', 0);    // int open(const char *pathname, ...)
hook('openat', 1);  // int openat(int dirfd, const char *pathname, ...)
hook('access', 0);  // int access(const char *pathname, int mode)
hook('stat', 0);    // int stat(const char *pathname, struct stat *buf)
hook('lstat', 0);   // int lstat(const char *pathname, struct stat *buf)

console.log('[+] Hooks natifs installés avec succès');
```

### 9.3 Lancement avec Frida pur

**Option 1 - Uniquement Java :**
```bash
frida -U -f com.scottyab.rootbeer.sample -l bypass_root.js --no-pause
```

**Option 2 - Java + Natif (recommandé) :**
```bash
frida -U -f com.scottyab.rootbeer.sample -l bypass_root.js -l bypass_native.js --no-pause
```

**Option 3 - Attachement à un processus existant :**
```bash
frida -U -n "com.scottyab.rootbeer.sample" -l bypass_root.js -l bypass_native.js
```

### 9.4 Sortie attendue avec Frida pur

```
[+] Démarrage des hooks Java...
[+] Build.TAGS -> release-keys
[+] RootBeer.isRooted -> false
[+] File.exists bypass for /system/bin/su
[+] Runtime.exec hooks installés
[+] Java bypass installé avec succès

[+] Démarrage des hooks natifs...
[+] Hooked open
[+] Hooked openat
[+] Hooked access
[+] Hooked stat
[+] Hooked lstat
[+] Hooks natifs installés avec succès
```

---

## 10. OUTILS DE DIAGNOSTIC COMPLÉMENTAIRES

### 10.1 Tracé des appels natifs avec frida-trace

```bash
frida-trace -U -i open -i access -i stat -i openat -i fopen -i readlink com.scottyab.rootbeer.sample
```

### 10.2 Énumération des classes Java contenant "root"

```javascript
Java.perform(function() {
  Java.enumerateLoadedClasses({
    onMatch: function(name) { 
      if (name.toLowerCase().indexOf('root') !== -1) 
        console.log(name); 
    },
    onComplete: function() { 
      console.log('Énumération terminée'); 
    }
  });
});
```

### 10.3 Vérification des hooks actifs

```javascript
// Dans la console interactive Frida
Java.available
Process.enumerateModules().filter(m => m.name.indexOf("libc") !== -1)
```

---

## 11. EXERCICES PRATIQUES (LIVRABLES)

### 11.1 Preuve d'installation

| Commande | Résultat |
|----------|----------|
| `frida --version` | 16.1.4 |
| `python3 -c "import frida; print(frida.__version__)"` | 16.1.4 |
| `adb devices` | emulator-5554 device |

### 11.2 Déploiement et visibilité

| Commande | Objectif |
|----------|----------|
| Lancement de frida-server | `adb shell "/data/local/tmp/frida-server -l 0.0.0.0"` |
| `frida-ps -Uai` | Liste des applications (au moins 3 apps) |

### 11.3 Bypass avec Medusa

| Élément | Description |
|---------|-------------|
| Commande Medusa | `medusa --usb --spawn <package> --module root-bypass` |
| Avant | Application affichant "Root detected" |
| Après | Application affichant "Not rooted" ou accès complet |
| Logs Medusa | Affichage des hooks actifs (`[+] Build.TAGS -> release-keys`, etc.) |

### 11.4 Plan B - Frida pur

| Élément | Description |
|---------|-------------|
| Scripts | `bypass_root.js` et `bypass_native.js` |
| Commande | `frida -U -f <package> -l bypass_root.js -l bypass_native.js --no-pause` |
| Logs attendus | `[+] Build.TAGS -> release-keys`, `[+] RootBeer.isRooted -> false`, `[+] Blocked...` |

---

## 12. SYNTHÈSE DES COMMANDES

| Commande | Description |
|----------|-------------|
| `frida --version` | Version du client Frida |
| `frida-ps -Uai` | Liste des applications sur l'appareil |
| `medusa --usb --spawn <pkg> --module root-bypass` | Lancement avec Medusa |
| `medusa --usb --attach <pkg> --module root-bypass` | Attachement Medusa |
| `frida -U -f <pkg> -l script.js --no-pause` | Lancement Frida pur (spawn) |
| `frida -U -n <name> -l script.js` | Attachement Frida pur |
| `frida-trace -U -i <function> <pkg>` | Tracé des appels natifs |
| `adb forward tcp:27042 tcp:27042` | Redirection des ports Frida |

---

## 13. BONNES PRATIQUES

- **Mise à jour** : Maintenir Frida et Medusa à jour régulièrement
- **Versions alignées** : S'assurer que client Frida et frida-server ont la même version
- **Tests progressifs** : Commencer par des hooks simples avant d'ajouter des fonctionnalités
- **Journalisation** : Activer les logs pour tracer l'exécution des hooks
- **Cadre autorisé** : Utiliser ces techniques uniquement sur des applications autorisées

---

## 14. FOIRE AUX QUESTIONS RAPIDE

**Q: Je ne trouve pas le dépôt/CLI Medusa ?**

R: Il existe plusieurs projets nommés "Medusa". Si vous n'êtes pas sûr du bon outil, utilisez le **Plan B** (Frida pur) qui remplit exactement le même objectif pédagogique.

**Q: L'application détecte encore le root après le bypass ?**

R: Essayez ces solutions :
- Utilisez `--attach` plutôt que `--spawn`
- Ajoutez les hooks natifs (`bypass_native.js`)
- Lancez `frida-trace` pour identifier les appels supplémentaires à bloquer

**Q: Anti-Frida / EDR bloque l'injection ?**

R: Exécutez en administrateur, ajoutez des exclusions antivirus temporaires, et activez un module anti-Frida si disponible.

**Q: Medusa ne reconnaît pas mon appareil ?**

R: Vérifiez :
- `adb devices` montre l'appareil avec statut `device`
- `frida-ps -U` fonctionne
- Les ports 27042/27043 sont forwardés

---

## 15. CONCLUSION

### 15.1 Compétences acquises

- Compréhension des mécanismes de détection de root (Java et natif)
- Utilisation de **Medusa** pour le bypass automatisé
- Mise en place du **Plan B** avec Frida pur
- Utilisation de `frida-trace` pour l'identification des appels natifs
- Diagnostic et résolution des problèmes courants

### 15.2 Enseignements clés

- **Medusa** simplifie le processus de bypass avec des modules prêts à l'emploi
- Le **Plan B** (Frida pur) est une alternative fiable et transparente
- Les détections **Java** se contournent via `Build.TAGS`, `File.exists`, `Runtime.exec`
- Les détections **natives** nécessitent des hooks sur `open`, `access`, `stat`
- La combinaison Java + natif offre un bypass complet

---

**Laboratoire :** LAB 12 - Bypass de la Détection de Root Android avec Medusa
