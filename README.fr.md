[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | 🇫🇷 **Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Estrattore

![Estrattore : collez, extrayez, copiez chaque champ](docs/screenshot-estrattore-fr.png)

![Démo de Estrattore : collez, extrayez, copiez, cherchez — pas à pas](docs/demo-estrattore-fr.gif)

Web app, ton **extracteur local de champs** : colle n'importe quel texte — email, facture, contrat, page web — et extrais emails, téléphones, IBAN, dates, montants, TVA, URL et codes postaux, groupés par type, toucher pour copier, avec graphiques par type et export CSV. Tout reste sur ton appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctions

- 🔍 8 types : email, téléphone, IBAN, date, montant (€ 1.234,56 / 1,234.56), TVA, URL, code postal — sans doublons
- 📋 Touche un champ pour le copier ; l'onglet Champs rassemble tout de chaque extraction
- 📊 Diagramme par type, recherche par valeur/type, export CSV + TXT
- ⚠️ Alerte données sensibles avant enregistrement
- 📤 Zéro dépendance, installable, 100 % hors-ligne, 🌐 5 langues UI

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Estrattore.git
cd BoduareLabs-NEW-Estrattore
```

1. Ouvre `index.html` (ou `python3 server.py`).
2. + Texte : colle un texte, touche Extraire les champs, vérifie, Enregistrer.
3. Champs rassemble tout ; Recherche trouve les valeurs ; CSV exporte.

## Confidentialité

Tout reste sur ton appareil (localStorage). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
