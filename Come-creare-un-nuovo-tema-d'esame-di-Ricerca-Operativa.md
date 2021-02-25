In questo repository sono presenti vari script (descritti singolarmente [qui](https://github.com/romeorizzi/esami-RO-public/wiki/Descrizione-degli-script)). Se il tuo obiettivo è quello di usarli così come sono, senza modificarli, allora puoi tralasciarne il funzionamento in dettaglio e considerarli come black-box.

Ciò che ti interessa sapere è:

<details><summary>Come creare i nuovi esercizi e in quale formato</summary>


1. Se già non l'hai fatto, scarica questo repository aprendo una finestra di terminale e digitando `git clone https://github.com/romeorizzi/esami-RO-public.git` oppure scarica direttamente lo [.zip](https://github.com/romeorizzi/esami-RO-public/archive/master.zip).

2. Supponi che la data dell'esame sia YYYY-MM-DD e  crea le seguenti cartelle:
- __collections\RO-YYYY-MM-DD__: conterrà _n + 1_ sottocartelle, una per ogni tipologia di esercizio che sarà inserito nel tema d'esame (in formato .yaml), più la cartella graphml-YYYY-MM-DD per i grafi (in formato .graphml);

per esempio, considerando l'appello del 30 settembre 2020, ecco come appare la relativa cartella collections\RO-2020-09-30:
![collections1](https://user-images.githubusercontent.com/40467889/108514695-765e9a80-72c4-11eb-815c-10a4aa4224ba.png)

ed ecco il contenuto di una sottocartella:

![collections2](https://user-images.githubusercontent.com/40467889/108514705-78c0f480-72c4-11eb-87d0-d9df29914dae.png)

- __students\_lists\YYYY-MM-DD__: conterrà dei file .csv con la lista degli studenti iscritti all'appello e le loro chiavi;

![studentslists1](https://user-images.githubusercontent.com/40467889/108515229-20d6bd80-72c5-11eb-9401-d82d8b825a6d.png)

3. Per ogni tipologia di esercizio che vuoi includere nel tuo tema esame, crea la relativa sottocartella.
Al momento (marzo 2021), le tipologie supportate sono le seguenti:
- dp_knapsack
- dp_lcs
- dp_poldo
- dp_robot_senza_gemme
- dp_triangle
- graphs_flows_and_cuts
- graphs_min_spanning_trees
- graphs_planarity
- graphs_shortest_paths
- lp_interactive
- lp_modelling
- lp_two_phases

Le tipologie i cui nomi iniziano con il prefisso `dp_` sono problemi di _Programmazione Dinamica_; quelle che iniziano con `graphs_` sono problemi sui grafi; infine, quelle che iniziano con `lp_` sono invece problemi di _Programmazione Lineare_ e _Programmazione Lineare Intera_.

4. Per ogni tipologia che hai aggiunto, crea almeno un'istanza in formato .yaml.
Per creare un'istanza di una specifica tipologia, ti invitiamo a consultare [questa pagina](https://github.com/romeorizzi/esami-RO-public/wiki/Creazione-delle-istanze).

5. Quando hai creato tutte le istanze che vuoi, la cartella `collections\RO-YYYY-MM-DD` è pronta. Anzi, __quasi__. Devi controllare che le istanze che hai scritto siano tutte corrette sintatticamente. Lo puoi fare generando i fogli Jupyter corrispondenti e verificandoli uno a uno.

- Apri una finestra di terminale e posizionati nella cartella `esami-RO-public`.
- Attiva l'ambiente `ROexam` con il comando `conda activate ROexam`:
![ROexam](https://user-images.githubusercontent.com/40467889/108517477-c68b2c00-72c7-11eb-9346-9903278e7355.png)
- Genera tutte le istanze della tua cartella `collections\RO-YYYY-MM-DD` con il comando `python generate_all_exercises_given_date.py YYYY-MM-DD`:
![generate_all_exercises](https://user-images.githubusercontent.com/40467889/108517495-c8ed8600-72c7-11eb-82e2-05a808ba5260.png)
- **Work in progress... Stay tuned**
</details>

<details><summary>Come generare un tema d'esame data una lista di studenti</summary>

</details>