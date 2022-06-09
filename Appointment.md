# Windows cmd
## A patient finds available vaccines
```
curl -b ./cookie_patient1 -X GET "http://localhost:9000/patient/vaccine/findAvailableVaccines"
```
## A patient finds available appointment time by vaccine center id
```
curl -b ./cookie_patient1 -X GET "http://localhost:9000/patient/appointment/findSlotByVaccineCenterId/1"
```
## A patient creates an appointment
```
curl -b ./cookie_patient1 -X POST "http://localhost:9000/patient/appointment/create" -H "Content-Type: application/json" -d "{\"vaccineCenterId\": \"1\",  \"vaccineId\": \"1\", \"time\": \"time1\"}"
```
## A patient finds all appointments he/she made
```
curl -b ./cookie_patient1 -X GET "http://localhost:9000/patient/appointment/findAll?page=0&size=20"
```
## An admin finds all appointments
```
curl -b ./cookie_admin1 -X GET "http://localhost:9000/admin/appointment/findAll?page=0&size=20"
```
## A nurse finds all appointments
```
curl -b ./cookie_nurse1 -X GET "http://localhost:9000/nurse/appointment/findAll?page=0&size=20"
```



