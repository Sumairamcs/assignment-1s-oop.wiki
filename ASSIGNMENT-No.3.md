abstract class bike{
                        
bike(){

 system.out.println("bike is created");

}

  abstract void run();

   void change gear();

{ 

 system.out.println("gerar changed");

}

 }

  class honda extends bike{

    void run ();

   {

  system.out.println("runing safely");

   }

}

 class test Abstraction{

public static void main(string args[]){

bike obj=new honda();

 obj.run();

 obj.change gear();

}

  }

# INTERFACE CLASS 

  interfacemy interface

  {

  public void method1();

  public void method2();

  }

class xyz implements my interface

 {

   public void method1()

   {

     system.out.println("implemention of method1");

    }

public void method2 ()

{

 system.out.println("implemention of method2");

}


  public static void main (string args[])

  my interface obj=new xyz ();

   obj.method1();

 }

}
