This WIKI documents errors I have seen, and mistakes I have made. 

***
# illegal start of expression//#error message
## A method is defined inside another//##explaination 
```java//code
public class MyCode {
    public static void main (String[] args) throws java.lang.Exception {
       public boolean matchLeftOrRight(String str) { // cannot define method matchLeftOrRight inside main method. Move it out!
           for(int i=0,j=str.lenght()-1;i<j;i++,j--) {
               if(str.charAt(i)!=strcharAt(j)) {
                   return false;
               }
               return true;
           }
       }
       matchLeftOrRight("ada");
    }
}
```

# cannot find symbol
## typo on the variable or method name
```java
for (int i=0, j = str.lenght() - 1; i < j; i++, j--){} // lenght is a typo of length
```
## calling length() method on an array
```java
for(int i = 0; i < args.length(); i++) {} // Array arr does not have a method length(). It has a length property. Change to "args.length"!
```

# non-static method cannot be referenced from a static context
## Calling non-static method from a static method
```java
class MyCode {
    public void hello() {
        System.out.println("Hello");
    }

    public static void main (String[] args) {
       hello(); // make hello static, or use MyCode object to call hello.i.e. MyCode mc = new MyCode(); mc.hello();
    }
}
```
## use class name to call a non-static method
```java
if(String.charAt(i)=='L'){//should use String's object to call non-static method
    numberL++;
}
```


# int cannot be converted to boolean
## missing a = in comparasion
```java
int a = 0;
if (a = 0) { // should be ==. Use [Yoda conditions](https://en.wikipedia.org/wiki/Yoda_conditions) to avoid this. i.e. 0 == i. 
    System.out.println("a == 0");
}
```

# The constructor PushingBox.element(int) is undefined
## enum's objects are int
````java
public enum element{
    BLANK(0),PLAY(1),BOX(2),DESTINATION(3),OBSTACLE(4);
      char ch;//int ch
      element(char ch){//element(int ch)
          this.ch=ch;
      }
```     

# This method must return a result of type PushingBox.Element
## if input n is IllegalArgumentException
````java
public static Element fromInt(int n) {
            for (Element e : Element.values()) {
                if (n == e.getEl()) {
                    return e;
                }
            }
        //throw new IllegalArgumentException("Invalid element value: " + n);
        //}
```




# The left_hand side of an assignment must be a variable
## String is immutable，should use StringBuilder
````java
public void reverseWords(String str,int start,int end){//StringBuilder 
        for(int i=start,j=end-1;i<end;i++,j--){
          char temp=str.charAt(i);  //String is immutable
          str.charAt(i)=str.charAt(j);
          str.charAt(j)=temp;
```



## sb.setCharAt(int index,char a )
````java
 public void reverseWords(String str,int start,int end){
        StringBuilder sb=new StringBuilder(str);
        for(int i=start,j=end-1;i<end;i++,j--){
          char temp=sb.charAt(i);
          sb.setCharAt(i)=sb.charAt(j);//sb.setCharAt(i,sb.charAt(j));
          sb.setCharAt(j)=temp;//sb.setCharAt(j,temp);
          
        }
```
