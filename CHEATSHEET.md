# Developer Cheatsheet

## Osnovno — nikako ne zaboravi

### Mobile-first

U novoj komponenti uvijek kreni od **mobile-first** pristupa. Prvo napravi dobar prikaz za mobitel, a zatim dodaj prilagodbe za veće ekrane.

## Konvencije imenovanja

| Vrsta | Konvencija | Primjer |
|---|---|---|
| React komponente | PascalCase | `SiteHeader.tsx` |
| Pomoćne funkcije | camelCase | `mapState.ts` |
| Direktoriji | lowercase | `components/map/` |
| CSS moduli | PascalCase | `Stats.module.css` |
| Datoteke s podacima | lowercase | `services.data.ts` |

## Container, responsive klase i grid

Koristi ih za različite stvari:

- **Container** ograničava širinu sadržaja i drži ga uredno poravnatim.
- **Mobile-first klase** određuju kako se elementi ponašaju na različitim veličinama ekrana.
- **Grid** određuje raspored elemenata u redove i stupce.

Primjer:

```tsx
<Container>
  <h1 className="text-3xl md:text-5xl">
    Moji projekti
  </h1>

  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    ...
  </div>
</Container>
```

Razmišljaj ovako:

- Container: „Koliko široko smije biti ovo područje?”
- Heading: „Koliko je naslov velik na mobitelu i desktopu?”
- Grid: „Koliko kartica ide u jedan red?”

## Git workflow

1. Napravi branch za zadatak.
2. Implementiraj promjene.
3. Pokreni provjere (lint, testove i/ili build).
4. Dodaj promjene: `git add`.
5. Napravi commit.
6. Pushaj branch.
7. Otvori Pull Request.
8. Nakon reviewa i mergea povuci ažurirani `main`.
9. Za novi zadatak napravi novi branch.

## Commit types

| Tip | Namjena |
|---|---|
| `feat` | Nova funkcionalnost |
| `fix` | Popravak buga |
| `refactor` | Promjena strukture koda bez nove funkcionalnosti |
| `style` | Promjene izgleda ili formatiranja |
| `chore` | Održavanje projekta, konfiguracija, dependency update |
| `docs` | Dokumentacija |
| `test` | Dodavanje ili izmjena testova |
| `perf` | Poboljšanje performansi |
| `build` | Build sustav i konfiguracije |
| `ci` | CI/CD promjene |
| `revert` | Poništavanje prethodnog commita |

## Opis profesionalnog Pull Requesta

- **Summary** — što smo napravili i zašto.
- **Testing** — koje smo provjere izvršili.
- **Notes** — što nije dio ovog PR-a ili što treba znati reviewer.

## Next.js osnove

```text
layout.tsx = zajednički okvir stranica
page.tsx   = sadržaj određene rute
component  = ponovljivo sučelje ili dio stranice
Tailwind   = utility klase za stiliziranje
```

## Moderna Next.js struktura

Ovo je primjer strukture za veći projekt. Nemoj unaprijed stvarati sve foldere — dodaj ih kada projekt stvarno treba tu funkcionalnost.

```text
my-project/
├── .env.local
├── .env.example
├── package.json
├── next.config.ts
├── tsconfig.json
├── components.json          # ako koristiš shadcn/ui
│
├── prisma/                  # ili drizzle/
│   ├── schema.prisma
│   └── migrations/
│
├── public/
│   ├── images/
│   └── icons/
│
└── src/
    ├── app/
    │   ├── (auth)/
    │   │   ├── login/
    │   │   │   └── page.tsx
    │   │   └── register/
    │   │       └── page.tsx
    │   │
    │   ├── (dashboard)/
    │   │   ├── layout.tsx
    │   │   ├── page.tsx
    │   │   └── projects/
    │   │       ├── page.tsx
    │   │       └── [id]/
    │   │           └── page.tsx
    │   │
    │   ├── api/
    │   │   └── webhooks/
    │   │       └── stripe/
    │   │           └── route.ts
    │   │
    │   ├── layout.tsx
    │   ├── page.tsx
    │   ├── loading.tsx
    │   └── error.tsx
    │
    ├── features/
    │   ├── auth/
    │   │   ├── actions.ts
    │   │   ├── queries.ts
    │   │   ├── schema.ts
    │   │   ├── types.ts
    │   │   └── components/
    │   │
    │   └── projects/
    │       ├── actions.ts
    │       ├── queries.ts
    │       ├── schema.ts
    │       ├── types.ts
    │       └── components/
    │
    └── components/
        ├── ui/
        └── shared/
```

## useActionState hook

`useActionState` povezuje funkciju (često Server Action) s React formom i daje stanje rezultata te funkciju koju forma poziva.

```tsx
const [state, formAction] = useActionState(createPost, null);
```

- `state` — rezultat/stanje koje vraća action.
- `formAction` — funkcija koju predaješ formi kao `action`.
- `createPost` — funkcija koja obrađuje slanje forme.

## Next.js cache — osnovni pojmovi

```text
                  NEXT.JS CACHE
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
   Data Cache      Full Route       Router Cache
                    Cache
       |               |               |
       v               v               v
     fetch           HTML/RSC       client nav
```

Nazivi i ponašanje cache slojeva ovise o verziji Next.js-a i konfiguraciji. Provjeri aktualnu dokumentaciju prije nego što se osloniš na određeno ponašanje.

### Kako razmišljati o cacheu

1. Treba li podatak biti svjež pri svakom zahtjevu?
2. Može li se sigurno ponovno koristiti?
3. Ako se može cacheirati, koliko često se mijenja?
4. Odaberi odgovarajuću strategiju cacheiranja i revalidacije.

Nemoj automatski pretpostaviti da je svaki `fetch` cacheiran — ponašanje se mijenjalo između Next.js verzija.

## Cookie vs. session

```text
Cookie  = podatak koji browser šalje uz zahtjeve
Session = stanje prijave spremljeno i provjereno na serveru
```

Cookie može sadržavati session ID ili potpisani token. Nemoj u običan cookie spremati osjetljive podatke.

## Stari Next.js vs. moderni Next.js

Stariji projekti često koriste **Pages Router** (`pages/`). Moderni App Router koristi `app/`.

### Legacy Pages Router

```text
pages/
├── index.tsx              → /
├── about.tsx              → /about
├── posts/
│   ├── index.tsx          → /posts
│   └── [id].tsx           → /posts/:id
├── api/
│   └── posts.ts           → /api/posts
├── _app.tsx               → globalni wrapper / provideri
└── _document.tsx          → prilagodba HTML dokumenta
```

### Kad vidiš ovo u starijem projektu...

- `getServerSideProps()` — Pages Router, dohvat podataka na serveru za svaki zahtjev.
- `getStaticProps()` — Pages Router, generiranje stranice tijekom builda.
- `getStaticPaths()` — Pages Router, određuje dinamičke putanje za statičko generiranje.
- `pages/api/...` — API Route u Pages Routeru.
- `_app.tsx` — globalni wrapper i provideri.
- `_document.tsx` — prilagodba osnovnog HTML dokumenta.

Za novi kod u Fugugleu koristimo **App Router**. Kad radiš s konkretnim Next.js API-jem, provjeri dokumentaciju za verziju instaliranu u projektu.
