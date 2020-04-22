# Structural alignment project

<form action="/action_page.php">
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname"><br><br>
  <label for="lname">Last name:</label>
  <input type="text" id="lname" name="lname"><br><br>
  <input type="submit" value="Submit">
</form>


## The aim of the project
The aim of this project is to extend Victor library. The added function calculate the best superimposition of two molecules and various metrics for define the quality of the find superimposition. The rotation method implemented is the kabsch method. The final result is an executable file named "PdbAlignment".

## Prepare your computer and installation
To use PdbAlignment is necessary to download and install eigen library.
To start to go on [Eigen website](http://eigen.tuxfamily.org/index.php?title=Main_Page) and download the library. The program compile with the last version at this moment (3.2.5), but it probably will work also with the newer versions (see the note `6` for the GPL version). So download eigen (in any one of the compressed formats) and decompress it on your computer. Note that for all the releases the name of the compressed eigen folder is different. In this example we used the released named "eigen-eigen-bdd17ee3b1b3".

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

They give back also the first molecule rototrasled and the second in the original position (in pdb format). Furthermore for Maxsub, GDT and TMScore is also returned the range of amino acids corresponding to the best superimposition found.

## Implementation details
The project add to the Victor library the class SuperImposition and Rotator. The first provide the code for calculate the four metrics. The second is only an abstract class. Its aim is to provide a general method to give back the best rototraslation that minimize the RMSD between two given sets. In particular the developed rotation method is the kabsch method, but having used an abstract class during the development, add a new method becomes very easy.

In these two classes has been used the Eigen library. The principal reason is the reuse of the svg decomposition in the kabsch method and in general the utilities provided for the matrices manipulation.

About the tests, the PdbAlignment output values have been tested with the output values of the programs `1` and `4`. These have been wrote by the autors of the papers where the four methods are defined. About the input of the tests have been used two proteins taken from [CASP11 predictions](http://predictioncenter.org/download_area/CASP11/predictions/). These molecules have been choosen because the proposed input files "15C8_H_input.pdb" and  "25C8_H_input.pdb" are read by the class PdbLoader in a different way from the programs `1` and `4`(some amino acids are ignored). Practically there is no visible difference in the rototrasled molecules, but the little difference in output values could have distort the tests.

### Features of the individual methods
1. RMSD method returns the value of the rmsd after the application of the rotation obtained from the kabsch method. The values returned by this method are in agreed with the rmsd values returned by maxsub program of Fischer D. `1`;

2. Maxsub method is implemented how described in `2`. This method gives back values really close to the values returned from maxsub program of Fischer D. `1`. In particular the values are correct for a distance of 3.5 Angstron and have an error of the order of 10^(-2) for different distances;

3. Gdt method is implemented how describe in `3`. The error of this method is in the order of 10^(-2) comparing with the online program `4`. Moreover this method gives back more then one couples of molecules. In particular four couples, that is one for every research computed during its execution;

4. TMScore method is implemented how describe in `5`. The error of this method is in the order of 10^(-2) comparing with the online program `4`;

About the error associated to the implementation it could consider acceptable. This because, how described in `3`, there is not a standard way to implement this methods and every executable probably return different values.

Maxsub, GDT and TMScore have also an extra feature. PdbAlignment take in input only molecules with the same length, but the three methods take in also input a vector of couples. These couples represent an alignment of the amino acids of the two input molecules. So in the perspective of developing a new method that will take in input molecules with different length, the vector of couples may be regarded as the alignment of the two input molecules. At this moment the executable PdbAlignment uses like vector of couples an hard coded vector with all the ordered couples namely (1,1), (2,2), (3,3), ecc... So is considered the alignment one to one.

## Tutorial
The parameter take in input from PdbAlignment are of four type:

1. `-i` (mandatory), this parameter recognises the input files. You must enter the paths of two pdb files after this parameter;

2. `-r,-m,-g,-t` (at least one between parameters `2` and `3` mandatory), these parameters correspond to the four methods implemented. You can type one or more of these letters and in the terminal it will be printed the value for the related metrics. Moreover in the current directory it will be saved the output pdb file and (for the last three methods) the range of amino acid corresponding to the best superimposition;

3. `-R,-M,-G,-T` (at least one between parameters `2` and `3` mandatory), these parameters correspond to the four methods implemented. Using these capitals letters the calculations performed are the same of small letters, but there is no outputs in the terminal. Moreover if you use a combination of small letters and capitals letters, then in the current folder only the files associated to the capitals letters are saved;

4. `-x`(optional), this parameter is associated with the rotation method. It is not mandatory because there is only one rotation method implemented and so the kabsch method has become the default method. However the name of the rotation method must to be typed after the parameter.

In particular the output files are as follows:

1. The pdb file are composed of two proteins: the first protein given in input rototraslated and the second protein in the original position. The name of the file is formed by the name of the method follow by the word "output";

2. The file containing the range of amino acids with inside a list of couples. Note that only the amino acids of the best subset found are included, so the couples are ordered but, correctly, there may be some gaps inside the file, due to the amino acids not included in the best subset. The name of the file is formed by the name of the method followed by the words "Alignment Output";

### Pratical example

The two protein are called:
* "15C8_H_input.pdb";
* "25C8_H_input.pdb".

We want to get (printed in the terminal) the rmsd and maxsub values between the two proteins, but only the maxsub output files. So we type in the terminal (supposed PdbAlignment executable and pdb files are in the current folder):

`./PdbAlignment -i 15C8_H_input.pdb 25C8_H_input.pdb -r -m -M`

The output in the terminal is the follow:

`The rmsd value is': 2.87163`

`The maxsub value is: 0.855031`

In the current folder are saved two files named:
* "maxsuboutput.pdb";

* "maxsubAlignmentOutput";

About the two file you can see in the following images:

* the two originals proteins (the first in green and the second in light blue);

* the first protein rototrasled and the second in the original position. Note that now all the two proteins are about in the position of the second protein.


![Original proteins output](https://raw.githubusercontent.com/wiki/StefanoCecconello/Victor/Originals.png)

![Program output](https://raw.githubusercontent.com/wiki/StefanoCecconello/Victor/programOutput.png)

 
## Possible bugs found
This is a list of possible bugs found in Victor:

* The methods Spacer::getAmino() and Group::giveAtoms() cannot be call two times on the same object. If two calls are done all the coordinates of the spacer are wrongly modify;

* The methods Spacer::setRot(r) and Spacer::addRot(r) teorically applies a rotation to the spacer of invocation. But in the code of these methods only the first amino acid, of the spacer, is rotated;

* Using the option noConnection of PdbLoader set on false, the output pdb file is wrong. This probably happend when the parameter Atom::trans is modified using the method Atom::setCoords. Moreover the problem is probably correlated to the use of Atom::setCoords with cyclic amino acids;

* Using the option noConnection of PdbLoader set on true, the output pdb file is wrong. This problem happend whenever PdbLoader is used and simply doing the read and the save of a pdb file. What happens is that some atoms have wrong coordinates. This is probably related to the incorrect use of the methods AminoAcid& Spacer::getAmino(unsigned int n) and const AminoAcid& Spacer::getAmino(unsigned int n) const in the PdbLoader procedure. Also note that if some amino acids have a wrong position, using PdbAlignment, this is due to this error in the PdbLoader of the library.

## References

1. This program is downloadable from [http://fischerlab.cse.buffalo.edu/maxsub/](http://fischerlab.cse.buffalo.edu/maxsub/);

2. Siew N, Elofsson A, Rychlewski L, Fischer D., "MaxSub: an automated measure for the assessment of protein structure prediction quality";

3. Michal Jamroz and Andrzej Kolinski, "ClusCo: clustering and comparison of protein models";

4. This program is usable on [http://zhanglab.ccmb.med.umich.edu/TM-score/](http://zhanglab.ccmb.med.umich.edu/TM-score/);

5. Y. Zhang, J. Skolnick, "Scoring function for automated assessment of protein structure template quality";

6. For a version of Eigen with a GPL licenze go to the page [http://eigen.tuxfamily.org/index.php?title=Special%3AAllPages&from&to&namespace=100](http://eigen.tuxfamily.org/index.php?title=Special%3AAllPages&from&to&namespace=100) and download a version previous of 3.1.1, the project has been tested with eigen 3.0.6.
