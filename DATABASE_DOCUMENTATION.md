# Documentation de la Base de Données - Système de Gestion de Présence

## Vue d'ensemble

Cette base de données PostgreSQL gère un système complet de gestion de présence avec pointage, absences, corrections, planification et audit.

## Architecture

### Tables Principales

#### 1. **users** - Utilisateurs/Employés
Stocke tous les utilisateurs du système avec leurs rôles et informations.

**Colonnes clés:**
- `role`: super_admin, hr_payroll, manager, employee, auditor
- `manager_id`: Référence hiérarchique au manager
- `site_id`: Site d'affectation
- `matricule`: Identifiant unique employé

**Relations:**
- Référence `sites` (site d'affectation)
- Auto-référence pour hiérarchie manager/employé
- Référencé par `attendance_records`, `absence_requests`, `correction_requests`

#### 2. **sites** - Sites/Bureaux
Emplacements physiques avec configuration réseau pour anti-fraude.

**Colonnes clés:**
- `allowed_ips`: Array d'IPs autorisées
- `allowed_ssids`: Array de réseaux WiFi autorisés
- `timezone`: Fuseau horaire du site

#### 3. **attendance_records** - Enregistrements de Présence
Pointages quotidiens des employés.

**Colonnes clés:**
- `clock_in/clock_out`: Horodatages de pointage
- `status`: present, absent, late, in_progress, on_break
- `total_hours`: Heures travaillées calculées
- `device_id`: Appareil utilisé (anti-fraude)

**Contrainte:** Un seul enregistrement par employé par jour (UNIQUE)

#### 4. **breaks** - Pauses
Pauses prises pendant la journée de travail.

**Relations:**
- Référence `attendance_records` (CASCADE DELETE)

#### 5. **absence_requests** - Demandes d'Absence
Workflow de demande d'absence avec approbation.

**Colonnes clés:**
- `type`: sick_leave, vacation, personal, unpaid, other
- `status`: pending, approved, rejected, cancelled
- `approved_by`: Manager ayant approuvé

**Contrainte:** end_date >= start_date

#### 6. **absence_justifications** - Justificatifs
Fichiers joints aux demandes d'absence.

**Relations:**
- Référence `absence_requests` (CASCADE DELETE)

#### 7. **correction_requests** - Demandes de Correction
Corrections de pointage avec workflow d'approbation.

**Colonnes clés:**
- `requested_clock_in/out`: Horaires corrigés demandés
- `status`: pending, approved, rejected
- `reviewed_by`: Manager ayant traité la demande

#### 8. **devices** - Appareils Enregistrés
Système anti-fraude par empreinte d'appareil.

**Colonnes clés:**
- `device_fingerprint`: Empreinte unique de l'appareil
- `is_trusted`: Appareil de confiance
- `last_used_at`: Dernière utilisation

#### 9. **work_schedules** - Horaires de Travail
Planning hebdomadaire par employé.

**Colonnes clés:**
- `day_of_week`: 0-6 (Dimanche-Samedi)
- `start_time/end_time`: Horaires de travail
- `effective_from/until`: Période de validité

#### 10. **shift_templates** - Modèles d'Horaires
Templates réutilisables pour les horaires.

#### 11. **notifications** - Notifications
Système de notifications pour les utilisateurs.

**Colonnes clés:**
- `type`: Type de notification
- `priority`: low, normal, high, urgent
- `is_read`: Statut de lecture

**Index optimisé:** Index partiel sur (user_id, is_read) pour les non-lues

#### 12. **audit_logs** - Journal d'Audit
Traçabilité complète des actions système.

**Colonnes clés:**
- `action`: Type d'action effectuée
- `entity_type/entity_id`: Entité concernée
- `details`: JSON avec détails supplémentaires

**Index:** GIN sur colonne JSONB pour recherche rapide

#### 13. **system_settings** - Paramètres Système
Configuration système key-value.

## Vues Matérialisées

### v_daily_attendance
Vue en temps réel de la présence du jour avec informations employé.

### v_monthly_stats
Statistiques mensuelles agrégées par employé (jours présents, heures totales, retards).

### v_pending_requests
Union des demandes d'absence et corrections en attente.

## Triggers

### update_updated_at_column()
Trigger automatique sur toutes les tables avec `updated_at` pour mise à jour automatique.

## Index de Performance

### Index Critiques
- `idx_attendance_employee_date`: Recherche rapide des pointages
- `idx_notifications_user_unread`: Notifications non lues (index partiel)
- `idx_audit_details`: Recherche dans les détails JSON (GIN)
- `idx_users_role`: Filtrage par rôle

### Stratégie d'Indexation
- Index composites pour requêtes fréquentes
- Index partiels pour sous-ensembles (ex: is_active = true)
- Index GIN pour colonnes JSONB et arrays

## Sécurité

### Contraintes d'Intégrité
- Foreign keys avec CASCADE/SET NULL appropriés
- CHECK constraints sur énumérations
- UNIQUE constraints sur identifiants métier

### Anti-Fraude
- Table `devices` pour empreinte d'appareil
- Colonnes `ip_address` dans attendance_records
- Arrays `allowed_ips/ssids` dans sites

## Migrations

### Scripts Disponibles
1. `001_create_schema.sql`: Création complète du schéma
2. `002_seed_data.sql`: Données de test

### Ordre d'Exécution
\`\`\`bash
psql -U username -d database < scripts/001_create_schema.sql
psql -U username -d database < scripts/002_seed_data.sql
\`\`\`

## Requêtes Courantes

### Présence du jour
\`\`\`sql
SELECT * FROM v_daily_attendance;
\`\`\`

### Statistiques employé
\`\`\`sql
SELECT * FROM v_monthly_stats 
WHERE employee_id = 'xxx' 
AND month = DATE_TRUNC('month', CURRENT_DATE);
\`\`\`

### Demandes en attente
\`\`\`sql
SELECT * FROM v_pending_requests;
\`\`\`

### Audit d'un employé
\`\`\`sql
SELECT * FROM audit_logs 
WHERE user_id = 'xxx' 
ORDER BY created_at DESC 
LIMIT 50;
\`\`\`

## Maintenance

### Vacuum Régulier
\`\`\`sql
VACUUM ANALYZE attendance_records;
VACUUM ANALYZE audit_logs;
\`\`\`

### Archivage
Considérer l'archivage des données > 2 ans dans tables séparées.

## Performance

### Métriques Cibles
- Requêtes de pointage: < 50ms
- Dashboard: < 200ms
- Rapports mensuels: < 1s

### Optimisations
- Index couvrants pour requêtes fréquentes
- Partitionnement par date pour audit_logs (si volume élevé)
- Connexion pooling recommandé

## Évolutions Futures

### Fonctionnalités Planifiées
- Géolocalisation des pointages
- Reconnaissance faciale (table `face_embeddings`)
- Intégration badgeuse physique
- Export paie automatisé

---

**Version:** 1.0  
**Dernière mise à jour:** Mars 2025  
**Compatibilité:** PostgreSQL 12+
