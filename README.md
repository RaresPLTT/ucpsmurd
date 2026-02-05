# SMURD UCP - User Control Panel

Panou de control pentru membrii SMURD dintr-un server GTA V Roleplay.

## Caracteristici

- 🔐 Autentificare Discord (doar membrii înregistrați)
- 📊 Dashboard personal cu profil și statistici
- 👥 Director membri cu funcție de căutare
- ⚙️ Panou de administrare (Director General/Adjunct)
  - Promovare/Retrogradare membri
  - Excludere membri cu motivație
  - Recrutare membri noi
- 🎖️ Sistem automat de indicative bazat pe grad

## Ierarhia Gradelor și Indicative

| Grad | Interval Indicativ |
|------|-------------------|
| Director General | 001 - 002 |
| Director Adjunct | 003 - 005 |
| Medic Primar | 006 - 099 |
| Medic Chirurg | 100 - 199 |
| Medic Rezident | 200 - 299 |
| Asistent | 300 - 399 |
| Paramedic | 400 - 499 |
| Stagiar | 500 - 599 |

## Stack Tehnic

- **Framework:** Next.js 14 (App Router)
- **Database:** MySQL cu Prisma ORM
- **Auth:** NextAuth.js cu Discord Provider
- **Styling:** Tailwind CSS (Dark Mode)
- **Deployment:** Docker / Coolify

## Setup Local

1. Clonează repository-ul
2. Copiază `.env.example` în `.env` și completează valorile:

```bash
cp .env.example .env
```

3. Instalează dependențele:

```bash
npm install
```

4. Generează Prisma client și sincronizează schema:

```bash
npx prisma generate
npx prisma db push
```

5. Pornește serverul de dezvoltare:

```bash
npm run dev
```

## Configurare Discord OAuth

1. Mergi la [Discord Developer Portal](https://discord.com/developers/applications)
2. Creează o aplicație nouă
3. În secțiunea OAuth2:
   - Adaugă redirect URI: `http://localhost:3000/api/auth/callback/discord` (sau URL-ul de producție)
   - Copiază Client ID și Client Secret în `.env`

## Deployment pe Coolify

1. Push la un repository Git
2. În Coolify, creează o nouă aplicație
3. Selectează repository-ul
4. Setează variabilele de mediu din `.env.example`
5. Deploy!

## Structura Proiectului

```
smurd-ucp/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/
│   │   ├── members/
│   │   └── admin/
│   ├── dashboard/
│   ├── members/
│   ├── admin/
│   └── login/
├── components/
│   ├── layout/
│   └── ui/
├── lib/
│   ├── auth.ts
│   ├── db.ts
│   └── callsign.ts
├── prisma/
│   └── schema.prisma
└── public/
```

## Licență

Proiect privat pentru uz intern SMURD Roleplay.
