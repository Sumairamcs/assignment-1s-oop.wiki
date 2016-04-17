package stack;

  public class stack{

   public int[] stack1=new int[10];

           public int top;

 public stack(){

  this.top=-1;

}

  public boolean is full(){

    if(this.top==10-1){

   retrun true;

}

 else{

retrun  flase;

}

  }

public bolean is empty(){

  if(this.top==-1)

 {

retrun true;

}

  else{

    retrun flase;

}

  }

public void push(int n)

{

 if(is full()==true)

{

 system.outprintln("stack is full");

}

else

{

 this.top=this.top+1;

stack[this.top]=n;

}

}

 public void display(){

  if(is empty()==true)

{

system.outprintln("stack is empty");

}

 else

{

 system.outprintln("\n display the stack elements:");

 for(int x=this.top;x>=0;x--)

{

system.outprint(stack[c]+" ");

}

system.outprintln();

}

}

  public int pop(){

  int n=0;

 if(is empty()==true)

{

 system.outprint("stack is empty,not possible pop");

 }

  else

{

  system.outprint("pop element=");

  number=this.stack1[this.top];

  this.top=this.top-1;

  system.outprint(number+" ");

 }

  retrun number;

 }

  public static void main (string[]args)

 {

   stack=new stack();

   s.push(100);

   s.push(200);

    s.display();

    s.pop();

    s.display();

 }

}