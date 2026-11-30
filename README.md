==> DATA TYPE : Data type is a classification that defines what kind of data is stored in a variable.

 $name = 'Susmita';
 $age = 20;

==> Variable : A variable is a container used to storedata in a program. 

1. String = A String is a data type in JavaScript used to store text,words,sentences or characters by single quotes or double quotes.

   ex: $name = 'susmita';

    echo $name;

2. Number = A Number is used to store numeric values.There are two types of numbers.

   ==> Integers : Integers are whole numbers that do not have decimal points.They can be positive,negative or zero.
       ex: $price = 100;

   ==> Float : A float is a number that contains a decimal point.
       ex: $pi = 3.14;

3. Boolean = A boolean data type represents only two values ( True or False ).  
   $isStudent = true;

   var_dump($isStudent);

4. Null = Null represents a variable with no value . 
    ex:  $user = null;

         var_dump($name);

5. Undefined = An undefined variable is a variable that has not been declared or assigned a value.
    ex: echo $age;

6. Array = An array is a variable that can store multiple values in a single variable.
    ex : $fruits = ["Apple", "Mango", "Banana"];

          echo $fruits[0]; 
          echo $fruits[1];
          echo $fruits[2];

7. Object =  An Object is a collectin of related data stored in key-value pairs.
     ex:  class Student {
           public $name = "Susmita";
           public $age = 25;

           public function study() {
                  echo "I am studying";
              }
           }

           $student = new Student();

   echo $student->name;
   echo $student->age;

$student->study();

