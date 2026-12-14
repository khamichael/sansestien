# Sansestien
Dobbeltklik på **index.html** for at åbne prototypen. Hele appen ligger i denne fil og kan bruges offline.

Prototypen åbner i medarbejdernes billedkø. Demodata omfatter syv bogrupper med fem eller seks fiktive beboere i hver. Første gang tilføjes fire fiktive kamerabilleder til køen: en gruppe, to optagelser af samme gruppe og en forbipasserende. Vælg et scenarie under **Sensor-demo** og tryk **Simulér passage**. Det efterligner en optagelse fra kameraet på stien og lægger automatisk billedet i køen. Prøv **To billeder af samme gruppe** for at registrere det ene og afvise det andet. Et afvist billede fjernes uden besøg, point eller publicering. Ved registrering vælger medarbejderen deltagerne og tager stilling til visning på infoskærmene. Sensor og fysisk kamera er simuleret i HTML-filen.

Open **Infoskærm 1** for the podium with up to three of each placed group’s latest approved photos beside its ranking, or **Infoskærm 2** for a pair of pictures. The second screen rotates every 15 seconds. A podium group with no approved photos shows demo illustrations. Browser Back returns from the standalone display.

## Data and scope

The views share localStorage when the browser permits storage for the opened file. The first visit creates fictional groups, residents and recent visits. This demonstration has no authentication, server database, backups or cross-device synchronization. Use fictional data and non-identifying images only.

Each activity stores its participants and group membership at the time of registration. Competition points are calculated per resident per Copenhagen calendar day. Monthly denominators are saved when a month is first encountered, and can be adjusted in Administration. Historical standings are derived from the visit records and those denominators. Editing a visit date records its prior timestamp in local history. Historical backfills in a previously unseen month use the current roster.

The evaluation indicator is a prototype assumption because the brief does not define its formula. It shows the percentage of currently active residents with at least one visit in the 28 days ending on the selected date. Historical roster changes can therefore affect this percentage.

Images stay in this browser. Publication is chosen during registration and can be changed in Administration. Data is intended for a single editing session. Production use requires shared persistent storage, staff authorization and a reviewed consent and retention process.
