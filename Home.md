Welcome to the VAXSYS wiki!

## System Admin login:
### MacOS
``` 
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d '{"email": "vaxsysadmin@gmail.com", "password": "Soen6471$"}' --cookie-jar ./cookie_admin
```
### Windows cmd
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d "{\"email\": \"vaxsysadmin@gmail.com\", \"password\": \"Soen6471$\"}" --cookie-jar ./cookie_admin
```
## System Admin creates a nurse account:
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/account" -H "Content-Type: application/json" -d '{"firstName": "Nurse", "lastName": "Number 1", "email": "nurse1@gmail.com", "password": "123456", "role": "NURSE"}'
```
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/account" -H "Content-Type: application/json" -d "{\"firstName\": \"Nurse\", \"lastName\": \"Number 1\", \"email\": \"nurse1@gmail.com\", \"password\": \"123456\", \"role\": \"NURSE\"}"
```
## System Admin creates a vendor account:
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/account" -H "Content-Type: application/json" -d '{"firstName": "Vendor", "lastName": "Number 1", "email": "vendor1@gmail.com", "password": "123456", "role": "VENDOR"}'
```
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/account" -H "Content-Type: application/json" -d "{\"firstName\": \"Vendor\", \"lastName\": \"Number 1\", \"email\": \"vendor1@gmail.com\", \"password\": \"123456\", \"role\": \"VENDOR\"}"
```
## System Admin creates a vaccine information:
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/vaccine" -H "Content-Type: application/json" -d '{"name": "Vaccine2", "description": "Vaccine 2 Description"}'
```
## System Admin creates a vaccine center information:
```
curl -b ./cookie_admin -X POST "http://localhost:9000/admin/vaccineCenter" -H "Content-Type: application/json" -d '{"name": "VaccineCenter1", "address": "Vaccine Center 2 Address", "contact": "4389119834"}'
```
## The vendor1 login:
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d '{"email": "vendor1@gmail.com", "password": "123456"}' --cookie-jar ./cookie_vendor1
```
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d "{\"email\": \"vendor1@gmail.com\", \"password\": \"123456\"}" --cookie-jar ./cookie_vendor1
```
## The vendor1 creates vaccine information:
```
curl -b ./cookie_vendor1 -X POST "http://localhost:9000/vendor/vaccine" -H "Content-Type: application/json" -d '{"name": "Vaccine1", "description": "Vaccine 1 Description"}'
```
```
curl -b ./cookie_vendor1 -X POST "http://localhost:9000/vendor/vaccine" -H "Content-Type: application/json" -d "{\"name\": \"Vaccine1\", \"description\": \"Vaccine 1 Description\"}"
```
## The vendor1 queries vaccine by name:
```
curl -b ./cookie_vendor1 -X GET "http://localhost:9000/vendor/vaccine/Vaccine1"
```
## The nurse1 login:
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d '{"email": "nurse1@gmail.com", "password": "123456"}' --cookie-jar ./cookie_nurse1
```
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d "{\"email\": \"nurse1@gmail.com\", \"password\": \"123456\"}" --cookie-jar ./cookie_nurse1
```
## The nurse1 queries vaccine by name:
```
curl -b ./cookie_nurse1 -X GET "http://localhost:9000/nurse/vaccine/Vaccine1"
```
## The nurse1 queries all vaccines
```
curl -b ./cookie_nurse1 -X GET "http://localhost:9000/nurse/vaccine?page=0&size=20"
```
## Nurse creates an appointment slot for 20:30 at the Vaccine Center with ID 2
```
curl -X POST "http://localhost:9000/nurse/slot" -H "Content-Type: application/json" -d "{\"time\": \"20:30\",\"vaccineCenter\": {\"id\": 2}}" -b ./cookie_nurse1
```
## Patient1 registers account:
```
curl -X POST "http://localhost:9000/home/register" -H "Content-Type: application/json" -d '{"firstName": "Patient", "lastName": "Number 1", "email": "patient1@gmail.com", "password": "123456"}'
```
```
curl -X POST "http://localhost:9000/home/register" -H "Content-Type: application/json" -d "{\"firstName\": \"Patient\", \"lastName\": \"Number 1\", \"email\": \"patient1@gmail.com\", \"password\": \"123456\"}"
```
## Patient1 login:
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d '{"email": "patient1@gmail.com", "password": "123456"}' --cookie-jar ./cookie_patient1
```
```
curl -X POST "http://localhost:9000/home/login" -H "Content-Type: application/json" -d "{\"email\": \"patient1@gmail.com\", \"password\": \"123456\"}" --cookie-jar ./cookie_patient1
```

## Patient1 queries vaccine by name:
```
curl -b ./cookie_patient1 -X GET "http://localhost:9000/patient/vaccine/Vaccine1"
```

## Patient1 creates a new appointment for slot ID 6 with vaccine ID 1:
```
curl -b ./cookie_patient1 -X POST "http://localhost:9000/patient/appointment/create" -H "Content-Type: application/json" -d "{\"slot\": {\"id\": 6},\"vaccine\": {\"id\": 1}}"
```

## Finding Vaccine to a Corresponding Disease:

```
curl -b ./cookie_patient1 -X GET "http://localhost:9000/patient/disease/{disease_name}/vaccine"

```
