## Descrizione

<details>
<summary>generate all exams given the students' list</summary>

- Usage:
```bash
    python generate_all_exams_given_students_list.py YYYY-MM-DD
```

- Prerequisiti:
		
	- La cartella `students_lists/YYYY-MM-DD/` con i file `.csv` contenenti le informazioni degli iscritti (vedere [qui](https://github.com/romeorizzi/esami-RO-public/students_lists/) per informazioni, esempi, e script di generazione);
	- La cartella `collections/RO-YYYY-MM-DD/` con le [istanze](https://github.com/romeorizzi/esami-RO-public/wiki/Le-istanze).

- Output: lo script genera la cartella `shuttle` con i temi d'esame desiderati, invocando per ogni studente lo script `generate\_exam\_for\_one\_student.py`.
</details>

<details><summary>generate all exercises given date</summary>

- Usage:
```bash
    python generate_all_exercises_given_date.py YYYY-MM-DD
```
- Prerequisiti:
		
	- La cartella `collections/RO-YYYY-MM-DD/` con le [istanze](https://github.com/romeorizzi/esami-RO-public/wiki/Le-istanze).

- Output: lo script genera la cartella `esame-RO_YYYY-MM-DD_tutti-gli-es`.
</details>

<details><summary>generate exam</summary>

- Questo script viene chiamato da `generate\_all\_exams\_given\_students\_list.py` passando come parametri la data d'esame YYYY-MM-DD e le informazioni anagrafiche di uno studente, genera la sua cartella contenente il suo tema d'esame compresso in due formati (`.zip` e `.tgz`).
- Il tema d'esame conterrà una sottocartella per ogni tipologia specificata in `collections/RO-YYYY-MM-DD`.

1. Lo script sceglie quali istanze di esercizi assegnare a ogni studente, in base alla sua matricola e alla sua data d'esame, attraverso la funzione _extract\_ex_.
2. Crea la nuova cartella relativa al tema d'esame.
3. In seguito chiama la funzione `add\_exercises` che, in base alla tipologia di ogni esercizio, crea una o più delle seguenti sotto-cartelle:
	
	- `modo_libero` (per la modalità libera-strutturata) attraverso la funzione `create\_exercise` codificata nel modulo `create\_exercise\_free.py`;
	- `modo_applet` (per gli esercizi con i grafi), sempre attraverso la funzione `create\_exercise` codificata nel modulo `create\_exercise\_free.py`;
	- `modo_verif` (per gli esercizi dotati di verificatori) attraverso la funzione `create\_exercise` nel modulo  `create\_exercise\_verifier.py`.

4. Una volta creati tutti gli esercizi, lo script aggiunge la mappa d'esame attraverso la funzione `add_map`, che copia nella cartella del tema d'esame lo script `avvia\_esame.py` e poi lancia lo script `map\_generatory.py` per creare il file `.html` della mappa.
5. Attraverso la funzione `add\_graph\_utils`, lo script crea una sotto-cartella con gli script Javascript necessari al funzionamento degli esercizi offerti in modalità applet.
6. Infine, chiama la funzione `create\_archives` per generare gli archivi `.zip` e `.tgz` della cartella del tema d'esame, sfruttando le chiavi dello studente specificate nel file `students_lists/YYYY-MM-DD/lista_studenti_con_chiavi.csv`.
</details>

<details><summary>create exercise free</summary>

- Contiene la funzione `create\_exercise` per la modalità libera-strutturata e per quella con le applet.
	
	1. Legge l'esercizio di cui creare un foglio Jupyter da un file `.yaml` contenuto nella cartella `collections\RO-YYYY-MM-DD\tipologia\tipologiaX.yaml`, dove `tipologia` è il `name` della categoria di esercizio e `tipologiaX` è l'istanza numero X (vedi [qui](https://github.com/romeorizzi/esami-RO-public/wiki/Le-istanze)).
	2. Crea un nuovo foglio Jupyter vuoto.
	3. Inserisce gli import necessari al foglio attraverso le funzioni `insert_mode_free` e/o `insert_needed_import` e/o `insert_graph_import` e/o `insert_user_bar_lib`.
	4. Aggiunge l'intestazione con il `title` dell'istanza mediante `insert_heading`.
	5. Inserisce una cella con la `description1` dell'istanza (ed eventualmente un'altra con la `description2`), corrispondente alla consegna principale dell'esercizio.
	6. Con `insert_tasks`, lo script aggiungono i `tasks` dell'esercizio, singolarmente con la funzione `insert_single_task` (modalità libera-strutturata) oppure `insert_single_graph_task` (modalità applet).
	7. Dopo le richieste, si aggiunge il bottone `Salva & Esporta`.
	8. Il foglio Jupyter viene poi salvato e si inseriscono eventuali sotto-cartelle aggiuntive attraverso la funzione `insert_suppl_folders` (come, per esempio, la cartella `allegati`).
	9. Infine, si salvano i `tags` e il link dell'esercizio (che saranno poi usati nella mappa d'esame).
 </details>

<details><summary>create exercise verifier</summary>

- Contiene la funzione `create\_exercise` per la modalità con i verificatori.
	
	1. In base alla tipologia di esercizio, chiama la funzione `generate_nb` nel generatore corrispondente. Al momento (giugno 2021), tali genratori sono stati meglio separati (ciascun problema deve diventare un oggetto a parte, spendibile e testabile separatamente) e portati nella cartella `problem_types`. I generatori già separati attualmente disponibili in essa sono:

		- `dp\_knapsack\_generator.py`
		- `dp\_lcs\_generator.py`
		- `dp\_poldo\_generator.py`
		- `dp\_robot\_senza\_gemme\_generator.py`
		- `dp\_triangle\_generator.py'`

	2. La funzione `generate_nb` legge l'esercizio di cui creare un foglio Jupyter da un file `.yaml` contenuto nella cartella `collections\RO-YYYY-MM-DD\tipologia\tipologiaX.yaml`, dove `tipologia` è il `name` della categoria di esercizio e `tipologiaX` è l'istanza numero X (vedi [qui](https://github.com/romeorizzi/esami-RO-public/wiki/Le-istanze)).
	3. Crea un nuovo foglio Jupyter vuoto.
	4. Inserisce gli import necessari al foglio attraverso le funzioni `insert_mode_free` e `insert_user_bar_lib`.
	4. Aggiunge l'intestazione con il `title` dell'istanza mediante `insert_heading`.
	5. Inserisce una cella di codice con i verificatori necessari per l'esercizio.
	5. Aggiunge una cella con la `description1` dell'istanza (ed eventualmente un'altra con la `description2`), corrispondente alla consegna principale dell'esercizio.
	6. Aggiunge i `tasks` dell'esercizio, ognuno di essi corredato da una cella dove lo studente potrà inserire la risposta da far controllare al verificatore corrispondente della richiesta.
	7. Crea il dizionario `yaml_gen` contenente le informazioni dell'esercizio compatibili con la modalità libera-strutturata.
	8. Restituisce al metodo `create_exercise` il foglio Jupyter `note` e il dizionario `yaml_gen`.
	9. Si aggiunge il bottone `Salva & Esporta`.
	10. Il foglio Jupyter viene poi salvato e si inseriscono eventuali sotto-cartelle aggiuntive attraverso la funzione `insert_suppl_folders` (come, per esempio, la cartella `allegati`).
	11. Chiama la funzione `create_exercise` dello script `create_exercise_free.py` e aggiungere la modalità libera-strutturata.
	12. Infine, si salvano i `tags` e i link dell'esercizio (che saranno poi usati nella mappa d'esame).
</details>
 
<details><summary>avvia esame</summary>

- Usage:
```bash
    python avvia_esame.py
```
- Prerequisiti:
		
	- Avere attivato l'environment `ROexam`.

- Output: lo script verifica che Python3 sia installato, controlla l'environment attivo, si accerta dell'esistenza del modulo `notebook`; una volta superati i controlli, cerca una porta libera per lanciare Jupyter e un'altra per il server http della mappa, che viene infine aperta in una nuova scheda del browser.

</details>

<details><summary>map generator</summary>

- Modulo per generare la mappa d'esame sfruttando i template contenuti nella cartella `utils\map_templates`:

	- `exercise.html`
	- `footer.html`
	- `header.html`
	- `task.html`.
</details>