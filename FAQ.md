* Do I use "X" or "Cl" or "Br" or "I" as label for halogens in my rule?
I would suggest *Cl* everywhere. *X* is bad because it can not be used in smiles notation.
At leaast =mod= does not like it:
#+begin_src shell
mod.mod_.InputError: Error in graph loading from smiles string, 'X'.
#+end_src

* Where do I get the latest rules?
Please get the updated, better named and all around fancier rules with:
#+begin_src sh
$ scp -r prak10.bioinf.uni-leipzig.de:~/Documents/corerules/ ./
#+end_src

In there you find a =runAsSets.py=.
Try a
#+begin_src sh
$ cd corerules
$ mod -f runAsSets.py
#+end_src
and after that
#+begin_src sh
$ atril summary/summary.pdf &
#+end_src

For more detail on how to use runAsSets, see [[documentation runAsSets]]

* *MY RULE IS NOT IN THE summary.pdf! WHAT IS WRONG?*
We do not really know but =mod= does not accept your rule.
Please fix it.
Also tell us about it, please.
Come to PRAK05 or PRAK01.

* How do I use these rules?
All reactions are referred to by their respective reaction numbers as given [[https://de.wikibooks.org/wiki/Reaktionsmechanismen_der_Organischen_Chemie][here]]. 
Replace =.= with =_= .
If you want to try reactions 4.5 and 1.1 for example you would do something like
#+begin_src python
strat = (
    >> addSubset(inputgraphs)
    >> repeat[3](revive({r4_5, r1_1}))
)
#+end_src
For a more thorough description see 