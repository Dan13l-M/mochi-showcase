**Español** · [English](README.en.md)

# Mochi

<img src="docs/img/mochi.webp" width="180" align="right" alt="Mochi, una mascota redonda color menta que sonríe">

Agenda para Android con una mascota virtual. Junta tareas, calendario, dinero, medicamentos y gimnasio. Mochi entrega los recordatorios y celebra lo que terminas, sin regañar.

Funciona sin cuenta y sin internet: los datos se guardan cifrados en el teléfono.

**[Ver la página del proyecto](https://dan13l-m.github.io/mochi-showcase/)**, con más capturas y diagramas interactivos.

> El código es privado. Este repositorio solo presenta el proyecto. Las capturas usan datos inventados.

## Capturas

| Hoy | Agenda | Mochi | Gimnasio |
|---|---|---|---|
| ![Hoy en Matcha](docs/img/hoy-matcha.webp) | ![Agenda en Matcha](docs/img/agenda-matcha.webp) | ![Mochi en Matcha](docs/img/mochi-matcha.webp) | ![Gimnasio en Matcha](docs/img/gym-matcha.webp) |
| ![Hoy en Nocturno](docs/img/hoy-nocturno.webp) | ![Agenda en Nocturno](docs/img/agenda-nocturno.webp) | ![Mochi en Nocturno](docs/img/mochi-nocturno.webp) | ![Gimnasio en Nocturno](docs/img/gym-nocturno.webp) |

Arriba, tema Matcha con tarjetas de Fieltro; abajo, Nocturno con Burbujas. Finanzas no sale porque la app bloquea las capturas en esa pantalla.

## Qué hace

| Módulo | Función |
|---|---|
| Hoy y Agenda | Tareas con pasos, repetición y aviso; calendario mexicano con festivos y efemérides |
| Finanzas | Cuentas, gastos, tarjetas, compras a meses, apartados e inversiones |
| Medicamentos | Cada tantas horas, a horas fijas o una vez al día, con un segundo aviso si no marcas la toma; en los últimos días dice cuánto falta |
| Gimnasio | Rutinas, 1,034 ejercicios y los tuyos, descansos, progreso y propuesta de peso; el entreno se sigue desde la pantalla bloqueada |
| Mochi | Experiencia, niveles, racha y ropa por desbloquear; color, cuerpo, cara y textura a tu gusto |
| Ciclo | Opcional y apagado de fábrica; se puede cerrar con huella o PIN |
| Widgets | Cinco, con el tema de la app; tareas y tomas se marcan sin abrirla; en Ajustes se ven antes de ponerlos |

## Cómo se usa

1. Toca **+** y escríbelo como lo dirías: «Pagar la luz mañana 6 pm». Ves qué entendió antes de guardar.
2. Cuando llegue el aviso, toca **Hecho** o aplázalo desde la notificación.
3. Revisa **Hoy** para ver qué sigue.
4. Agrega un widget a la pantalla de inicio.
5. Haz un respaldo en **Ajustes → Datos**; puede llevar contraseña.

## Arquitectura

![Arquitectura de Mochi](docs/img/arquitectura.es.svg)

Las pantallas pasan siempre por repositorios. Las reglas son funciones puras. La única salida a internet es «Tarea con Mochi», que es opcional: pide código de invitación y manda solo lo que se escribe ahí. El proveedor de IA puede conservar ese texto; la app lo avisa.

<details><summary>Un recordatorio, con la app cerrada</summary>

![Secuencia de un recordatorio](docs/img/recordatorio.es.svg)
</details>

<details><summary>«Tarea con Mochi»</summary>

![Secuencia de Tarea con Mochi](docs/img/tarea-con-mochi.es.svg)
</details>

## Retos técnicos

- **Avisos con la app cerrada.** La respuesta entra a una cola guardada en el teléfono antes de atenderse, así que no se pierde si el proceso muere.
- **Datos sensibles.** Base cifrada con la llave en el almacén seguro; respaldos con AES-256-GCM.
- **IA sin llave en la app.** La guarda un servidor FastAPI, que limita a 20 consultas al día por instalación.
- **Migraciones.** La base va en la versión 37; cada cambio lleva migración y prueba.
- **Pruebas.** 6,315 de la app en la integración del 28 de diciembre de 2026, más 115 de los widgets en Kotlin.

## Hecha con

Flutter, Dart, Riverpod, Drift, SQLite3MultipleCiphers, Kotlin, Python, FastAPI y PostgreSQL.

## Estado

En desarrollo, versión 1.18.0 para Android. Aún no está en Google Play. Faltan la sincronización, el diseño completo para tablet y iOS.

---

Diagramas con [archify](https://github.com/tt-a1i/archify). Letra [Outfit](docs/fonts/OFL.txt) (OFL).
