Welcome to the java-practise-basic wiki!
`//1.java practise program for strings
import java.io.*;


public class NewClass {
    public static void main(String[]args)throws IOException
    {
        String s1 ="hello";
        String s2, s5, s6, s7;
        String s3 = new String();
        s2 = new String(s1);
       // System.out.println(s1);
        if(s1.equals(s2))
        {
            System.out.println("equal");
        }
        System.out.println(s3);
        s3=s1;
        if(s1==s3)
        {
            System.out.println("s1 equals s3");
        }
        String s4 = s2.toUpperCase();
        System.out.println(s2);
        System.out.println(s4);
        s2 = s4.concat(s2).concat("rishabh seth");
        System.out.println(s2);          
    }
    
}`