# Viikkotehtävä 5: Sääsovellus (Retrofit + OpenWeather API)

Tämä on harjoitusprojekti, jossa opetellaan tekemään verkkokutsuja Android-sovelluksessa käyttäen moderneja työkaluja kuten Retrofit, Coroutines ja Jetpack Compose.

## Tekniikat ja toteutus

### 1. Retrofit – HTTP-pyyntöjen hallinta
Retrofit on sovelluksen "verkkomoottori". Sen avulla määriteltiin rajapinta (`WeatherApi`), joka kertoo millaisia hakuja OpenWeather-palveluun voidaan tehdä. Retrofit hoitaa yhteyden muodostamisen, URL-osoitteiden rakentamisen ja varsinaisen verkkoliikenteen puolestamme.

### 2. JSON-datan muuntaminen dataluokiksi (Gson)
OpenWeather API palauttaa tiedot JSON-muodossa. Käytimme **Gson**-kirjastoa, joka on integroitu Retrofitiin. Se lukee automaattisesti JSON-vastauksen ja "mätsää" sen luomiimme Kotlin-dataluokkiin (`WeatherResponse`). Näin meidän ei tarvitse käsitellä raakaa tekstiä, vaan voimme käyttää valmiita olioita koodissa.

### 3. Coroutines – Taustatyö ja sujuvuus
Verkkokutsut voivat kestää hetken, eikä niitä saa ajaa käyttöliittymäsäikeessä (UI thread), koska se jähmettäisi sovelluksen. Käytimme **Coroutines**-kirjastoa (`viewModelScope.launch`), jotta API-kutsu tehdään taustasäikeessä. Kun data saadaan, se palautetaan turvallisesti UI-säikeelle ja näyttö päivittyy heti.

### 4. UI-tila ja Jetpack Compose
Sovelluksen tilaa hallitaan `WeatherViewModel`-luokassa olevalla `WeatherUiState`-dataluokalla. 
* **ViewModel** pitää tallessa tiedon siitä, ladataanko parhaillaan, tuliko virhe vai onko meillä säädataa.
* **Compose** tarkkailee tätä tilaa automaattisesti. Kun tilassa tapahtuu muutos, Compose "piirtää" näkymän uusiksi (recomposes) ja näyttää esimerkiksi latausympyrän tai sääkortin.

### 5. API-avaimen suojaaminen
Tietoturvan vuoksi API-avainta ei kovakoodattu suoraan koodiin:
1. Avain tallennettiin **local.properties**-tiedostoon, jota ei pushata Gittiin.
2. Gradle lukee avaimen sieltä ja lisää sen **BuildConfig**-tiedostoon.
3. Retrofit-kutsu hakee avaimen tästä muuttujasta.

