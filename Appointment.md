# Windows cmd
```
curl -b ./cookie_patient1 -X POST "http://localhost:9000/patient/appointment/create" -H "Content-Type: application/json" -d "{\"vaccineCenterId\": \"1\", \"patientId\": \"4\", \"vaccineId\": \"1\", \"time\": \"2019-02-03"\}"
```