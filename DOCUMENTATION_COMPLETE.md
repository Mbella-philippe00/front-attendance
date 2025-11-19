# Documentation Complète - Système de Gestion de Présence

## Table des Matières

1. [Vue d'ensemble](#vue-densemble)
2. [Architecture du système](#architecture-du-système)
3. [Guide d'installation](#guide-dinstallation)
4. [Structure de la base de données](#structure-de-la-base-de-données)
5. [Modules fonctionnels](#modules-fonctionnels)
6. [Guide utilisateur](#guide-utilisateur)
7. [API et intégrations](#api-et-intégrations)
8. [Sécurité et conformité](#sécurité-et-conformité)
9. [Maintenance et support](#maintenance-et-support)

---

## Vue d'ensemble

### Description du projet

Le **Système de Gestion de Présence** est une application web complète conçue pour gérer les pointages, les absences, les plannings et les approbations des employés d'une entreprise. Le système offre une interface moderne et intuitive avec des fonctionnalités avancées de sécurité et de traçabilité.

### Objectifs principaux

- ✅ Simplifier le pointage quotidien (< 2 clics)
- ✅ Automatiser la gestion des absences et corrections
- ✅ Faciliter la planification des horaires
- ✅ Fournir des rapports détaillés et exports
- ✅ Assurer la sécurité et la conformité RGPD
- ✅ Offrir une traçabilité complète des actions

### Technologies utilisées

**Frontend:**
- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui components
- Recharts pour les graphiques

**Backend:**
- Next.js API Routes
- Server Actions
- PostgreSQL (base de données)

**Outils:**
- SWR pour le cache client
- Zod pour la validation
- date-fns pour les dates

---

## Architecture du système

### Structure du projet

\`\`\`
presence-app/
├── app/                          # Pages Next.js (App Router)
│   ├── (dashboard)/             # Routes protégées
│   │   ├── dashboard/           # Tableau de bord
│   │   ├── punch/               # Interface de pointage
│   │   ├── timesheets/          # Feuilles de temps
│   │   ├── attendance/          # Présence quotidienne
│   │   ├── requests/            # Demandes employé
│   │   ├── approvals/           # Approbations manager
│   │   ├── planning/            # Planification
│   │   ├── employees/           # Gestion employés
│   │   ├── sites/               # Gestion sites
│   │   ├── reports/             # Rapports
│   │   ├── notifications/       # Notifications
│   │   ├── admin/               # Administration
│   │   └── help/                # Aide
│   ├── login/                   # Page de connexion
│   ├── layout.tsx               # Layout racine
│   └── globals.css              # Styles globaux
├── components/                   # Composants React
│   ├── ui/                      # Composants shadcn/ui
│   ├── app-sidebar.tsx          # Navigation latérale
│   ├── app-header.tsx           # En-tête
│   ├── punch-clock-card.tsx     # Carte de pointage
│   ├── *-dialog.tsx             # Dialogues modaux
│   └── *-table.tsx              # Tableaux de données
├── lib/                         # Utilitaires et logique
│   ├── types.ts                 # Types TypeScript
│   ├── auth-context.tsx         # Contexte d'authentification
│   ├── hooks/                   # Hooks personnalisés
│   └── mocks/                   # Données de test JSON
│       ├── employees.json
│       ├── attendance.json
│       ├── absences.json
│       ├── sites.json
│       └── index.ts
├── scripts/                     # Scripts SQL
│   ├── 001_create_schema_v3.sql
│   └── 002_seed_data.sql
└── public/                      # Assets statiques
\`\`\`

### Flux de données

\`\`\`
┌─────────────┐
│   Client    │
│  (Browser)  │
└──────┬──────┘
       │
       ↓
┌─────────────────────┐
│   Next.js Frontend  │
│  - React Components │
│  - Client State     │
│  - SWR Cache        │
└──────┬──────────────┘
       │
       ↓
┌─────────────────────┐
│   API Routes /      │
│   Server Actions    │
│  - Validation       │
│  - Business Logic   │
└──────┬──────────────┘
       │
       ↓
┌─────────────────────┐
│   PostgreSQL DB     │
│  - 20+ Tables       │
│  - Triggers         │
│  - Views            │
└─────────────────────┘
\`\`\`

---

## Guide d'installation

### Prérequis

- Node.js 18+ 
- PostgreSQL 14+
- npm ou yarn

### Installation locale

\`\`\`bash
# 1. Cloner le projet
git clone <repository-url>
cd presence-app

# 2. Installer les dépendances
npm install

# 3. Configurer les variables d'environnement
cp .env.example .env.local

# Éditer .env.local avec vos configurations:
DATABASE_URL="postgresql://user:password@localhost:5432/presence_db"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# 4. Créer la base de données
createdb presence_db

# 5. Exécuter les migrations
psql -d presence_db -f scripts/001_create_schema_v3.sql
psql -d presence_db -f scripts/002_seed_data.sql

# 6. Lancer le serveur de développement
npm run dev
\`\`\`

### Déploiement en production

\`\`\`bash
# 1. Build de production
npm run build

# 2. Démarrer le serveur
npm start

# Ou déployer sur Vercel
vercel deploy --prod
\`\`\`

---

## Structure de la base de données

### Tables principales

#### 1. **users** - Utilisateurs
Stocke tous les utilisateurs du système avec leurs rôles et informations.

**Colonnes clés:**
- `id`: Identifiant unique
- `email`: Email (unique)
- `role`: super_admin | hr_payroll | manager | employee | auditor
- `site_id`: Site d'affectation
- `manager_id`: Manager direct

#### 2. **attendance_records** - Enregistrements de présence
Enregistre tous les pointages quotidiens.

**Colonnes clés:**
- `user_id`: Employé concerné
- `date`: Date du pointage
- `clock_in`: Heure d'arrivée
- `clock_out`: Heure de départ
- `break_start/break_end`: Pauses
- `total_hours`: Heures calculées automatiquement
- `status`: present | absent | late | on_break | clocked_out

#### 3. **absences** - Demandes d'absence
Gère les demandes d'absence avec workflow d'approbation.

**Colonnes clés:**
- `type`: sick_leave | vacation | personal | unpaid | other
- `start_date/end_date`: Période d'absence
- `status`: pending | approved | rejected | cancelled
- `approved_by`: Manager ayant approuvé

#### 4. **correction_requests** - Demandes de correction
Permet aux employés de demander des corrections de pointage.

**Colonnes clés:**
- `request_type`: clock_in | clock_out | break | full_day
- `current_*`: Valeurs actuelles
- `requested_*`: Valeurs demandées
- `status`: pending | approved | rejected

#### 5. **schedules** - Plannings
Plannings assignés aux employés.

**Colonnes clés:**
- `user_id`: Employé concerné
- `date`: Date du planning
- `start_time/end_time`: Horaires
- `shift_template_id`: Modèle d'horaire utilisé

#### 6. **notifications** - Notifications
Système de notifications en temps réel.

**Colonnes clés:**
- `type`: absence_request | correction_request | approval | reminder | alert
- `priority`: low | normal | high | urgent
- `is_read`: Statut de lecture

### Relations entre tables

\`\`\`
users (1) ──→ (N) attendance_records
users (1) ──→ (N) absences
users (1) ──→ (N) correction_requests
users (1) ──→ (N) schedules
users (1) ──→ (N) notifications

sites (1) ──→ (N) users
sites (1) ──→ (N) attendance_records
sites (1) ──→ (N) site_allowed_ips
sites (1) ──→ (N) site_allowed_ssids

shift_templates (1) ──→ (N) schedules
\`\`\`

### Triggers automatiques

1. **update_updated_at**: Met à jour automatiquement le champ `updated_at`
2. **calculate_total_hours**: Calcule les heures travaillées automatiquement
3. **notify_on_request**: Crée une notification lors d'une nouvelle demande

### Vues matérialisées

1. **employee_attendance_stats**: Statistiques de présence par employé
2. **department_stats**: Statistiques par département
3. **pending_approvals**: Vue consolidée des demandes en attente

---

## Modules fonctionnels

### 1. Authentification et sécurité

**Fonctionnalités:**
- Connexion par email/mot de passe
- Gestion des sessions
- Contrôle d'accès basé sur les rôles (RBAC)
- Enregistrement des appareils (anti-fraude)
- Validation IP et SSID

**Rôles disponibles:**
- **Super Admin**: Accès complet au système
- **RH/Paie**: Gestion des employés et rapports
- **Manager**: Approbations et gestion d'équipe
- **Employé**: Pointage et demandes personnelles
- **Auditeur**: Consultation en lecture seule

### 2. Pointage (Punch Clock)

**Fonctionnalités:**
- Pointage arrivée/départ en 1 clic
- Gestion des pauses
- Affichage du temps en cours
- Historique du jour
- Validation de localisation (IP/SSID)

**Composants:**
- `PunchClockCard`: Interface de pointage
- `TodaySummaryCard`: Résumé du jour
- `RecentActivityCard`: Activité récente

### 3. Feuilles de temps (Timesheets)

**Fonctionnalités:**
- Vue calendrier mensuelle
- Détail des heures par jour
- Demande de correction avec justificatifs
- Statistiques mensuelles
- Export PDF/Excel

**Composants:**
- `TimesheetCalendar`: Calendrier interactif
- `TimesheetSummary`: Résumé mensuel
- `TimesheetCorrectionDialog`: Formulaire de correction

### 4. Gestion des absences

**Fonctionnalités:**
- Demande d'absence avec justificatifs
- Types d'absence multiples
- Workflow d'approbation
- Historique des absences
- Calcul automatique des jours

**Composants:**
- `AbsenceRequestDialog`: Formulaire de demande
- `MyAbsencesCard`: Mes absences

### 5. Approbations (Managers)

**Fonctionnalités:**
- Vue consolidée des demandes
- Filtres par type et statut
- Approbation/rejet avec commentaires
- Visualisation des justificatifs
- Notifications automatiques

**Composants:**
- `ApprovalCard`: Carte de demande
- `ApprovalDetailDialog`: Détails et actions

### 6. Planification

**Fonctionnalités:**
- Calendrier hebdomadaire d'équipe
- Création de plannings
- Modèles d'horaires réutilisables
- Assignation par employé
- Publication des plannings

**Composants:**
- `ScheduleCalendar`: Calendrier de planning
- `CreateScheduleDialog`: Création de planning
- `ShiftTemplateCard`: Modèles d'horaires

### 7. Gestion des employés

**Fonctionnalités:**
- Liste complète des employés
- Ajout/modification/suppression
- Recherche et filtres
- Assignation de site et manager
- Gestion des rôles

**Composants:**
- `EmployeeTable`: Tableau des employés
- `AddEmployeeDialog`: Ajout d'employé
- `EditEmployeeDialog`: Modification
- `DeleteEmployeeDialog`: Suppression

### 8. Rapports et analytics

**Fonctionnalités:**
- Rapports de présence
- Statistiques par département
- Graphiques de tendance
- Export PDF/Excel/CSV
- Filtres avancés

**Composants:**
- `AttendanceChart`: Graphiques de présence
- `DepartmentStats`: Stats par département
- `ExportReportDialog`: Export de rapports

### 9. Notifications

**Fonctionnalités:**
- Notifications en temps réel
- Filtres par type et statut
- Marquage lu/non lu
- Préférences personnalisables
- Liens directs vers les actions

**Composants:**
- `NotificationPreferencesDialog`: Préférences

### 10. Administration

**Fonctionnalités:**
- Dashboard super admin global
- Gestion des sites
- Configuration des règles
- Logs d'audit
- Statistiques système

**Composants:**
- `SuperAdminDashboard`: Dashboard global
- `SiteCard`: Gestion des sites
- `AuditLogTable`: Logs d'audit

---

## Guide utilisateur

### Connexion

1. Accéder à la page de connexion
2. Utiliser un des comptes de test:
   - **Super Admin**: admin@company.com / admin123
   - **Manager**: manager@company.com / manager123
   - **Employé**: employee@company.com / employee123

### Pointage quotidien (Employé)

1. Se connecter au système
2. Cliquer sur "Pointer l'arrivée" sur le dashboard
3. Le système enregistre automatiquement l'heure et la localisation
4. Pour la pause: cliquer sur "Commencer la pause"
5. Pour le départ: cliquer sur "Pointer le départ"

### Demande d'absence (Employé)

1. Aller dans "Tableau de bord"
2. Cliquer sur "Demander une absence"
3. Remplir le formulaire:
   - Type d'absence
   - Dates de début et fin
   - Raison
   - Joindre un justificatif (optionnel)
4. Soumettre la demande
5. Suivre le statut dans "Mes demandes"

### Correction de pointage (Employé)

1. Aller dans "Feuilles de temps"
2. Sélectionner le jour à corriger
3. Cliquer sur "Demander une correction"
4. Indiquer les heures correctes
5. Expliquer la raison
6. Joindre un justificatif
7. Soumettre la demande

### Approbation de demandes (Manager)

1. Aller dans "Approbations"
2. Voir toutes les demandes en attente
3. Cliquer sur une demande pour voir les détails
4. Consulter les justificatifs si fournis
5. Approuver ou rejeter avec un commentaire
6. L'employé reçoit une notification automatique

### Création de planning (Manager)

1. Aller dans "Planning"
2. Cliquer sur "Créer un planning"
3. Sélectionner l'employé
4. Choisir les jours de la semaine
5. Définir les horaires
6. Sauvegarder le planning

### Génération de rapports (RH/Admin)

1. Aller dans "Rapports"
2. Sélectionner le type de rapport
3. Choisir la période
4. Appliquer les filtres (département, site, etc.)
5. Cliquer sur "Exporter"
6. Choisir le format (PDF, Excel, CSV)
7. Télécharger le fichier généré

---

## API et intégrations

### Structure des API Routes

\`\`\`typescript
// Exemple: /app/api/attendance/route.ts
export async function POST(request: Request) {
  const data = await request.json()
  // Validation
  // Logique métier
  // Retour de la réponse
  return Response.json({ success: true })
}
\`\`\`

### Server Actions

\`\`\`typescript
// Exemple: actions/attendance.ts
'use server'

export async function clockIn(userId: string) {
  // Logique de pointage
  // Enregistrement en base
  // Retour du résultat
}
\`\`\`

### Endpoints principaux

- `POST /api/auth/login` - Connexion
- `POST /api/attendance/clock-in` - Pointer l'arrivée
- `POST /api/attendance/clock-out` - Pointer le départ
- `POST /api/absences` - Créer une demande d'absence
- `POST /api/corrections` - Créer une demande de correction
- `PUT /api/approvals/:id` - Approuver/rejeter une demande
- `POST /api/schedules` - Créer un planning
- `GET /api/reports` - Générer un rapport

---

## Sécurité et conformité

### Mesures de sécurité

1. **Authentification**
   - Mots de passe hashés (bcrypt)
   - Sessions sécurisées avec tokens
   - Expiration automatique des sessions

2. **Autorisation**
   - Contrôle d'accès basé sur les rôles (RBAC)
   - Validation des permissions à chaque requête
   - Isolation des données par utilisateur

3. **Anti-fraude**
   - Validation IP et SSID
   - Enregistrement des appareils
   - Détection des anomalies
   - Logs d'audit complets

4. **Protection des données**
   - Chiffrement des données sensibles
   - Validation des entrées (Zod)
   - Protection CSRF
   - Headers de sécurité HTTP

### Conformité RGPD

- ✅ Consentement explicite
- ✅ Droit d'accès aux données
- ✅ Droit de rectification
- ✅ Droit à l'effacement
- ✅ Portabilité des données
- ✅ Logs d'audit complets
- ✅ Durée de conservation définie

### Audit et traçabilité

Toutes les actions sont enregistrées dans `audit_logs`:
- Qui a fait l'action
- Quand
- Quelle action
- Sur quelle entité
- Anciennes et nouvelles valeurs
- IP et user agent

---

## Maintenance et support

### Sauvegarde de la base de données

\`\`\`bash
# Sauvegarde complète
pg_dump -U postgres presence_db > backup_$(date +%Y%m%d).sql

# Restauration
psql -U postgres presence_db < backup_20250107.sql
\`\`\`

### Rafraîchissement des vues matérialisées

\`\`\`sql
-- Rafraîchir toutes les vues
REFRESH MATERIALIZED VIEW employee_attendance_stats;
REFRESH MATERIALIZED VIEW department_stats;
REFRESH MATERIALIZED VIEW pending_approvals;

-- Automatiser avec un cron job
-- Tous les jours à 2h du matin
0 2 * * * psql -d presence_db -c "REFRESH MATERIALIZED VIEW employee_attendance_stats;"
\`\`\`

### Monitoring

**Métriques à surveiller:**
- Temps de réponse des API
- Taux d'erreur
- Nombre de connexions actives
- Utilisation de la base de données
- Espace disque

**Outils recommandés:**
- Vercel Analytics
- Sentry pour les erreurs
- PostgreSQL logs
- Uptime monitoring

### Support utilisateur

**Canaux de support:**
- Documentation en ligne (page /help)
- Email: support@company.com
- Tickets internes
- Formation des utilisateurs

**FAQ:**
1. Comment réinitialiser mon mot de passe ?
2. Que faire si j'ai oublié de pointer ?
3. Comment demander une correction ?
4. Qui peut approuver mes demandes ?
5. Comment exporter mes données ?

---

## Annexes

### Glossaire

- **Pointage**: Action d'enregistrer son arrivée ou départ
- **Feuille de temps**: Récapitulatif des heures travaillées
- **Correction**: Demande de modification d'un pointage
- **Planning**: Horaires assignés à un employé
- **Shift**: Période de travail définie

### Contacts

- **Équipe technique**: dev@company.com
- **Support utilisateur**: support@company.com
- **Administrateur système**: admin@company.com

### Changelog

**Version 3.0 (2025-01-07)**
- ✅ Système complet de gestion de présence
- ✅ Module d'approbations fonctionnel
- ✅ Gestion des employés avec CRUD complet
- ✅ Export de rapports PDF/Excel/CSV
- ✅ Système de notifications avancé
- ✅ Dashboard super admin optimisé
- ✅ Base de données complète (20+ tables)
- ✅ Documentation complète

---

**© 2025 - Système de Gestion de Présence - Tous droits réservés**
