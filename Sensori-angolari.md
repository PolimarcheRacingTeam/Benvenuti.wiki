# Sensori di posizione angolare custom
Visto l'elevato costo di sensori specifici per applicazioni "racing" è da considerare la possibilità di costruire in casa dei sensori di posizione angolare: sono utilizzabili per misurare tutti gli spostamenti meccanici macroscopici sul veicolo (pedali, volante, sospensioni e altro).

Si possono usare potenziometri economici integrati in coperture stampate in 3D. Le vibrazioni potrebbero essere un grosso problema, inoltre potrebbe essere poco pratico rendere l'albero del potenziometro impermeabile.

Studiando come funziona l'acceleratore del KTM 690 abbiamo pensato che si potrebbe fissare un magnete alla parte che si muove (pedale) e una bussola elettronica alla parte fissa (supporto). 

Le due parti possono essere incapsulate separatamente per cui l'impermeabilizzazione è facile da ottenere.
La sensibilità alle vibrazioni è praticamente eliminata vista che non si basa sullo strisciamento della resistenza variabile.

Avendo visto su mouser il circuito integrato NXP KMZ60, datasheet: 
https://www.nxp.com/docs/en/data-sheet/KMZ60.pdf

Application Note che esprime abbastanza in dettaglio un modo per realizzare un sensore angolare: 
http://www.ebvnews.ru/doc13/KMZ60_AN.pdf

Prezzo per 10 circuiti integrati: circa 15€
https://www.mouser.it/ProductDetail/NXP-Semiconductors/KMZ60115?qs=sGAEpiMZZMtjJbtednZihtudT9lBD9Dw

Non necessitano di amplificazione esterna.

A Luglio ne abbiamo ordinati 10 per provare, uno è stato montato su una millefori ma sembra non funzionare. Per mancanza di tempo l'esperimento è finito lì.