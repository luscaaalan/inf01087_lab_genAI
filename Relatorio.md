# Uso Consciente de Assistentes de IA

Ferramenta utilizada: Claude
Data: 01/12/26
Versão: Gratuita
Link da conversa: https://claude.ai/share/78311777-0f22-4dac-8486-3c275c54748e

## Perguntando para a IA:
O tema escolhido foi "Inteligência Artificial e Aprendizado de Máquina". Primeiro apenas pedi para que o Claude falasse sobre esse assunto, sem dizer quem sou ou quem estaria lendo a resposta. Na segunda tentatia, expliquei que estamos em uma aula do curso de Ciẽncia da Computação, fazendo ele entender quem é o público alvo da conversa.
Primeira resposta: Ao ser questionada, a IA deu explicações mais simples e resumidas, sem termos complexos e exemplos fáceis de entender.
Segunda resposta: Respondendo pela segunda vez, o modelo se aprofundou mais no assunto, utilizando termos da área, fórmulas matemáticas e conceitos mais avançados.

## Geração de código:
Pedindo código simples:
Prompt solicitado: Crie um pequeno programa que simula um dado sendo jogado, sorteando um número aleatório
Código gerado: 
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
Análise: Claude escolheu python como linguagem, conhecida por ser simples e intuitiva, criando um código fácil de entender e que cumpre com o solicitado.



Pedindo código elaborado:
Prompt solicitado: Crie um programa que simula um dado sendo jogado, gerando um número aleatório, em Java, com comentários, de uma forma que um programador iniciante consiga compreender o código
Código gerado:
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
Análise: Foi criado um código mais complexo, em uma linguagem mais avançada e não tão amigável como o python, mas dessa vez com comentários para auxiliar na compreensão, mas ainda atingindo o que foi pedido.
