# Tidslinje: rita vad som händer

Välj snutt 5 och snutt 10. Fyll i tabellerna steg för steg. Skriv vad som ligger i varje del **efter** varje steg.

Förklaring:

- **Anropsstacken** är den kod som körs just nu.
- **Microtask-kön** är promise-callbacks som väntar på att få köra.
- **Task-kön** är timer-callbacks och liknande som väntar på att få köra.
- Regel: när stacken är tom körs först ALLA microtasks, sedan EN task, sedan tomma microtasks igen, och så vidare.

## Snutt 5

| Steg | Vad händer | Stacken | Microtask-kön | Task-kön | Utskrift hittills |
|---|---|---|---|---|---|
| 1 | setTimeout anropas | setTimeout | - | log| -
| 2 | Promise.resolve().then(...) anropas | Promise | log | log |
| 3 | console.log("sync") | log ("sync") | Promise | | |
| 4 | Stacken tom: vad körs först? | promise  | | | |
| 5 | Nästa | log("timeout") | | | |

## Snutt 10

| Steg | Vad händer | Stacken | Microtask-kön | Task-kön | Utskrift hittills |
|---|---|---|---|---|---|
| 1 | console.log("1") |log("1") | | |1 |
| 2 | första setTimeout | | |log("2") |1|
| 3 | Promise.resolve().then(3) | | log("3") |log("2") |1 |
| 4 | andra setTimeout | | log("3") | log("2") log("4")| |
| 5 | console.log("6") |log("6") | | |1 6 |
| 6 | stacken tom, microtask-kön först | | log("2") log(4) | |1 6 3 |
| 7 | första tasken | | |  log("4") | 1 6 3 2 |
| 8 | andra tasken | | | | 1 6 3 2 4 |
| 9 | microtask 5 | | | | 1 6 3 2 4 5 |

## Min förklaring i en mening

Varför kommer en promise-callback före en timer med 0 ms?

Dom lägg i olika köer, microtask kön kör allt i kön sedan körs den första i kön för Task kön.
