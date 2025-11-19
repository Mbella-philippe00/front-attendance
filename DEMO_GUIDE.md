# Guide de Démonstration

## 🎯 Scénarios de Test

### Scénario 1: Employé - Pointage Quotidien

1. **Connexion**
   - Utilisez: `jean.dupont@company.com`
   - Cliquez sur le bouton de connexion rapide

2. **Tableau de bord**
   - Consultez votre profil employé
   - Visualisez vos statistiques de présence
   - Vérifiez vos absences récentes

3. **Pointage**
   - Cliquez sur "Pointer l'arrivée"
   - Prenez une pause avec le bouton "Pause"
   - Reprenez avec "Reprendre"
   - Terminez avec "Pointer la sortie"

4. **Demande d'absence**
   - Cliquez sur "Demander une absence"
   - Remplissez le formulaire
   - Ajoutez un justificatif (certificat médical)
   - Soumettez la demande

### Scénario 2: Manager - Gestion d'Équipe

1. **Connexion**
   - Utilisez: `marie.martin@company.com`

2. **Vue d'ensemble**
   - Consultez la présence quotidienne de l'équipe
   - Visualisez les statistiques en temps réel

3. **Approbations**
   - Accédez à "Approbations"
   - Consultez les demandes en attente
   - Approuvez ou rejetez avec commentaire

4. **Planning**
   - Créez des horaires pour l'équipe
   - Utilisez les modèles d'horaires
   - Assignez les employés

### Scénario 3: Super Admin - Vue Globale

1. **Connexion**
   - Utilisez: `admin@company.com`

2. **Dashboard Administrateur**
   - Accédez à "Dashboard Admin"
   - Consultez les métriques globales:
     - Total employés
     - Présents aujourd'hui
     - Demandes en attente
   - Visualisez les graphiques par département
   - Consultez les métriques hebdomadaires

3. **Gestion des Employés**
   - Accédez à "Employés"
   - Recherchez et filtrez
   - Consultez les détails

4. **Configuration des Sites**
   - Accédez à "Sites"
   - Configurez les IPs autorisées
   - Gérez les réseaux WiFi

5. **Audit**
   - Consultez le journal d'audit
   - Filtrez par action et utilisateur

## 🎨 Points à Mettre en Avant

### Design Professionnel
- Thème sombre moderne
- Interface responsive
- Animations fluides
- Hiérarchie visuelle claire

### Expérience Utilisateur
- Pointage en moins de 2 clics
- Navigation intuitive
- Feedback visuel immédiat
- États de chargement

### Fonctionnalités Avancées
- Graphiques interactifs
- Filtres et recherche
- Upload de fichiers
- Gestion des rôles

### Architecture Technique
- Code TypeScript typé
- Composants réutilisables
- Données mock structurées
- Prêt pour API backend

## 📱 Test Responsive

1. **Desktop** (1920x1080)
   - Navigation latérale complète
   - Grilles multi-colonnes
   - Graphiques larges

2. **Tablette** (768x1024)
   - Navigation adaptée
   - Grilles 2 colonnes
   - Touch-friendly

3. **Mobile** (375x667)
   - Menu hamburger
   - Grilles 1 colonne
   - Boutons optimisés

## 🔍 Détails Techniques à Montrer

- **Types TypeScript**: Ouvrez `lib/types.ts`
- **Mocks JSON**: Consultez `lib/mocks/*.json`
- **Composants**: Explorez `components/`
- **Hooks personnalisés**: `lib/hooks/use-attendance.ts`
- **Context API**: `lib/auth-context.tsx`

## ✅ Checklist de Démonstration

- [ ] Connexion avec différents rôles
- [ ] Pointage complet (arrivée → pause → sortie)
- [ ] Demande d'absence avec justificatif
- [ ] Approbation manager
- [ ] Dashboard admin avec métriques
- [ ] Navigation responsive
- [ ] Graphiques interactifs
- [ ] Recherche et filtres
