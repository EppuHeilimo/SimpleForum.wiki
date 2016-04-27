# Simple Forum
 **Tekijät: Eppu Heilimo**   
 **27.4.2016**   
 **WWW-Palvelinohjelmointi (iim50300) Harjoitustyö**    

### Sisältö
* **1. Johdanto**
* **2. Käytännön totetutus**
   * 2.1 Ominaisuudet
   * 2.2 Toteutus
* **3. Ongelmat, bugit ja jatkokehitys**
    * 3.1. Ongelmat
    * 3.2. Bugit
    * 3.3. Jatkokehitys
* **4. Ajankäyttö**


***

## 1. Johdanto
SimpleForum on WWW-palvelinohjelmointi kurssilla tehty harjoitustyö. Ohjelma on yksinkertaiselle keskustelupalstalle tarkoitettu palvelin rajapinta. Projekti siis ei sisällä laajaa frontend ohjelmointia. SimpleForum sisältää välineet yksinkertaisen keskustelupalstan palvelinpuolen luomiseen. 

## 2. SimpleForum
### 2.1 Ominaisuudet
SimpleForumilla käyttäjille voidaan jakaa oikeustasoja eri boardien sisälle. Esimerkiksi käyttäjä voi olla normaalia käyttäjää korkeampi, jolla on oikeus poistaa tai lukita posteja. Esimerkki versiossa, harjoitustyössä on toteutettu kaikille normaalia tasoa korkeammille käyttäjille oikeus tehdä uusia boardeja. Käyttäjä joka ei ole kirjautunut sisään ei voi tehdä uusia threadeja tai vastata threadeihin. 

### 2.2 Toteutus
SimpleForum on tehty puoliksi olio-ohjelmointia hyödyntäen, mutta se sisältää myös yksinkertaisia julkisia funktioita. Koska projekti on harjoitustyö se on ohjelmoitu erilaisia keinoja testaten. Ohjelman uml-kaaviot löytää [täältä.](https://github.com/EppuHeilimo/SimpleForum/wiki/uml) SimpleForumin tiedontallennus tapahtuu MySQL-tietokantaa käyttäen. Tietokanta sijaitsee JAMKin (JAMK university of applied sciences) labranet palvelimella. Arkkitehtuurista lisää [täällä](https://github.com/EppuHeilimo/SimpleForum/wiki/kuvaus) ja tietokannan ER kaaviot löytyvät [täältä.](https://github.com/EppuHeilimo/SimpleForum/wiki/tietokanta) Ohjelma sisältää Sessio luokan joka käsittelee kaikki session tiedon tallennuksen ja haun. Olio-ohjelmoinnilla toteutettuna on myös tietokanta luokka DataBase, johon on sijoitettu tietokannan käsittely. Koska ohjelma sijaitsee palvelimella, johon on asennettu PHP 5.3, salasanojen hashaukseen käytettiin erillistä frameworkkia nimeltä [PHPass.](http://www.openwall.com/phpass/)

## 3. Ongelmat, bugit, jatkokehitys
### 3.1 Ongelmat
Tietokannan ForumUser taulussa ei ole yksilöivää kenttää jolla voidaan yksinkertaisesti hakea tiettyä postia. Kierretty käyttämällä haettaessa postin nimeä ja lähetysaikaa. Aika voisi periaatteessa olla uniikki sillä ajan tarkkuus on sekunnin tuhannesosissa. 

### 3.2 Bugit
Ohjelman viimeisimmässä versiossa ei ole tullut vastaan bugeja. Ohjelmaa ei ole testattu tarpeeksi. 

## 3.3 Jatkokehitys
Suunitelmaan kuului idea tehdä profiili sivusto ja enemmän admin/moderaattori käyttöliittymään. 

### 5. Ajankäyttö

| Viikko | Mitä tehdään | Aika |
|:----:|:----:|:-----:|
| 13 | Suunnitelua, tehdään mockup -luonnos sovelluksesta ninjamockilla, uml -kaavioita | 5h |
| 14 | Tietokannan suunnitelu ja luonti, Sisäänkirjautuminen, rekisteröinti | 10h |
| 15 | PHP -ohjelmointia, Board, thread, post käsittely | 15h |
| 16 | Profiili, Admin käsittely | 8h |
| 17 | Suunitelman viimeistely githubiin, sivustojen viimeistely, Palautus | 15h |


