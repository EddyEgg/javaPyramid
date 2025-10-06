
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Enter Level: ");
        int level = input.nextInt();
        for (int i = 1; i <= level; i++) {
            for (int k = level - i; k > 0; k--)
                System.out.print(" ");
            for (int j = 1; j <= (2 * i - 1); j++)
                System.out.print("*");
            System.out.println();
        }
        }
    }
