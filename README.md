1019-Conversão de Tempo
Leia um valor inteiro, que é o tempo de duração em segundos de um determinado evento em uma fábrica, e informe-o expresso no formato horas:minutos:segundos.

Entrada
O arquivo de entrada contém um valor inteiro N.

Saída
Imprima o tempo lido no arquivo de entrada (segundos), convertido para horas:minutos:segundos, conforme exemplo fornecido.

Exemplo de Entrada	
556

1

140153

Exemplo de Saída
0:9:16

0:0:1

38:55:53

-

O QUE FAZER?

1-criar um arquivo de entrada contendo um valor inteiro N (tempo em segundos) ( criar 4 inteiros, totalSegundos, horas, minutos, segundos) 
2-converter o tempo em horas (dividir o totalSegundos por 3600, que é 60 seg * 60 minutos = 1 hora ou 3600seg) (totalSegundos / 3600)
3-converter o tempo em minutos (dividir o totalSegundos 

3- ( usar "%02d:%02d:%02d%n", horas, minutos, segundos, para mostrar o resultado no formato : ) ou (System.out.println(horas + ":" + minutos + ":" + segundos);)
