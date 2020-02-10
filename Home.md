## Table of Contents
1. [Problem Statement](#problemstatement)
2. [Solution](#solution)
    1. [Flow of the application](#flow)
    2. [Build the application](#build)
    3. [Run the application](#run)

## Problem Statement <a name="problemstatement"></a>
Create a program that displays how many times a word appears in a file, or across files. The
program will be seeded with an input file where each line in this file, is another file’s relative
path. Each file within the input file, will contain the words needed to be tracked. User should be
able to run the program and see a list of all the words and their respective counts. The program will
need to quickly handle 1000’s lines in the input file and display results in a timely manner.

User should be able to select a word (from the list of words) and display which files the word came
from, display how many times the word showed up in each file and display how many times the
word showed up in total.

## Solution <a name="solution"></a>
1. Main logic of the project is implemented in [WordFrequency](https://github.com/shwetavc/word-frequency/blob/master/src/main/java/org/sample/project/wordfrequency/WordFrequency.java) class.
2. Class [WordFrequencyClient](https://github.com/shwetavc/word-frequency/blob/master/src/main/java/org/sample/project/wordfrequency/WordFrequencyClient.java) is the client class which provides user interaction via command line.
3. Class [WordFrequencyTest](https://github.com/shwetavc/word-frequency/blob/master/src/test/java/org/sample/project/wordfrequency/WordFrequencyTest.java) contains all the unit tests covering 100% of code in [WordFrequency](https://github.com/shwetavc/word-frequency/blob/master/src/main/java/org/sample/project/wordfrequency/WordFrequency.java) class which has core business logic.

### Flow of the application<a name="flow"></a>
1. On initializing [WordFrequency](https://github.com/shwetavc/word-frequency/blob/master/src/main/java/org/sample/project/wordfrequency/WordFrequency.java) class, it loads the [seeder file](https://github.com/shwetavc/word-frequency/blob/master/src/main/resources/seederfile).
2. For [each file](https://github.com/shwetavc/word-frequency/tree/master/src/main/resources) mentioned in [seederfile](https://github.com/shwetavc/word-frequency/blob/master/src/main/resources/seederfile), populate the words separated by a regex pattern in a Map. This map is a collection of `String Key (word)` and `Map Value (fileName, frequency)`. The `Map Value` is a collection of `String Key (fileName)` and `Integer Value (frequency)`.
        <p>Example- </p>
        <pre><code>{'hello',{{file1,5},{file2,3},{file3,1}}}</code></pre>
        which essentially means-
        Word `hello` appears `5` times in `file1`, `3` times in `file2` and `1` time in `file3`
3. Once the Map is loaded at the beginning, rest of the user interaction is just retrieving values from the loaded Map.
        <p>Example- </p>
        <pre><code>

        Available operations:
        1. Print all words frequency
        2. Print frequency details of a word
        3. Exit
        Enter option # to perform operation: 1

        aware
        total frequency -> 2

        can
        total frequency -> 66

        hair
        total frequency -> 1

        Longbourn
        total frequency -> 7

        marriage
        total frequency -> 4

        eligible
        total frequency -> 3
        
        Available operations:
        1. Print all words frequency
        2. Print frequency details of a word
        3. Exit
        Enter option # to perform operation: 2

        Enter word to get frequency details: Longbourn
        Longbourn
        frequency in inputfile2 -> 2
        frequency in inputfile5 -> 2
        frequency in inputfile1 -> 3
        total frequency -> 7

        Available operations:
        1. Print all words frequency
        2. Print frequency details of a word
        3. Exit
        Enter option # to perform operation: 3
</code></pre>

### Build the application <a name="build"></a>
<p></p>
<pre><code>git clone https://github.com/shwetavc/word-frequency.git</code></pre>
<pre><code>cd word-frequency </code></pre>
<pre><code>mvn clean install </code></pre>


### Run the application <a name="run"></a>
<p></p>
<pre><code>java -jar target/word-frequency.jar
</code></pre>

#### Note:
To make it convenient, application jar is already uploaded [here](https://github.com/shwetavc/word-frequency/blob/master/target/word-frequency.jar) 