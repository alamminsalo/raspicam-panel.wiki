Lue ensin [Setup instructions](Setup-instructions)

##Konfiguraatiotiedostot

- Raspicam: /etc/raspicam/config.txt

- Nginx: /etc/nginx/nginx.conf

Nginxille täytyy asettaa konfiguraatiotiedostossa oikea polku sijaintiin, jossa php-sivut ovat.

(Asennusskripti asettaa tämän defaulttina /var/www/php-polkuun, sekä myös siirtää php-tiedostot sinne)


## Paneelin käyttöohje

Oletustunnukset:

- Käyttäjä: admin
- Salasana: password

Etusivulle saavuttaessa näkyy yhteenveto laitteen tilasta (kaikki ominaisuudet eivät ole vielä implementattuja)

Jos olet unohtanut salasanan, login-sivulla on linkki salasanan resettaukseen (tämä vaatii, että olet asettanut emailin config.txt-tiedostoon)

Livekuvan katselu tapahtuu watch-sivulta. Sivulla on yksinkertainen kytkin streamauksen aloittamiseen ja lopettamiseen. Muista kytkeä stream pois päältä (joko päivittämällä sivu tai painamalla Offline-nappia) lopettaessasi katselun, sillä muutoin se jää päälle.

Asetustenvaihtosivulla voit vaihtaa laitteen asetuksia. Sivu lataa arvot suoraan config.txt-tiedostosta, joten voit samalta sivulta myös käydä katsomassa arvot oikeiksi. Salasanan vaihto edellyttää vähintään kuusimerkkistä jonoa password-kentissä.

Kirjautuminen laitteesta ulos tapahtuu logout-linkillä paneelissa.


##Raspicam-palvelun käynnistys ja pysäytys

`sudo service raspicam start`

`sudo service raspicam stop`

##Järjestelmän päivitys

Järjestelmän voi päivittää ajamalla git-kansiossa yksinkertaisesti git pull, joka hakee muutokset projektin git-reposta. Tämän jälkeen asennus uudelleen install.sh-skriptillä.