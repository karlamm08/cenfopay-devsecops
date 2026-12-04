# Justificación de umbrales de bloqueo y riesgos residuales · CenfoPay

> Este documento acompaña a `security/politica-umbrales.yml`. Cada número de la
> política debe tener aquí su razón. Se evalúa en el criterio 4 de la rúbrica del proyecto.

## 1. Contexto de riesgo de la aplicación
- Tipo de datos que maneja (ficticios en el curso, pero tratados como si fueran reales):La aplicación CenfoPay simula una plataforma de pagos que maneja información ficticia de usuarios, credenciales de acceso y datos relacionados con operaciones de pago. Aunque los datos son de prueba, se deben proteger como si fueran reales.
- Exposición (Internet / red interna / solo laboratorio):Actualmente, la aplicación se utiliza en un entorno de laboratorio académico. No está destinada a estar expuesta públicamente en Internet.
- Marco de referencia aplicable (p. ej. PCI-DSS 6.2-6.3, Ley 8968, normativa SUGEF de TI):se considera la Ley 8968 de Costa Rica como referencia para la protección de datos personales.

## 2. Umbrales por herramienta
| Herramienta | Severidad | Umbral | Modo | Por qué este número (impacto, explotabilidad, ruido, costo de bloquear) |
|-------------|-----------|-------:|------|--------------------------------------------------------------------------|
| semgrep     | ERROR     | 5      |bloquear|  Se permiten los 5 errores que ya existen para evitar bloquear el proyecto por problemas anteriores. No se deben agregar errores nuevos.                                                                        |
| zap         | High      | 0      |bloquear|  No se permiten alertas de nivel alto porque pueden representar riesgos importantes para la seguridad de la aplicación.                                                                        |
| zap         | Medium    | 3      |bloquear|  

Se permiten las 3 alertas actuales mientras se trabaja en corregirlas. No se deben agregar alertas nuevas de este nivel.                                                                        |
| hadolint    | error     |        |      |                                                                          |
| trivy-so    | CRITICAL / HIGH |  |      |                                                                          |
| trivy-dependencias | CRITICAL / HIGH | |  |                                                                          |
| bandit      | HIGH      |        |      |                                                                          |
| gitleaks    | SECRETO   | 0      |      |                                                                          |
| endurecimiento | ALTA   |        |      |                                                                          |
| registros   | ALTA      | 0      |      |                                                                          |

## 3. Disparadores
| Evento | Qué corre | Por qué |
|--------|-----------|---------|
| pull_request a main | | |
| push a main | | |
| schedule semanal | | |
| workflow_dispatch | | |

## 4. Riesgos residuales (lo que queda abierto después de corregir)
| # | Riesgo | Origen (hallazgo/huella) | Por qué no se corrige ahora | Control compensatorio | Dueño | Revisión |
|---|--------|--------------------------|-----------------------------|-----------------------|-------|----------|
| 1 | Python 3.9 ya no recibe parches (desde oct. 2025) | Imagen base `python:3.9` | Las librerías viejas no funcionan con Python más nuevo | Imagen slim, contenedor sin root y escaneo con Trivy | Karla | Semana 2 |

### INC-001 · Secretos en el historial de git

- **Qué se filtró:** 6 secretos críticos que encontró Gitleaks: una SECRET_KEY de Flask, una contraseña y un token de integración, escritos en `app/cenfopay/config.py`, en el Dockerfile viejo y en `despliegue/credenciales-qa.env`. Este último archivo lo "borró" el equipo anterior, pero sigue en el historial.
- **Desde cuándo:** 14 de noviembre de 2026. El commit `c7b8b2b` ("Initial commit") trae los de `config.py` y el Dockerfile; el commit `fbfcc03` ("Agregar configuración de despliegue a QA") trae los de `credenciales-qa.env`.
- **Qué voy a hacer:** cancelar las contraseñas (revocar), crear unas nuevas (rotar), investigar si alguien las usó, sacarlas del código y anotar el caso. Las nuevas vendrán del environment de GitHub y de Vault.
- **Estado:** en atención. Son datos de prueba del curso, no hay contraseñas reales.
- **Responsable:** Karla (karlamm08)

## 5. Excepciones
| Herramienta | ID | Justificación | Responsable | Vence |
|---|---|---|---|---|
| trivy-config | DS-0031 | Falso positivo: `ENV GPG_KEY` está vacía y la regla solo mira el nombre. Se vacía a propósito porque la app no la usa. | Karla | 2026-12-15 |
