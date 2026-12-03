# Dossier Complet — Uzès en Commun & IA Uzéa : Prise en Main, Alertes Automatisées, Passation & Lancement Habitants

> **Collectivité :** Ville d’Uzès & CC Pays d’Uzès (35 communes)  
> **Démo Live :** https://chrisautier90-cmd.github.io/uzes-citoyen/  
> **Présentation Exécutive Maire :** https://chrisautier90-cmd.github.io/uzes-citoyen/presentation-maire.html  
> **PIN démo Admin (Uzéa Support Pro) :** `30700` *(à modifier dès la passation)*

---

## 1. Alertes Officielles Automatisées (Zéro Intervention Humaine)

- **Capteurs État interrogés automatiquement 24h/24 :**
  - **VigiEau État (INSEE `30334`)** : restrictions officielles sécheresse en direct (Vigilance / Alerte / Crise) + rappels Source de l’Eure et Argiles RGA (96 % des bâtis exposés).
  - **Météo & Indice Risque Feu Garrigue en direct** (Température + Vent + Humidité) pour les massifs d’Uzège & la Vallée de l’Eure.
  - **Hub’Eau / Vigicrues `V718401501`** (*Le Gardon à Russan*) pour les crues cévenoles en aval d’Uzès.
- **Action autonome sans humain :** passage auto en Orange/Rouge, consignes officielles (fermeture massifs, OLD débroussaillement, restrictions eau, ponts submersibles), Push navigateur et alerte proactive de **✨ Uzéa**.
- **Test démo en 1 clic :** boutons *« 🔥 Feu Garrigue »* et *« 💧 Crise VigiEau »* intégrés pour la démo devant le Maire.


## 2. Audit Écologique Scientifique & Chiffrage 2 Scénarios
- **Uzéa** chiffre chaque projet en **Version Optimiste** vs **Version Qualité-Prix Optimal & Écologique** et affiche systématiquement un **audit écologique scientifique long terme** basé sur **BRGM, INRAE, OFB, CEREMA, ADEME et CNRS** (hors greenwashing médiatique), avec **alerte ROUGE** si le projet nuit au cycle de l’eau ou aux sols.

## 3. Passation 100 % Autonome (Détacher du compte créateur)
1. Copier les fichiers statiques (`index.html`, `uzea-pro.js`, `manifest.json`) sur le serveur de la commune (ou GitHub/Cloudflare Pages officiel).
2. Déployer le Worker IA souverain de la commune depuis **Uzéa Support Pro → 📦 Studio → 📋 Copier Proxy Universel** avec une clé **Mistral AI France** (`MISTRAL_API_KEY`) ou Gemini.
3. Remplacer `DEFAULT_PUBLIC_PROXY_URL` dans `uzea-pro.js`, saisir `services-techniques@uzes.fr`, changer le PIN `30700`, puis couper le relais de démonstration du créateur.

## 4. Processus de Lancement Habitants (15 jours)
1. **Domaine officiel :** pointer `https://citoyen.uzes.fr` + bouton direct sur `uzes.fr`.
2. **PWA 1-tap :** grâce à `manifest.json`, installation directe en icône sur iPhone & Android sans attendre les App Stores.
3. **Diffusion QR Code :** bulletin municipal, Marchés Mercredi/Samedi Place aux Herbes, Vallée de l’Eure, Mairie du Duché, Médiathèque, L’Ombrière, écoles & 35 communes du Pays d’Uzès.
4. **Inclusion seniors :** Code Foyer `UZE-30700-4821`, accueil téléphonique `04 66 03 48 48`, permanences d’aide au CCAS et bulletin papier OMR.
