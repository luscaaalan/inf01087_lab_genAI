# Primeiro código gerado:
```
import random

def jogar_dado(lados=6):
    """Simula o lançamento de um dado com o número de lados informado."""
    return random.randint(1, lados)

def main():
    print("🎲 Simulador de Dado")
    while True:
        resultado = jogar_dado()
        print(f"Você tirou: {resultado}")
        de_novo = input("Jogar novamente? (s/n): ").strip().lower()
        if de_novo != "s":
            print("Até a próxima!")
            break

if __name__ == "__main__":
    main()
```

# Segundo código gerado:

```
import java.util.Random;
import java.util.Scanner;

public class SimuladorDeDado {

    public static void main(String[] args) {

        // Random: classe do Java usada para gerar números aleatórios
        Random gerador = new Random();

        // Scanner: classe usada para ler o que o usuário digita no teclado
        Scanner teclado = new Scanner(System.in);

        // Variável que guarda a resposta do usuário ("s" ou "n")
        String resposta;

        System.out.println("=== Simulador de Dado ===");

        // do-while: executa o bloco pelo menos uma vez
        // e repete enquanto a condição no final for verdadeira
        do {
            // nextInt(6) gera um número de 0 a 5.
            // Somamos 1 para obter um número de 1 a 6, como em um dado real.
            int resultado = gerador.nextInt(6) + 1;

            System.out.println("Você tirou: " + resultado);

            // Pergunta se o usuário quer jogar de novo
            System.out.print("Jogar novamente? (s/n): ");
            resposta = teclado.nextLine();

        } while (resposta.equalsIgnoreCase("s")); // equalsIgnoreCase aceita "s" ou "S"

        System.out.println("Até a próxima!");

        // Fecha o Scanner para liberar o recurso
        teclado.close();
    }
}
```
