Welcome to the GPSI wiki!

Here you will find the instructions on how to use or compile this library.

The package can be either compiled as a NetBeans project, or run directly from the JAR files. In any case, you might need to download the JAR files provided in this [link](http://www.recod.ic.unicamp.br/~jalbarracin/gpsi/gpsi.zip).


## Dependencies

The library depends on the next packages:

+ **JGAP:** Java Genetic Algorithms Package [:link:](http://jgap.sourceforge.net/)
+ **args4j:** Java command line arguments parser [:link:](http://args4j.kohsuke.org/)
+ **BeanShell:** Lightweight Scripting for Java [:link:](http://www.beanshell.org/)
+ **Apache Log4j** [:link:](https://logging.apache.org/log4j/)
+ **Commons Math:** The Apache Commons Mathematics Library [:link:](http://commons.apache.org/proper/commons-math/)
+ **JMatIO:** Matlab's MAT-file I/O in JAVA [:link:](https://sourceforge.net/projects/jmatio/)
+ **Weka:** Data Mining Software in Java [:link:](http://www.cs.waikato.ac.nz/ml/weka/)

Be sure of adding the corresponding versions of the packages to the project. You can get the JAR files [here](http://www.recod.ic.unicamp.br/~jalbarracin/gpsi/gpsi.zip).

## How to use

### Compile

If you want to compile the source code, the most straightforward way is to clone this repository from [Netbeans](https://netbeans.org/kb/docs/ide/git.html#clone). The last version of Netbeans in which this code was tested was the 8.2. The dependency problems can be solved by associating the JAR files provided above.

### Execute

The execution of **gpsi.jar** must include some arguments to work. Here is a [StackOverflow entry](https://stackoverflow.com/questions/9883918/how-change-build-options-in-netbeans) that quickly shows how to add arguments in execution time of the project.

If you go for the command-line option, make sure that you have the next file structure:

```
-root_folder
  |-lib
  |  |- <JAR files of the dependencies>
  |-gpsi.jar

```
The execution command is:

    $ java -jar gpsi.jar <list of arguments> <list of classes>

#### Arguments

With the arguments you can specify things such as the paths to the datasets and details about the GP algorithm. A list of the arguments is presented bellow:

| Flag | Description | Data type | Default value |
|-|-|-|-|
| -dataset | Path to the scene | String |  |
| -out | Path where the results must be saved | String |  |
| -popSize | Population size | int | 10 |
| -numGens | Number of generations | int | 50 |
| -maxInitDepth | Max initial depth of trees | int | 6 |
| -maxDepth | Max depth of trees | int | 100 |
| -maxNodes | Max number of nodes of the trees | int | 500 |
| -crossRate | Crossover probability | double | 0.9 |
| -mutRate | Mutation probability | double | 0.1 |
| -val | Number of individuals used for validation | int | 0 |
| -bootstrap | Number of boostrapped samples during evolution | double | 0 |
| -dumpGens | Whether to save the distribution of samples through generations | boolean |  |
| -score | Distance measure to be considered in the fitness function | String | "None" |
| -errorScore | Threshold of error score to consider a pixel. This value must be in the last spectral band. | double | 0.0 |
| -seed | Seed of the algorithm | long |  |

The flags **-dataset** and **-out** are mandatory, so you always have to specify the paths of the dataset and where you want the results to be stored.

Here are some comments of the non-self-explanatory flags:

+ **-val** asks whether to use the correction strategy with validation set proposed by [Torres et al. 2016](https://www.sciencedirect.com/science/article/pii/S0031320308001623)

After all the flags, you can include the list of classes involved in the algorithm. You must provide only the numbers of the classes in increasing order, e.g.,

    $ java -jar gpsi.jar -dataset /path/to/dataset/ -out /output/path/ 1 2 4

Considers only the classes 1, 2 and 4.

#### Dataset Structure

The GPSI library supports MATLAB datafiles, as most of the [commonest hyperspectral datasets](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes) follow this format. The hyperspectral scene is read from a 3-dimensional matrix of float type, whose dimensions are *height \* width \* n_bands*, the gorundtruth is read from 2-dimensional binary matrices whose dimensions are *height \* width*, so each class must have its associated binary matrix. Additionally, the library demands the data to be separated by folds in explicit folders.

Masks are necessary only when not all the pixels of the scene belong to the same class. In the case where all the pixels of the scene have the same class, the library admits the use of various scenes (3D-matrices).

##### Directory structure for one-scene dataset

In this case, the same scene has pixels that either belong to different classes or do not belong to anyone.

```
-root_folder_of_the_dataset
 |-1
 | |-1.mat
 | |-2.mat
 | |-3.mat
 | |-4.mat
 | |-5.mat
 | |-6.mat
 | |-7.mat
 | |-8.mat
 | |-9.mat
 | |-10.mat
 | |-11.mat
 | |-12.mat
 |-2
 | |-...
 |-3
 | |-...
 |-img.mat
```

For this example we consider three folds and twelve classes. The multispectral scene (3D-matrix) is in the file *img.mat*, at the root folder. Each fold is represented one folder, and each of the folders contains one MATLAB data file per class, containing the masks for each of the classes. The naming conventions are rigid, so it must be followed strictly: the scene must have the name *img.mat*, the folders representing the folds must be named with a number from one to the number of classes, without gaps, and so the masks within each folder.

##### Directory structure for miltiple-scene dataset

In this case, all the pixels of one scene belongs to the same class, so no unique scene in the root folder should exist and, instead of mask files, inside each fold folder, should be a set of folders, each representing one class and, inside of these folders, an unfixed number of files with the scenes (3D-matrices).

```
-root_folder_of_the_dataset
 |-1
 | |-1
 | | |-my_first_scene_of_class_one.mat
 | | |-my_second_scene_of_the_same_class.mat
 | | |-my_third_scene.mat
 | | |-...
 | |-2
 | | |-...
 | |-3
 | | |-...
 | |-4
 | | |-...
 | |-5
 | | |-...
 |-2
 | |-...
 |-3
 | |-...
 ```

Notice that, even thought the name of the folders must be strictly named with the number of the fold and the class, the name of the files containing the scenes has less restrictions, so important information can be used in the names for tracking purposes.