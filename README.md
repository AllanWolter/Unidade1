Unidade 3 exercício 9 volume para lata de óleo em java

//Análise: Utilizar cm, Utilizar litros, Utilizar Pi = 3,14   
//Entradas: raio, altura em cm
//Saída: volume em litros
//Processo: volumecm3 = raio² * 3,14 * altura * 0,001  
//Fluxograma: ler raio, ler altura, calcular volume em cm³, calcular volume em L, escrever volume

import java.util.Scanner;
public class Uni3Exe09 {
    
    public static void main(String[] args) {
        Scanner leitor = new Scanner(System.in);

        System.out.print("Digite o raio da lata (cm): ");
        Double raio = leitor.nextDouble();

        System.out.print("Digite a altura da lata (cm): ");
        Double altura = leitor.nextDouble();

        Double volumecm3 = ((raio * raio * 3.14) * altura);
        Double volumeL = (volumecm3 * 0.001); 
        System.out.print("O volume da lata de óleo é: " + volumeL + " litros");

        leitor.close();

    }
}
