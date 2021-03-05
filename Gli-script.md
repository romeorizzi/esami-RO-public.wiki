## Informazioni principali

<details>
<summary>Generare un tema d'esame a partire da una lista di iscritti all'appello in data YYYY-MM-DD</summary>
</details>
Lo script è
 __generate\_all\_exams\_given\_list.py__: a partire dalla lista di studenti iscritti all'appello in data YYYY-MM-DD, riempie la cartella _shuttle_ con i temi d'esame corrispondenti, invocando per ogni studente lo script _generate\_exam.py_;
- __generate\_exam.py__: a partire dalla data d'esame e dalle informazioni anagrafiche di uno studente, genera la sua cartella contenente il tema d'esame compresso in due formati (.zip e .tgz); invoca _n_ volte gli script per generare gli esercizi come fogli Jupyter (2020-07-06: al momento chiama solo _create\_exercise\_free.py_ per aggiungere la modalità di sottomissione libera e strutturata);
- __create\_exercise\_free.py__: a partire dalle informazioni di un dato studente e dall'istanza scelta di una certa tipologia di esercizio, genera il singolo esercizio in modalità libera e strutturata;
- __create\_exercise\_verifier.py__: esercizi con verificatori (2020-07-06: non ancora implementato);
- __create\_exercise\_applet.py__: esercizi con applet (2020-07-06: non ancora implementato);
- __generate\_all\_instances\_given\_date.py__: script per generare, in un'unica cartella, tutti gli esercizi di una certa collezione relativa alla data passata come parametro.
- ___map\_generator.py__: funzione per generare la mappa (utilizza  i template html contenuti in /template)

## Per generare tutti i temi d'esame di una certa data:
`python generate_all_exams_given_list.py YYYY-MM-DD path_to_students_list.csv`

Check `python generate_all_exams_given_list.py -h` per informazioni più dettagliate sui parametri da passare (in tutti gli script è presente l'help).

### Altre cartelle presenti:
- __script\_instances__: contiene script per generare automaticamente nuove istanze (2020-07-06: al momento ci sono solo _dp\_poldo_ e _dp\_string_ (LCS)); ricevono come parametro la data dell'esame in formato YYYY-MM-DD, in modo da aggiungere i nuovi file alla cartella _collection\_YYYY-MM-DD_ corrispondente;
- __other\_exercises__: istanze di esercizi da controllare e/o sistemare.
- __map__: contiene i file necessari al funzionamento della mappa html che viene generata. Tali file verranno copiati in ogni esame.