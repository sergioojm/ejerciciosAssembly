> [!IMPORTANT]
> Lee que luego te olvidas 

## Para compilar

- Ensamblar el archivo .s -> .o con 'as'

```bash

as -o archivo.o archivo.s

```

- Compilar el archivo .o -> .out con 'gcc'

```bash
gcc -o archivo.out archivo.o -nostdlib -static
```


