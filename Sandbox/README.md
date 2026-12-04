# ALGA

A Sandbox be van kötve az ALGA projektre (`Sandbox/Sandbox.csproj`), a `using`-ok benne vannak a `Sandbox/Program.cs`-ben.
Így a `Main`-ben bármelyik megírt osztályt ki lehet próbálni, nem kell hozzá teszt.

A jegyzet is itt van: [`jegyzet.pdf`](jegyzet.pdf). Visual Studióban a Solution Explorerben a **Sandbox** projekt alatt látszik (a PDF a gép alapértelmezett PDF-olvasójában nyílik meg).

## Futtatás (Visual Studio)

1. Jobb klikk a **Sandbox** projekten -> **Set as Startup Project**
2. Kód a `Main`-be
3. **Ctrl+F5**: futtatás debug nélkül, a konzol nyitva marad

Parancssorból: `dotnet run --project Sandbox`

## Debug

| Billentyű | Mit csinál |
|---|---|
| F9 | breakpoint be/ki az aktuális sorra |
| F5 | indítás debuggal / folytatás a következő breakpointig |
| F10 | következő sor (a metódushívásba nem lép be) |
| F11 | belép a hívott metódusba (pl. `fa.Beszur(...)` -> `ReszfabaBeszur`) |
| Shift+F11 | kilép a metódusból a hívóhoz |
| Shift+F5 | debug leállítása |

Megállás közben:
- **Locals** ablak: az aktuális metódus változói. A `FaElem`, `LancElem` kinyitható, látszik a `bal`, `jobb`, `kov`.
- **Watch** ablak: ide be lehet írni kifejezést, pl. `p.tart` vagy `n`.
- Egér a változó fölé: rögtön mutatja az értékét.
- **Immediate Window** (Ctrl+Alt+I): futás közben kiértékel, pl. `lista.Elemszam`.

Ha a Debug ablakok nem látszanak: **Debug -> Windows -> Locals / Watch / Immediate**.

Hasznos még:
- Feltételes breakpoint: jobb klikk a piros pöttyön -> **Conditions**, pl. `ertek == 7`. Rekurziónál jól jön.
- Kivételnél megállás: **Debug -> Windows -> Exception Settings** (Ctrl+Alt+E), itt be lehet pipálni, hogy már dobáskor álljon meg, ne csak akkor, ha senki nem kapja el.
- **Call Stack** ablak: rekurziónál látszik, hányadik hívásban vagyunk.

## Példa

```csharp
LancoltLista<int> lista = new LancoltLista<int>();
lista.Hozzafuz(3);
lista.Beszur(0, 1);
lista.Bejar(x => Console.Write(x + " "));   // 1 3
Console.WriteLine();

FaHalmaz<int> fa = new FaHalmaz<int>();
fa.Beszur(5);
fa.Beszur(3);
Console.WriteLine(fa.Eleme(3));             // True

HasitoSzotarTulcsordulasiTerulettel<string, int> szotar = new HasitoSzotarTulcsordulasiTerulettel<string, int>(10);
szotar.Beir("alma", 3);
Console.WriteLine(szotar.Kiolvas("alma"));  // 3

try
{
    new TombVerem<int>(5).Verembol();
}
catch (NincsElemKivetel)
{
    Console.WriteLine("ures verem");
}
```

## Adatszerkezetek röviden

### 1–2. hét: Feladattárolók ([01_ImperativParadigma.cs](../ALGA/Paradigmak/01_ImperativParadigma.cs))
- **FeladatTarolo:** fix méretű tömb, feladatokat tárol. A `Felvesz` új feladatot vesz fel, és `TaroloMegteltKivetel`-t dob, ha a tömb megtelt. A `MindentVegrehajt` minden feladatot lefuttat.
- **FuggoFeladatTarolo:** ugyanez, de csak azokat a feladatokat futtatja, amelyeknek teljesül a függősége (`FuggosegTeljesul`).
- **FeltetelesFeladatTarolo** (2. hét, funkcionális paradigma): egy feltétel (lambda) dönti el, hogy melyik feladat fut le, illetve melyiket járja be a bejáró.
- **Bejáró:** minden tárolóhoz tartozik egy. Az index −1-ről indul, a `Kovetkezo()` egyet lép előre, az `Aktualis` pedig visszaadja az aktuális elemet.

### 3. hét: Tömbös implementáció ([03_TombImplementacio.cs](../ALGA/Adatszerkezetek/03_TombImplementacio.cs))
- **TombVerem (verem, LIFO):** egy `E` tömb és egy `n` darabszám. A betevés `E[n++]`-ba ír, a kivétel `E[--n]`-t adja vissza. Fix méretű: tele veremnél `NincsHelyKivetel`, üres veremnél `NincsElemKivetel` a kivétel.
- **TombSor (sor, FIFO):** körkörös tömb. Az `e` az első elem indexe, az `u` a következő szabad hely, az `n` az elemszám. Az indexek `% E.Length`-szel fordulnak körbe.
- **TombLista (lista):** dinamikus tömb.
  - Beszúráskor az elemek jobbra csúsznak.
  - Ha a tömb megtelik, a mérete **megduplázódik**.
  - A törlés egy menetben, balra csúsztatással az érték **összes** előfordulását eltávolítja.

### 4. hét: Láncolt implementáció ([04_LancoltImplementacio.cs](../ALGA/Adatszerkezetek/04_LancoltImplementacio.cs))
Minden elem egy `LancElem`: a `tart` a tartalmat, a `kov` a következő elemet tárolja.
- **LancoltVerem:** a betevés és a kivétel is a fejnél (`fej`) történik, mindkettő O(1). Sosem telik meg.
- **LancoltSor:** a betevés a végére (`vege`), a kivétel a fejről történik. Ha az utolsó elem is kikerül, a `vege` visszaáll `null`-ra.
- **LancoltLista:** egy adott indexhez a fejtől kell végiglépkedni, ez O(n). Az `Elemszam` is bejárással számol. A törlés minden egyező elemet kiláncol.

### 5. hét: Bináris keresőfa → halmaz ([05_BinarisKeresoFa.cs](../ALGA/Adatszerkezetek/05_BinarisKeresoFa.cs))
- **FaHalmaz:** a kisebb érték balra, a nagyobb jobbra kerül. Egy már meglévő érték beszúrása nem csinál semmit, ettől halmaz.
- **Törlés:** a csúcs gyerekeinek számától függ.
  - 0 vagy 1 gyerek esetén a gyerek lép a helyére.
  - 2 gyerek esetén a csúcs megkapja a **bal részfa legnagyobb elemét** (az inorder megelőzőt), és helyette az a csúcs törlődik.
- **Bejárás:** a `Bejar` preorder sorrendben jár be. Van inorder segédfüggvény is (ez rendezett sorrendet ad), és postorder is.
- **Műveletigény:** O(fa magassága). Kiegyensúlyozott fánál ez O(log n), lánccá torzult fánál O(n).

### 6. hét: Hasítótáblás szótár túlcsordulási területtel ([06_Szotar.cs](../ALGA/Adatszerkezetek/06_Szotar.cs))
- **HasitoSzotarTulcsordulasiTerulettel:** kulcs → érték párokat tárol az `E` tömbben, a `h(kulcs) % méret` pozíción.
- **Ütközés:** ha a hely már foglalt, az új elem egy külön **túlcsordulási listába (`U`)** kerül (ez egy `LancoltLista`).
- **Keresés:** először a hasított helyet nézi meg, utána lineárisan végignézi az `U` listát.
- **Hiba:** nem létező kulcsnál `HibasKulcsKivetel` a kivétel.

### 10. hét: Súlyozatlan gráf ([10_SulyozatlanGraf.cs](../ALGA/Adatszerkezetek/10_SulyozatlanGraf.cs))
- **CsucsmatrixSulyozatlanEgeszGraf:** csúcsmátrix, `bool[n,n]`. Ha `M[i,j] = true`, akkor van él i-ből j-be. Az élek irányítottak.
- A `Szomszedai`, a `Csucsok` és az `Elek` is `FaHalmaz`-t ad vissza. Az éleket (`EgeszGrafEl`) a program (honnan, hova) szerint hasonlítja össze, ezért tudja őket fában tárolni.
- **Bejárások:**
  - A szélességi bejárás egy sort és egy „elért" halmazt használ.
  - A mélységi bejárás rekurzív.

### 11. hét: Kupac ([11_Kupac.cs](../ALGA/Adatszerkezetek/11_Kupac.cs))
- **Kupac:** tömbben tárolt teljes bináris fa, amelyben minden szülő prioritása nagyobb a gyerekeiénél. A prioritást a `nagyobb` lambda határozza meg, így max- és min-kupac is lehet.
  - A `Kupacol(i)` az i. elemet lefelé süllyeszti a helyére.
  - A `KupacotEpit` `n/2`-től 0-ig minden indexre meghívja a `Kupacol`-t.
- **KupacRendezes (kupacrendezés):** felépíti a kupacot, aztán ismételten kicseréli a gyökeret az utolsó elemmel, csökkenti `n`-t, és újra kupacol. Műveletigénye O(n log n).
- **KupacPrioritasosSor (prioritásos sor):**
  - A `Sorba` a végére teszi az új elemet, és **felfelé** viszi (`KulcsotFelvisz`).
  - A `Sorbol` kiveszi a gyökeret, az utolsó elemet a helyére teszi, majd **lefelé** süllyeszti.
  - A `Frissit` egy prioritásváltozás után helyre teszi az elemet. Erre a Dijkstrának és a Primnek van szüksége.
- ⚠️ **Vizsgatipp:** az indexképletek az 1-től indexelt tankönyvi képletek (`Bal=2i`, `Jobb=2i+1`, `Szulo=i/2`), de a tömb 0-tól indexelt. A kód így is működik, a 0. indexnek gyakorlatilag egy gyereke van (az 1-es). Ha papíron kérdezik, 0-tól indexelve a képletek: `2i+1`, `2i+2` és `(i-1)/2`.

### 12. hét: Súlyozott gráf ([12_SulyozottGraf.cs](../ALGA/Adatszerkezetek/12_SulyozottGraf.cs))
- **CsucsmatrixSulyozottEgeszGraf:** ugyanez a csúcsmátrixos elv `float[n,n]`-nel. Egy cella az él súlyát tárolja, vagy `NaN`-t, ha nincs él.
- A `Suly(i,j)` `NincsElKivetel`-t dob, ha nincs él i és j között.

### Algoritmusok (7–9. és 13. hét)
Ezek nem új adatszerkezetek, hanem algoritmusok: a hátizsák-probléma nyers erővel, dinamikus programozással, visszalépéses kereséssel és szétválasztás és korlátozás módszerével, valamint a Dijkstra, a Prim és a Kruskal. A fenti adatszerkezetekre épülnek:
- A Dijkstra és a Prim a szótárat és a prioritásos sort használja.
- A Kruskal az élek prioritásos sorát használja, és egy szótárban követi, melyik csúcs melyik komponenshez tartozik.

## Ha valami nem megy

- Nem fordul: **Build -> Rebuild Solution**, a hibák az **Error List**-ben (Ctrl+W, E).
- Nem látja az osztályt: legyen `public`, és jó névtérben (`OE.ALGA.Adatszerkezetek` vagy `OE.ALGA.Optimalizalas`).
- Nem a Sandbox indul: a Startup Project nincs átállítva (1. lépés).
