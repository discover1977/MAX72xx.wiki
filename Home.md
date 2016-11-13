MAX7219/MAX7221 Wiki

#Модуль индикатора на MAX7219
Модуль представляет из себя ПП с микросхемой MAX7219, обвязкой, и двумя семисегментными четырёхразрядными индикаторами. MAX7219 включен по стандартной схеме. Модуль имеет два разъема для подключения.

![Modul MAX7219 face](https://github.com/discover1977/MAX72xx/blob/master/Photo/MAX7219_face.png)
![Modul MAX7219 rear](https://github.com/discover1977/MAX72xx/blob/master/Photo/MAX7219_rear.png)

Разъёмы отличаются только выводом данных, на левом разъеме DIN, а на правом DOUT. Это вход и выход последовательных данных. DIN для загрузки данных в микросхему, а DOUT для подключения следующего индикатора – каскадирование. На плате установлен защитный диод по питанию. Если вы используете один модуль, то этот диод имеет право на жизнь, а если более одного, то яркость каждого следующего индикатора будет уменьшаться. Я выпаял этот диод. 

##Особенности библиотеки

• предназначена для микроконтроллеров AVR, 
• поддерживает работу с микросхемами MAX7219, MAX7221 (MAX7221 проверено только в Протеусе)

###Состав библиотеки

**MAX72xx.h** – настройка параметров
**MAX72xx.c** – реализация функций

**Подключение к проекту**

1. Копируем все файлы в папку проекта. 
2. Инклюдим заголовочный файл **MAX72xx.h** к сишному файлу, в котором будут использоваться функции библиотеки (например main.c). 
3. Прописываем в код вызов функций библиотеки MAX72xx
Настройка библиотеки индикатора
Настройка конфигурации состоит из следующих шагов.
1. Указываем количество микросхем, если требуется более 8-ми разрядов индикатора.

`#define MAX72XX_NUMBERS	2`

2. Включаем/отключаем поддержку пользовательских символов. 

`#define SYMBOL_INCLUDE		1`

1 – использовать пользовательские символы
0 – не использовать пользовательские символы.
Использование символов требует большей памяти МК. 

3. Настройка Выводов SPI-порта.

`#define SPI_PORT			PORTB`

`#define SPI_DDR			DDRB`

`#define SPI_MOSI			3`

`#define SPI_MISO			4`

`#define SPI_SCK			5`

`#define SPI_CS			2`


###Использование библиотеки
**void MAX72xx_Init (uint8_t intensity);** – инициализация микросхемы. 
Аргументы: 
**uint8_t intensity** – значение интенсивности (яркости) индикатора, значение 0 — 15. 
Инициализируются все подключенные микросхемы при каскадном подключении. 

**void MAX72xx_Clear (uint8_t ic_addr);** –очистка индикатора. 
Аргументы: 
**uint8_t ic_addr** – адрес микросхемы при каскадном подключении.
В функции устанавливается маска для вывода символов из встроенной таблицы, в буфер индикатора записываются значения символов SYMBOL_BLANK, отправляется буфер на микросхему по указанному адресу.

**void MAX72xx_Send (int8_t ic_addr, uint8_t reg, uint8_t data);** – передача данных на микросхему.
Аргументы: 
**int8_t ic_addr** – адрес микросхемы, 
**uint8_t reg** – адрес регистра, 
**uint8_t data** – данные.

**void MAX72xx_OutInt (uint8_t ic_addr, int32_t value, uint8_t comma_pos);** – вывода знакового числа на индикатор. Число выводится, начиная с первого разряда. 
Аргументы: 
**uint8_t ic_addr** – адрес индикатора/микросхемы, 
**int32_t value** – значение, 
**uint8_t comma_pos** – позиция точки. 
Вывод точки для одного индикатора с позиции 1 до 8, нумерация разрядов справа налево.
Пример:

`MAX72xx_OutInt(0, 8563, 3);`

![Example view](https://github.com/discover1977/MAX72xx/blob/master/Photo/85_63.png)
 
**void MAX72xx_OutIntFormat (int32_t value, uint8_t start_pos, uint8_t stop_pos, uint8_t comma_pos);** – форматированный вывод знакового числа.

Аргументы: 
**int32_t value** – значение, 
**uint8_t start_pos** – начальная позиция вывода числа, 
**uint8_t stop_pos** – конечная позиция вывода числа, 
**uint8_t comma_pos[/b] – позиция вывода точки.
В отличии от функции **MAX72xx_OutInt**, где число выводиться с первой позиции и на указанный адрес индикатора, в функции форматированного вывода, адрес не указывается, при количестве индикаторов/микросхем более одной, разряды индикаторов имеют «сквозную» нумерацию. Пример: индикатор с адресом 0 имеет нумерацию разрядов 1-8, индикатор с адресом 1 имеет нумерацию разрядов 9-16 и так далее. При выводе отрицательно числа необходимо добавить разряд для вывода символа «-». 
Пример с одним индикатором: 
Вывод положительного числа – 

`MAX72xx_OutIntFormat(1234, 2, 5, 4);`

![Example view](https://github.com/discover1977/MAX72xx/blob/master/Photo/f12_34.png)

Вывод отрицательного числа – 
`MAX72xx_OutIntFormat(-1234, 2, 6, 4);`

![Example view](https://github.com/discover1977/MAX72xx/blob/master/Photo/f-12_34.png) 

Пример с двумя индикаторами: 

`1MAX72xx_OutIntFormat(23, 1, 2, 0);`

`MAX72xx_OutIntFormat(456, 8, 10, 0);`

`MAX72xx_OutIntFormat(-123, 13, 16, 0);`

![Example view](https://github.com/discover1977/MAX72xx/blob/master/Photo/-123%20%20%20%20456%20%20%2023.png) 

**void MAX72xx_SetComma (uint8_t pos, uint8_t val);** – установка точки.

Аргументы: 
**uint8_t pos**– позиция точки, 

**uint8_t val** – значение.

Точка устанавливается или убирается в заданной позиции в зависимости от значения: 
1 – установить точку, 0 – убрать точку.
При нескольких индикаторах, нумерация разрядов сквозная, справа налево.
Пример: 

**MAX72xx_SetComma (9, 1);**


[b]void MAX72xx_SetCommaMask (uint8_t ic_addr, uint8_t comma_mask);[/b] – установка точки по маске.
Аргументы: 
[b]uint8_t ic_addr[/b] – адрес индикатора/микросхемы, 
[b]uint8_t comma_mask[/b] –маска.
Для установки/снятия точек задаётся адрес индикатора и маска.
Пример: 
[code]MAX72xx_SetCommaMask(0,  0x02); // вариант записи: MAX72xx_SetCommaMask(0,  (1 << 1));
MAX72xx_SetCommaMask(1,  0x21); // вариант записи: MAX72xx_SetCommaMask(0,  ((1 << 5) | (1 << 0)));[/code]
[center][thumb]http://datagor.ru/uploads/posts/2016-08/1472541750_2016-08-30-10-14-30-statya.docx-microsoft-word.png[/thumb][/center]

[b]void MAX72xx_SetIntensity (uint8_t ic_addr, uint8_t val); [/b]– установка интенсивности (яркости) индикатора.
Аргументы: 
[b]uint8_t ic_addr[/b] – адрес индикатора/микросхемы, 
[b]uint8_t val[/b] – значение.
Значение может быть задано в диапазоне 0-15.

[b]void MAX72xx_OutSym (char *str, int8_t pos);[/b] – вывод строки. Нет, даже и не надейтесь – не сможет семисегментный индикатор вывести красивую буковку, только в рамках семи сегментов. Более того, весь алфавит в удобочитаемом виде вывести тоже сложно.
Аргументы: 
[b]char *str[/b] – указатель на строку, 
int8_t pos – начальная позиция вывода строки.
В отличии от вывода числа, строка выводиться слева направо, как мы пишем.
Пример: 
[code]
MAX72xx_OutSym(“ HELLO    7219  ”,  16);[/code]
[center][thumb]http://datagor.ru/uploads/posts/2016-08/1472541750_2016-08-30-10-14-30-statya.docx-microsoft-word.png[/thumb][/center]
[code]char Text[16];
sprint(Text, “ HELLO    %4u  ”, 7219);
MAX72xx_OutSym(Text, 16);[/code]
[center][thumb]http://datagor.ru/uploads/posts/2016-08/1472541750_2016-08-30-10-14-30-statya.docx-microsoft-word.png[/thumb][/center]
Набор символов находиться в файле MAX72xx.c
[hide][code]FLASH_VAR(uint8_t sym[]) =
{ /*символы*/
  '-', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '=', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '*', (1<<SEG_A)|(1<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '_', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  ' ', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),

  /*цифры*/
  '0', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  '1', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  '2', (1<<SEG_A)|(1<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '3', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '4', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '5', (1<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '6', (1<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '7', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  '8', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  '9', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  /*буквы*/
  'A', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'F', (1<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'b', (0<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'U', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  'S', (1<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(0<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'I', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  'i', (0<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(0<<SEG_E)|(0<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  't', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'H', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'E', (1<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'L', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  'r', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'O', (1<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  'o', (0<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'P', (1<<SEG_A)|(1<<SEG_B)|(0<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'C', (1<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(0<<SEG_G)|(0<<SEG_H),
  'G', (1<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'c', (0<<SEG_A)|(0<<SEG_B)|(0<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'n', (0<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'd', (0<<SEG_A)|(1<<SEG_B)|(1<<SEG_C)|(1<<SEG_D)|(1<<SEG_E)|(0<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
  'h', (0<<SEG_A)|(0<<SEG_B)|(1<<SEG_C)|(0<<SEG_D)|(1<<SEG_E)|(1<<SEG_F)|(1<<SEG_G)|(0<<SEG_H),
   0
};
[/code][/hide]

Массив, может быть дополнен необходимыми символами. В одинарных кавычках пишем символ, который мы будем использовать в коде, далее определяем сегменты, которые будут включены для вывода этого символа. Ненужные символы можно исключить из массива для экономии места.
Хочу отметить то, что встроенная таблица MAX7219,7221, кроме цифр содержит пять символов: "H", "E", "L", "P", "-". Не густо, можно составить следующие слова: HELL0 (для вывода буквы "О", используем 0(символ ноль)), HELP, HELL, HOPE, HOLE, HOLP, LOPE, POLE, HOE, HOP, LOP. Это наиболее вразумительные слова, которые я нашел.

Мы писали, мы писали
Наши пальчики устали
Мы немножко отдохнем
И опять писать начнём…

[h3]Пример работы[/h3]
Вот мы и дошли до примера использования. Будем разбирать пример кода, который показан в демонстрационном видео вначале статьи. Код в достаточной мере прокомментирован, поэтому разберём только основные моменты.
Инициализация аппаратных устройств МК.

Инициализация входа внешнего прерывания INT0.
[code]// External interrupt INT0
EIMSK = (1 << INT0);
EICRA = ( 0 << ISC01) | (1 << ISC00);
// ISC11 ISC10 Description
// 0 0 The low level of INT1 generates an interrupt request.
// 0 1 Any logical change on INT1 generates an interrupt request.
// 1 0 The falling edge of INT1 generates an interrupt request.
// 1 1 The rising edge of INT1 generates an interrupt request.
[/code]
На вход прерывания подается сигнал SQW с модуля DS3231. Сигнал подается с частотой 1Гц. Прерывание настроено любое изменение уровня, на спад и подъём. В результате, обработчик вызывается два раза в секунду.

Инициализация Таймера 0.
[code]
// Timer 0 init
TCCR0A = 0x00;
TCCR0B = (1 << CS02) | (0 << CS01) | (1 << CS00);
TCNT0 = 0x00;
TIMSK0 = (1 << TOIE0);
[/code]
Таймер срабатывает по переполнению с интервалом в 30,5 мс. В обработчике таймера устанавливается флаг проверки кольцевого буфера USART приемника. Поскольку маломальского кнопочного интерфейса в этом демо-проекте я не предусматривал, а время как-то надо было установить, вот я и прикрутил простенький обмен, благо плата Arduino NANO имеет на борту USB-serial COM TTL. 

Инициализация MAX72xx и программного I2C интерфейса
[code]
MAX72xx_Init(5);		// Инициализация MAX72xx

i2c_Init();			// Инициализация программного интерфейса I2C
Инициализация RTC.
	/* Инициализация RTC */
#ifdef DS1307
	rtc_init( 1 << CTRL_SQWE );	// DS1307 init data
#endif
#ifdef DS323x
	rtc_init( ( 1 << CTRL_CONV ) | ( 0 << CTRL_EOSC ) | ( 1 << CTRL_BBSQW ) | ( 0 << CTRL_INTCN ) );	// DS323x init data
#endif
[/code]

Для примера, я под определителями написал инициализацию для DS1307 и для DS323x.
Вызов функции инициализации USART.

[code]USART_Init(MYUBRR);			// Инициализация USART[/code]

Далее идет блок кода демонстрирующий возможности вывода.
/[code]
	/* Демонстрация возможностей вывода библиотеки MAX72xx*/
	_delay_ms(1000);
	MAX72xx_OutSym("  HELLO   7219  ", 16);		// Вывод строки
	_delay_ms(4000);
	for(int c = 0; c < 4; c++) {
		for(int i = 0; i < 16; i++) {
			MAX72xx_SetIntensity(0, i);		// Установка яркости индикатора 0
			MAX72xx_SetIntensity(1, i);		// Установка яркости индикатора 1
			_delay_ms(50);
		}
		_delay_ms(100);
		for(int i = 15; i > -1; i--) {
			MAX72xx_SetIntensity(0, i);
			MAX72xx_SetIntensity(1, i);
			_delay_ms(50);
		}
		_delay_ms(100);
	}
	_delay_ms(4000);

	MAX72xx_SetIntensity(0, 5);
	MAX72xx_SetIntensity(1, 5);
	_delay_ms(4000);

	MAX72xx_Clear(0);				// Очистка индикатора 0
	MAX72xx_Clear(1);				// Очистка индикатора 1
	_delay_ms(1000);

	MAX72xx_OutInt(0, 78456, 0);	// Простой вывод числа на индикатор 0
	MAX72xx_OutInt(1, -12345, 0);	// Простой вывод отрицательного числа на индикатор 1
	_delay_ms(4000);

	MAX72xx_Clear(0);
	MAX72xx_Clear(1);
	_delay_ms(1000);

	MAX72xx_OutInt(0, 123456, 3);	// Простой вывод числа на индикатор 0 с установкой точки в позицию 3
	MAX72xx_OutInt(1, 654321, 3);	// Простой вывод отрицательного числа на индикатор 1 с установкой точки в позицию 3
	_delay_ms(4000);

	MAX72xx_Clear(0);
	MAX72xx_Clear(1);
	_delay_ms(1000);

	MAX72xx_OutIntFormat(123, 1, 3, 0);	// Форматированный вывод числа с позиции 1 по позицию 3
	_delay_ms(4000);

	MAX72xx_OutIntFormat(222, 5, 7, 6);	// Форматированный вывод числа с позиции 5 по позицию 7 с установкой точки
	_delay_ms(4000);

	MAX72xx_OutIntFormat(-111, 9, 12, 0);	// Форматированный вывод отрицательного числа с позиции 9 по позицию 12
	_delay_ms(4000);

	MAX72xx_OutIntFormat(-333, 13, 16, 14);	// Форматированный вывод отрицательного числа с позиции 13 по позицию 16 с установкой точки
	_delay_ms(4000);

	MAX72xx_Clear(0);
	MAX72xx_Clear(1);
	_delay_ms(1000);

	MAX72xx_OutIntFormat(1234, 3, 6, 0);
	_delay_ms(4000);

	MAX72xx_SetCommaMask(0, 40);
	_delay_ms(4000);

	MAX72xx_OutIntFormat(8746, 11, 14, 0);
	_delay_ms(4000);

	MAX72xx_SetComma(12, 1);
	_delay_ms(4000);

	MAX72xx_SetComma(12, 0);
	_delay_ms(4000);

	MAX72xx_Clear(0);
	MAX72xx_Clear(1);
	_delay_ms(1000);
	/******************************************************/
[/code]

Главный цикл программы.
В главном цикле программы я проверяю два флага: ReadRTC и ReadRingBuffer.
Флаг ReadRTC устанавливается в обработчике внешнего прерывания INT0. По этому флагу, я читаю данные с RTC.
 
[code]
if (ReadRTC == 1) {		// Проверяем флаг чтения данных с RTC

	ReadRTC = 0;
	/* Чтение времени, даты, температуры */
	rtc_get_time( (uint8_t*)&DateTime.Hour, (uint8_t*)&DateTime.Minute, (uint8_t*)&DateTime.Second);
	rtc_get_date( (uint8_t*)&DateTime.Day, (uint8_t*)&DateTime.Mons, (uint8_t*)&DateTime.Year);
	#ifdef DS323x
		Temperature = rtc_get_temperature();
	#endif
#if SYMBOL_INCLUDE
	/* Вывод на индикатор */
	sprintf(Text, "%02u%02u %2u*", DateTime.Hour, DateTime.Minute, Temperature);
	MAX72xx_OutSym(Text, 16);
	MAX72xx_SetComma(15, (BlinkPoint)?(15):(0));

	sprintf(Text, "%02u%02u", DateTime.Day, DateTime.Mons);
	MAX72xx_OutSym(Text, 8);
	MAX72xx_SetCommaMask(0, ((1 << 6) | (1 << 4)));
	MAX72xx_OutIntFormat(DateTime.Year + 2000, 1, 4, 0);
	/******************************************************/
#else
	/* Вывод на индикатор */
	MAX72xx_OutIntFormat(DateTime.Hour, 15, 16, (BlinkPoint)?(15):(0));
	MAX72xx_OutIntFormat(DateTime.Minute, 13, 14, 0);

	MAX72xx_OutIntFormat(Temperature, 9, 11, 0);

	MAX72xx_OutIntFormat(DateTime.Year + 2000, 1, 4, 0);
	MAX72xx_OutIntFormat(DateTime.Mons, 5, 6, 5);
	MAX72xx_OutIntFormat(DateTime.Day, 7, 8, 7);
#endif
	if(++BlinkPoint > 1) BlinkPoint = 0;
}
/******************************************************/
[/code]

Показаны способы вывода с таблицей символов и без использования таблицы.
[code]
#if SYMBOL_INCLUDE
	/* Вывод на индикатор */
	sprintf(Text, "%02u%02u %2u*", DateTime.Hour, DateTime.Minute, Temperature);
	MAX72xx_OutSym(Text, 16);
	MAX72xx_SetComma(15, (BlinkPoint)?(15):(0));

	sprintf(Text, "%02u%02u", DateTime.Day, DateTime.Mons);
	MAX72xx_OutSym(Text, 8);
	MAX72xx_SetCommaMask(0, ((1 << 6) | (1 << 4)));
	MAX72xx_OutIntFormat(DateTime.Year + 2000, 1, 4, 0);
	/******************************************************/
#else
	/* Вывод на индикатор */
	MAX72xx_OutIntFormat(DateTime.Hour, 15, 16, (BlinkPoint)?(15):(0));
	MAX72xx_OutIntFormat(DateTime.Minute, 13, 14, 0);

	MAX72xx_OutIntFormat(Temperature, 9, 11, 0);

	MAX72xx_OutIntFormat(DateTime.Year + 2000, 1, 4, 0);
	MAX72xx_OutIntFormat(DateTime.Mons, 5, 6, 5);
	MAX72xx_OutIntFormat(DateTime.Day, 7, 8, 7);
#endif
	if(++BlinkPoint > 1) BlinkPoint = 0;
}
/******************************************************/
[/code]

Проверка флага [b]ReadRingBuffer[/b]
Флаг выставляется в обработчике прерывания таймера 0 по переполнению. То есть, мы через заданный интервал проверяем кольцевой буфер на наличие правильного пакета. Как я реализую обмен я рассказывал в своей статье про Машинку.
[code]
if (ReadRingBuffer == 1) {		// Проверяем флаг чтения кольцевого буфера

	ReadRingBuffer = 0;

	if ( RB_read_buffer((uint8_t *)&RXPacket) == 1 ) {		// Проверяем кольцевой буфер
		/* Разбор команд */
		switch(RXPacket.Cmd) {
			case SetTime: {
				rtc_set_time(RXPacket.Data[0], RXPacket.Data[1], 0 );
			}; break;
			case SetDate: {
				rtc_set_date(RXPacket.Data[0], RXPacket.Data[1], RXPacket.Data[2] );
			}; break;
			case SetRS: {
				memcpy(RXText, (uint8_t*)&(RXPacket.Data), 16);
				RXText[16] = 0x00;
			}; break;
			case ShowRS: {
				MAX72xx_OutSym(RXText, 16);
				for (int c = 0; c < RXPacket.Data[0]; c++) {
					_delay_ms(1000);
				}
			}; break;
			case SetIntensity: {
				MAX72xx_Send(RXPacket.Data[0], INTENSITY, RXPacket.Data[1]);
			}; break;
			default: break;
		}
		/**************************************************************************/
	}
}
[/code]

В условии switch, разбирается пакет в зависимости от команды.
Команд всего пять: 
1. Установить время – 0x00
2. Установить дату – 0x01
3. Послать строку – 0x02
4. Показать строку – 0x03
5. Установить яркость индикатора.
Пакет всегда одинаковой длины – 19 байт.
Формат пакета: 
Стартовый байт, 
Байт команды, 
16 байт данных, 
Стоповый байт.
Установка времени: 's', 0x00, 0x05 (часы), 0x05 (минуты), 0x00 (секунды), 13 байт любых данных, 'e'.
Установка даты: 's', 0x01, 0x05 (день), 0x05 (месяц), 0x0F (год), 13 байт любых данных, 'e'.
Установка строки: 's', 0x02, '   HELLO   7219  ', 'e'.
Показать строку: 's', 0x03, 0x05 (время отображения в секундах), 15 байт любых данных, 'e'.
Установить яркость: 's', 0x04, 0x01 (адрес индикатора), 0x05 (интенсивность), 14 байт любых данных, 'e'.

Ну, вот вроде бы и все:  :smile:  
