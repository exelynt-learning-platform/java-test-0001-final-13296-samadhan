# java-test-0001-final-13296-samadhan
Final Project Assignment - This repository contains the complete final project code and documentation.
public class HollowDiamond {
    public static void main(String[] args) {

        int n = 5;

        // Upper Part
        for(int i=1;i<=n;i++)
        {
            for(int j=1;j<=n-i;j++)
                System.out.print(" ");

            System.out.print("*");

            if(i>1)
            {
                for(int j=1;j<=2*i-3;j++)
                    System.out.print(" ");

                System.out.print("*");
            }

            System.out.println();
        }

        // Lower Part
        for(int i=n-1;i>=1;i--)
        {
            for(int j=1;j<=n-i;j++)
                System.out.print(" ");

            System.out.print("*");

            if(i>1)
            {
                for(int j=1;j<=2*i-3;j++)
                    System.out.print(" ");

                System.out.print("*");
            }

            System.out.println();
        }
    }
}
