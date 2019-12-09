## Könyvtárstruktúra

* my-hotel-client
  * app
  * assets
    * img
  * domain
* src
  * main
    * java
      * hu.elte.myHotel
        * controller
        * model
        * repository
        * security
    * resources
  * test

## Végpontok

* **Get /** főoldal
* **GET /login** bejelentkő oldal
* **POST /login** bejelentkezés
* **GET /logout** kijelentkezés
* **GET /bookings** foglalások listázása
* **GET /bookings/:id** egy foglalás részletesen
* **GET /gallery/:id/edit** egy foglalás szerkesztése (csak az admin számára)
* **GET /bookings/new** új foglalás
* **POST /bookings/new** új foglalás felvétele
* **GET /gallery** képgaléria a hotelről
* **GET /service** a hotel szolgáltatásai
* **GET /about** kapcsolat

A Foglalások oldalon az eddigi foglalásokat listázza ki az oldal, közülük az állapotuk szerint válogatni is lehet. Ha a felhasználó az egyikre rákattint, egy külön oldalon az összes részletet megjeleníti az alkalmazás; ha pedig a felhasználó admin, innen szerkeszteni is tudja az adott foglalást.

## Fejlesztőkörnyezet beállítása

1. Node.js telepítése
2. my-hotel-client mappába való belépés
3. npm install parancs indítása
4. npm start parancs indítása

## Adatbázis

![UML](./images/adatbazis.jpg)
