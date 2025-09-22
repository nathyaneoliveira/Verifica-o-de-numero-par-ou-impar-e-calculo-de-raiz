# 🔢 Verificação de Número e Cálculo de Raiz em Java

## Descrição
Este projeto implementa um programa em **Java** que realiza as seguintes operações com base em um número inteiro informado pelo usuário:  

- Se o número for **par**, calcula e exibe a **raiz cúbica**;  
- Se o número for **ímpar**, calcula e exibe a **raiz quadrada**.

O programa utiliza a biblioteca **Math** do Java para os cálculos.

---

## Funcionalidades

- Entrada de um **número inteiro** pelo usuário;  
- Verificação se o número é **par ou ímpar**;  
- Cálculo da **raiz cúbica** para números pares;  
- Cálculo da **raiz quadrada** para números ímpares;  
- Exibição do resultado no console.

---

## Código Principal

```java
import java.util.Scanner;

public class Main{

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Digite um número: ");
        int numero = scanner.nextInt();

        if (numero % 2 == 0) {
            double raizCubica = Math.cbrt(numero);
            System.out.println("Raiz cúbica de " + numero + " = " + raizCubica);
        } else {
            double raizQuadrada = Math.sqrt(numero);
            System.out.println("Raiz quadrada de " + numero + " = " + raizQuadrada);
        }

        scanner.close();
    }

}
````

---

## Requisitos

* Java JDK 11 ou superior;
* IDE ou editor de texto (IntelliJ, Eclipse, VS Code, etc.);
* Conhecimentos básicos de terminal ou console para execução.

---

## Execução

1. Abra o terminal ou console;
2. Navegue até a pasta do arquivo `Main.java`;
3. Compile o programa:

```bash
javac Main.java
```

4. Execute o programa:

```bash
java Main
```

5. Insira um número inteiro quando solicitado.

---

## Exemplo de Uso

```text
Digite um número: 8
Raiz cúbica de 8 = 2.0
```

```text
Digite um número: 7
Raiz quadrada de 7 = 2.6457513110645907
```

---

## Contribuição

Este projeto pode ser expandido com:

* Suporte a **vários números** em sequência;
* Opções de cálculo de **outras raízes** ou potências;
* Interface gráfica simples com **Swing** ou **JavaFX**;
* Validação de entrada para números negativos, zero ou não inteiros.

---

## Licença

Uso acadêmico.

