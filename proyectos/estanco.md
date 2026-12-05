# Estanco · Punto de venta e inventario

Aplicación de gestión local para una tienda. Reúne ventas, inventario, compras y caja en una interfaz web en español. El repositorio de la aplicación es privado.

![Demostración de Estanco con datos ficticios. Se registra un producto, se abre caja, se confirma una venta, se revisa la existencia y se cierra caja.](./estanco-demo.gif)

## Qué resuelve

Registrar una venta afecta tanto al inventario como al efectivo del turno. Estanco conserva esos movimientos junto con los datos de la venta para que el personal pueda revisar qué se vendió, cuántas unidades quedan y cuánto efectivo debería haber al cerrar.

## Decisiones técnicas

- **Instalación local.** Node.js y Express sirven la interfaz y la API desde el mismo equipo. MariaDB guarda el catálogo, los lotes, las ventas y los turnos.
- **Cambios concurrentes.** El backend compara la revisión recibida con la revisión almacenada dentro de una transacción. Si otra sesión guardó primero, rechaza la actualización para evitar sobrescribir sus cambios.
- **Cuadre de caja.** La aplicación calcula el efectivo esperado a partir de la apertura y los movimientos del turno. El cierre se registra cuando los totales contados coinciden con los esperados.

## Escenario verificado

La demostración se ejecutó con la aplicación real y una base MariaDB desechable. Todos los datos de la tienda, el operador y el producto son ficticios.

| Paso | Resultado |
| --- | --- |
| Registrar el producto | 20 unidades a COP 4.500 cada una |
| Abrir caja | Saldo inicial de COP 20.000 |
| Confirmar la venta en efectivo | 10 unidades por COP 45.000, con COP 5.000 de cambio al recibir COP 50.000 |
| Revisar inventario | 10 unidades restantes, por debajo del mínimo de 11 |
| Cerrar caja | COP 65.000 esperados y contados |

La instalación se probó desde un clon limpio de `main`. Pasaron las 31 pruebas del backend y se completó el recorrido de venta y cierre en Chromium.

[Guía de instalación en `main` (requiere acceso al repositorio privado)](https://github.com/JerssonF/Estanco/blob/main/README.md#inicio-rápido-para-desarrollo-en-linux) · [Volver al perfil](../README.md)
