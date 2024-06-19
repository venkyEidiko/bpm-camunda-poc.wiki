# API's 👍 

### Start Process Endpoint 👍 

Post Method :  

URL : http://localhost:8080/engine-rest/process-definition/key/Loan-Process/start 

> 

Body : 
{
  "variables": {
    "name": {
      "value": "Venkat",
      "type": "String"
    },
    "age": {
      "value": 27,
      "type": "Integer"
    },
    "gender": {
      "value": "male",
      "type": "String"
    },
    "company": {
      "value": "Eidiko",
      "type": "String"
    },
    "salary": {
      "value": 35000.00,
      "type": "Double"
    },
    "existingLoan": {
      "value": 200000.00,
      "type": "Double"
    },
    "newLoanAmount": {
      "value": 100000.00,
      "type": "Double"
    },
    "ternure": {
      "value": 2,
      "type": "Double"
    },
    "rateOfInterest": {
      "value": 7,
      "type": "Double"
    }
  },
  "businessKey": "1234567"
}
>
Response : 
{
    "links": [
        {
            "method": "GET",
            "href": "http://localhost:8080/engine-rest/process-instance/265ae57d-2e05-11ef-a073-00919e9b59fb",
            "rel": "self"
        }
    ],
    "id": "265ae57d-2e05-11ef-a073-00919e9b59fb",
    "definitionId": "Loan-Process:2:6c60d3ed-2d60-11ef-bb5a-00919e9b59fb",
    "businessKey": "1234567",
    "caseInstanceId": null,
    "ended": false,
    "suspended": false,
    "tenantId": null
}

## Get UnAssign Tasks API 👍
URL :  http://localhost:8080/engine-rest/history/task
>
Payload : 
>
{
    
    "unassigned":"true"

}
>
## Get All Assign Tasks 👍 
>
URL : http://localhost:8080/engine-rest/history/task?taskAssignee=admin
>
Header : taskAssignee=assignName

   


