# Guide du Développeur - Système de Gestion de Présence

## Introduction

Ce guide est destiné aux développeurs qui souhaitent comprendre, maintenir ou étendre le système de gestion de présence.

---

## Architecture technique

### Stack technologique

**Frontend:**
- **Next.js 15**: Framework React avec App Router
- **React 19**: Bibliothèque UI avec Server Components
- **TypeScript**: Typage statique
- **Tailwind CSS v4**: Framework CSS utility-first
- **shadcn/ui**: Composants UI réutilisables
- **Recharts**: Bibliothèque de graphiques
- **SWR**: Cache et synchronisation des données
- **date-fns**: Manipulation des dates

**Backend:**
- **Next.js API Routes**: Endpoints REST
- **Server Actions**: Actions serveur React
- **PostgreSQL**: Base de données relationnelle
- **Zod**: Validation de schémas

### Principes de conception

1. **Separation of Concerns**: Séparation claire entre UI, logique métier et données
2. **Component-Based**: Architecture basée sur des composants réutilisables
3. **Type Safety**: Utilisation intensive de TypeScript
4. **Server-First**: Privilégier les Server Components quand possible
5. **Progressive Enhancement**: Fonctionnalités de base sans JavaScript

---

## Structure du code

### Organisation des fichiers

\`\`\`
app/
├── (dashboard)/              # Routes protégées avec layout partagé
│   ├── layout.tsx           # Layout avec sidebar et header
│   └── [module]/            # Chaque module dans son dossier
│       ├── page.tsx         # Page principale
│       └── loading.tsx      # État de chargement
├── login/                   # Authentification
├── layout.tsx               # Layout racine
└── globals.css              # Styles globaux + design tokens

components/
├── ui/                      # Composants shadcn/ui de base
│   ├── button.tsx
│   ├── dialog.tsx
│   └── ...
├── [feature]-card.tsx       # Composants de carte
├── [feature]-dialog.tsx     # Composants de dialogue
├── [feature]-table.tsx      # Composants de tableau
├── app-sidebar.tsx          # Navigation
└── app-header.tsx           # En-tête

lib/
├── types.ts                 # Types TypeScript globaux
├── auth-context.tsx         # Contexte d'authentification
├── hooks/                   # Hooks personnalisés
│   └── use-attendance.ts
└── mocks/                   # Données de test
    ├── employees.json
    ├── attendance.json
    └── index.ts

scripts/
└── *.sql                    # Scripts de base de données
\`\`\`

### Conventions de nommage

**Fichiers:**
- Composants: `kebab-case.tsx` (ex: `punch-clock-card.tsx`)
- Pages: `page.tsx`
- Layouts: `layout.tsx`
- Types: `types.ts`

**Variables et fonctions:**
- camelCase pour les variables et fonctions
- PascalCase pour les composants et types
- UPPER_CASE pour les constantes

**Composants:**
\`\`\`typescript
// ✅ Bon
export function PunchClockCard() { }

// ❌ Mauvais
export function punchClockCard() { }
export const PunchClockCard = () => { }
\`\`\`

---

## Patterns et bonnes pratiques

### 1. Composants React

**Structure d'un composant:**

\`\`\`typescript
"use client" // Si nécessaire

import { useState } from "react"
import { Button } from "@/components/ui/button"
import type { User } from "@/lib/types"

interface MyComponentProps {
  user: User
  onAction?: (id: string) => void
}

export function MyComponent({ user, onAction }: MyComponentProps) {
  const [state, setState] = useState(false)

  const handleClick = () => {
    console.log("[v0] Action triggered")
    onAction?.(user.id)
  }

  return (
    <div className="space-y-4">
      <h2 className="text-xl font-semibold">{user.firstName}</h2>
      <Button onClick={handleClick}>Action</Button>
    </div>
  )
}
\`\`\`

**Bonnes pratiques:**
- Toujours typer les props avec une interface
- Utiliser `"use client"` uniquement si nécessaire
- Préférer les Server Components par défaut
- Extraire la logique complexe dans des hooks
- Utiliser des callbacks optionnels avec `?`

### 2. Gestion de l'état

**État local:**
\`\`\`typescript
const [isOpen, setIsOpen] = useState(false)
\`\`\`

**État global (Context):**
\`\`\`typescript
const { user, login, logout } = useAuth()
\`\`\`

**État serveur (SWR):**
\`\`\`typescript
const { data, error, mutate } = useSWR('/api/attendance', fetcher)
\`\`\`

### 3. Formulaires

**Pattern de formulaire contrôlé:**

\`\`\`typescript
const [formData, setFormData] = useState({
  firstName: "",
  lastName: "",
  email: ""
})

const handleSubmit = (e: React.FormEvent) => {
  e.preventDefault()
  // Validation
  // Soumission
}

return (
  <form onSubmit={handleSubmit}>
    <Input
      value={formData.firstName}
      onChange={(e) => setFormData({ ...formData, firstName: e.target.value })}
    />
  </form>
)
\`\`\`

### 4. Dialogues et modales

**Pattern de dialogue:**

\`\`\`typescript
const [open, setOpen] = useState(false)

return (
  <Dialog open={open} onOpenChange={setOpen}>
    <DialogTrigger asChild>
      <Button>Ouvrir</Button>
    </DialogTrigger>
    <DialogContent>
      {/* Contenu */}
    </DialogContent>
  </Dialog>
)
\`\`\`

### 5. Tableaux de données

**Pattern de tableau avec recherche:**

\`\`\`typescript
const [searchQuery, setSearchQuery] = useState("")

const filteredData = data.filter(item =>
  item.name.toLowerCase().includes(searchQuery.toLowerCase())
)

return (
  <>
    <Input
      value={searchQuery}
      onChange={(e) => setSearchQuery(e.target.value)}
      placeholder="Rechercher..."
    />
    <Table>
      {filteredData.map(item => (
        <TableRow key={item.id}>
          {/* Cellules */}
        </TableRow>
      ))}
    </Table>
  </>
)
\`\`\`

---

## Styling avec Tailwind

### Design tokens

Les couleurs et variables sont définies dans `globals.css`:

\`\`\`css
@theme inline {
  --color-background: #0a0a0a;
  --color-foreground: #fafafa;
  --color-primary: #3b82f6;
  /* ... */
}
\`\`\`

### Classes utilitaires courantes

\`\`\`typescript
// Layout
<div className="flex items-center justify-between gap-4">
<div className="grid grid-cols-2 gap-4">

// Spacing
<div className="p-6 space-y-4">
<div className="mt-4 mb-2">

// Typography
<h1 className="text-2xl font-semibold text-foreground">
<p className="text-sm text-muted-foreground">

// Colors
<div className="bg-background text-foreground">
<div className="bg-primary text-primary-foreground">

// Borders
<div className="border border-border rounded-lg">

// Responsive
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
\`\`\`

### Composants shadcn/ui

Tous les composants UI de base sont dans `components/ui/`:

\`\`\`typescript
import { Button } from "@/components/ui/button"
import { Dialog, DialogContent, DialogHeader } from "@/components/ui/dialog"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"
import { Select, SelectContent, SelectItem } from "@/components/ui/select"
import { Table, TableBody, TableCell, TableHead } from "@/components/ui/table"
\`\`\`

---

## Gestion des données

### Types TypeScript

Tous les types sont définis dans `lib/types.ts`:

\`\`\`typescript
export interface User {
  id: string
  email: string
  firstName: string
  lastName: string
  role: "super_admin" | "hr_payroll" | "manager" | "employee" | "auditor"
  // ...
}

export interface AttendanceRecord {
  id: string
  userId: string
  date: string
  clockIn?: string
  clockOut?: string
  // ...
}
\`\`\`

### Données mock

Les données de test sont dans `lib/mocks/`:

\`\`\`typescript
// lib/mocks/index.ts
import employeesData from "./employees.json"
import attendanceData from "./attendance.json"

export const mockEmployees: User[] = employeesData
export const mockAttendance: AttendanceRecord[] = attendanceData
\`\`\`

**Utilisation:**

\`\`\`typescript
import { mockEmployees } from "@/lib/mocks"

export default function Page() {
  return <EmployeeTable employees={mockEmployees} />
}
\`\`\`

### Intégration avec la base de données

**Exemple de requête:**

\`\`\`typescript
// app/api/attendance/route.ts
import { sql } from "@vercel/postgres"

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const userId = searchParams.get("userId")
  
  const { rows } = await sql`
    SELECT * FROM attendance_records
    WHERE user_id = ${userId}
    ORDER BY date DESC
    LIMIT 10
  `
  
  return Response.json(rows)
}
\`\`\`

---

## Authentification

### Contexte d'authentification

\`\`\`typescript
// lib/auth-context.tsx
export function AuthProvider({ children }) {
  const [user, setUser] = useState<User | null>(null)
  
  const login = async (email: string, password: string) => {
    // Logique de connexion
  }
  
  const logout = () => {
    setUser(null)
  }
  
  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  )
}

// Utilisation
const { user, login, logout } = useAuth()
\`\`\`

### Protection des routes

\`\`\`typescript
// app/(dashboard)/layout.tsx
export default function DashboardLayout({ children }) {
  const { user } = useAuth()
  
  if (!user) {
    redirect("/login")
  }
  
  return <>{children}</>
}
\`\`\`

---

## Tests et debugging

### Console logs

Utiliser le préfixe `[v0]` pour les logs de debug:

\`\`\`typescript
console.log("[v0] User logged in:", user)
console.log("[v0] Form submitted:", formData)
\`\`\`

### Validation des données

Utiliser Zod pour la validation:

\`\`\`typescript
import { z } from "zod"

const userSchema = z.object({
  email: z.string().email(),
  firstName: z.string().min(2),
  lastName: z.string().min(2)
})

const result = userSchema.safeParse(data)
if (!result.success) {
  console.error(result.error)
}
\`\`\`

---

## Déploiement

### Variables d'environnement

\`\`\`env
# .env.local
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"
\`\`\`

### Build de production

\`\`\`bash
npm run build
npm start
\`\`\`

### Déploiement Vercel

\`\`\`bash
vercel deploy --prod
\`\`\`

---

## Contribution

### Workflow Git

\`\`\`bash
# Créer une branche
git checkout -b feature/nouvelle-fonctionnalite

# Faire des commits
git add .
git commit -m "feat: ajout de la fonctionnalité X"

# Pousser et créer une PR
git push origin feature/nouvelle-fonctionnalite
\`\`\`

### Convention de commits

- `feat:` Nouvelle fonctionnalité
- `fix:` Correction de bug
- `docs:` Documentation
- `style:` Formatage
- `refactor:` Refactoring
- `test:` Tests
- `chore:` Maintenance

---

## Ressources

### Documentation officielle

- [Next.js](https://nextjs.org/docs)
- [React](https://react.dev)
- [TypeScript](https://www.typescriptlang.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui](https://ui.shadcn.com)

### Outils utiles

- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Tailwind Play](https://play.tailwindcss.com)
- [Recharts Examples](https://recharts.org/en-US/examples)

---

**Bon développement ! 🚀**
