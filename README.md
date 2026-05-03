# ecommerce-alu

Plateforme e-commerce moderne avec déploiement automatisé via GitHub Actions.

## 📋 Structure du projet

```
ecommerce-alu/
├── backend/                 # API backend
├── frontend/               # Application frontend
├── docker/                 # Configuration Docker
├── .github/workflows/      # GitHub Actions CI/CD
├── docs/                   # Documentation
└── README.md
```

## 🚀 Déploiement

Ce projet utilise **GitHub Actions** pour l'automatisation du déploiement :

- **Build automatique** à chaque push
- **Tests automatisés**
- **Déploiement en staging/production**
- **Notifications de statut**

Voir `.github/workflows/` pour plus de détails.

## 🔧 Configuration

1. Cloner le repository
2. Configurer les secrets GitHub (voir `docs/DEPLOYMENT.md`)
3. Pousser du code sur la branche `main`
4. Les workflows se déclenchent automatiquement

## 📚 Documentation

- [Déploiement](./docs/DEPLOYMENT.md)
- [Configuration](./docs/CONFIG.md)
- [Architecture](./docs/ARCHITECTURE.md)

---

**Dernière mise à jour**: 2026-05-03
