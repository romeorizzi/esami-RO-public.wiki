## Descrizione

<details>
<summary>__generate\_all\_exams\_given\_list.py__</summary>

- Usage:

		python generate_all_exams_given_list.py YYYY-MM-DD

- Prerequisiti:
		
	- La cartella students_lists/YYYY-MM-DD/ con i file .csv contenenti le informazioni degli iscritti (vedere [qui]());
	- La cartella collections/RO-YYYY-MM-DD/ con le istanze (vedere [qui]())

- Output: lo script genera la cartella _shuttle_ con i temi d'esame desiderati, invocando per ogni studente lo script _generate\_exam.py_.
</details>

<details><summary>__generate\_exam.py__</summary>

- RIPRENDERE DA QUI

 a partire dalla data d'esame e dalle informazioni anagrafiche di uno studente, genera la sua cartella contenente il tema d'esame compresso in due formati (.zip e .tgz); invoca _n_ volte gli script per generare gli esercizi come fogli Jupyter (2020-07-06: al momento chiama solo _create\_exercise\_free.py_ per aggiungere la modalità di sottomissione libera e strutturata);
 </details>
- __create\_exercise\_free.py__: a partire dalle informazioni di un dato studente e dall'istanza scelta di una certa tipologia di esercizio, genera il singolo esercizio in modalità libera e strutturata;
- __create\_exercise\_verifier.py__: esercizi con verificatori (2020-07-06: non ancora implementato);
- __create\_exercise\_applet.py__: esercizi con applet (2020-07-06: non ancora implementato);
- __generate\_all\_instances\_given\_date.py__: script per generare, in un'unica cartella, tutti gli esercizi di una certa collezione relativa alla data passata come parametro.
- ___map\_generator.py__: funzione per generare la mappa (utilizza  i template html contenuti in /template)
