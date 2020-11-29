# Analyzing server with SonarQube
A szerver forráskódján a SonarQube eszközzel hajtottunk végre statikus analízist.
### Az analízis eredménye
![BackendSonarQube](https://github.com/kristof12345/SzamitogepBiztonsagHF/blob/master/docs/images/backend/BackendSonarQube.png?raw=true)

A talált hibákat sikeresen javítottuk.
### Analízis eredménye a javítások után
![BackendSonarQubeFixed](https://github.com/kristof12345/SzamitogepBiztonsagHF/blob/master/docs/images/backend/BackendSonarQubeFixed.png?raw=true)

Mivel a kapott biztonsági hibák valójában nem tekinthetők hibáknak, azokat nem javítottuk.

![SecurityHotspotsIsAdmin](https://github.com/kristof12345/SzamitogepBiztonsagHF/blob/master/docs/images/backend/SecurityHotspotsIsAdmin.png?raw=true)
![SecurityHotspotsUserId](https://github.com/kristof12345/SzamitogepBiztonsagHF/blob/master/docs/images/backend/SecurityHotspotsUserId.png?raw=true)

Az IsAdmin és UserId függvények esetén ellenőrzésre kerül, hogy a felhasználó létezik-e, illetve adminisztátor-e, ezért az implementáció valójában helyes.

![SecurityHotspotsLogInjection](https://github.com/kristof12345/SzamitogepBiztonsagHF/blob/master/docs/images/backend/SecurityHotspotsLogInjection.png?raw=true)

A logger esetében pedig nem tekintjük hibásnak a konzolra való logolást.
