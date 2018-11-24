Функция проверки вводимых значений ******check()****** . 
``` haxe 
int check()
{
	while (1)
	{
		printf("Enter data:  ");
		scanf_s("%c", &el);
		if (isalpha(el) != 0 and isalnum(el))
		{
			return el;
			break;
		}
	}
}