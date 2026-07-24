
import java.util.Scanner;
public class Main {
    public static void main(String[] args){
        Scanner input = new Scanner(System.in);
        double far , cel ;
        System.out.printf("Input temperature (fahrenheit) =");
        far = input.nextDouble();
        cel = ( far -32)*5/9;
        if (cel < 23){
            System.out.print("Weather :cold");
        }else if(cel < 28){
            System.out.print("Weather :cool");
        }else if (cel < 33){
            System.out.print("Weather :warm");
        }else if (cel > 33){
            System.out.print("Weather :hot");
        }
    }
}
