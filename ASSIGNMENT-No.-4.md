public  class stack 

{

  public int[] stack =new int[5];

   int top;

  stack();

  {

    this.top=-1;

   }

public boolean is full()

{

  if(top==-1)

  return true;

  else

   return flase;

}

 public boolean is empty()

  {

    if (top==-1)

   return true;

   else

  return flase;

}

public void push(int n)

{

 if (is full()==true)

 system.out.println("full");

else

 {

   top=top+1;

   stack[top]=n;

}

 }

public void pop()

{

  if(is empty()==true)

  system.out.print("empty");

else

{

  top=top-1;

}

  }

void display()

{ 

  if(is empty()==true)

  system.out.println("stack element");

for(int i=top;i>0;i--)

 {

   system.
