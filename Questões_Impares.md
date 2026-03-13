# Questões Ímpares do PDF
### 5. Leia um numero real e imprima a quinta parte desse numero.

```c
#include <stdio.h>

int main() {
    float x;
    scanf("%f", &x);

    // Quando uma expressão mistura tipos: int e float, em C, o int é convertido para float para evitar perda de precisão.
    // Nessa questão, X é float e 5 int, logo esse resultado será um float.

    float quinta_parte = x / 5;
    printf("%f", quinta_parte);

    return 0;

    // Caso aconteça de serem duas variáveis int e você deseje que o resultado seja um float, basta converter apenas uma das variáveis, que o restante da expressão também será convertida para float.
    // EX:
    // int x = 11;
    // int y = 2;
    // float divisao = (float) x / y; // resultado = 5.50000
    
    // Um erro comum desse exemplo seria:
    //float divisão = x / y; // resultado = 5, pois não há conversão para float
}
```

### 7. Leia uma temperatura em graus Fahrenheit e apresente-a convertida em graus Celsius. A formula de conversão é: C = 5.0 ∗ (F − 32.0)/9.0, sendo C a temperatura em Celsius e F a temperatura em Fahrenheit.

```c
#include <stdio.h>

int main() {
    float F;
    scanf("%f", &F);

    // Parêntese necessário, sem ele será seguido a hierarquia de operadores e a multiplicação e divisão serão feitas primeiro, resultando em um valor incorreto
    float C = 5.0 * (F - 32.0)/9.0;
    printf("%f", C);
    return 0;
}
```

### 9. Leia uma temperatura em graus Celsius e apresente-a convertida em graus Kelvin. A formula de conversão é: K = C + 273.15, sendo C a temperatura em Celsius e K a temperatura em Kelvin.

```c
#include <stdio.h>

int main() {
    float C;
    scanf("%f", &C);

    float K = C + 273.15;
    printf("%f", K);
    return 0;
}
```

### 11. Leia uma velocidade em m/s (metros por segundo) e apresente-a convertida em km/h (quilometros por hora). A fórmula de conversão é: K = M ∗ 3.6, sendo K a velocidade em km/h e M em m/s.

```c
#include <stdio.h>

int main() {
    float M;
    scanf("%f", &M);

    float K = M * 3.6;
    printf("%f", K);
    return 0;
}
```

### 13. Leia uma distancia em quilômetros e apresente-a convertida em milhas. A fórmula de conversão é: M = K / 1.61 , sendo K a distancia em quilômetros M em milhas.

```c
#include <stdio.h>

int main() {
    float K;
    scanf("%f", &K);

    float M = K / 1.61;
    printf("%f", K);
    return 0;
}
```

### 15. Leia um angulo em radianos e apresente-o convertido em graus. A fôrmula de conversão é: G = R ∗ 180/π, sendo G o ângulo em graus e R em radianos e π = 3.14.

```c
#include <stdio.h>

int main() {
    float R;
    scanf("%f", &R);

    float G = R * 180 / 3.14;
    printf("%f", G);
    return 0;
}
```

<!-- ## OPCIONAL:
# Outra maneira de fazer a questão. 

```c
#include <stdio.h>
# define PI 3.14
// #define trata-se de uma substituição textual no código, ou seja, onde estiver localizado o termo "PI" será substituido por 3.14.
// Isso é útil para definir constantes, como o caso de PI que tem um valor fixo

int main() {
    float R;
    scanf("%f", &R);

    float G = R * 180 / PI;
    printf("%f", G);
}
``` -->

### 17. Leia um valor de comprimento em centímetros e apresente-o convertido em polegadas. A formula de conversão é: P = C 2,54 , sendo C o comprimento em centímetros e P o comprimento em polegadas.

```c
#include <stdio.h>

int main() {
    float C;
    scanf("%f", &C);

    float P = C / 2.54;
    printf("%f", P);
    return 0;
}
```

### 19. Leia um valor de volume em litros e apresente-o convertido em metros cúbicos m³. A formula de conversão é: M = L/1000 , sendo L o volume em litros e M o volume em metros cúbicos.

```c
#include <stdio.h>

int main() {
    float L;
    scanf("%f", &L);

    float M = L / 1000;
    printf("%f", M);
    return 0;
}
```

### 21. Leia um valor de massa em libras e apresente-o convertido em quilogramas. A fórmula de conversão é: K = L ∗ 0.45 , sendo K a massa em quilogramas e L a massa em libras

```c
#include <stdio.h>

int main() {
    float L;
    scanf("%f", &L);

    float K = L * 0.45;
    printf("%f", K);
    return 0;
}
```

### 23. Leia um valor de comprimento em metros e apresente-o convertido em jardas. A fórmula de conversão é: J = M / 0.91 , sendo J o comprimento em jardas e M o comprimento em metros.

```c
#include <stdio.h>

int main() {
    float M;
    scanf("%f", &M);

    float J = M / 0.91;
    printf("%f", J);
    return 0;
}
```

### 25. Leia um valor de area em acres e apresente-o convertido em metros quadrados m². A fórmula de conversão é: M = A ∗ 4048.58 , sendo M a área em metros quadrados e A a área em acres.

```c
#include <stdio.h>

int main() {
    float A;
    scanf("%f", &A);

    float M = A * 4048.58;
    printf("%f", M);
    return 0;
}
```

### 27. Leia um valor de área em hectares e apresente-o convertido em metros quadrados m². A fórmula de conversão é: M = H ∗ 10000, sendo M a area em metros quadrados e H a área em hectares.

```c
#include <stdio.h>

int main() {
    float H;
    scanf("%f", &H);

    float M = H * 10000;
    printf("%f", M);
    return 0;
}
```

### 29. Leia quatro notas, calcule a média aritmética e imprima o resultado.

```c
#include <stdio.h>

int main() {
    float nota1, nota2, nota3, nota4;
    scanf("%f %f %f %f", &nota1, &nota2, &nota3, &nota4);

    float media = (nota1 + nota2 + nota3 + nota4) / 4;
    printf("%.2f", media);
    // O %.Nf , (sendo N um número qualquer) limita a quantidade de casas decimais da variável
    
    // EX:
    // float pi = 3,14159;
    // printf("%f", pi);   // resultado = 3,14159
    // printf("%.2f", pi); // resultado = 3,14; limita a variável à duas casas decimais
}
```

### 31. Leia um numero inteiro e imprima o seu antecessor e o seu sucessor.

```c
#include <stdio.h>

int main() {
    int numero;
    scanf("%d", &numero);

    int antecessor = numero - 1;
    int sucessor = numero + 1;
    printf("%d %d", antecessor, sucessor);
    return 0;
}
```

### 33. Leia o tamanho do lado de um quadrado e imprima como resultado a sua área.

```c
#include <stdio.h>

int main() {
    float lado;
    scanf("%f", &lado);

    float area = lado * lado;
    printf("%.2f", area);
    return 0;
}
```

## Outra forma de resolver, utilizando a biblioteca <math.h>

```c
#include <stdio.h>
#include <math.h>

int main() {
    float lado;
    scanf("%f", &lado);

    // pow(base, expoente) é utilizado para indicar exponenciação, está presente na biblioteca <math.h>
    float area = pow(lado, 2);
    printf("%.2f", area);
    return 0;
}
```

### 35.  Sejam a e b os catetos de um triângulo, onde a hipotênusa é obtida pela equação: hipotenusa = √a² + b². Faça um programa que receba os valores de a e b e calcule o valor da hipotenusa através da equação. Imprima o resultado dessa operação.

```c
#include <stdio.h>
#include <math.h>

int main() {
    float a, b;
    scanf("%f %f", &a, &b);

    // sqrt() é usada para calcular raiz quadrada, está presente na biblioteca <math.h>
    float hipotenusa = sqrt( pow(a, 2) + pow(b, 2) );

    // Caso não tenha dominado o uso do pow(base, expoente), o cálculo pode ser feito desta forma:
    // float hipotenusa = sqrt( a*a + b*b );
    // lembrando sempre que multiplicação tem uma maior hierarquia que a soma, logo, é interpretado como: (a*a) + (b*b)

    printf("%.2f", hipotenusa);
    return 0;
}
```

### 37. Faça um programa que leia o valor de um produto e imprima o valor com desconto, tendo em vista que o desconto foi de 12%

```c
#include <stdio.h>

int main() {
    float valor_produto;
    scanf("%f", &valor_produto);

    // PODE SER FEITO DE DIFERENTES MANEIRAS

    // 12% pode ser representado como 0.12, já que 12/100 = 0.12
    // float valor_com_desconto = valor_produto - valor_produto * 0.12;
    // Estou pegando o 100% (valor_produto) menos o desconto, para saber o desconto multiplicamos: valor_produto * 0.12

    // Outro modo é: 100% - 12% = 88% , 88% é o valor com desconto, então podemos simplificar a conta:
    float valor_com_desconto = valor_produto * 0.88;

    printf("%.2f", valor_com_desconto);
    return 0;
}
```

### 39. A importância de R$ 780.000,00 será dividida entre três ganhadores de um concurso. Sendo que da quantia total:

## • O primeiro ganhador recebera 46%; ´
## • O segundo recebera 32%; ´
## • O terceiro recebera o restante;

### Calcule e imprima a quantia ganha por cada um dos ganhadores.

```c
#include <stdio.h>

int main() {
    float primeiro = 780000.00 * 0.46;
    float segundo = 780000.00 * 0.32;
    float terceiro = 780000.00 - (primeiro + segundo);

    printf("%.2f %.2f %.2f", primeiro, segundo, terceiro);
    return 0;
}
```

### 41. Faça um programa que leia o valor da hora de trabalho (em reais) e número de horas trabalhadas no mês. Imprima o valor a ser pago ao funcionário, adicionando 10% sobre o valor calculado.

```c
#include <stdio.h>

int main() {
    float valor_por_hora;
    int horas_trabalhadas;
    scanf("%f %d", &valor_por_hora, &horas_trabalhadas);

    float valor = (valor_por_hora * horas_trabalhadas) * 1.10;
    // multiplicar por 1.10 é o mesmo que adicionar os 10% sobre o valor

    printf("%.2f", valor);
    return 0;
}
```

### 43. Escreva um programa de ajuda para vendedores. A partir de um valor total lido, mostre:

## • o total a pagar com desconto de 10%;
## • o valor de cada parcela, no parcelamento de 3× sem juros;
## • a comissão do vendedor, no caso da venda ser a vista (5% sobre o valor com desconto)
## • a comissao do vendedor, no caso da venda ser parcelada (5% sobre o valor total)

```c
#include <stdio.h>

int main() {
    float valor;
    scanf("%f", &valor);

    float valor_desconto10 = valor * 0.90;
    // multiplicar por 0.90 vai resultar no desconto de 10%

    float valor_parcela = valor / 3;

    float comissao_a_vista = valor_desconto10 * 0.05;

    float comissao_parcelada = valor * 0.05;

    printf("%.2f %.2f %.2f %.2f", valor_desconto10, valor_parcela, comissao_a_vista, comissao_parcelada);
    return 0;
}
```

### 45. Faça um programa para converter uma letra maiúscula em letra minúscula. Use a tabela ASCII para resolver o problema.

![tabela ASCII](https://www.ime.usp.br/~kellyrb/mac2166_2015/tabela_ascii.html)

```c
#include <stdio.h>

int main() {
    char maiuscula;
    scanf("%c", &maiuscula);

    // OBSERVE A TABELA

    // cada caractere é representado por um código ASCII.
    // perceba que a diferença entre as minusculas e maiusculas equivalentes tem o mesmo valor.

    // EX1:
    // A -> 65
    // a -> 97
    // 97 - 65 = 32

    // EX2:
    // B -> 66
    // b -> 98 
    // 98 - 66 = 32

    // EX3:
    // C -> 67
    // c -> 99
    // 99 - 67 = 32

    // ...

    // Logo, se queremos saber a letra minuscula, basta somar o valor da maiuscula por 32
    // Essa soma é possivel, pois o char (caractere) é apenas uma representação de um número para o computador, dessa forma conseguimos manipular e chegarmos no char que desejamos

    char minuscula = maiuscula + 32;

    printf("%c", minuscula);

    return 0;
}
```

### 47. Leia um numero inteiro de 4 dígitos (de 1000 a 9999) e imprima 1 dígito por linha.

```c
#include <stdio.h>

int main() {
    int numero;
    scanf("%d", &numero);

    // LEMBRANDO
    // divisão entre dois inteiros resulta em um int, ou seja, não tem casas decimais
    int milhar = numero / 1000;

    // EX centena:
    // 7591 / 100 = 75
    // 75 % 10 = 5
    int centena = (numero / 100) % 10;

    // EX dezena:
    // 8015 / 10 = 801
    // 801 % 10 = 1
    int dezena = (numero / 10) % 10;

    // EX unidade:
    // 2058 % 10 = 8
    int unidade = numero % 10;

    printf("%d\n %d\n %d\n %d\n", milhar, centena, dezena, unidade);

    return 0;
}
```

### 49. Faça um programa para leia o horário (hora, minuto e segundo) de inicio e a duração, em segundos, de uma experiência biológica. O programa deve resultar com o novo horário (hora, minuto e segundo) do término da mesma.

```c
#include <stdio.h>

int main() {
    int hora, minuto, segundo, duracao;
    scanf("%d %d %d %d", &hora, &minuto, &segundo, &duracao);

    int total_segundos = (hora * 3600) + (minuto * 60) + segundo + duracao;

    int h = total_segundos / 3600;
    int m = (total_segundos % 3600) / 60;
    int s = total_segundos % 60;

    printf("%d:%d:%d", h, m, s);

    return 0;
}
```

### 51. Escreva um programa que leia as coordenadas x e y de pontos no R² e calcule sua distância da origem (0, 0).


```c
#include <stdio.h>
#include <math.h>

int main() {
    float x, y;
    scanf("%f %f", &x, &y);

    // Temos aqui uma questão que envolve pitágoras, onde x e y representam os catetos e a distancia representa a hipotenusa

    float distancia = sqrt( pow(x, 2) + pow(y, 2) );

    printf("%.2f", distancia);

    return 0;
}
```

### 53. Faça um programa para ler as dimensões de um terreno (comprimento c e largura l), bem como o preço do metro de tela p. Imprima o custo para cercar este mesmo terreno com tela.

```c
#include <stdio.h>
#include <math.h>

int main() {
    int c, l, preco;
    scanf("%d %d", &c, &l);
    scanf("%f", &preco);
    
    float perimetro = 2 * (c + l);
    float custo = preco * perimero;

    printf("%.2f", custo);

    return 0;
}
```