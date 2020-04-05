POST:/createSentence

{"name":"new alert",
 "description":"bla bla blu bla",      
 "id":0,            //if REMOVE THEN ADD ID HERE  
 "remove":0         //1= REMOVE 0=NOT REMOVE
}



RETURN:
{
  "response_code" : 16,
  "message" : "Successfully created alert"
}

OR response_code>500 IF FAIL