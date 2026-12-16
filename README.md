[README.md](https://github.com/user-attachments/files/36433315/README.md)[Uploading # Decoració & Mobiliari Casament

Aplicació d'una sola pàgina (`index.html`, sense compilació) amb targetes girables, comparador de proveïdors, mode públic, importació d'Excel i sincronització en temps real amb **Supabase** (gratuït).

Sense configurar res, funciona en **mode local** (les dades es guarden només al navegador). Per compartir-la entre dues persones cal connectar Supabase (uns 5 minuts).

## 1. Provar-la en local
Obre `index.html` amb el navegador (o `npx serve .` dins la carpeta). Ja hi ha 10 targetes d'exemple.

## 2. Crear la base de dades compartida (Supabase)
1. Crea un compte gratuït a https://supabase.com i prem **New project** (tria regió UE, desa la contrasenya).
2. Quan el projecte estigui llest, ves a **SQL Editor → New query**, enganxa això i prem **Run**:

```sql
create table if not exists cards (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz default now()
);

alter table cards enable row level security;
create policy "acces obert amb la clau anon" on cards
  for all using (true) with check (true);

-- activa la sincronització en temps real
alter publication supabase_realtime add table cards;
```

3. Ves a **Project Settings → API** i copia:
   - **Project URL**
   - **anon public** key
4. Enganxa-les a l'app de dues maneres possibles:
   - **Sense editar codi:** obre l'app → icona ⚙ **Configuració** → omple URL i clau → *Desar i reconnectar*. (Es guarda al navegador; cal fer-ho a cada dispositiu.)
   - **Al codi (recomanat):** edita el bloc `SUPABASE_CONFIG` al principi del `<script>` d'`index.html` i desplega. Així tots els dispositius ja venen configurats.

A la primera connexió, si la taula és buida, es pugen automàticament les targetes (les locals o les d'exemple).

## 3. Desplegar i compartir l'enllaç
- **Netlify:** https://app.netlify.com/drop → arrossega la carpeta `casament`.
- **Vercel:** `npx vercel` dins la carpeta (o importa-la des de GitHub; és un lloc estàtic, sense *build*).
- **GitHub Pages:** puja `index.html` i activa Pages.

Envia l'enllaç a la teva parella: els canvis (estats, unitats, preus, fotos…) apareixen a l'altre dispositiu en uns instants. L'indicador de dalt mostra *Sincronitzat / Desant… / Mode local*.

## Notes de seguretat
- La política SQL anterior permet llegir i escriure a **qualsevol persona que tingui l'enllaç i la clau**. Per a un ús privat entre dues persones és suficient si no difoneu l'enllaç. Per a més control, activa Supabase Auth i restringeix la política a usuaris concrets.
- Fes servir de tant en tant **⚙ → Exportar còpia** (JSON) com a còpia de seguretat.
- Les fotos pujades es redimensionen i es guarden en base64 dins la targeta; per a moltes fotos és millor enganxar URL.

## Format d'importació Excel / CSV
Botó **Importar Excel / CSV → Descarregar plantilla Excel**. Columnes: Nom, Zona, Estat, Unitats, Descripció, Fotos (separades per `|`), i fins a 3 proveïdors (Proveïdor/Web/Foto/Tipus `unitari` o `fix`/Preu) + `Preferit` (1, 2 o 3). Zones i estats que no coincideixin queden com `(Sense categoria)` i `Pendent`.

## Exportar PDF
El botó **Exportar PDF** obre el diàleg d'impressió amb una vista neta de les targetes filtrades. En **Mode Públic** s'imprimeixen quadres buits per apuntar preus; en **Mode Planificació** inclou proveïdors i totals. Tria «Desar com a PDF».

## Limitacions conegudes
- L'ID nou es calcula com «màxim + 1»; si dues persones afegeixen una targeta exactament alhora podrien coincidir (poc probable).
- Si dues persones editen el mateix camp alhora, guanya l'última escriptura.
README.md…]()
