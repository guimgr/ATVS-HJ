# ATVS-HJ


1- 



#include <stdio.h>
#include <math.h>

int main(int argc, char** argv)
{
	int senha3, resto1;
	
	printf("digite a sua senha de 3 digitos:\n");
	scanf("%i", &senha3);
	
	resto1 = (senha3/10) %10;
	
	printf("seu numero de classificacao e:%i\n", resto1);
	
	return 0;
}


2-

3- 

4-



#include <stdio.h>
#include <math.h>

int main()
{
	
	float raio, altura;
	
	printf("informe o raio da lata(cm):\n");
	scanf("%f", &raio);
	
	printf("informe a altura da lata(cm):\n");
	scanf("%f", &altura);
	
	float volume, valor;
	
	volume = (M_PI) * pow(raio,2) * altura;
	valor = (volume *2) / 100;
	
		
	printf("o volume e(cm3):%.2f\n", volume);
	printf("o valor e(R$):%.2f\n", valor);
		
	return 0;
}
