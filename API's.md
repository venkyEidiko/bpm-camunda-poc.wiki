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