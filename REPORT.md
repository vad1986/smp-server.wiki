POST: /report

``{``

  ``"report_id":2,    // 1=TASK_REPORT 2=PUNCH_CLOCK``

   ``"from_date_time":"2018-09-19 19:41:39", //START``

   ``"to_date_time":"2022-10-23 12:46:00",   //END``

   ``"group":0,             //IF(FOR 1 USER)->group=0 ``

`                         //IF(FOR ALL USERS)->group=1`

                  ``//IF(FOR department USER)>group=2``

   ``"id":2,      //USER_ID or DEPARTMENT_ID .ONLY WHEN FOR ONE USER OR DEPARTMENT. ELSE =0 
                             ``
   ``"mail":"vad.nuskin@gmail.com"``
``}``