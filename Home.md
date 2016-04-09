package hw1_2;
import java.util.Scanner;

public class HugeInteger
{
    private int[] array=new int[40];
    void parse(String str)
    {
        for(int i=0;i<40;i++)
        {
            char ch=str.charAt(i);
            int ie=Integer.parseInt(String.valueOf(ch));
            array[i]=ie;
        }
    }
    public String toString()
    {
        String str="";
        for(int i=0;i<40;i++)
            str=str.concat(String.valueOf(array[i]));
        return str;
    }
    public HugeInteger add(HugeInteger hi)
    {
        HugeInteger hi1=new HugeInteger();
        int c=0;
        for(int i=39;i>=0;i--)
        {
            hi1.array[i]=array[i]+hi.array[i]+c;
            if(hi1.array[i]>9)
            {
                hi1.array[i]%=10;
                c=1;
            }
            else
                c=0;
        }
        return hi1;
    }
    public HugeInteger subtract(HugeInteger hi)
    {
        HugeInteger hi1=new HugeInteger();
        int c=0,a=0;
        for(int i=39;i>=0;i--,c=0)
        {
            if(array[i]<hi.array[i])
                c=10;
            hi1.array[i]=(c+array[i]-a)-hi.array[i];
            if(array[i]<hi.array[i])
                a=1;
            else
                a=0;
        }
        return hi1;


    }
    public String isEqualTo(HugeInteger hi)
    {
        for(int i=0;i<40;i++) {
            if (array[i] != hi.array[i]) {
                return "false";
            }
        }
        return "true";
    }
    public String isNotEqualTo(HugeInteger hi)
    {
        for(int i=0;i<40;i++) {
            if (array[i] != hi.array[i]) {
                return "true";
            }
        }
        return "false";
    }
    public String isGreaterThan(HugeInteger hi) {
        int n=0;
        for(int i=0;i<40;i++)
        {
            if(array[i]<hi.array[i])
                return "false";
            if(array[i]==hi.array[i])
                n++;
        }
        if(n==40)
            return "false";
        return "true";
    }
    public String isLessThan(HugeInteger hi)
    {
        int n=0;
        for(int i=0;i<40;i++)
        {
            if(array[i]>hi.array[i])
                return "false";
            if(array[i]==hi.array[i])
                n++;
        }
        if(n==40)
            return "false";
        return "true";
    }
    public String isGreaterThanOrEqualTo(HugeInteger hi)
    {
        for(int i=0;i<40;i++) {
            if (array[i] < hi.array[i]) {
                return "false";
            }
        }
        return "true";
    }
    public String isLessThanOrEqualTo(HugeInteger hi)
    {
        for(int i=0;i<40;i++) {
            if (array[i] > hi.array[i]) {
                return "false";
            }
        }
        return "true";
    }
}
