Salut Pascal,

Je te fais un point sur la reproduction du papier.
(C'est un peu difficile de faire en message WhatsApp simple)
J'ai enfin réussi à reproduire le phénomène ! mais j'ai beaucoup galéré au début, je voulais même d'abord laissé avant de tenir comptes de certains details et remarque et details comme celle de la section 3.3 deuxième paragraphe sur le weight decay.

Ce que j'ai compris et confirmé par les experiences :
![1750400162927](image/README/1750400162927.png)
 Image 1 : Avec weight_decay = 0 et Adam, exactement comme la Figure 1 du papier - le modèle reste en overfitting complet après 1M steps. Train 100%, Test 1.2%.

![1750400285059](image/README/1750400285059.png)
Image 2 : Avec weight_decay = 1.0 et AdamW - GROKKING ! La transition arrive au step 2950, test accuracy passe de 0 à 100% d'un coup.

![1750400312261](image/README/1750400312261.png)
Image 3 : Comparaison des optimiseurs sur différentes fractions de données. AdamW avec WD=1 écrase tous les autres.

Points importants que j'ai compris :
- Le weight decay est absolument crucial, c'est comme s'il est impossible d'avoir le grokking
- AdamW et Adam+weight_decay c'est pas pareil du tout (decoupled weight decay)
- Le warmup_steps=10 dont ils parlent aide pour la stabilité au début mais c'est pas critique, j'ai essayé certains tests dans une autre machine et c'est nettement plus repide
- Le MLP grokke aussi bien que le Transformer, tu avais raison !

Temps de calcul :
J'ai lancé les entraînements mardi vers 4h... Ils tournent encore, donc j'ai pas toujours fini, c'est au niveau de de la section 3.1.1 (LEARNING TIME CURVES), au vu des derniers resultas ca va prendre encore meme deux 3 jours . La division modulaire avec 100k époques etait très long. J'ai dû faire certains tests sur l'addition qui grokke plus vite pour me rassurer que j'etais sur le bon chemin

Difficultés :
Au début je comprenais pas pourquoi ça marchait pas, puis j'ai réalisé que le code reproduisait exactement la Figure 1 (avec WD=0 exprès), aussi la différence subtile entre Adam et AdamW m'a pris du temps à comprendre.


Je suis entrain d'attendre que les opperations soient terminées. 