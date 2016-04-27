# QUEUE# 
<PRE>
package Queue;

/**
 *
 * @author sila
 */
public class Queue1 {
    int[] q=new int[10];
    int front;
    int rear;
    int e;
    public void enqueue(int e){
        if(front==-1)
            this.front=0;
        if(rear==10-1)
            System.out.print("queue is not possible");
        else
       this.q[++rear]=e;
    }
    public int dequeue(){
        if(front==-1||front>rear)
            System.out.print("Underflow of queue");
        else
        {
            int e=q[front++];
            System.out.print("Dequeue number is" + e+ " ");
            
        }
        return e;
    }
    public void display(){
        for(int i=front; i<rear; i++){
            System.out.print(q[i]+ " ");
        }
    }
        public static void main(String[] args){
            Queue1 obj=new Queue1();
            obj.enqueue(23);
            obj.enqueue(12);
            obj.enqueue(32);
            obj.dequeue();
            obj.display();
            
        }
        
    }
</PRE>
# STACK
<PRE>
public class Stack {

    public int[] stack=new int[10];

    int top;

  Stack()

  {

      this.top = -1;

  }

  public boolean isFull()

  {

      if(top == 10-1)

        //stack is full

       return true;

      else

          return false;

  }

public boolean isEmpty()

{

    if(top == -1)

        //stack is empty

      return true;

    else

        return false;

}

public void push(int n)

{

    if(isFull()== true)

        System.out.print("stack is full");

    else

    {

        top = top+1;

        stack[top] = n;

    }

}

public void pop()

{

    if(isEmpty() == true)

        System.out.print("stack is empty");

    else

    { 

        top = top-1;

    }

}

void display()

{

    if(isEmpty() == true)

        System.out.print("stack is empty");

    else

    {

        System.out.println("stack elements");

        for(int i=top; i>=0; i--)

        {

            System.out.println(stack[i] +" ");

        }

    } 

}

public static void main(String[] args) {

    Stack obj = new Stack();

    obj.push(10);

    obj.push(20);

    obj.push(30);

    obj.pop();

    obj.display();


}
}</PRE>