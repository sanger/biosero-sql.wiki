```sql 

-- Are there any events on a particular run?
-- NOTES: without using both automation_system_id and system_run_id, cost was ~4500
-- with both automation_system_id and system_run_id, cost was ~0.35
-- adding type currently doesnt make a different, maybe add event with other types
-- CHECK: when there are more automation_system_id 's and if the key on this field is worth it, as there may only be 1/2/3 systems
-- CHECK: runs with different event JSON and type
-- CHECK: runs with different systems
SELECT asr.automation_system_id, asr.system_run_id, asr.user_id, re.type, re.event 
FROM biosero_uat.automation_system_runs AS asr
INNER JOIN biosero_uat.run_events AS re
	ON re.automation_system_run_id = asr.id
WHERE asr.automation_system_id = 1
	AND asr.system_run_id = 1
    -- AND re.type = 'info'
;

-- What events are there for a particular run?
-- NOTES: cost ~0.35
SELECT *
FROM biosero_uat.run_events AS re
WHERE re.automation_system_run_id = 1
;

 
-- Source Plate Queries

-- Which samples are on a source place
-- NOTES: when given barcode DS010000002, with 66 total samples are returned, cost was ~23
-- when given barcode DS000410005, with 5 total samples, cost was ~1.7
-- does use expected index
SELECT *
FROM biosero_uat.source_plate_wells AS spw
WHERE spw.barcode = 'DS000410005'
;

-- Which samples on a source plate have not been picked?
-- NOTES: when given barcode DS010000002, with 55 unpicked samples, cost was ~660
-- when given barcode DS000410005, with 1 unpicked samples, cost was ~50
SELECT spw.barcode AS source_barcode, spw.coordinate AS source_coordinate
FROM biosero_uat.source_plate_wells AS spw 
LEFT OUTER JOIN biosero_uat.destination_plate_wells AS dpw 
	ON dpw.source_plate_well_id = spw.id
WHERE dpw.id IS NULL
	AND spw.barcode = 'DS000410005' 
;

-- Which samples on a source plate have been picked? using IN
-- NOTES: when given barcode DS010000002, with 11 picked samples, cost was ~2226
-- when given barcode DS000410005, with 4 picked samples, cost was ~168
-- same query but using INNER JOIN is more performant
SELECT * 
FROM biosero_uat.destination_plate_wells
WHERE source_plate_well_id
IN (
	SELECT spw.id
	FROM biosero_uat.source_plate_wells AS spw
	WHERE spw.barcode = 'DS000410005'
)
;

-- Which samples on a source plate have been picked? using INNER JOIN
-- NOTES: when given barcode DS010000002, with 11 picked samples, cost was ~660
-- when given barcode DS000410005, with 4 picked samples, cost was ~50
SELECT spw.barcode AS source_barcode, spw.coordinate AS source_coordinate
FROM biosero_uat.source_plate_wells AS spw 
INNER JOIN biosero_uat.destination_plate_wells AS dpw 
	ON dpw.source_plate_well_id = spw.id
WHERE spw.barcode = 'DS000410005' 
;

-- Desintation plate queries

-- What destinaiton plate and position has a sample with source plate barcode and position been picked into?
-- NOTES: when given spw barcode DS000410005 and coordinate E9, which has been picked, cost was ~0.35
SELECT *
FROM biosero_uat.source_plate_wells AS spw 
INNER JOIN biosero_uat.destination_plate_wells AS dpw 
	ON dpw.source_plate_well_id = spw.id
WHERE spw.barcode = 'DS000410005' 
	AND spw.coordinate = 'E9'
;

-- CHECK: when using rna_id
-- NOTES: when given spw rna_id RNA-S-00001-00000003, cost was ~431000
-- update rna_id to be <source_plate>_<well>
-- CHECK: is this unique? 
-- CHECK: add index?
SELECT *
FROM biosero_uat.source_plate_wells AS spw 
INNER JOIN biosero_uat.destination_plate_wells AS dpw 
	ON dpw.source_plate_well_id = spw.id
WHERE spw.rna_id = 'RNA-S-00001-00000003' 
;

-- CHECK: when using sample_id
-- NOTES: when given spw sample_id 2c01613b-5f92-44f3-983c-7ce0ec824cbf, cost was ~431000
-- CHECK: is this unique? 
-- CHECK: add index?
SELECT *
FROM biosero_uat.source_plate_wells AS spw 
INNER JOIN biosero_uat.destination_plate_wells AS dpw 
	ON dpw.source_plate_well_id = spw.id
WHERE spw.sample_id = '2c01613b-5f92-44f3-983c-7ce0ec824cbf' 
;

-- Which source plates are used in this destination plate?
-- NOTES: when given barcode DN00000001 or DN00000004, with 2 or 4 source plates, cost was ~67
-- would be interesting to remove the index on the barcode as see how performant it is
SELECT spw.barcode
FROM  biosero_uat.destination_plate_wells AS dpw 
INNER JOIN  biosero_uat.source_plate_wells AS spw 
	ON dpw.source_plate_well_id = spw.id
WHERE dpw.barcode = 'DN00001000'
GROUP BY spw.barcode
;

-- Which source plates are used in this destination plate? Using the view
-- NOTES: when given barcode DN00000001 or DN00000004, with 2 or 4 source plates, cost was ~100
SELECT source_barcode FROM biosero_uat.sample_level_view
WHERE destination_barcode = 'DN00000004'
GROUP BY source_barcode
;

SELECT * FROM biosero_uat.sample_level_view
WHERE destination_barcode = 'DN00001000'
;

   
-- What state is a destination plate in?
-- NOTES: when given barcode DN00000004, where every well is completed, cost was ~67
-- same cost as above, when joining form dpw
-- all dpw are in state completed
-- when not given a barcode, if wanting to find the state of all runs, cost was ~130852
SELECT asr.id, asr.state
FROM  biosero_uat.destination_plate_wells AS dpw 
INNER JOIN  biosero_uat.automation_system_runs AS asr 
	ON dpw.automation_system_run_id = asr.id
WHERE dpw.barcode = 'DN00000004'
;

-- Are there any problems with a destination plate?
-- NOTES: when given barcode DN00000004, cost was ~110
SELECT dpw.barcode, re.type, re.event 
FROM biosero_uat.destination_plate_wells AS dpw
INNER JOIN  biosero_uat.automation_system_runs AS asr 
	ON dpw.automation_system_run_id = asr.id
INNER JOIN biosero_uat.run_events AS re
	ON re.automation_system_run_id = asr.id
WHERE dpw.barcode = 'DN00000004'
GROUP BY re.automation_system_run_id
;
```