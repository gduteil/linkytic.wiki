Lors du passage du mode historique au mode standard des nouveaux capteurs sont créés et ne sont plus liés aux anciens.
Pour les raccrocher, une solution est d'utiliser le plugin SQLite Web pour executer ces requêtes (en ayant fait une sauvegarde avant bien sûr) :

Old : sensor.linky_index_option_base

New : sensor.linky_energie_active_soutiree_totale
 
-- Add last sum from old sensor to all new sensors values (long term)

`` 
UPDATE statistics SET sum=sum+(SELECT sum from statistics WHERE metadata_id=(SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_index_option_base')  ORDER BY sum DESC LIMIT 0,1) 
WHERE metadata_id=(SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_energie_active_soutiree_totale')
``
 
-- Add last sum from old sensor to all new sensors values (short term)
 
``
UPDATE statistics_short_term SET sum=sum+(SELECT sum from statistics_short_term WHERE metadata_id=(SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_index_option_base')  ORDER BY sum DESC LIMIT 0,1) 
WHERE metadata_id=(SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_energie_active_soutiree_totale')
``
 
-- Move old values to new sensor (long term)
 
``
UPDATE or REPLACE statistics SET metadata_id = (SELECT id FROM statistics_meta WHERE  statistic_id = 'sensor.linky_energie_active_soutiree_totale') 
WHERE  metadata_id = (SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_index_option_base')
``

-- Move old values to new sensor (short term)

`` 
UPDATE or REPLACE statistics_short_term SET metadata_id = (SELECT id FROM statistics_meta WHERE  statistic_id = 'sensor.linky_energie_active_soutiree_totale') 
WHERE  metadata_id = (SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.linky_index_option_base')
``