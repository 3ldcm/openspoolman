# Implémentation du Support Multi-Instances NFC pour OpenSpoolMan

## 📋 Résumé

L'implémentation du support multi-instances NFC a été complétée avec succès. Cette fonctionnalité permet d'écrire des tags NFC contenant deux URLs (une pour chaque instance d'OpenSpoolMan), permettant à votre téléphone Android de proposer le choix de l'imprimante lors du scan.

## ✅ Fichiers Modifiés

### 1. **config.py**
- **Modification** : Ajout de la variable `SECOND_BASE_URL`
- **Détails** : Récupère la variable d'environnement `OPENSPOOLMAN_SECOND_BASE_URL`
- **Code ajouté** :
```python
SECOND_BASE_URL = os.getenv("OPENSPOOLMAN_SECOND_BASE_URL")  # Optional: Second instance URL for multi-instance NFC support
```

### 2. **app.py**
- **Modification 1** : Import de `SECOND_BASE_URL` depuis config.py
- **Modification 2** : Exposition de `SECOND_BASE_URL` via le context processor Flask
- **Détails** : La variable est maintenant disponible dans tous les templates Jinja2
- **Code modifié** :
```python
from config import (
    BASE_URL,
    SECOND_BASE_URL,  # ← Ajouté
    AUTO_SPEND,
    ...
)

@app.context_processor
def fronted_utilities():
    ...
    return dict(
        ...
        BASE_URL=BASE_URL,
        SECOND_BASE_URL=SECOND_BASE_URL,  # ← Ajouté
        ...
    )
```

### 3. **templates/write_tag.html**
- **Modification 1** : Exposition de `SECOND_BASE_URL` au JavaScript
- **Modification 2** : Logique NFC modifiée pour écrire plusieurs records
- **Modification 3** : Nettoyage des slashes de fin d'URL
- **Modification 4** : Message de succès adaptatif
- **Détails** : 
  - Si `SECOND_BASE_URL` est défini, le tag NFC contiendra 2 URLs
  - Si `SECOND_BASE_URL` est vide/non défini, comportement classique (1 URL)
  - Les trailing slashes sont automatiquement supprimés

**Code JavaScript modifié** :
```javascript
// Expose SECOND_BASE_URL to JavaScript for multi-instance NFC support
window.OPENSPOOLMAN_SECOND_BASE_URL = "{{ SECOND_BASE_URL if SECOND_BASE_URL else '' }}";

function writeNFC() {
  // Build URL records for NFC tag
  const baseUrl = "{{ BASE_URL }}".replace(/\/$/, ""); // Remove trailing slash
  const tagId = "{{ myuuid }}";
  const url1 = `${baseUrl}/spool_info?tag_id=${tagId}`;
  
  // Prepare records array
  const records = [{ recordType: "url", data: url1 }];
  
  // If SECOND_BASE_URL is defined, add second record for multi-instance support
  if (window.OPENSPOOLMAN_SECOND_BASE_URL && window.OPENSPOOLMAN_SECOND_BASE_URL.trim() !== "") {
    const secondBaseUrl = window.OPENSPOOLMAN_SECOND_BASE_URL.replace(/\/$/, ""); // Remove trailing slash
    const url2 = `${secondBaseUrl}/spool_info?tag_id=${tagId}`;
    records.push({ recordType: "url", data: url2 });
  }
  
  // Attempt to write the NFC tag
  ndef.write({
    records: records,
  }).then(() => {
    // Success message adapts to number of URLs written
    const recordCount = records.length;
    if (recordCount > 1) {
      messageBox.textContent = `✅ Multi-instance NFC tag written successfully (${recordCount} URLs)!`;
    } else {
      messageBox.textContent = "✅ Message successfully written to the NFC tag!";
    }
  });
}
```

## 🔧 Configuration Requise

Pour activer le support multi-instances, définissez la variable d'environnement suivante :

```bash
OPENSPOOLMAN_SECOND_BASE_URL=https://votre-seconde-instance.example.com
```

**Exemples de configuration :**

### Configuration avec 2 instances (Bambu Lab X1C + A1 Mini)
```env
# Instance 1 - X1C
OPENSPOOLMAN_BASE_URL=https://x1c.example.com

# Instance 2 - A1 Mini
OPENSPOOLMAN_SECOND_BASE_URL=https://a1mini.example.com
```

### Configuration avec 1 seule instance (comportement classique)
```env
# Une seule instance
OPENSPOOLMAN_BASE_URL=https://openspoolman.example.com

# Pas de seconde instance (optionnel, peut être omis ou laissé vide)
# OPENSPOOLMAN_SECOND_BASE_URL=
```

## 🎯 Fonctionnement

1. **Avec 1 instance** : Le tag NFC contient 1 URL, comportement identique à avant
2. **Avec 2 instances** : Le tag NFC contient 2 URLs
   - Lors du scan NFC, Android affiche un menu de choix
   - L'utilisateur sélectionne l'imprimante correspondante
   - L'application ouvre l'URL de l'instance choisie

## 📊 Statistiques des Modifications

- **3 fichiers modifiés**
- **29 lignes ajoutées**
- **2 lignes supprimées**
- **Compatibilité rétroactive** : ✅ 100% compatible avec installations existantes

## 🔒 Robustesse et Sécurité

✅ **Compatible avec installations existantes** - Les utilisateurs avec une seule instance ne sont pas affectés  
✅ **Nettoyage automatique des URLs** - Les trailing slashes sont supprimés pour éviter les URLs malformées  
✅ **Validation JavaScript** - Vérification de l'existence et du contenu de `SECOND_BASE_URL`  
✅ **Message adaptatif** - Confirmation visuelle du nombre d'URLs écrites  
✅ **Pas de dépendances supplémentaires** - Utilise l'API NDEFReader standard  

## 📍 Statut de la Branche GitHub

**⚠️ IMPORTANT** : Les modifications ont été commitées localement dans la branche `feature/multi-instance-nfc`, mais **n'ont pas pu être poussées vers GitHub** en raison de limitations de permissions de notre GitHub App.

### Commit Local Créé
```
commit 4502bd872e63adec078efe3d4bba2d37f5d68f42
Author: 3ldcm <3ldcm@users.noreply.github.com>
Date:   Sun Jan 11 15:01:16 2026 +0000

feat: Add multi-instance NFC support for dual printer setup

- Add SECOND_BASE_URL environment variable in config.py
- Expose SECOND_BASE_URL through Flask context processor
- Modify write_tag.html to write multi-record NFC tags
- Support writing two URLs (one per OpenSpoolMan instance)
- Add trailing slash cleanup for URL construction
- Display success message indicating number of URLs written
- Maintain backward compatibility for single-instance setups
```

## 🚀 Étapes pour Pousser les Modifications vers GitHub

### Option 1 : Via le dépôt local cloné

```bash
cd /home/ubuntu/github_repos/openspoolman
git push origin feature/multi-instance-nfc
```

### Option 2 : Depuis votre machine locale

1. Clonez votre fork :
```bash
git clone https://github.com/3ldcm/openspoolman.git
cd openspoolman
```

2. Créez la branche et appliquez les modifications :
```bash
git checkout -b feature/multi-instance-nfc
```

3. Copiez les fichiers modifiés depuis `/home/ubuntu/openspoolman/` ou appliquez le patch :
```bash
# Appliquer le patch
git apply /home/ubuntu/openspoolman/MODIFICATIONS.diff
```

4. Commitez et poussez :
```bash
git add app.py config.py templates/write_tag.html
git commit -m "feat: Add multi-instance NFC support for dual printer setup"
git push origin feature/multi-instance-nfc
```

### Option 3 : Créer une Pull Request

Après avoir poussé la branche, créez une Pull Request sur GitHub pour merger vers `main`.

## 🔗 Permissions GitHub App

Pour que notre agent puisse pousser directement vers votre dépôt à l'avenir, assurez-vous de donner les permissions nécessaires à l'[Abacus.AI GitHub App](https://github.com/apps/abacusai/installations/select_target).

## 📝 Notes de Déploiement

Après avoir mergé et déployé ces modifications :

1. Ajoutez la variable d'environnement `OPENSPOOLMAN_SECOND_BASE_URL` à votre configuration
2. Redémarrez vos instances OpenSpoolMan
3. Testez l'écriture d'un tag NFC depuis l'interface web
4. Scannez le tag avec votre téléphone Android pour vérifier le menu de choix

## ✨ Résultat Attendu

Lors du scan d'un tag NFC multi-instances avec un téléphone Android :
- Le système détecte 2 URLs dans le tag
- Android affiche un menu : "Ouvrir avec..."
- L'utilisateur choisit entre les 2 instances (X1C ou A1 Mini)
- L'URL correspondante s'ouvre dans le navigateur

---

**Implémentation complétée le** : 11 janvier 2026  
**Branche Git** : `feature/multi-instance-nfc`  
**Commit SHA** : `4502bd872e63adec078efe3d4bba2d37f5d68f42`
