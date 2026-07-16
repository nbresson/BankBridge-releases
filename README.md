# BankBridge

**Intégration bancaire pour Sage 100 Comptabilité.**

BankBridge transforme des extraits bancaires multi-formats (CFONB 120,
CAMT.053, MT940, CSV) en écritures comptables injectées **en brouillard** dans
Sage 100 via les Objets Métiers, avec affectation comptable automatique pilotée
par un **moteur de règles définissable par l'utilisateur**, puis prépare et
réalise le **rapprochement bancaire**.

Application Windows de bureau, **100 % hors ligne** (aucune dépendance cloud),
robuste et traçable — pensée pour les PME et les cabinets d'expertise comptable.

---

## 📦 Ce dépôt

Ce dépôt **public** ne sert qu'à la **distribution** : il héberge les
**installeurs des versions stables** et leurs notes de version. Le code source
est privé. C'est aussi le canal que l'application interroge pour vous signaler
une mise à jour.

## ⬇️ Télécharger et installer

1. Ouvrez la **[dernière version](https://github.com/nbresson/BankBridge-releases/releases/latest)**.
2. Téléchargez le fichier `BankBridge-Setup-X.Y.Z.exe`.
3. Lancez l'installeur et suivez les étapes (en français).

Au démarrage, l'application vérifie discrètement s'il existe une version plus
récente et vous le signale — **la mise à jour reste à votre main**, jamais
imposée, et l'application fonctionne sans connexion.

## ✅ Prérequis

- **Windows** (application de bureau).
- **Sage 100 Comptabilité v12.10+** avec les **Objets Métiers** installés sur le
  poste. Le runtime .NET nécessaire est embarqué dans l'installeur — rien
  d'autre à installer.

## 🔒 Sécurité & données

- Les écritures sont créées **en brouillard** dans Sage : vous gardez la main,
  rien n'est validé automatiquement.
- Aucune écriture directe dans les tables Sage : tout passe par les Objets
  Métiers officiels.
- Fonctionnement **local**, une base par dossier comptable ; aucune donnée
  n'est envoyée vers un service tiers.

## 📝 Notes de version

L'historique complet est sur la page
**[Releases](https://github.com/nbresson/BankBridge-releases/releases)**.

---

<sub>Les préversions de test (alpha) ne sont pas publiées ici.</sub>
