Algorithms to find the first occurrence of a string in ACSII text.

* **Knuth-Morris-Pratt**:

  Finds the first occurance of a pattern in linear time by building a DFA on the pattern.\
  This algorithm can act on a stream of characters as it avoids backtracking.
  

* **Boyer-Moore**:

  Uses the bad character heuristic to improve a brute-force scan. Uses constant additional space. 

* **Rabin-Karp**

  Matches the target pattern in linear time by comparing successive hashes.\
  This is the Los Angelese variant of the algorithm, which can be recast into the Monte-Carlo variant.



