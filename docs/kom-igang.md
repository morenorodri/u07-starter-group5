# Kom igång

Det här är första dagen, steg för steg. Gör stegen i ordning. Varje steg tar högst en kvart, och det står när steget är klart.

## Steg 1: Få appen att köra

Gör det här var för sig, på er egen dator.

1. En person i gruppen trycker på **Use this template** på GitHub och skapar gruppens repo. Lägg till de andra under Settings > Collaborators.
2. Alla klonar gruppens repo och kör:

```
npm install
npm run dev
```

3. Öppna adressen som visas i terminalen, oftast `http://localhost:5173`.
4. Skriv ett namn och tryck på **Visa året**.

**Klart när** sidan visar "34 bidrag".

## Steg 2: Läs koden

Läs filerna i den här ordningen. De är korta. Svara på frågan till varje fil, gärna högt för varandra.

| Fil | Fråga |
|---|---|
| `src/domain/year.ts` | Vilka tre typer finns? Vad heter fältet som säger hur många bidrag en dag har? |
| `src/domain/stats.ts` | Vad gör `total`? Varför har den ingen `fetch` och ingen `document`? |
| `src/domain/ports.ts` | Vad behöver appen från GitHub? Står det någonstans hur det hämtas? |
| `src/data/github-fake.ts` | Vilken port uppfyller den? Räkna själva: blir det 34? |
| `src/ui/render.ts` | Vilken funktion ritar "34 bidrag"? Varifrån får den siffran? |
| `src/ui/router.ts` | Vad händer när adressen efter `#` ändras? |
| `src/main.ts` | Vilken rad väljer adapter? Vilken rad kopplar `/u/:login` till en vy? |

**Klart när** ni har hittat raden där 34 räknas fram och raden där det visas.

## Steg 3: En ny siffra hela vägen

Målet: sidan ska visa hur många dagar personen gjorde minst ett bidrag. I det falska året är svaret 10.

1. **Domänen.** Skriv en funktion `activeDays` i `src/domain/stats.ts`. Den får `days` och returnerar ett tal.
2. **Vyn.** Ändra `renderYear` i `src/ui/render.ts` så att den tar emot en siffra till och visar den.
3. **main.** Ändra raden i `src/main.ts` som anropar `renderYear`, så att den skickar med `activeDays(year.days)`.
4. Kör `npm run check`. Läs det första felet om det kommer något.

<details>
<summary>Ett sätt att göra det, titta först när ni har försökt</summary>

`src/domain/stats.ts`:

```ts
export function activeDays(days: Day[]): number {
  return days.filter((day) => day.count > 0).length;
}
```

`src/ui/render.ts`:

```ts
export function renderYear(root: HTMLElement, login: string, total: number, active: number): void {
  const number = text("p", `${total} bidrag`);
  number.className = "number";

  root.replaceChildren(
    text("h1", `${login}, året i kod`),
    number,
    text("p", `${active} aktiva dagar`),
    link("Ett år till", "#/"),
  );
}
```

`src/main.ts`:

```ts
import { activeDays, total } from "./domain/stats";
// ...
renderYear(app, year.login, total(year.days), activeDays(year.days));
```

</details>

Lägg märke till att ni ändrade i tre mappar, och att ingen av ändringarna rörde de andras. Så ser varje del ut som ni bygger härnäst.

**Klart när** sidan visar "10 aktiva dagar" och `npm run check` inte visar några fel. Gör en commit och pusha.

## Steg 4: Dela upp arbetet

1. Läs "Det här bygger ni" i README:n. Där finns fyra delar.
2. Skapa ett issue på GitHub för varje del. Skriv vem som tar den.
3. Gör en gren för varje del:

```
git switch -c github-live
```

När något fungerar pushar ni grenen och öppnar en pull request. Någon annan i gruppen läser den och godkänner innan den slås ihop.

**Klart när** varje del har ett issue med ett namn.

## Steg 5: Det första lilla steget i varje del

Börja inte med hela delen. Börja med det här.

**GitHub på riktigt.** Lägg in din GitHub-token i `.env`, se README:n. Öppna `http://localhost:5173/api/github?login=ditt-namn` i webbläsaren och titta på svaret. Skriv sedan `parseYear` så att den bara kontrollerar `login` och returnerar tomma listor för dagar och repon. Läs [funktionerna.md](funktionerna.md) först.
**Klart när** appen visar ditt riktiga namn och 0 bidrag med den riktiga adaptern.

**Skribenten.** Skriv den falska skribenten först, `data/writer-fake.ts`, som alltid svarar med samma text. Anropa den i `showYear` i `main.ts` och visa texten.
**Klart när** texten syns under siffran. Ingen nyckel behövs ännu.

**Statistiken.** Skriv `bestDay` i `src/domain/stats.ts`. Svaret i det falska året står i en kommentar i `src/data/github-fake.ts`.
**Klart när** sidan visar 9 december.

**De sparade åren.** Skriv ingen kod ännu. Skriv porten i `src/domain/ports.ts` som en typ: vad ska appen kunna göra med listan? Läs [vyer.md](vyer.md) om hur en knapp säger till `main.ts`.
**Klart när** porten finns i `ports.ts` och `npm run check` inte visar några fel.
