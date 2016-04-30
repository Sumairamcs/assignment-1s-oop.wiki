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

   system.out.println(stack[i]+" ");

} 

 }

   }

public static void main (string[]args)

{

  stack obj=new stack();

   obj.push(4);

   obj.push(2);

    obj.pop();

     obj.display();

}

  }

																									

# QEUEUE IN JAVA

public class qeueue

{

  int [] q=new int[20];

  int font;

  int rear;

  int e;

public void enqueue(int e)

{

  if(front==-1)

   front=0;

if(rear==(20-1))

system.out.println("overflow")

 else

 {

   rear=rear+1;

   rear=e;

}

  }

  public int deqeueue()

{

  if(front==-1||front>rear)

system.out.println("under flow");

else

{

int e=front;

 front=front+1;

}

}

return e;

}

