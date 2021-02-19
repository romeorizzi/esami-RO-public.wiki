# Istruzioni passo passo per generare un nuovo tema d'esame

In questo repository sono presenti vari script, descritti uno a uno in un'[altra pagina](https://github.com/romeorizzi/esami-RO-public/wiki/Descrizione-degli-script). Se il tuo obiettivo è quello di usarli così come sono, senza modificarli, allora puoi tralasciarne il funzionamento in dettaglio e usarli direttamente come black-box.

Ciò che ti interessa sapere è:

<details><summary>Come creare i nuovi esercizi e in quale formato</summary>
Assumiamo che la data dell'esame sia YYYY-MM-DD.
Se già non l'hai fatto, scarica questo repository aprendo una finestra di terminale e digitando `git clone https://github.com/romeorizzi/esami-RO-public.git` oppure direttamente lo [.zip](https://github.com/romeorizzi/esami-RO-public/archive/master.zip).

## Cartelle necessarie
1. __collection\_YYYY-MM-DD__: contenitore delle istanze possibili; contiene _n_ sottocartelle, una per ogni tipologia di esercizio che sarà inserita nel tema esame; ogni sottocartella deve contenere almeno un'istanza in formato .yaml; _n_ è anche il valore del parametro NB\_EXERCISES nello script _generate\_exam.py_;
2. __students\_list\_YYYY-MM-DD__: contiene dei file .csv con la lista degli studenti iscritti all'appello e le loro chiavi;
3. __img\_YYYY-MM-DD__: contiene le immagini necessarie ad alcune istanze di esercizi nella cartella _collection\_YYYY-MM-DD_;
4. __utils__: indispensabile per ogni generazione, non dipende dalla data dell'esame.
</details>

<details><summary>Come generare un tema d'esame data una lista di studenti</summary>

</details>