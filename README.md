# Galleria del vento virtuale

Web app didattica per lo studio di un profilo alare NACA in flusso bidimensionale: coefficienti aerodinamici, polari, strato limite, separazione e stallo.

**Apri la web app:** https://braucci.github.io/galleria-vento/

Autore: Prof. Ing. Biagio Raucci, ITIS «E. Majorana», Somma Vesuviana (NA), Laboratorio di Costruzioni Aeronautiche.

## Cosa fa

- Profilo NACA a 4 o 5 cifre, scelto digitando la sigla oppure regolando freccia `m`, posizione `p` e spessore `t` (anche con valori non interi).
- Condizioni di prova: incidenza, velocità, corda, superficie alare, quota (aria tipo ISA), transizione forzata.
- Misure: `Cl`, `Cd`, efficienza `E = Cl/Cd`, `Cm` a `c/4`, portanza e resistenza in newton, punti di transizione e di separazione, `Cl,max`, incidenza e velocità di stallo.
- Grafici: curva di portanza, polare, distribuzione di `−Cp`, efficienza `E(α)`. La polare si copia negli appunti in formato CSV e si può fissare come riferimento per confrontare due profili.
- Campo di moto animato: fumo a impulsi, velocità, pressione, vorticità.

## Modello

| Parte | Metodo |
|---|---|
| Flusso esterno | Metodo a pannelli di Hess–Smith, 160 pannelli, condizione di Kutta |
| Strato limite laminare | Thwaites |
| Transizione | Criterio di Michel, bolla di separazione laminare, turbolatore |
| Strato limite turbolento | Entrainment di Head, attrito di Ludwieg–Tillmann |
| Resistenza | Squire–Young |
| Portanza in separazione | Kirchhoff–Helmholtz, post-stallo di Hoerner |
| Campo di moto | Lattice-Boltzmann D2Q9 su GPU (WebGL 2), collisione regolarizzata, LES di Smagorinsky, modello di parete accoppiato allo strato limite |

## Limiti di validità

- Flusso bidimensionale e incomprimibile (`M < 0,3`): ala di allungamento infinito, senza resistenza indotta.
- Il modello è semi-empirico. Rispetto ai dati sperimentali NACA a `Re = 3·10⁶` lo scarto tipico su `Cl,max` è del 10%.
- Il campo lattice-Boltzmann ha un Reynolds di griglia limitato: è una rappresentazione qualitativa. I coefficienti mostrati non sono integrati dal campo.
- Oltre lo stallo i valori sono indicativi: non c'è isteresi.

## Requisiti

Un browser con WebGL 2 e rendering su texture in virgola mobile. Senza, restano attivi misure e grafici. La pagina carica i caratteri e KaTeX dalla rete.

## Struttura

Un solo file, `index.html`: nucleo aerodinamico (geometria, pannelli, strato limite) e interfaccia sono due blocchi di script separati e non minificati.

## Crediti e licenza

Il principio di funzionamento è ispirato al simulatore «Soufflerie» del corso BIA (brevet.initiation.aero). Modello e codice sono stati riscritti da zero.

Licenza MIT, © 2026 B. Raucci. Vedi `LICENSE`.
