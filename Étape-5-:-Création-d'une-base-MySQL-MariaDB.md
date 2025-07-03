<h2 data-start="135" data-end="230">Objectif : créer une base MySQL/MariaDB avec une table <code data-start="196" data-end="215">adresses_logiques</code> pour stocker :</h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Champ | Type | Description
-- | -- | --
id | INT | Clé primaire
adresse_logique | VARCHAR | IP attribuée (ex : 192.168.50.103)
adresse_physique | VARCHAR | Adresse MAC associée
attribuee | BOOLEAN | TRUE/FALSE → est-elle utilisée ?
date_attribution | DATETIME | Quand l’IP a été attribuée

</div></div>