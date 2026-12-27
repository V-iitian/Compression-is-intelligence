# Week 1 lab note — <your name>

## 1. The table

| Text | Order-0 H | Huffman | gzip | bzip2 | xz |
| --- | ---: | ---: | ---: | ---: | ---: |
| english | 4.761| | 3.156| 2.504| 2.848|
| python_code | 4.409| |2.014| 1.913| 1.931|
| random_64 | 6.000| |6.060| 6.053| 6.149|
| hindi_marathi |4.837 | | 4.641| 3.394| 4.002|
|
## 2. Questions from started.ipynb 
### Part 03 :- 
1. gzip beats the order-0 entropy on English and code. How is that possible if entropy is a lower bound?

Soln :- order-0 H is not the the lower bound defined by shannon. Since, Order-0 entropy assumes probability of a character at each position independent of the characters nearby. but that is not the case in real life. if the previous characters are "Mathematic" there is really high probability for the next character to be 's' and it require less bits than that fixed amount because it highly predictable. 


2. Why can no compressor beat ~6 bpc on `random_64`? Look closely: do they even reach 6?

Soln :- Since each character produced by random-64 is equally likely among all 64 chracters so probability of a chracter at any position is $1/2^6$ and by the lower bound. getting below $-log_2(1/2^6)=6$
is impossible.

3. If you added Hindi/Marathi: its bpc is per *character*, but each Devanagari character is 3 bytes of UTF-8. Is per-character even a fair unit for comparing languages?



## 3. Questions (2–4 sentences each)

1. **Ranking.** Rank your texts from most to least predictable. What *kind* of structure makes the top one predictable?
2. **The lower bound that isn't.** Huffman can never go below the order-0 entropy, but gzip does. Explain exactly which assumption gzip violates.
3. **The wrong model.** In 5b, coding English with the Python model cost how many extra bits per character? How close was that to the KL divergence you computed in Part 4? What does this predict about a language model trained on code and then used on Shakespeare?
4. **Huffman's flaw.** For the 99%-`a` source: what k would block Huffman need to get within 5% of the entropy, and how many blocks would the codebook have to cover? Why is that a dead end?
5. **Too good to be true** *(only if you did Part 6)*. Why does the plug-in conditional entropy fall towards 0 as k grows? How would you measure it honestly?
6. **Units** *(only if you added Hindi/Marathi)*. Is bits per *character* a fair way to compare English and Devanagari? Propose a fairer unit and justify it.

## 4. One thing that surprised me

<one or two sentences>

## 5. Expedition

Which expedition, and a link to `expeditions/<E?>/my_work/FINDINGS.md`.

## 6. Bonus (optional)

- Shannon game: who played, how many characters, average guesses, entropy of the guess counts.
- Lowest meaningful gzip text: what it is and its bpc.
