Welcome to the local-db-service wiki!

# LOCAL DB SERVICE
Local db service layer communicates directly with the local database (SQLite DB). Mainly this service includes persistence and retrieval related tasks.

## WSDL FILE

https://ancient-spire-46344.herokuapp.com/ws/people?wsdl

### Available SOAP service

* @WebMethod(operationName="readPerson")
* @WebMethod(operationName="readPersonList")
* @WebMethod(operationName="createPerson")
* @WebMethod(operationName="updatePerson")
* @WebMethod(operationName="deletePerson")
* @WebMethod(operationName="readPersonHistory")
* @WebMethod(operationName="readMeasureTypes")
* @WebMethod(operationName="readPersonMeasure")
* @WebMethod(operationName="savePersonMeasure")
* @WebMethod(operationName="updatePersonMeasure")
* @WebMethod(operationName="readPersonGoalHistory")
* @WebMethod(operationName="readGoalTypes")
* @WebMethod(operationName="readPersonGoal")
* @WebMethod(operationName="savePersonGoal")
* @WebMethod(operationName="updatePersonGoal")

