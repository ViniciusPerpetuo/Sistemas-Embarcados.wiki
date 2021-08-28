**TRABALHO 1 - SISTEMAS EMBARCADOS**


_INTRODUÇÃO_

Os sistemas de tempo real são processos que estão diretamente ligados a
situações onde a exatidão temporal é imprescindível para realizar determinada
tarefa. Através do laboratório será possível estudar determinados algoritmos para
solução dos problemas relacionados à concorrência para o desenvolvimento de
sistemas de tempo real.

_OBJETIVO_

Construir algoritmos para sincronização e comunicação.

_DESENVOLVIMENTO_

Exercício 01 - BLINK

O exemplo Blink consiste em fazer o LED piscar quando solicitado, utilizando
um LED que será embutido na porta 13. É um exercício simples que facilita em um
primeiro contato com o sistema.
Materiais:

• Placa Arduino;
• LED;
• Resistor de 220 ohms;

Figura 01: Esquemático do tutorial Blink:
https://prnt.sc/1qnafie

Código utilizado para colocar o sistema em funcionamento:
https://prnt.sc/1qnaiyp

Breve explicação do código:

void setup() {
pinMode(LED_BUILTIN, OUTPUT);
/*Inicia o LED*/
}
void loop() {
digitalWrite(LED_BUILTIN, HIGH);
/*Liga o LED*/
delay(1000);
/*Aguarda 1 segundo*/
digitalWrite(LED_BUILTIN, LOW);
delay(1000);
/*Aguarda 1 segundo*/

Exercício 02 - DIGITALREADSERIAL

Este exemplo ajuda a obter conhecimentos sobre como controlar e ler as
entradas digitais, através de uma comunicação serial entre a placa Arduino e o seu
computador pela entrada USB.
Materiais:

• Placa Arduino;
• Um botão ou chave (switch);
• Resistor de 10k ohm;
• Jumpers;
• Protoboard.

Figura 03: Esquemático para leitura do serial:
https://prnt.sc/1qnanf8

Código utilizado para colocar o sistema em funcionamento:
https://prnt.sc/1qnap9i

Breve explicação do código:

int pushButton = 2;
/*Salva o local de conexão do botão (porta número2)*/
void setup() {
Serial.begin(9600);
/*Inicia em 9600 bits*/
pinMode(pushButton, INPUT);
/*Lança INPUT ao apertar o botão*/
}
void loop() {
int buttonState = digitalRead(pushButton);
/*Identifica a situação do botão*/
Serial.println(buttonState);
/*Imprime a situação do botão*/
delay(1);
/*Adiciona um atraso entre as leituras*/
}

_CONCLUSÃO_

Tendo em vista os aspectos observados conclui-se que os RTOS (Real Time
Operating Systems) são sistemas operacionais indispensáveis, portanto é de suma
importância o desenvolvimento dos algoritmos para solução dos problemas
relacionados à concorrência para o desenvolvimento de sistemas de tempo real.