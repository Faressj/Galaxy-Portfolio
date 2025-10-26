# 🌌 Galaxy Portfolio - Fares Kouki

Un portfolio interactif en 3D basé sur l'espace, présentant le système solaire avec des planètes interactives représentant différentes sections du portfolio.

## 🚀 Aperçu

Ce projet est un portfolio personnel innovant qui utilise **Babylon.js** pour créer une expérience 3D immersive. L'utilisateur navigue dans un système solaire virtuel où chaque planète représente une section différente :

- **Soleil** : À propos de moi
- **Mercure** : Mes compétences techniques
- **Vénus** : Mon travail et mes projets
- **Terre** : Contact
- **Mars** : Réseaux sociaux

## ✨ Fonctionnalités

- **Rendu 3D en temps réel** avec Babylon.js
- **Système de particules** pour les effets visuels du soleil
- **Animation fluide** des planètes en orbite
- **Interface utilisateur interactive** avec transitions animées
- **Skybox spatiale** pour l'immersion
- **Écran de chargement** avec animations CSS personnalisées
- **Formulaire de contact** fonctionnel avec EmailJS
- **Design responsive** adapté à tous les écrans

## 🛠️ Technologies Utilisées

### Frontend
- **HTML5** - Structure de base
- **CSS3** - Styles et animations
- **JavaScript ES6+** - Logique interactive
- **Babylon.js** - Moteur de rendu 3D

### Services
- **EmailJS** - Service d'envoi d'emails pour le formulaire de contact
- **Cloudflare Pages** - Hébergement et déploiement

### Assets
- **Textures planétaires** haute résolution
- **Skybox spatiale** pour l'environnement 3D
- **Polices personnalisées** (AGaramond, Montserrat, Poppins)

## 📁 Structure du Projet

```
galaxy.fareskouki.com/
├── assets/
│   ├── textures/
│   │   ├── Planets/          # Textures des planètes
│   │   └── Space/            # Skybox spatiale
│   ├── fonts/                # Polices personnalisées
│   └── FK.png               # Favicon
├── css/
│   ├── styles.css           # Styles principaux
│   ├── loadingbar.css       # Animation de chargement
│   ├── skills.css           # Section compétences
│   └── contact.css          # Formulaire de contact
├── js/
│   ├── main.js              # Logique Babylon.js principale
│   ├── loadingscreen.js     # Animation d'écran de chargement
│   └── contact.js           # Gestion du formulaire
├── index.html               # Page principale
├── package.json             # Dépendances npm
├── wrangler.toml           # Configuration Cloudflare
└── README.md               # Documentation
```

## 🚀 Installation et Développement Local

### Prérequis
- Node.js (version 14+)
- npm ou yarn

### Installation
```bash
# Cloner le repository
git clone https://github.com/Faressj/galaxy.fareskouki.com.git

# Accéder au dossier
cd galaxy.fareskouki.com

# Installer les dépendances
npm install
```

### Développement
```bash
# Serveur de développement local
npx http-server . -p 8080
```

Puis ouvrir `http://localhost:8080` dans votre navigateur.

## 🌐 Déploiement sur Cloudflare Pages

Ce projet est configuré pour être déployé automatiquement sur Cloudflare Pages.

### Configuration
Le fichier `wrangler.toml` contient la configuration :
```toml
name = "galaxy"
compatibility_date = "2023-11-01"
pages_build_output_dir = "."
```

### Déploiement Manuel
```bash
# Déployer vers Cloudflare Pages
npm run deploy
```

### Déploiement Automatique
Le projet se déploie automatiquement à chaque push sur la branche `main` grâce à l'intégration Git de Cloudflare Pages.

## 🎮 Utilisation

1. **Chargement** : L'écran de chargement animé se lance automatiquement
2. **Navigation** : Utilisez les boutons en haut pour naviguer entre les planètes
3. **Interaction** : Cliquez sur une planète pour zoomer et afficher le contenu
4. **Contrôles** : 
   - Rotation de la caméra avec la souris
   - Zoom avec la molette
   - Navigation tactile sur mobile

## 🎨 Personnalisation

### Modifier les Textures
Les textures des planètes se trouvent dans `assets/textures/Planets/`. Remplacez les fichiers `.jpg` par vos propres textures.

### Ajuster les Animations
Les vitesses d'orbite et de rotation sont configurables dans `js/main.js` :
```javascript
const planets = [
    { planet: mercure, rotationSpeed: 0.017, animationSpeed: 0.161, distance: 10 },
    // ...
];
```

### Personnaliser les Couleurs
Le thème de couleur principal (`#41CBF7`) peut être modifié dans les fichiers CSS.

## 📱 Compatibilité

- ✅ Chrome (recommandé)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Navigateurs mobiles (iOS/Android)

## 🔧 Configuration du Formulaire de Contact

Le formulaire utilise EmailJS. Pour le configurer :

1. Créer un compte sur [EmailJS](https://www.emailjs.com/)
2. Modifier les paramètres dans `js/contact.js`
3. Remplacer les clés d'API par les vôtres

## 🚨 Notes de Sécurité

- Les clés d'API EmailJS sont actuellement exposées côté client
- Pour la production, considérez l'utilisation d'un backend pour sécuriser les communications

## 🌟 Améliorations Futures

- [ ] Ajout de nouvelles planètes (Jupiter, Saturne, etc.)
- [ ] Système de particules avancé pour les anneaux
- [ ] Mode VR/AR
- [ ] Optimisation mobile
- [ ] Backend sécurisé pour les emails
- [ ] Système de blog intégré

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

**Fares Kouki**
- Portfolio : [galaxy.fareskouki.com](https://galaxy.fareskouki.com)
- GitHub : [@Faressj](https://github.com/Faressj)
- LinkedIn : [fares-kouki](https://www.linkedin.com/in/fares-kouki)

## 🙏 Remerciements

- **Babylon.js** pour le moteur 3D extraordinaire
- **Cloudflare** pour l'hébergement gratuit et performant
- **Patrick Ryan** pour les textures de particules du soleil
- La communauté open source pour l'inspiration