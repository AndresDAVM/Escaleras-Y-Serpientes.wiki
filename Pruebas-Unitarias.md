# Pruebas Unitarias

El proyecto cuenta con pruebas unitarias desarrolladas con **JUnit 5**, ubicadas en `src/test/java/co/unilibre/edu/serpientesyescaleras/modelo/`. Cubren las clases principales de la lógica del juego (paquete `modelo`).

## Cobertura de pruebas

### `DadoTest`
- Verifica que `lanzar()` siempre devuelva un valor entre 1 y 6.
- Verifica que `getUltimoValor()` coincida con el último valor lanzado.

### `JugadorTest`
- Verifica que un jugador nuevo inicie en la casilla 1.
- Verifica que `moverA(pos)` actualice correctamente la posición.
- Verifica que el nombre y el color asignados en el constructor se conserven.

### `TableroTest`
- Verifica que `calcularPosicionBase()` sume correctamente el valor del dado a la posición actual.
- Verifica que un jugador no se mueva si el resultado se pasa de la casilla 100.
- Verifica que `aplicarSerpienteOEscalera()` devuelva la cola correcta al caer en la cabeza de una serpiente.
- Verifica que `aplicarSerpienteOEscalera()` devuelva el final correcto al caer en el inicio de una escalera.
- Verifica que una casilla sin serpiente ni escalera no altere la posición.

### `PartidaTest`
- Verifica que no haya ganador al iniciar la partida.
- Verifica que `verificarGanador()` detecte correctamente al jugador que llega a la casilla 100.
- Verifica que `avanzarTurno()` pase correctamente al siguiente jugador.
- Verifica que el turno regrese al primer jugador tras recorrer toda la lista.

## Cómo ejecutar las pruebas

Desde IntelliJ: clic derecho sobre el paquete `modelo` dentro de `src/test/java` → **Run 'Tests in modelo'**.

Desde la terminal:
```bash
mvn test
```

## Resultado esperado

Todas las pruebas deben pasar (en verde), validando que la lógica del juego (movimiento, serpientes, escaleras, turnos y condición de victoria) funciona correctamente antes de integrarla con la interfaz gráfica.