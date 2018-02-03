## Forma di partenza
Sono partita dalla creazione di un plane, l'ho convertito in editable poly e ho selezionato uno degli edge minori e col comando move + shift ho seguito il profilo del componente.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/plane.JPG)

Ho fin da subito dato spessore al piano appena creato avvalendomi del comando shell

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/2%20-%20shell.JPG)

## Parte superiore
A questo punto ho cancellato le facce interne del piano, ho selezionato gli edges e li ho scalati per ottenere la parte più piccola. Ho selezionato prima i vertici della parte orizzontale e col comando make planar li ho allineati, ho poi fatto lo stesso per quelli dello spigolo e della parte verticale.

Una volta ottenuto il bordo della parte più piccola ho selezionato gli edges e li ho mossi e scalati per dare spessore. Ho infine usato il comando bridge per avere la faccia superiore chiusa e mantenere allo stesso tempo la suddivisione data dagli edge.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/3%20-%20parte%20superiore.JPG)

## Fori
Ho utilizzato il comando connect per ottenere i loop da cui ricavare i fori, come si vede nell'immagine seguente.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/4%20-%20inserimento%20loop.JPG)

### Foro inferiore
Per il foro più piccolo ho selezionato il vertice centrale e col comando chamfer ho creato un ottagono. Ovviamente ho fatto questa operazione da entrambi i lati poichè dovevo ottenere un foro passante. Ho quindi cancellato le facce ottagonali e ho usato bridge tra gli edge interni per chiudere lateralmente il foro.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/5b%20-%20foro%20inferiore.JPG)

### Foro superiore
Per il foro superiore invece ho selezionato il loop centrale e col comando chamfer ho creato una forma che si avvicinasse il più possibile al foro che dovevo ottenere.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/5a%20-%20foro%20superiore.JPG)

## Spigoli smussati
Dato che il componente ha gli angoli molto smussati sono intervenuta sui vertici per ottenere uno spigolo più morbido che poi si "aggiustasse" con l'applicazione del turbosmooth

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/6%20-%20angoli%20smussati.JPG)

Ho quindi applicato il turbosmooth

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/7%20-%20turbosmooth.JPG)

e ho portato a 1 il valore crease degli spigoli che volevo al vivo

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/102646_piatta/8%20-%20crease.JPG)
