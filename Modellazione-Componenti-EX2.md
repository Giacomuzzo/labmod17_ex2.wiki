# Barilotto femmina_100505

## Forma di base
Partendo da questa foto di riferimento, ho iniziato a modellare il componente creando un cilindro di 8 lati.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/ref/100505_barilotto%20femmina.jpg)

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/1%20-%20cilindro.JPG)

## Aggiunta Loop
1. Successivamente ho creato dei loop nel punto in cui il cilindro si sarebbe dovuto modificare: in corrispondenza del foro passante e del taglio sulla faccia superiore.
Avendo selezionato prima i loop verticali ho usato il comando connect per ottenere un loop orizzontale centrale e poi, avendo selezionato quelli orizzontali, ho ottenuto il loop centrale verticale.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/2%20-%20connect%20loop%20centrali.JPG)

2. Arrivata a questo punto ho creato altri due loop orizzontali sempre col comando connect per poter creare il foro.
3. Ho quindi unito i vertici in modo da creare una croce in corrispondenza di dove avrei dovuto forare il cilindro.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/3%20-%20croce%20per%20foro.JPG)

## Foro
1. A questo punto ho selezionato il vertice centrale e ho utilizzato il comando chamfer per ottenere un ottagono per il mio foro. Successivamente ho cancellato la faccia ottenuta (polygon) e ho usato il comando bridge tra gli edge dei fori opposti in modo da avere un foro passante.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/4%20-%20foro.JPG) 

2. Per renderlo più somigliante al componente ho selezionato, aiutandomi col comando ring, gli edge interni al foro e ho usato il comando connect aprendo il menù per controllare meglio il numero di loop di cui necessitavo.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/5%20-%20connect%20interno.JPG)

3. Infine ho selezionato le facce interne al foro (selezionandone una sì e una no) e ho aperto il menù del comando extrude, ho selezionato alla prima voce local e alla seconda ho regolato il valore di estrusione.

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/7%20-%20extrude%20polygon_local.JPG)

## Taglio superiore
A questo punto mi sono concentrata sul taglio superiore.
1. Sempre col comando connect ho creato altri due loop verticali
2. Ho eliminato il polygon sulla faccia superiore del cilindro
3. Ho selezionato i due edge e li ho spostati verso il basso (asse z) tenendo premuto shift
4. Ho usato il comando bridge per unire i due edge appena ottenuti
5. Ho cancellato le due facce laterali in corrispondenza del taglio
6. Ho unito col comando bridge la parte bassa delle facce appena cancellate
7. Ho portato a 1 il valore crease degli spigoli che volevo al vivo

![](https://github.com/Giacomuzzo/labmod17_ex2/blob/master/img/tutorial/100505_barilotto/6%20-%20taglio%20superiore.JPG)


