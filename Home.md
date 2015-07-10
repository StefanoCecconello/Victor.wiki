# Alignment project

## The aim of the project
The aim of this project is to extend Victor library. The added function calculate the best superimposition of two molecules and various metrics for define the quality of the find superimposition. The rotation method implemented is the kabsch method. The final result is an executable file named "PdbAlignment".

## Prepare your computer and installation
Prepare your computer and installation
To use PdbAlignment is necessary to download and install eigen library.
To start to go on Eigen website and download the library. The program compile with the last version at this moment (3.2.5), but it probably will work also with the newer versions. So download eigen (in any one of the compressed formats) and decompress it on your computer. Note that for all the releases the name of the compressed eigen folder is different. In this example we used the released named "eigen-eigen-bdd17ee3b1b3".

Open the terminal on the folder that has inside the decompressed eigen folder. And type:

`cd eigen-eigen-bdd17ee3b1b3`

Now the procedure is different according to different needs.

To install Eigen on your computer (this operation need root permission) use :

`sudo mkdir /usr/include/eigen3`

`sudo cp -r Eigen /usr/include/eigen3`

To only compile PdbAlignment use (in this example the folder "Victor-master" is place in your home folder):

`mkdir ~/Victor-master/Biopool/Sources/eigen3`

`cp -r Eigen ~/Victor-master/Biopool/Sources/eigen3/eigen3`

After this operations Eigen 3.x is install.

From here onwards the procedure, to compile Victor, is the same described in [Victor wiki](http://protein.bio.unipd.it/victor/index.php/Main_Page).

## Introduction
This project provides four methods to describe the quality of the superimposition of two given proteins. The used metrics are:

1. RMSD;

2. Maxsub;

3. GDT;

4. TMScore.

They give back also the best rototrasled structures found for every methods (in pdb format). Furthermore for Maxsub, GDT and TMScore is also returned the range of amino acids corresponding to the best superimposition found.

## Implementation details
The project add to the Victor library the class SuperImposition and Rotator. The first provide the code for calculate the four metrics. The second is only an abstract class. Its aim is to provide a general method to give back the best rototraslation that minimize the RMSD between two given sets. In particular the developed rotation method is the kabsch method, but having used an abstract class during the development, add a new method becomes very easy.

In these two classes has been used the Eigen library. The principal reason is the reuse of the svg decomposition in the kabsch method and in general the utilities provided for the matrices manipulation.

### Features of the individual methods
1. RMSD method returns the value of the rmsd after the application of the rotation obtained from the kabsch method. The values returned by this method are in agreed with the rmsd values returned by maxsub program of Fischer D. `1`

2. Maxsub method is implemented how described in `2`. This method gives back values really close to the values returned from maxsub program of Fischer D. `1`. In particular the values are correct for a distance of 3.5 Angstron and has an error of the order of 10^(-2) for different distances;

3. Gdt method is implemented how describe in `3` ...

Maxsub, GDT and TMScore have also some extra caratatteristics. The program how describe in

dire che hanno la caratteristica extra di prendere coppie di numeri che sono un allineamento anche se il programma pdbalignment ignora questa caratteristica e da in input la lista (1,1) (2,2) ecc come da capitolato

## Tutorial

## Reference

TODO 
prendi da riferimento la wiki della libreria che hanno fatto loro
Deve essere un tutorial su cosa fa la tua app e su come farla usare agli altri
Quindi qualche riga di descrizione e codice c++ di esempio
Magari anche esempi di output se servono

## Implementation details
TODO(spiegare cosa e stato implementato nel dettaglio. Dire che si e' usato eigen nella versione lgpl come il metodo di rotazione, le 4 metriche e la loro percentuale di errore (con le motivazioni). Dire anche prima come sono strutturate le classi di rotator e derivati. Dire che i 3 metodi piu' complicati prendono in input la lista di coppie come extra al lavoro.


## How to use PdbAlignment
TODO (spiegare come dare in input i vari parametri e come funzionano le lettere maiuscole, dire cosa da in output e come. Spiegare inoltre come devono essere gli input ossia uguali in sequenza e lunghezza)

References:

1) The program is downloadable from [http://fischerlab.cse.buffalo.edu/maxsub/](http://fischerlab.cse.buffalo.edu/maxsub/);

2) "MaxSub: an automated measure for the assessment of protein structure prediction quality", Siew N, Elofsson A, Rychlewski L, Fischer D.

3) "ClusCo: clustering and comparison of protein models", Michal Jamroz and Andrzej Kolinski.