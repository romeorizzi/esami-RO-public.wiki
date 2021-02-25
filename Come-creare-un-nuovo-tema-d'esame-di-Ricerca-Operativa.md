In questo repository sono presenti vari script (descritti singolarmente [qui](https://github.com/romeorizzi/esami-RO-public/wiki/Descrizione-degli-script)). Se il tuo obiettivo è quello di usarli così come sono, senza modificarli, allora puoi tralasciarne il funzionamento in dettaglio e considerarli come black-box.


<details><summary>Come creare i nuovi esercizi e in quale formato</summary>

1. Se già non l'hai fatto, scarica questo repository aprendo una finestra di terminale e digitando `git clone https://github.com/romeorizzi/esami-RO-public.git` oppure scarica direttamente lo [.zip](https://github.com/romeorizzi/esami-RO-public/archive/master.zip).

2. Supponi che la data dell'esame sia YYYY-MM-DD e crea le seguenti cartelle:
	- __collections\RO-YYYY-MM-DD__: conterrà _n + 1_ sottocartelle, una per ogni tipologia di esercizio che sarà inserito nel tema d'esame (in formato .yaml), più la cartella graphml-YYYY-MM-DD per i grafi (in formato .graphml);
	
		per esempio, considerando l'appello del 30 settembre 2020, ecco come appare la relativa cartella collections\RO-2020-09-30:
	
		<img src="https://user-images.githubusercontent.com/40467889/108514695-765e9a80-72c4-11eb-815c-10a4aa4224ba.png" width="300">

		ed ecco il contenuto di una sottocartella:

		<img src="https://user-images.githubusercontent.com/40467889/108514705-78c0f480-72c4-11eb-87d0-d9df29914dae.png" width="300">

	- __students\_lists\YYYY-MM-DD__: conterrà dei file .csv con la lista degli studenti iscritti all'appello e le loro chiavi;

		<img src="https://user-images.githubusercontent.com/40467889/108515229-20d6bd80-72c5-11eb-9401-d82d8b825a6d.png" width="300">
	
3. Per ogni tipologia di esercizio che vuoi includere nel tuo tema esame, crea la relativa sottocartella.
Al momento (marzo 2021), le tipologie supportate sono le seguenti:
	- dp_knapsack
	- dp_lcs
	- dp_poldo
	- dp\_robot\_senza_gemme
	- dp_triangle
	- graphs\_flows\_and\_cuts
	- graphs\_min\_spanning\_trees
	- graphs\_planarity
	- graphs\_shortest\_paths
	- lp\_interactive
	- lp\_modelling
	- lp\_two\_phases

	Le tipologie i cui nomi iniziano con il prefisso `dp_` sono problemi di _Programmazione Dinamica_; quelle che iniziano con `graphs_` sono problemi sui grafi; infine, quelle che iniziano con `lp_` sono invece problemi di _Programmazione Lineare_ e _Programmazione Lineare Intera_.

4. Per ogni tipologia che hai aggiunto, crea almeno un'istanza in formato .yaml.
Per creare un'istanza di una specifica tipologia, ti invitiamo a consultare [questa pagina](https://github.com/romeorizzi/esami-RO-public/wiki/Creazione-delle-istanze).

5. Quando hai creato tutte le istanze che vuoi, la cartella collections\RO-YYYY-MM-DD è pronta. Anzi, __quasi__ pronta. Devi controllare che le istanze che hai scritto siano tutte corrette sintatticamente. Lo puoi fare generando i fogli Jupyter corrispondenti e verificandoli uno a uno.
	- Apri una finestra di terminale e posizionati nella cartella `esami-RO-public`.
	- Attiva l'ambiente `ROexam` con il comando `conda activate ROexam`:
	
		<img src="https://user-images.githubusercontent.com/40467889/108517477-c68b2c00-72c7-11eb-9346-9903278e7355.png" width=500>
	
	- Genera tutte le istanze della tua cartella collections\RO-YYYY-MM-DD con il comando `python generate_all_exercises_given_date.py YYYY-MM-DD`:
	
		<img src="https://user-images.githubusercontent.com/40467889/108517495-c8ed8600-72c7-11eb-82e2-05a808ba5260.png" width=500>
	
	- Per esempio, nel caso che la data sia 2020-09-30, lanciando lo script sarà creata la cartella `esameRO_2020-09-30_tutti-gli-es` che conterrà una sottocartella per ogni tipologia:
	
		<img src="images\generate_all_exercises1.png" width=500>
		
	- A questo punto, apri Jupyter nel browser con il comando `jupyter-notebook` per controllare una a una tutte le sottocartelle:

		<img src="images\generate_all_exercises2.png" width=400>
		
		Ogni tipologia conterrà una sottocartella per ogni istanza (per ogni file .yaml che avevi definito):
		
		<img src="images\generate_all_exercises3.png" width=400>
		
		Ogni istanza conterrà una sottocartella per ogni modalità di sottoposizione disponibile:
		
		<img src="images\generate_all_exercises4.png" width=400>
		
	- Verifica il corretto funzionamento di ogni foglio Jupyter e fai le dovute modifiche ai file .yaml o agli script se noti qualcosa che non va.

6. Ora la tua collezione è pronta. </details>



<details><summary>Come generare i temi d'esame di un appello data la lista di studenti iscritti</summary>

1. Supponi che la data dell'esame sia YYYY-MM-DD. Se già non l'hai fatto, crea una nuova collezione di esercizi seguendo le istruzioni riportate sopra alla voce "Come creare i nuovi esercizi e in quale formato".

2. Nella cartella students_lists dovresti avere gli script `start_from_esse3_xls_students_file.sh` e `add_chiavi_al_csv_file.py`:

	<img src="images\students_list1.png" width=500>
	
3. Al momento (marzo 2021), la lista di studenti iscritti all'appello di Ricerca Operativa è scaricabile da Esse3 dal Prof. Romeo Rizzi in formato .xls. Copiala nella cartella students_lists\YYYY-MM-DD e controlla che abbia il nome `ListaStudentiEsameExport.xls`.

	<img src="images\students_list2.png" width=500>

4. Digita `.\start_from_esse3_xls_students_file.sh YYYY-MM-DD`:

	<img src="images\students_list3.png" width=500>
	
5. Dovresti avere generato i due file `lista_studenti_iscritti.csv` e `lista_studenti_iscritti_con_chiavi.csv`, che trovi nella cartella YYYY-MM-DD:
	
	Nell'esempio dove la data è 2020-09-30:
	
	<img src="images\students_list4.png" width=350>
	
6. Torna nella cartella principale `esami-RO-public` e digita `python generate_all_exams_given_list.py YYYY-MM-DD`:

	<img src="images\generate_exam1.png" width=500>

7. Sarà generata così, nella cartella principale `esame-RO-public`, la cartella `shuttle` contenente tutti i temi d'esame desiderati, uno per studente:

	<img src="images\generate_exam2.png" width=500>
	
	Inoltre, sarà generato anche il file `all_exercises_list_YYYY-MM-DD.csv` che riporterà, per ogni studente, l'istanza assegnata di ogni tipologia.
	
8. I tuoi temi d'esame per la data YYYY-MM-DD sono pronti! Puoi inviare a ogni studente la sua relativa cartella manualmente oppure puoi sfruttare gli script definiti [qui](https://github.com/romeorizzi/download_upload) per caricare la cartella shuttle sui server dell'Università di Verona e inviarli poi in maniera automatica (verifica tuttavia se hai i permessi per farlo!).

</details>