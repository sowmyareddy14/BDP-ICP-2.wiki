Welcome to the BDP-ICP-2 wiki!

Input File :
![](https://github.com/sowmyareddy14/BDP-ICP-2/blob/master/Documentation/sampleinput.png)

(1) Finding the wordcount using MapReduce algorithm :

Code : 

![](https://github.com/sowmyareddy14/BDP-ICP-2/blob/master/Documentation/wordcountcode.png)

The code has mapper class and reducer class : 
Mapper class breaks the string into tokens and each word is counted and stored as a key value pair .
Reducer Class reduces all the key value pairs into one and returns the total word count .

Output : 
![](https://github.com/sowmyareddy14/BDP-ICP-2/blob/master/Documentation/wordcountoutput.png)

(2) Finding the wordcount of words starting with "A" using MapReduce algorithm :
 
Code :
![](https://github.com/sowmyareddy14/BDP-ICP-2/blob/master/Documentation/wordcountofAcode.png)

This code is similar to wordcount code , but this code just collects the words that starts with letter "A" . In this code each token is checked if the word starts with "A" in mapper class and only those words are counted.

Output : 
![](https://github.com/sowmyareddy14/BDP-ICP-2/blob/master/Documentation/WordcountofAOutput.png)