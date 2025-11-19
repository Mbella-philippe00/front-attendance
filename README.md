# Système de Gestion de Présence

Application web professionnelle de gestion de présence et pointage pour entreprises.

## 🚀 Fonctionnalités

### Pour les Employés
- ✅ Pointage arrivée/sortie en moins de 2 clics
- ⏸️ Gestion des pauses
- 📊 Tableau de bord personnel avec statistiques
- 📅 Consultation des feuilles de temps
- 📝 Demandes d'absence avec justificatifs
- 🔔 Notifications en temps réel

### Pour les Managers
- 👥 Vue d'ensemble de l'équipe
- ✅ Approbation des demandes
- 📆 Gestion des plannings
- 📈 Rapports d'équipe

### Pour les Administrateurs
- 🎯 Dashboard global avec métriques
- 👤 Gestion des employés
- 🏢 Configuration des sites
- 📊 Rapports et analytics avancés
- 🔍 Audit trail complet

## 🎨 Design

Interface professionnelle inspirée de Vercel avec:
- Thème sombre moderne
- Design responsive (mobile, tablette, desktop)
- Accessibilité WCAG 2.1 AA
- Animations fluides
- Typographie Inter

## 🛠️ Stack Technique

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Charts**: Recharts
- **State Management**: React Hooks + Context
- **Data**: Mock JSON (prêt pour API REST)

## 📦 Installation

\`\`\`bash
# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev

# Ouvrir http://localhost:3000
\`\`\`

## 👥 Comptes de Démonstration

### Super Administrateur
- **Email**: admin@company.com
- **Rôle**: Super Admin
- **Accès**: Dashboard admin, tous les modules

### Manager
- **Email**: marie.martin@company.com
- **Rôle**: Manager
- **Accès**: Approbations, planning, rapports

### Employé
- **Email**: jean.dupont@company.com
- **Rôle**: Employé
- **Accès**: Pointage, feuilles de temps, demandes

### RH
- **Email**: claire.petit@company.com
- **Rôle**: RH/Paie
- **Accès**: Gestion employés, sites, rapports

## 📁 Structure du Projet

\`\`\`
├── app/
│   ├── (dashboard)/          # Routes protégées
│   │   ├── dashboard/         # Tableau de bord employé
│   │   ├── admin/             # Dashboard super admin
│   │   ├── punch/             # Interface de pointage
│   │   ├── attendance/        # Présence quotidienne
│   │   ├── timesheets/        # Feuilles de temps
│   │   ├── requests/          # Demandes employé
│   │   ├── approvals/         # Approbations manager
│   │   ├── planning/          # Planification
│   │   ├── employees/         # Gestion employés
│   │   ├── sites/             # Gestion sites
│   │   └── reports/           # Rapports
│   └── login/                 # Page de connexion
├── components/                # Composants réutilisables
├── lib/
│   ├── mocks/                 # Données de test JSON
│   ├── hooks/                 # Custom hooks
│   ├── types.ts               # Types TypeScript
│   └── auth-context.tsx       # Contexte d'authentification
└── public/                    # Assets statiques
\`\`\`

## 🔐 Sécurité

- Authentification par rôle
- Contrôle d'accès basé sur les permissions
- Validation côté client et serveur
- Protection CSRF (prêt pour production)
- Audit trail complet

## 📊 Données Mock

Les données de test sont stockées dans `lib/mocks/`:
- `employees.json` - Liste des employés
- `attendance.json` - Enregistrements de présence
- `absences.json` - Demandes d'absence
- `sites.json` - Configuration des sites

## 🚀 Prochaines Étapes

1. Intégration API backend
2. Base de données (PostgreSQL/Supabase)
3. Authentification OAuth
4. Notifications push
5. Export PDF/Excel
6. Application mobile

## 📝 License

Propriétaire - Tous droits réservés
