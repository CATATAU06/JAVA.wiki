 ## 1-Ola mundo
`  public class Ola {`
     `public static void main(String[] args) {`
        `System.out.println("ola mundo");`
          `System.out.println("Segunda linha de texto");`
   `}`
 `}`

 ## 2-variaveis
 `class Main {`
   `public static void main(String[] args) {`
     `System.out.println("Olá Mundo!");`
     `int num = 5;`
     `System.out.println(num);`
     `int myNum = -2;`
     `float myFloatNum = 7.34f;`
     `char myLetter = 'R';`
     `boolean myBool = false;`
     `String myText = "Olá como é legal ser eu";`
     `System.out.println(myNum);`
     `System.out.println(myFloatNum);`
     `System.out.println(myLetter);`
     `System.out.println(myBool);`
     `System.out.println(myText);`
     `//parte dois do codigo`
     `System.out.println(myText + myBool);`
     `int x = 5;`
     `float y = x;`
     `System.out.println(x);`
     `System.out.println(y);`
     `double myDouble = 9.78d;`
     `int myInt = (int) myDouble;`
     `System.out.println(myDouble);`
     `System.out.println(myInt);`
   `}`
 `}`
 ## Ola mundo kotlin e variaveis
 `fun main() {`
   `println("Olá mundo!")`
   `var nome: String = "Raquel"`
   `val nascimento: Int = 2005`

   `println(nome)          // exibe o nome`
   `println(nascimento)     // exime o nascimento`

   `val myNum = 5             // Int`
   `val myDoubleNum = 5.99    // Double`
   `val myLetter = 'D'        // Char`
   `val myBoolean = true      // Boolean`
   `val myText = "Olá"      // String`

   `println (myNum)`
   `println (myDoubleNum)`
   `println (myLetter)`
   `println (myBoolean)`
   `println (myText)`
 `}`
 ## Operadores matematicos kotlin
 `fun main() {`
   `var x = 13`
   `var y = 3`
   `var soma=x+y`
   `println("A soma é:"+soma)`
   `var divisao=x/y`
   `println("A divisao é:"+divisao)`
   `var sub=x-y`
   `println("A subtraçao é:"+sub)`
   `var multi=x*y`
   `println("A multiplicaçao é:"+multi)`
   `//`
   `var rest=x%y`
   `println("O resto da divisao é:"+rest)`
   `println("O x é:"+ x)`
   `//`
   `++x`
   `println("Agora o x é:" +x)`
   `--x`
   `println("Agora o x menos 1 é:"+x)`

 `}`
 ## Condiçao
 `fun main() {`
   `println("Qual o seu nome:")`
   `val nome =readLine()!!`
   `println("Olá "+nome)`

   `//`
   `println("Qual sua idade:")`
   `val idade = readLine()!!`
   `println("Sua idade é: "+idade)`
   `val num = idade.toInt()`
   `if (num >= 18) {`
   `println("Voce é maior de idade")`

     `}else{`
       `println("Voce é menor de idade")`
     `}`

 `}`
 ## 6 classes em kotlin
