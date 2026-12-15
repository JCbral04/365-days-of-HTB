### Contexto
Trivial es el primer nivel de CTF de Hacker 101 CTF que requiere conocimientos web

### Reconocimiento

Incialmente accedemos a una pagina web con un simple texto `Welcome to level 0. Enjoy your stay.` la cual se ve asi:
![](Pasted%20image%2020261215101021.png)

Dado que de primera mano no logramos conseguir nada util ni vemos informacion que nos sea de ayuda procedemos a ver el codigo fuente bien sea en busca de comentarios o de otros elementos que podamos encontrar, esto lo hacemos con `ctrl + u` lo cual nos da este resultado:

```hmtl
<!doctype html>
<html>
    <head>
        <style>
            body {
                background-image: url("background.png");
            }
        </style>
    </head>
    <body>
        <p>Welcome to level 0.  Enjoy your stay.</p>
    </body>
</html>
```

No hay comentarios utiles ni demas informacion hardcodeada, pero el CSS embebido referencia el recurso `background.png`, para lo cual tenemos dos formas de acceder a el:

1. Concatenar el nombre a la URL de la instancia: `<el hash>.ctf.hacker101.com/background.png`
2. DevTools (F12) -> pestana Network -> recargar la pagina (F5) con DevTools abierto -> doble click a `background.png`
![](Pasted%20image%2020261215101604.png)

Al abrir ese recurso encontrado en el codigo fuente logramos capturar el flag
![](Pasted%20image%2020261215101907.png)