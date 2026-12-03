## Algoritmi di ordinamento non ricorsivi
Su un array d'esempio di n=8 interi:
{3, 10, 45, 2, 50, 7, 9, 13}
### SELECTION SORT:
Ad ogni passo si cerca il minimo della parte ordinata: (In questo caso: 2)
Il minimo si scambia con il primo elemento non ordinato: (2 con il 3: {2, 10, 45, 3, 50, 7, 9, 13})
Si traccia un nuovo limite tra parte ordinata e disordinata, e si ripete il ciclo.
### INSERTION SORT:
Considera il primo elemento sempre ordinato.
Poi prende il primo elemento non ordinato, e lo confronta a ritroso con quelli ordinati.
Se quello prima è più grande si continua a confrontare a ritroso fin quando non si trova dove può stare l'elemento: (3, 10 e 45 sono ordinati. 2 no, quindi l'algoritmo controlla a ritroso dove può inserirlo, 2, 3, 10, 45).
### BUBBLE SORT: