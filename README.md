# Battle City en Ensamblador RISC-V

Este proyecto es una reimplementación del clásico videojuego Battle City, desarrollado en lenguaje ensamblador RISC-V. Su propósito es demostrar el uso de instrucciones de bajo nivel para construir mecánicas de juego, organizar estructuras de control y manipular datos, todo dentro del contexto de un videojuego.

## Autores

- Kimberley Morales  
- Gabriel Arguedas

## Características

- Lenguaje: Ensamblador RISC-V  
- Plataforma: Simulador RISC-V (se recomienda RARS)  
- Interfaz: Consola textual (terminal de RARS)  
- Jugabilidad: Movimiento del jugador, disparo, colisiones, enemigos y niveles.

## Niveles del Proyecto

### Nivel 1: Movimiento y lógica básica

- Control del jugador mediante teclas.  
- Manejo de registros (instrucciones como add, sub, li, mv).  
- Detección de colisiones simples y renderizado en consola.

### Nivel 2: Disparos y enemigos

- Implementación de disparos con control de dirección.  
- Generación aleatoria de enemigos en el entorno.  
- Colisiones entre proyectiles y enemigos.  
- Uso de estructuras de control como beq, bne, jal y ret.

### Nivel 3: Power-ups y niveles

- Incorporación de power-ups (estrella, casco, pala, entre otros).  
- Progresión de niveles al eliminar enemigos.  
- Refuerzo de la base, pausas, reinicio del nivel y sistema de vidas.  
- Sistema de puntaje y mejoras para el jugador.

## Controles en RARS

Las teclas utilizadas se simulan mediante entrada por consola o llamadas del sistema personalizadas:

- Movimiento: W, A, S, D  
- Disparo: Barra espaciadora  
- Pausa / Reinicio: P, R  
- Selección de nivel: Teclas numéricas del 1 al 5  
- Salida: Tecla ESC

Nota: El manejo de entrada puede variar según el soporte del simulador utilizado.

## Requisitos

- RARS (RISC-V Assembler and Runtime Simulator): https://github.com/TheThirdOne/rars  
- Java (necesario para ejecutar RARS)  
- Conocimientos básicos de ensamblador y arquitectura RISC-V

## Ejecución

1. Abrir el simulador RARS.  
2. Cargar el archivo correspondiente (por ejemplo, nivel1.s, nivel2.s, nivel3.s).  
3. Ejecutar el simulador y observar el comportamiento en consola.  
4. Utilizar el modo paso a paso o establecer puntos de interrupción para análisis detallado.
