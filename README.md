# Lista III – PSC (Programação de Soluções Computacionais)

**Disciplina:** Programação de Soluções Computacionais (PSC)  
**Professor:** Daniel Henrique Matos de Paiva  
**Tarefa:** Lista III – Exercício sobre pontuação de emoções da Riley  

---

## Apresentação da Atividade

Esta atividade faz parte da **Lista III** da disciplina PSC. O objetivo do exercício é desenvolver um **programa em Java** que simule a experiência da Riley ao se mudar para uma nova cidade, calculando suas emoções **Alegria** e **Tristeza** com base em diferentes aspectos de sua vida na cidade.  

A proposta é **exercitar conceitos de programação**, incluindo:

- Entrada de dados pelo usuário  
- Estruturas condicionais (`if-else`)  
- Operações matemáticas e lógicas  
- Manipulação de variáveis e contadores  

---

## Objetivos do Exercício

O programa deve:

1. **Amizades:**  
   - Perguntar quantas amizades Riley fez na cidade.  
   - Para cada amizade feita, **Alegria** recebe 10 pontos.  
   - Se nenhuma amizade foi feita, **Tristeza** recebe 30 pontos.  

2. **Provas da universidade:**  
   - Riley fez três provas: A1, A2 e A3, cada uma valendo 10 pontos.  
   - Calcular a média das provas.  
   - Se a média ≥ 7, **Alegria** recebe 50 pontos.  
   - Caso contrário, **Tristeza** recebe 50 pontos.  

3. **Exercícios de programação:**  
   - Riley tem 10 exercícios para resolver.  
   - Perguntar quantos ela conseguiu fazer.  
   - Cada exercício realizado soma 10 pontos para **Alegria**.  
   - Cada exercício não realizado soma 10 pontos para **Tristeza**.  

4. **Resultado final:**  
   - Comparar Alegria e Tristeza.  
   - Se Alegria > Tristeza → `"A mudança para a nova cidade foi uma experiência incrível para a Riley."`  
   - Se Tristeza > Alegria → `"A mudança para a nova cidade foi uma experiência desagradável para a Riley."`  
   - Se empate → `"A Riley teve uma experiência neutra na nova cidade."`  

---

## Passo a Passo para Realizar o Exercício

1. Acesse o [repositório do professor](COLE_AQUI_O_LINK_DO_PROFESSOR) no GitHub.  
2. Clique em **Fork** para criar uma cópia em sua conta.  
3. Crie um arquivo `Main.java` no seu fork e cole o código abaixo.  
4. Compile e execute o programa em uma IDE Java ou no [Online Java](https://www.online-java.com/).  
5. Siga as instruções na tela para inserir dados de amizades, notas e exercícios resolvidos.  

---

## Código Fonte

```java
import java.util.Scanner;

class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int alegria = 0;
        int tristeza = 0;

        // Parte 1: Amizades
        System.out.print("Quantas amizades Riley fez na cidade? ");
        int amizades = sc.nextInt();

        if (amizades > 0) {
            alegria += amizades * 10;
        } else {
            tristeza += 30;
        }

        // Parte 2: Provas
        System.out.println("Digite as notas das 3 provas (0 a 10):");
        System.out.print("A1: ");
        double A1 = sc.nextDouble();
        System.out.print("A2: ");
        double A2 = sc.nextDouble();
        System.out.print("A3: ");
        double A3 = sc.nextDouble();

        double media = (A1 + A2 + A3) / 3.0;

        if (media >= 7.0) {
            alegria += 50;
        } else {
            tristeza += 50;
        }

        // Parte 3: Exercicios
        System.out.print("Quantos dos 10 exercicios Riley resolveu? ");
        int exercicios = sc.nextInt();

        if (exercicios < 0) exercicios = 0;
        if (exercicios > 10) exercicios = 10;

        alegria += exercicios * 10;
        int naoFeitos = 10 - exercicios;
        tristeza += naoFeitos * 10;

        // Resultado final
        System.out.println("\nPontuacao final:");
        System.out.println("Alegria: " + alegria + " pontos");
        System.out.println("Tristeza: " + tristeza + " pontos");

        if (alegria > tristeza) {
            System.out.println("A mudança para a nova cidade foi uma experiência incrível para a Riley.");
        } else if (tristeza > alegria) {
            System.out.println("A mudança para a nova cidade foi uma experiência desagradável para a Riley.");
        } else {
            System.out.println("A Riley teve uma experiência neutra na nova cidade.");
        }

        sc.close();
    }
}
