
REP1:
    -inicijalizacija projekta(promenjiva,callB fje,postavljanje osnovnih struktura..)
    -iscrtavanje kord. sistema
    -postavljanje tacke gledista

![Slika rep1(kord. sistem)](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep1/Screenshot%20from%202019-08-19%2017-25-07.png)






REP2: 
-postavljanje puta po kome ce prepreke da nadolaze 
-postavljanje kurzica(koji predstavlja auto(kasnije ce biti nacrtan autic)) na centru puta


![REP2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep2/Screenshot%20from%202019-08-19%2017-53-28.png)



REP3:
    -promenjive koje su bile stelovane sada postaju globalne
    -ubacujemo kretanje auta u levo i desno
    -animacija kretanja tako sto put ide ka autu
![rep3 1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep3/1.png)
![rep3 2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep3/2.png)
![rep3 3](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep3/3.png)
![rep3 4](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep3/4.png)



REP4:
    -vizuelni dodatak da se tacka gledista pomera sa kretanjem auta
    -dodavanjem druge ravni koja nailazi iza prve kako bi vizuelno bilo lepse animirano kretanje
    -sitne promene kod promenjivih i konstrukcija globalnih promenjivih za neke koje su ranije  
    bile nasumicno ubacene

![rep4 1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep4/1.png)
![rep4 2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep4/2.png)
![rep4 3](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep4/3.png)

REP 5:
    -ubacivanje prepreka koje nadolaze (kasnije ce biti ulepsane :D)
    -u narednom reportu pravimo koliziju sa preprekama 

![Rep 5 1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep5/1.png) 
![Rep 5 2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep5/2.png)
![Rep 5 3](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep5/3.png)



REP 6:
    -ubacena je jednostavna kolizija koja treba da se unapredi
    -efekat je ubrzavanje auta
    -vizuelno nema previse promena, kada se program pokrene efekat kolizije je ubrzavanje kretanja

![rep 6 1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep6/1.png)


REP 7:
    -ubaceno je okruzenje(kugla)
    -ubacen je skor i trajanje nitra
    -igra organizovana kroz 3 faze u 1. se generise manji broj prepreka, u 2 .malo vise u 3. najvise
    -ubacene su levi i desni ivicnjak
    -nitro malo redizajniran
    -ubacen novcic koji povecava skor i kamen kao smrtonosna prepreka
    -kada se pokupi novcic ili nitro nestaju
    -ubacene dodatne fje za regulisanje svih gore navedenih stavki

![rep7 1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/1.png)
![rep7 2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/2.png)
![rep7 3](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/3.png)
![rep7 4](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/4.png)
![rep7 5](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/5.png)
![rep7 6](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep7/6.png)

REP 8:
    -dodato je osvetljenje i materijali(ivicnjacima su dodati materijali da podsecaju na travnatu podlogu)
    -sredjeni su detalji u vezi kretanja,realnije kretanje,bolje podeseni parametri nitro ubrzanja  i kolizije
    sa preprekama
    -nitro modelovan da se rotira na putu
    -novcicima postavljen materijal da nalikuju na zlato
    -ubacen je high-score koji se ucitava iz datoteke i azurira svaki put kada se rekord u igri obori(HighScore.txt)
    -modelovan je autic,kada se pokupi nitro menja boju auto kao i okruzenje i smrtonosna prepreka u crvenu
    
OPIS IGRE(DODATAK):
    -igra organizovana u 3 faze
    -u I fazi generise se manji broj prepreka
    -u II fazi generise se vise prepreka
    -u III fazi najvise prepreka
    -nitro daje ubrzanje
    -kada se pokupi nitro svaki poen vredi vise nego inace
    -nitro moze da se pokupi vise puta , time povecavamo njegovo trajanje kao i ubrzanje autica
    -siva prepreka predstavlja kamen i ona je smrtonosna(kada se pokupi nitro menja boju u svetlo crvenu)
    -igra nema kraja, sto veci Score to bolje :)

KOMANDE:
    's' -> zapocinjemo igru
    'a' -> kretanje u levo
    'd' -> kretanje u desno
    'x' -> stopira tajmer
    'esc' -> gasimo igru

![rep 8-1](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep%208%20Final/1.png)
![rep 8-2](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep%208%20Final/2.png)
![rep 8-3](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep%208%20Final/3.png)
![rep 8-4](https://github.com/MATF-RG18/RG1xy-simulacija-automobila-koji-izbegava-prepreke/blob/master/rep%208%20Final/4.png)




