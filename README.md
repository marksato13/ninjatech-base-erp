# Tipo F · ERP de inventario, facturacion y contabilidad

Repositorio **base** de NinjaTech. Se clona para arrancar un proyecto de cliente
de este tipo, en vez de empezar de cero.

**Finalidad:** Control financiero, trazabilidad exacta, cumplimiento tributario y procesos operativos.

---

## Cuando NO usar esto

Casi siempre. Es la arquitectura mas cara de construir y mantener. Solo entra aqui un sistema donde UN ERROR DE DATOS CUESTA DINERO REAL: stock negativo, caja descuadrada, factura mal emitida.

El arbol de decision completo, para clasificar lo que pide un cliente en treinta
segundos:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/README.md

---

## Arquitectura

Monolito modular con DDD (Evans) + arquitectura hexagonal (Cockburn). Cada area es un modulo aislado que se comunica por contratos estrictos.

| | |
|---|---|
| **Stack** | FastAPI por dominios (núcleo de Ninja Tech, decisión T-11 del 19 dic 2026). Colas para reportes pesados y emision de documentos. |
| **Base de datos** | PostgreSQL relacional estricta, con transacciones ACID y control de concurrencia. |

Detalle completo del tipo F:
https://github.com/marksato13/ninjatech-arquitectura/blob/main/02-ARQUITECTURAS/

---

## Reglas de oro

- NUNCA se borra fisicamente. Borrado logico o asiento de anulacion. Un registro contable borrado es un agujero en la auditoria.
- Transacciones ACID y control de concurrencia: dos vendedores no pueden vender la misma ultima unidad. Se resuelve con bloqueo optimista o pesimista (Fowler), no con suerte.
- El dinero en DECIMAL o en centimos enteros. Jamas en coma flotante: 0.1 + 0.2 no es 0.3, y eso descuadra una caja.
- Multi-empresa desde el dia uno, no anadido despues.

---

## Extras propios de este tipo

| Extra | Por que |
|---|---|
| **Auditoria inalterable** | Quien creo, modifico o elimino cada registro, y cuando. |
| **Generador de documentos** | Facturas, boletas, guias en PDF. En segundo plano, no en la peticion. |
| **Multi-empresa** | Varias empresas o sucursales en el mismo sistema, con datos completamente aislados. |
| **Control de concurrencia** | Bloqueo optimista o pesimista para no vender dos veces el ultimo articulo. |
| **Facturacion electronica SUNAT** | Obligatoria por ley en Peru. Es lo que convierte un proyecto de una vez en una suscripcion mensual. |

---

## Estructura

Cada carpeta lleva su propio `LEEME.md` explicando que va dentro.

```
domains/inventario           Contexto delimitado. Stock, almacenes, movimientos.
domains/facturacion          Comprobantes electronicos. En Peru: XML UBL 2.1 firmado, envio a SUNAT u OSE, y guardar el CDR.
domains/compras              Ordenes, recepciones, proveedores.
domains/contabilidad         Asientos, plan de cuentas, cierres.
shared/audit-logs            Registro INALTERABLE. Solo se anade, nunca se edita.
shared/tenancy               Aislamiento multi-empresa. Toda consulta filtra por empresa, sin excepcion.
shared/money                 Tipos de dinero. Nunca flotante. Este archivo existe para que sea imposible equivocarse.
jobs/reportes                PDF y Excel pesados, en segundo plano. El contador va a pedir Excel. Siempre.
services                     Capa de servicio: las reglas de negocio no viven en el controlador (Service Layer, Fowler).
schemas                      Validacion en doble capa.
componentes/ui               Tablas con filtros multiples, atajos de teclado, captura rapida. Quien usa un ERP lo usa ocho horas al dia: prioriza velocidad de captura sobre todo lo demas.
utils                        IGV al 18 por ciento, validacion de RUC, redondeo tributario.

docs/                        Arquitectura, base de datos e instalacion
tests/                       Unitarias, integracion y extremo a extremo
.github/workflows/           CI
```

---

## Lo que lleva esto sin excepcion

Sea cual sea el tipo, aplican las capas base y la ingenieria transversal:

| | |
|---|---|
| Capas base | https://github.com/marksato13/ninjatech-arquitectura/blob/main/03-CAPAS-BASE.md |
| Ingenieria transversal | https://github.com/marksato13/ninjatech-arquitectura/blob/main/04-INGENIERIA-TRANSVERSAL.md |
| Estandares y sus fuentes | https://github.com/marksato13/ninjatech-arquitectura/blob/main/01-ESTANDARES.md |

Tres que se olvidan siempre y cuestan caro:

- **Estados vacio, cargando y error** en toda vista que muestre datos. Disenar
  solo el caso ideal lleno de datos produce una pantalla que se ve bien en
  captura y falla el primer dia real.
- **El dinero nunca en coma flotante.** DECIMAL exacto o centimos enteros.
- **Las fechas en UTC** en la base, convertidas a America/Lima solo al mostrar.

---

## Estado

**Base recien creada.** Estructura y documentacion, sin codigo todavia.

El sistema de diseno compartido (tokens y componentes) vive en la Forja:
https://github.com/marksato13/ninjatech-forja