# 🔫 Lab 13 : Bypass de la Détection de Root Android avec Objection

## Repo Name : `android-security-lab13-objection-root-bypass`

---

## Objectif

Utiliser **Objection** (CLI Python basée sur Frida) pour neutraliser la détection de root d'une application Android, valider le bypass et comprendre les limites de l'outil face aux checks natifs.

---

## ⚠️ Avertissement Éthique

N'utilisez ces techniques **que sur des applications/appareils pour lesquels vous avez une autorisation explicite**. Ce lab est pédagogique et orienté sécurité défensive.

---

## Objectifs Pédagogiques

- Installer et utiliser Objection pour le bypass de root
- Comprendre ce que fait `android root disable` en coulisse
- Valider le bypass avant/après
- Gérer les checks natifs avec Frida complémentaire
- Diagnostiquer les échecs courants

---

## Prérequis

| Outil | Vérification |
|-------|-------------|
| Python 3.8+ | `python --version` |
| pip | `pip --version` |
| ADB | `adb devices` |
| Frida (PC) | `frida --version` |
| Android 8.0+ | Options développeur + Débogage USB |

---

## Architecture

```
PC Hôte (Objection CLI)
      │
      │  ADB / USB
      ▼
Android Device (8.0+)
      │
      ├── frida-server (en cours d'exécution)
      └── App cible (com.example.rootcheck)
            │
            └── Hooks Java injectés par Objection
```

---

## Étape 1 — Installer Objection

```bash
# Méthode recommandée (isolation via pipx)
pip install --user pipx
pipx ensurepath
pipx install objection

# Ou via pip classique
pip install --upgrade objection

# Vérification
objection --version
objection --help
```

> **Windows :** Ajouter `%USERPROFILE%\AppData\Roaming\Python\Python3XX\Scripts` au PATH si la commande n'est pas trouvée

---

## Étape 2 — Préparer frida-server sur l'Appareil

```bash
# 1. Identifier l'architecture CPU
adb shell getprop ro.product.cpu.abi
# ex: arm64-v8a, x86_64

# 2. Télécharger depuis https://github.com/frida/frida/releases
# Fichier : frida-server-<version>-android-<arch>.xz

# 3. Pousser et lancer
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"

# 4. Redirection de ports (optionnel)
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043

# 5. Vérifier la visibilité
frida-ps -Uai
```

---

## Étape 3 — Lancer Objection sur l'App Cible

```bash
# Spawn : démarrer l'app et injecter dès le lancement
objection -g com.example.rootcheck explore

# Attacher à une app déjà ouverte
objection -g com.example.rootcheck explore --gadget-timeout 30
```

**Prompt attendu :**
```
com.example.rootcheck on (Android: X.X) [usb] # 
```

---

## Étape 4 — Commande de Bypass Root

Dans la console Objection :
```
com.example.rootcheck on (…) # android root disable
```

### Ce que fait `android root disable` en coulisse

| Hook installé | Effet |
|--------------|-------|
| `Build.TAGS` | Force `release-keys` au lieu de `test-keys` |
| `File.exists()` | Retourne `false` pour `/system/xbin/su`, `busybox`, etc. |
| `Runtime.exec()` | Bloque les exécutions de `su`, `which su` |
| `RootBeer.isRooted()` | Retourne `false` si RootBeer est présent |

---

## Étape 5 — Validation du Bypass

| Scénario | Résultat attendu |
|----------|----------------|
| Sans Objection | App affiche "Root detected" / fonctionnalités bloquées |
| Avec `android root disable` | App affiche "Not rooted" / fonctionnalités accessibles |
| Console Objection | Logs confirmant les hooks installés |

### Commandes utiles dans la console Objection
```
android hooking search classes root
android hooking search methods isRoot
android intent launch_activity <ActivityName>
android hooking watch class com.example.RootCheck
android hooking set return_value com.example.RootCheck isRooted false
```

---

## Étape 6 — Injection au Démarrage (Automatisation)

```bash
# Enchaîner plusieurs commandes au démarrage
objection -g com.example.rootcheck explore \
  --startup-command "android root disable" \
  --startup-command "android sslpinning disable" \
  --startup-command "android hooking search classes root"
```

---

## Étape 7 — Checks Natifs (C/C++)

Objection cible principalement Java. Pour les checks natifs, trois options :

### Option A — Hook Java passerelle
```
android hooking watch class com.example.RootCheck
android hooking set return_value com.example.RootCheck isRooted false
```

### Option B — Script Frida natif complémentaire
```bash
frida -U -n "NomDuProcessus" -l bypass_native.js
```

```javascript
// bypass_native.js
const SUS = ['/system/bin/su', '/system/xbin/su', '/system/bin/busybox'];
function hookFunc(name, idx) {
  try {
    Interceptor.attach(Module.getExportByName(null, name), {
      onEnter(args) {
        try {
          const p = args[idx].readCString();
          if (SUS.indexOf(p) !== -1) { this.block = true; this.path = p; }
        } catch (_) {}
      },
      onLeave(retval) {
        if (this.block) {
          console.log('[+] Blocked', name, 'on', this.path);
          retval.replace(ptr(-1));
        }
      }
    });
  } catch (_) {}
}
hookFunc('open', 0);
hookFunc('openat', 1);
hookFunc('access', 0);
hookFunc('stat', 0);
```

### Option C — Tracer les appels natifs suspects
```bash
frida-trace -U -i open -i access -i stat -i openat com.example.rootcheck
```

---

## Comparaison Objection vs Frida vs Medusa

| Aspect | Objection | Frida Pur | Medusa |
|--------|-----------|-----------|--------|
| Installation | `pip install objection` | `pip install frida-tools` | `git clone` |
| Interface | CLI interactive | Scripts JS | CLI + modules |
| Root bypass | `android root disable` | Script manuel | Module intégré |
| SSL bypass | `android sslpinning disable` | Script manuel | Module intégré |
| Checks natifs | ❌ Limité | ✅ Complet | 🟡 Partiel |
| Facilité débutant | ✅ Simple | ❌ Complexe | 🟡 Intermédiaire |

---

## Dépannage

| Problème | Solution |
|---------|---------|
| `objection: command not found` | Ajouter Scripts Python au PATH |
| `unable to connect to remote frida-server` | `adb devices` + aligner versions Frida |
| App détecte encore le root | Rejouer `android root disable` + vérifier les logs |
| Checks natifs persistants | Compléter avec `bypass_native.js` via Frida |
| App détecte Frida/Objection | Utiliser `--attach` + réduire les hooks |

---

## Exercices Pratiques (Livrables)

| Exercice | Points | Description |
|----------|--------|-------------|
| Installation et connexion | 20 pts | `objection --version`, `frida --version`, `adb devices` |
| Démarrage et visibilité | 20 pts | Prompt Objection `com.example.rootcheck on (…) #` |
| Bypass Java avec Objection | 40 pts | Avant/après dans l'app + logs `android root disable` |
| Bonus natif | 20 pts | `frida-trace` + hook natif neutralisant la détection |

---

## Ressources

| Ressource | URL |
|-----------|-----|
| Objection | https://github.com/sensepost/objection |
| Frida | https://frida.re/ |
| RootBeer | https://github.com/scottyab/rootbeer |
| ADB Platform Tools | https://developer.android.com/tools/releases/platform-tools |

---

## Référence du Lab

- **Numéro du lab :** 13 (Sécurité Android)
- **Titre :** Bypass de la Détection de Root Android avec Objection
- **Outil principal :** Objection
- **Concepts clés :** `android root disable`, hooks Java, frida-server, bypass natif complémentaire
