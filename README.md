# ALGA

A Sandbox be van kötve az ALGA projektre (`Sandbox/Sandbox.csproj`), a `using`-ok benne vannak a `Sandbox/Program.cs`-ben.
Így a `Main`-ben bármelyik megírt osztályt ki lehet próbálni, nem kell hozzá teszt.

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

## Ha valami nem megy

- Nem fordul: **Build -> Rebuild Solution**, a hibák az **Error List**-ben (Ctrl+W, E).
- Nem látja az osztályt: legyen `public`, és jó névtérben (`OE.ALGA.Adatszerkezetek` vagy `OE.ALGA.Optimalizalas`).
- Nem a Sandbox indul: a Startup Project nincs átállítva (1. lépés).
