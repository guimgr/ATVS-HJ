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
