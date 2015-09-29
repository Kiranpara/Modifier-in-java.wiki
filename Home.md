## Modifiers in java:
 A modifier is a keyword placed in a class, methods or variables declaration the changes how it operates.
## Four access levels:
 1-Visible to package the default no modifier are needed.
 2-Visible the class only(private).
 3-Visible to the world.
 4-Visible to package and sub class(protected).
## Default access modifier-no key word:
 Default access modifier means we do not declared modifier.A variable declared w/o access control modifier.
## Private access modifier:
 variable that declared private can access within the declared class itself.
## Public access modifier:
 A class declared public can be accessed from any other class e.x public static void main(string args[]) protected access modifier.it can be accessed only by subclass in other package.
## Non access modifier:
 static modifier is used for creating class.The final modifier for finalizing the implementation of classes.the abstract modifier for creating abstract classes and methods.
## What is constructor in java?
 Every class has a constructor.if we do not explicitly write a constructor for a class the java compiler builds a default constructor for that class.each time a new object is created at least one constructor will be invoked.the main rule of constructor is that they should have the same name as the class.A class have more than one constructor.
## Example of constructor:
  Public class cat{
 public cat(){
 }
 public cat.(string,name){
 // this is a constructor have one parameter name
  }
}
 

