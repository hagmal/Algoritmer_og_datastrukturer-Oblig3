# Algoritmer og datastrukturer - Oblig 3
Dette er tredje obligatoriske oppgave i faget Algoritmer og datastrukturer. Den ble levert via Github classroom, og er derfor bare kopiert hit. Prosjektstrukturen og klasseskjellettet ble levert av universitetet. Det opprinnelige prosjektet er i tillegg basert på to grensesnitt; Beholder.java og Oppgave.java. Dette har jeg ikke tatt dette med i denne mappen, da disse grensenittene ble levert av universitetet. Ellers er kode som er skrevet under // Oppgave x skrevet av meg.

## Oppgave 1
I oppgave 1 har jeg laget en metode som legger inn en verdi på rett plass i treet. Den starter i roten og søker nedover i treet (med en while-løkke), ved å sammenligne verdien som skal legges inn med verdien i eksisterende noder. Hvis verdien er mindre, går den til venstre, ellers går den til høyre. Når riktig plass er funnet, opprettes en ny node. Hvis treet er tomt, blir den nye noden roten. Ellers blir plassen bestemt i forhold til om verdien er mindre eller større eller lik verdien til foreldrenoden.

## Oppgave 2
I oppgave 2 har jeg laget en metode som teller antall forekomster i treet av en gitt verdi. Starter i rotnoden og søker gjennom treet ved å sammenligne aktuell verdi med verdien på nodene. Hvis verdien er lik nodens verdi, øker telleren og søket forstetter i høyre del av treet. Hvis verdien er mindre enn den nåværende noden, går man til venstre, hvis den er større, går den til høyre. Returnerer telleren med antall forekomster.

## Oppgave 3
Metoden private Node førstePostorden(Node p) finner den første noden i postorden. Den går så langt ned til venstre som mulig, og hvis det ikke finnes noen venstre barn, fortsetter den til høyre. Det returnerer noden når en bladnode er funnet.

Metoden private Node nestePostorden(Node p) finner den neste noden i postorden, etter noden p. Hvis p er roten, returnerer den null. Hvis p har et høyre søsken, finner den første postorden-noden i dette høyre subtreet ved hjelp av metoden over. Hvis det ikke finnes et høyre søsken, returnerer den forelderen til p.

## Oppgave 4
Metoden public void postorden(Oppgave <? super T> oppgave) finner den først enoden i postorden ved hjelp av førstePostorden-metoden. Den bruker en while-løkke for å gå gjennom alle nodene i post-ordenrekkefølge. For hver node utfører den oppgaven ved å kalle på utførOppgave. Neste node i postorden hentes med nestePostorden-metoden. Forsetter til p er null, altså at det ikke finnes flere noder.

Metoden private void postordenRekursiv(Node p, Oppgave<? super T> oppgave) sjekker først om noden har et venstre barn. Hvis den har det, kaller den seg selv med venstre barn som parameter. Det samme for høyre barn. Etter å ha gått gjennom begge subtrærne, utfører den oppgaven på den nåværende noden.

## Oppgave 5
Metoden public boolean fjern(T verdi) fjerner en spesifikk verdi ved å søke gjennom treet fra roten. Har to pekere; nåværendeNode som finner noden som skal fjernes, og forelder som er forelderen til noen som skal fjernes. Når noden er funnet, bruker man hjelpemetoden fjernNode for å fjerne den. Hjelpemetoden private void fjernNode(Node nåværendeNode, Node forelder) tar for seg fire situasjoner; noden har ingen barn, ett venstrebarn, ett høyrebarn eller to barn. Hvis noen har to barn, byttes verdien med den minste noden i høyre subtre, og denne fjernes.

Metoden public int fjernAlle(T verdi) fjerner alle noder med en spesifikk verdi, og teller disse. Har en teller som teller disse, og bruker en løkke som bruker forrige metode til å fjerne verdiene, samtidig som telleren øker for hver fjerning.

Metoden public void nullstill() tømmer hele treet ved å kalle på hjelpemetoden private void nullstill(Node p) med rotnoden, i tillegg til å sette rot og antall til null. Hjelpemetoden private void nullstill(Node p) nullstiller venstre subtre ved å kalle på seg selv, og deretter nullstille pekerne. Det samme på høyre subtre. Til slutt nullstilles verdien til noden og pekerne til forelderen.
