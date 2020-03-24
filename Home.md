Welcome to the EARMO implementation wiki!

# Introduction
[EARMO](https://moar82.github.io/EARMO/) (Energy-Aware Refactoring Approach for Mobile Apps) is an anti-pattern correction approach that accounts for energy consumption when refactoring mobile anti-patterns. It was published in IEEE Transactions of Software Engineering Journal.

This document contains an explanation of how to setup and use EARMO.
EARMO is implemented as a Java console executable file. Based on the energy delta's derived from  a preliminary study using an electronic bench, and a dataset of 20 Android apps, we can optimize energy consumption of mobiles apps and design quality.  What EARMO does is to suggests developers a sequence of refactoring operations to improve the design quality of an Android app, without changing the functionality.  If applied, the suggested refactoring operations  correct the following software anti patterns: Blob, Lazy class, Long parameter List, Spaghetti code, Refused Parent Bequest Speculative generality; and the following Android energy smells: Binding Resources too early, releasing resources too late, internal getter and setters, and HashMap usage.
 
The refactoring sequence generated follows an order that maximize the design quality improvement, eliminates the existence of conflict among refactoring operations, and reduce energy consumption.  Since this is a multiobjective problem, EARMO may generate more than one solution, which is non-dominated in terms of anti-pattern occurrences, and energy consumption.

You can safely run EARMO on your code, as it does not require to modify the code to generate the sequences of refactorings.

# Installation Guide
**Software requirements**

To install RefGen, it is necessary to comply with the following conditions:
* Java Standard Edition Development Kit 1.8
* Windows 10 or Scientific Linux have been already successfully tested
* The source code of the Android APP
* The **energy consumption (E0)** of your APP in Joules, which is a typical usage of the app in question. It is possible to measure this using software.  

**Setup and quick run**

If the above mentioned requirements are met, EARMO can be executed following the steps below:

1. Download [EARMO executable](https://moar82.github.io/EARMO/earmo_executable/earmo_executable.zip)
2. Download the [deltas of energy consumption](https://moar82.github.io/EARMO/earmo_executable/deltas.txt)
3. Extract the content of [EARMO executable](https://moar82.github.io/EARMO/earmo_executable/earmo_executable.zip) in in the root folder of the android app you want to analyze.
4. Copy **E0** as text file in the root of the android app you want to analyze
6. Set the paramters for the **RefactoringStandarStudyAndroid.prop** file (see below)
5. Run the following command from the bash terminal `bash testingStudy.sh` or `java -jar  RefactoringStandarStudyAndroid.jar RefactoringStandarStudyAndroid.prop` for Windows, in the App's root folder

# Understanding the configuration file **RefactoringStandarStudyAndroid.prop**

The config.prop contains different parameters to execute RefactoringStandarStudyAndroid.Jar

First, it is important to mentioned that in our experiments we used [dex2jar tool](https://sourceforge.net/projects/dex2jar) in order to extract the Java source code from a *.apk file (Android app).

To change the path of the app you want to analyze replace <p> in pathProjecttoAnalize key to the path of the app's root folder.

Example: /your_folder/air.air.air.com.tabc.gsn-2014_5_11-dex2jar/air.air.air.com.tabc.gsn-2014_5_11-dex2jar/air.air.air.com.tabc.gsn-2014_5_11-dex2jar.jar

Set  **outputDirectory key** to the path where you want to store the results of the refactoring process

Ensure that the key generateFromSourceCode is set to `generateFromSourceCode=2` for analyzing  .jar files.
`generateFromSourceCode=0`works for .class files (extracting the content of the jar file to a new folder)

And the type of anti-patterns you want to detect:

`detectedAntipatterns=LargeClassLowCohesion,Blob,RefusedParentBequest,LazyClass,LongParameterList,SpaghettiCode,SpeculativeGenerality,BindingResources2Early,ReleasingResources2Late,InternalGetterAndSettersAndroid,HashMapUsageAndroid`

Set `independentRuns=n`, where n is the number of independent execution runs you want to perform.  Remember that EARMO uses metaheuristics techniques which generate different solutions every time you execute it, so you need to perform several runs in order to have statistical confidence of the results. 

Set **androidEnergyDeltas** key with the path to the [deltas of energy consumption file](https://moar82.github.io/EARMO/earmo_executable/deltas.txt) in the app's root folder
Example:  `androidEnergyDeltas=deltas.txt`

Replace **energyOr** with E0's path.  E0 is the original App energy usage in Joules, expressed in double format.  For example: E0.txt with the real number 21.28127 in the first line.  This example is based on Android's calculator.

**We provided a file with E0 for the 13 apps validated (Table 14 of the paper), called E0_forTable_14.txt

# Interpreting the results

Below we present a sample of one execution of MOCell algorithm. This file will be created in the app's root folder if the parameters were correctly set, and there were no exceptions.

```
Number of classes in the original system: 43
 Number of refactoring opp. 196
Original anti-pattern count
7 solutions for LargeClassLowCohesion in  in 119 ms.
2 solutions for Blob in  in 4 ms.
8 solutions for RefusedParentBequest in  in 12 ms.
3 solutions for LazyClass in  in 12 ms.
0 solutions for LongParameterList in  in 11 ms.
5 solutions for SpeculativeGenerality in  in 3 ms.
0 solutions for BindingResources2Early in  in 1 ms.
14 solutions for InternalGetterAndSettersAndroid in  in 3 ms.
0 solutions for HashMapUsageAndroid in  in 2 ms.
OriginalFitness: 0.9069767441860466
fitness:-0.9941860465116279 16.973195317514154  total Nodes:73 ref.success:-1 ref.failed:-1
Num. of evaluations: 0
Best solution defect count
6 solutions for LargeClassLowCohesion in results-MOCell-0-p50 in 158 ms.
0 solutions for Blob in results-MOCell-0-p50 in 3 ms.
2 solutions for RefusedParentBequest in results-MOCell-0-p50 in 7 ms.
0 solutions for LazyClass in results-MOCell-0-p50 in 3 ms.
0 solutions for LongParameterList in results-MOCell-0-p50 in 2 ms.
0 solutions for SpeculativeGenerality in results-MOCell-0-p50 in 2 ms.
0 solutions for BindingResources2Early in results-MOCell-0-p50 in 1 ms.
0 solutions for InternalGetterAndSettersAndroid in results-MOCell-0-p50 in 2 ms.
0 solutions for HashMapUsageAndroid in results-MOCell-0-p50 in 3 ms.
Sequence:97, 7, 45, 184, 68, 194, 172, 13, 104, 84, 62, 125, 94, 52, 174, 32, 133, 50, 140, 162, 39, 48, 9, 116, 21, 28, 41, 38, 35, 51, 80, 27, 2, 43, 17, 31, 196, 8, 12, 40, 1, 3, 10, 191, 187, 20, 19, 190, 34, 195, 22, 29, 15, 16, 36, 188, 37, 72, 25, 30, 47, 4, 33, 26, 42, 120, 122, 158, 117, 123, 119, 150, 151
```

Typically you will be interested in the following line:
`fitness:-0.9941860465116279 16.973195317514154  total Nodes:73 ref.success:-1 ref.failed:-1`

The first real number after **fitness:** is the result of **Equation 5** in the paper.
The second real number after the space is the estimated energy consumption of the app in Joules after applying the refactoring sequence.
**total Nodes** is the number of refactorings in the sequence.

You are also provided with the refactoring sequence applied:
`Sequence:97, 7, 45, 184, 68, 194, 172, 13, 104, 84, 62, 125, 94, 52, 174, 32, 133, 50, 140, 162, 39, 48, 9, 116, 21, 28, 41, 38, 35, 51, 80, 27, 2, 43, 17, 31, 196, 8, 12, 40, 1, 3, 10, 191, 187, 20, 19, 190, 34, 195, 22, 29, 15, 16, 36, 188, 37, 72, 25, 30, 47, 4, 33, 26, 42, 120, 122, 158, 117, 123, 119, 150, 151`

The numbers represent the ID of the refactoring generated for the app in question. You will find the complete list of refactorings in  **refactoringList-.txt** file 


## Other folders and files generated
Note that subfolders created after executing EARMO, named _R_, _data_, _latex _and _referenceFronts _are generated by JMetal Framework. For further information visit [JMetal Framework](https://sourceforge.net/projects/jmetal/files/jmetal4.5/jmetal4.5.userManual.pdf/download).

# References

[EARMO website] (https://moar82.github.io/EARMO/)
