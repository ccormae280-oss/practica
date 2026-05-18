---
title: yaml
author: Experto en Docs
date: 2023-10-27
tags: [markdown, documentación, tutorial]
draft: false
---

# Titulo 1
## Titulo 2
### Titulo 3
#### Titulo 4

**negrita**
*Cursiva*
***Ambas***

* Elemento 1
* Elemento 2
* Elemento 3

1. Primero
2. Segundo

[Enlace a google](https://google.com)

![Aquí iría una imagen](https://picsum.photos/200/300)

| COUMNA1 | COLUMNA2 |
|---------|----------|
| FILA 1 | FILA 2 |

[BAJAR A SECCIÓN DE DIAGRAMAS](#diagramas)

```para comandos
def saludar():
  print("Hola mundo");
```

>Esto es una cita
>HOlaaaa

Esta es una afirmación que necesita una nota[^2]

[^2]: Esto es una cita



---

| Columna1 | Columna2 | 
|----------|----------|
| Fila 1 | Fila 1 |

- [ ] Tarea 1
- [X] Tarea 2

## Diagramas
```mermaid
graph LR
    A[Formulario Registro] --> B{Validar Datos}
    B -- Error --> C[Mostrar Alerta]
    B -- OK --> D[Cifrar Password]
    D --> E[(Guardar en DB)]
    E --> F[Enviar Email Confirmación]


