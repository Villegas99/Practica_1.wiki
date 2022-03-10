# Practica 1

## Introducción 

Se implementara un sistema basado en microcontrolador que decodifique un número de 4 bits que será mostrado en el display de 7 segmentos. 

Material

Para el desarrollo de esta practica se utilizara:
 Protoboard
 PIC18F4550/ATmega328p
 8 push buttom
 Display de 7 segmentos
 Resistencias de 1KΩ

## Desarrollo

1.-Se definió los puertos B y C como entada y el puerto D como salida, además se definieron 4 variables que se usaran en el programa: num1, num2 y mask.

![image](https://user-images.githubusercontent.com/57148339/157699571-c27aa6f8-c4aa-4f32-bab9-ff1b02112e8b.png)

2.- En nuestro loop se guardara la entrada del Puerto B en Num1, y la del Puerto C en Num2, y se carga un 0x0f en mask para posteriormente aplicar en ambas variables un and con mask(0x0F) para asegurarnos que en las variables solo tomemos en cuenta los 4 bits de nuestro numero. 
Se asignara el valor de 0 a núm. 3 para después sumarlo con núm. 1 y después con núm. 2; de esta manera el valor de la suma entre núm. 1 y núm. 2 se guardara a núm.3 para posteriormente llamar a nuestro decodificador.

![image](https://user-images.githubusercontent.com/57148339/157708800-e675bc82-41f5-4d40-a700-07e0ad0b2231.png)

3.- Nuestro decodificador consiste en cargar en mask el numero con el cual será comparado nuesto num. 3; si no son iguales se llamara a la sig. subrutina donde se cargara el numero siguiente; de ser iguales se mandara en el puerto D el numero puesto en mask y asi reflejar el resultado de nuestra suma. En caso de que el valor de Num. 3 excede el valor de F se asignara al display el carácter "-".

![image](https://user-images.githubusercontent.com/57148339/157711360-b8fb10f8-c26d-46af-9f94-5ff3bed92bdd.png)

![image](https://user-images.githubusercontent.com/57148339/157711410-f51c6cc0-bb25-4554-a780-a200205526cb.png)

4.- Para saber que valor mandar al puerto D para que se refleje en el display los números deseados, se realizo la siguiente tabla de verdad considerando que nuestro display es de cátodo común.

![image](https://user-images.githubusercontent.com/57148339/157714833-1e02785a-399c-403e-9ed0-d276462f6bc8.png)

## Resultados


