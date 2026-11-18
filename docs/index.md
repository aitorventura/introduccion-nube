# ☁️ Introducción a la Nube Pública

Módulo optativo de **Formación Profesional** — se imparte sobre **AWS Academy Learner Lab**

Montar un servidor ya no significa comprar una máquina. Significa pedirla, usarla el tiempo justo y devolverla — y pagar solo por eso. Este módulo va de saber pedir bien: qué servicio elegir, cómo conectarlo, cómo protegerlo, cómo hacer que aguante y, sobre todo, cuánto cuesta.

---

## 🎯 Qué vas a aprender

- 🧭 Moverte con soltura por la consola y la línea de comandos de un proveedor de nube real.
- 🕸️ Diseñar una red virtual con subredes públicas y privadas, y diagnosticarla cuando no funciona.
- 💾 Elegir entre almacenamiento de bloque, de objetos y compartido, y usar bases de datos gestionadas.
- ⚖️ Montar una arquitectura que sobreviva a la caída de una máquina y que escale sola cuando llega tráfico.
- 🔐 Dar permisos sin repartir contraseñas, y saber quién hizo qué y cuándo.
- 💶 Estimar el coste de una arquitectura antes de construirla, y bajarlo sin perder disponibilidad.
- 🤖 Declarar la infraestructura en código para levantarla y destruirla con un comando.

---

## 📘 Temas del módulo

Los temas se van publicando a medida que avanza el curso. Los que todavía no están disponibles aparecen bloqueados en la tabla.

| Tema | Qué cubre | RA |
|------|-----------|-----|
| 🧭 [Tema 1 — Introducción a la nube pública](tema1/index.md) | Modelos de servicio, infraestructura global, responsabilidad compartida, consola y CLI | RA1 · RA2 |
| 🕸️ [Tema 2 — Redes virtuales y cómputo](tema2/index.md) | VPC, subredes, grupos de seguridad, instancias e imágenes propias | RA3 |
| 🗄️ [Tema 3 — Almacenamiento, datos y primera arquitectura](tema3/index.md) | Bloque, objetos y ficheros compartidos, bases de datos gestionadas, arquitectura de tres capas | RA4 · RA3 |
| ⚖️ [Tema 4 — Alta disponibilidad y entrega de contenido](tema4/index.md) | Balanceo, escalado automático, DNS gestionado, HTTPS y CDN | RA3 |
| 🔐 [Tema 5 — Gobierno de la nube](tema5/index.md) | Monitorización y diagnóstico, identidad y permisos, economía de la nube | RA2 · RA1 |
| 🔒 Tema 6 — Automatización y modelos de ejecución *(próximamente)* | Infraestructura como código, serverless, contenedores gestionados | RA3 · RA4 |
| 🔒 Tema 7 — Arquitectura bien diseñada *(próximamente)* | Los seis pilares como lista de comprobación, auditoría y mejora | RA4 |

<!-- Al desbloquear un tema (ver mkdocs.yml): cambia su fila de "🔒 Tema N — título *(próximamente)*"
     a "[emoji] [Tema N — título](temaN/index.md)", igual que la fila del Tema 1. -->

---

## 🧪 Las actividades

Cada actividad es independiente: tiene su propio escenario y, cuando hace falta, su propio recurso para desplegar (una aplicación mínima, una base de datos, una imagen de contenedor...). No vas construyendo una única aplicación a lo largo del curso — cada sesión te enfrenta a un caso distinto, para que aprendas a aplicar cada servicio por sí mismo y no solo a repetir un mismo proyecto.

---

!!! danger "Norma de aula: apagar antes de salir"
    El crédito del laboratorio es limitado y compartido. Al final de **cada** sesión: parar instancias, borrar lo que no haga falta y revisar el gasto. Una instancia olvidada un fin de semana se come lo que necesitas en enero.

!!! tip "Cómo navegar"
    Haz clic en cualquier tema para empezar. Dentro de cada uno están los apuntes y las actividades en orden. Puedes usar las **flechas al pie de cada página** para avanzar o retroceder.

!!! info "Actividades A y B"
    Cada actividad tiene una parte **A**, guiada, que debe terminar todo el mundo, y una parte **B**, un reto que va más allá y suma en la calificación.
