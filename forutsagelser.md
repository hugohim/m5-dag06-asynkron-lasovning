# Förutsägelser: asynkron kod

Regler:

1. Titta på snutten i `snuttar/sNN.js` (eller på sidan `index.html`). **Kör den inte än.**
2. Skriv din gissning i tabellen: utskrifterna i den ordning du tror att de kommer, separerade med ` | `.
3. Kör snutten (knappen *Kör*). Skriv vad som faktiskt skrevs ut.
4. Hade du rätt? Skriv en regel med egna ord för varje snutt du gissade fel på.

| Snutt | Min gissning (i ordning) | Faktisk utskrift | Rätt? | Min regel om jag hade fel |
|---|---|---|---|---|
| 1 |1,2,3 |1,2,3 | Rätt | |
| 2 |A C B |A C B | Rätt | |
| 3 | start noll kort lång | | Rätt | |
| 4 | then: inuti promise klart efter|inutipromise efter then: klart | Fel | Promise körs alltid direkt och det finns ingen t.ex. timeout i promiset så det printas först. .then körs alltid efter all synkron kod är klart. Därmed körs "efter" före then koden. |
| 5 | sync timeout promise | sync promise timeout  | Fel | set timeout och .then läggs i samma kö (microtask) och timeout lägg i kön först. (Steg 5: Fel promise kö kör före timeout) |
| 6 |1| först? 6 7 | Fel | v har samma scope inom varje .then anrop |
| 7 |fel: slut på mjölk städar | | RÄTT | |
| 8  beställer sätter mig bullen klar kaffet klart | | RÄTT | |
| 9 | väntar på båda kaffe bulle|väntar på båda ["kaffe","bulle"] | RATT | |
| 10 |1 6 2 3 4 5  | 1 6 3 2 4 5 | Fel | .then() sätts i microtask kön och setTimeout läggs i Task kön. microtask kön körs före |
| 11 | c ab | | Rätt| |

## Tre meningar med egna ord

1. JavaScript väntar inte på `setTimeout`, utan kör klart all synkron kod först.
2. En promise har tre tillstånd: fulfilled, reject, pending.
3. `then` körs alltid asnynkront och läggs i microtask kön. 
