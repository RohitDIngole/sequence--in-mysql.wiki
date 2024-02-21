Welcome to the sequence--in-mysql wiki!


                  SEQUENCE IN MYSQL

 > 1) A sequence is a created by the user in database object that can automatically generate integers values.
 
 > 2) It can generated automatically  unique numbers.

 > 3) used To create on primary key value as it is unique.


                Syntax  for Sequence

    CREATE SEQUENCE sequence_name
    START WITH intial_value
    INCREMENT BY increment_value
    MIN VALUE min value 
    Max VALUE max value
    CYCLE|NOCYCLE:
    INSERT into table_name   VALUES(sequence_name.nextval);


                   EXPLANATION :
      
    In the first line we have to give the name to sequence. Then after from which value we have to start we can already give the instruction in it .
    Then we have give give the number by which it will increment after that we have to give the min value or maximum value so according to 
    which it will generate the value in ascending or descending format . After that if we have to choose if we want to apply cycle or not if we apply the 
   cycle it we start from the initial value from which we have start if not it will show the exception error. This sequence we have to insert on which 
   table we have to give the table name and it will also increment according to our syntax

        
