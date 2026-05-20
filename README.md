# QR DESDE LA TERMINAL

Un código qr es la representación gráfica de **información en binario** donde los espacios en blanco son 0 y los espacios en negro son 1. 
Estos códigos tienen limitada la cantidad de contenido o texto que pueden almacenar: 

1. **Datos numéricos**: Hasta 7.089 caracteres
2. **Datos alfanuméricos**: Hasta 4.296 caracteres
3. **Datos binarios/bytes**: Hasta 2.953 bytes (o bytes de 8 bits)
4. **Kanji/Caracteres especiales**: Hasta 1.817 caracteres

Estas limitaciones vienen de la mano del **tamaño del pixel** y del **nivel de corrección de errores** ya que, si falta información en uno de estos, puede que el contenido no sea accesible. 

- El tamaño del pixel
	- Esto es lógico debido a que cuanta más superficie tengamos para escribir información, mayor información podemos almacenar.

- Nivel de corrección de errores
	- Esto es una fórmula que te permite seguir leyendo el contenido del código QR sin importar si los datos se han "perdido" o no se pueden leer. 
	- Esta capacidad de corrección viene con cuatro diferentes niveles:
		- **Bajo (L)**: Aproximadamente el 7% de las palabras clave pueden restaurarse
		- **Media (M)**: Alrededor del 15% de las palabras clave pueden restaurarse
		- **Cuartil (Q)**: Alrededor del 25% de las palabras clave pueden restaurarse
		- **Alto (H)**: Alrededor del 30% de las palabras clave pueden restaurarse
	- Esto implica que, cuanto mayor sea la capacidad de corrección, menor es el espacio disponible para los datos.

[Información](https://qrplanet.com/help/es/article/que-capacidad-de-almacenamiento-tiene-un-codigo-qr)

# QR DESDE LA TERMINAL

## 1 - Dependencias

    sudo apt install qrencode

## 2. Parámetros

Los parámetros que podemos proporcionarle {a nivel general} son: 

    -o FILENAME
        Para indicar el nombre del archivo 
    
    -t FORMAT
        El formato con el que se guardará
            PNG PNG32 EPS SVG XPM ANSI ANSI256 ASCII ASCIIi UTF8 UTF8i ANSIUTF8 ANSIUTF8i ANSI256UTF8

    -l {LMQH}
        Nivel de corrección de errores

    -v (1-40)
        Versión/tamaño del qr

```bash
for _ in $(echo "${types[@]}"); 
do 
	qrencode -o "file.$_" -l H -v 1 -t "$_" "https://n1ghtryd3r.github.io"
done
```

## Formatos interesantes y ligeros

UTF8i           1.7 KB    
UTF8            2.2 KB
SVG             35 KB
ANSIUTF8i       2.0 KB
ANSIUTF8        2.5 KB
ANSI256UTF8     2.7 KB
ANSI256         9.7 KB
ANSI            6.4 KB
