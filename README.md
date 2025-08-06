# Lec8  : Byte Pair Encoding

Recap :
    - Implement Simple Tokenisation:
        - every word is unique token

BPE :
    - used in chatgpt
    - we will learn this scheme from scratch

Tokenisation Algorithms:
    - word based : 
        - every word is one token
        - problem : 
            - words not present in vocab?
            - user inputs are not present so leads to error
            - OOV : out of vocab words
            - boy and boys will have different tokens
            - similarity not captured
            - English vocab : 170 thousands
    
    - character
        - instead of having words each character is considered as token
        - Vocab size would be equal to alphabets
            - every language has fixed number of characters
        - it has very small vocabloury size
        - Solve OOV problem
        - memory efficient
        - Problem : meaning with words completely lost
            - For example : boy vs boys 
        - Token sequence is much larger than word
        - Tokenisation and modernisation  meaning would be lost Root words lost

    - subword : best of both
        - Rule1: do not split frequently used words into smaller subwords
        - Rule 2 : split the rare words into smaller meaningful subwords
        - For Example :
            - boy should not be splits
            - boys should  be split into "boy" and "s"

        - because boy appear very frequently

Advantage:
    - The subword splitting helps the model learn that different words with same root word as "token" like "tokens" and tokenizing are similar in meaning

    -  helps model to understand that tokenization and medernisarion are made up of different root words but have the same suffix "ization" and are used in same syntactic situations

    - BPE is subword algorithm 1994 it was data compression algorithms : most common paitr of consecutive bytes of data is replated with a byte that does not occur in data
       - Research Paper: A new algorithm for data compression    

    - Example :
        original data: aaabdaaabac
        byte pair occurs the most : "aa" size should always 2
        replace with "z" because z does not occur
        compressed : zabdzabac

        Now we have "ab" will replace by y
        zydzyac
        
        ac remains it only appears once

        we can do with zy

BPE Algorithm : exactly are rule1 and rule2
    - Example: { old 7, older 3, finest 9, lowest 4 }
        1. Preprocessing : augment additional end token "</w>" 
            { old "</w>" 7, older "</w>" 3, finest "</w>" 9, lowest "</w>" 4 }
            root words still not captured
        2. split words in character and count frequency : table shown in table
        3. we will do byte pair coding: we will merge and same iteration again and again as we have seen compression above
            - es appear many times 13 times
            - when we add es we subtract from : (e and s frequency - es frequency)
            - we continously do that
            - now we will see second iteration "est" is another byte bair token
                - est comes 13 times now substract : freq(es) - freq(est)
            - now we look "</w>" token which is "est</w>" which is 13 times

            Why we add "</w>" : it helps us estimate highest pair : it shows root representation

            Condition:
                - Now we will do ol and d because it appear multiple times in 
                - f i n appear same way but it appear one time in vocab so we will not merge them
                - old <w> does not appear many times so we will not merge them
        - we do until we reach final table it is for training models

        Stopping Crieteria:
            - token count or number of iterations we are not covering stopping criteria
        Advantage:
            - its better than word level encoding it solves out of vocabloury problem
            - solve the problem : 
                - root words meanings are captured
                - gives vocab size which is managable
                - used in GPT2- and GPT3
        We use tiktoken library to implement
            - pretty popular in Github
            - method: get_encoding("gpt2")
            - here is <endoftext> things are going
            - look someunknownplace --> byte pair encoding can manage this can somehow encode this
            - english language has 170,000 to 200,000 words
            - for unknown words we do not have special character |unk| because character level and subword encoding 
            
            
