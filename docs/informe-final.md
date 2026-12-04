# Informe final del proyecto · Pipeline DevSecOps de CenfoPay

**Estudiante(s):** _Karla Monge Morales_____  ·  **Curso:** CIB-665 Automatización y DevSecOps  ·  **Profesor:** Carlos Cantero Granados
**Repositorio:** https://github.com/______/______  ·  **Fecha:** _03/12/2026_____

## 1. Resumen ejecutivo (media página)
CenfoPay es una billetera digital ficticia y para protegerla, el proyecto incorpora revisiones automáticas en distintas etapas del desarrollo, por lo que cada cambio activa pruebas y análisis de seguridad. Luego, una compuerta revisa los resultados según los límites establecidos y determina si el cambio puede continuar, así, los problemas pueden detectarse antes y las decisiones quedan respaldadas por evidencia.

Al comparar los escaneos inicial y final, se observa una reducción considerable de hallazgos, aunque el resultado muestra un avance, es necesario documentar los riesgos que siguen pendientes y revisar las alertas nuevas.

Este proyecto muestra que la seguridad del pipeline depende de combinar herramientas automatizadas con reglas claras y revisión cuidadosa, para decidir si un cambio puede avanzar, no basta con contar los hallazgos: también hay que considerar su gravedad, si existe una corrección, qué tan expuesto está el sistema y por qué se acepta cualquier excepción.

## 2. Arquitectura del pipeline
Diagrama de etapas (pruebas → SAST → contenedor → DAST → secretos → compuerta) y disparadores.
Enlace a la versión final de `.github/workflows/devsecops.yml` y a la corrida aprobada.
El pipeline de CenfoPay avanza por varias etapas: primero ejecuta las pruebas de la aplicación,segundo Semgrep y Bandit revisan el código, Hadolint y Trivy analizan el contenedor y sus componentes, OWASP ZAP prueba la aplicación mientras está encendida y Gitleaks busca secretos en los archivos y en el historial. Al terminar, la compuerta de seguridad compara los resultados con los límites definidos y decide si el cambio puede continuar y el flujo se activa al abrir un pull request o hacer un push a main, cada lunes y también cuando se ejecuta manualmente con “Run workflow”. Su configuración está en .github/workflows/devsecops.yml, y la corrida final compartida puede consultarse aquí: https://github.com/karlamm08/cenfopay-devsecops/actions/runs/47023163237 
https://github.com/karlamm08/cenfopay-devsecops 

## 3. Comparativo antes vs. después
Inserta `docs/comparativo.md` (generado con `tools/comparar_reportes.py`) y comenta los cambios más relevantes.
El comparativo, generado con tools/comparar_reportes.py, muestra una disminución general de los hallazgos entre los escaneos inicial y final. En el resultado final ya no aparecen hallazgos de Bandit, Semgrep, Gitleaks ni Trivy de dependencias. Sin embargo, permanecen alertas altas en componentes del sistema operativo, una alerta crítica de configuración y otros hallazgos que requieren seguimiento.

El comparativo también identifica hallazgos persistentes y nuevos. Estos deben revisarse y documentarse según su gravedad y el estado de su corrección. Para consultar las cantidades exactas y el desglose por herramienta y severidad, véase docs/comparativo.md.
https://github.com/karlamm08/cenfopay-devsecops/blob/3721f1ee305fac2ca69ed1680af75188783cd122/docs/comparativo.md 

## 4. Escaneo de imágenes y SAST
Resumen de `docs/inventario-imagen.md` y `docs/triage-hallazgos.md`: decisiones, falsos positivos y correcciones.

Trivy permitió revisar los componentes y la configuración del contenedor , en el análisis final, Bandit, Semgrep y Trivy para dependencias ya no muestran los hallazgos iniciales.
El triage clasificó como verdaderos positivos varios problemas del código, entre ellos estaban la ejecución de comandos con datos controlados por el usuario, la inyección SQL, la carga insegura de archivos YAML, el recorrido de rutas y el registro de contraseñas, las correcciones descritas incluyen validar los destinos permitidos, usar consultas parametrizadas, cargar YAML de forma segura, restringir el acceso a archivos y evitar escribir contraseñas en los registros.

En el código se corrigieron problemas de inyección SQL y de comandos, el uso inseguro de YAML, el almacenamiento de contraseñas con MD5 y el registro de contraseñas. La imagen del contenedor se endureció mediante el uso de una base más pequeña, la ejecución sin privilegios de administrador, la eliminación de `pip` de la imagen final y la fijación de la imagen por digest. Además, se revisaron nueve hallazgos en `docs/triage-hallazgos.md` y se documentó la decisión correspondiente para cada uno: falla real, falso positivo o riesgo aceptado. También se agregó una regla propia de Semgrep para detectar `verify=False` y se comprobó su funcionamiento con siete pruebas, todas satisfactorias.

## 5. Gestión y rotación de secretos
Evidencia de rotación (`reportes/evidencia-rotacion-*.txt`), revocación y del hallazgo en el historial de git:
qué se rotó, qué se revocó y por qué el secreto quedó en `.gitleaksignore`.

El incidente INC-001 se registró después de que Gitleaks detectara seis secretos en el historial de Git, con registros desde el 14 de noviembre de 2026, se encontraban en `config.py`, en una versión anterior del Dockerfile y en `despliegue/credenciales-qa.env`, los secretos se retiraron del código y las credenciales se entregan a la aplicación mediante archivos en `/run/secrets`, no como variables de entorno, las contraseñas de prueba se almacenan en el environment `laboratorio` de GitHub y en Vault.

Durante la rotación, Vault cambió la contraseña de la base de datosa contraseña anterior fue rechazada, la nueva funcionó y la aplicación respondió con HTTP 200 sin reiniciarse. También se revocó una contraseña temporal, se destruyó el gafete anterior de la aplicación y se eliminó la versión 1 de `SECRET_KEY`. Las seis huellas se registraron en `.gitleaksignore` como hallazgos atendidos porque el historial de Git conserva las versiones anteriores; esto se hizo después de rotar y revocar las credenciales.

Al probar el proceso, `rotar-secreto.sh` indicó que la contraseña anterior seguía funcionando. La revisión comprobó que PostgreSQL aceptaba cualquier clave al conectarse por `127.0.0.1`, pero sí validaba la contraseña al conectarse por `db`. Se cambió `127.0.0.1` por `db` en `scripts/_comun.sh` y la prueba pasó. Las evidencias son `reportes/evidencia-rotacion-20261203-020114.txt` y `reportes/evidencia-revocacion-20261203-020752.txt`.

## 6. Umbrales y riesgos residuales
Resumen de `docs/umbrales-y-riesgo-residual.md`.
Se establece para Semgrep un límite de cinco errores existentes y señala que no deben incorporarse errores nuevos, para ZAP, fija un umbral de cero alertas High y un máximo de tres Medium, la corrida final compartida registró una alerta Medium, dentro del límite definid, tmbién se establecen umbrales de cero para secretos detectados por Gitleaks y alertas altas en los registros. 
Como riesgo residual, se documenta el uso de Python 3.9, mitigado mediante una imagen más pequeña, la ejecución del contenedor sin privilegios de administrador y el escaneo con Trivy. También se registra la excepción DS-0031 como falso positivo, con vencimiento el 15 de diciembre de 2026.

**Riesgos que quedan.**

| Riesgo | Por qué sigue | Qué lo reduce |
|---|---|---|
| 229 piezas del sistema operativo sin corrección | No existe versión corregida | Imagen pequeña, sin administrador, sin herramientas extra |
| `END-05`: la imagen aún trae `apt-get` | Viene en la base slim | El contenedor no corre como administrador |
| Alertas menores de ZAP | Están por debajo del umbral | Límite de 3 alertas medias |

**Excepción.** `DS-0031` (trivy-config) es un falso positivo: `ENV GPG_KEY` está vacía y la regla solo mira el nombre de la variable. Se vacía a propósito porque la imagen base trae esa clave pública y la app no la usa. Responsable: Karla. Vence: 15/12/2026.

## 7. Uso ético de datos y de la IA
Declaración de que solo se usaron datos y credenciales de prueba, y resumen de `docs/bitacora-ia.md`.

CenfoPay es un entorno ficticio de práctica. Durante el proyecto se utilizaron únicamente datos y contraseñas de prueba del curso, sin incluir datos personales ni credenciales reales. Claude se empleó como guía para seguir los pasos y comprender errores, sus respuestas se verificaron ejecutando los comandos y contrastando los resultados con los reportes del proyecto. Por ejemplo, se corrigió una indicación equivocada sobre debug=True y se eliminaron ejemplos de triage que no aparecían en los reportes. El detalle de las consultas y verificaciones está registrado en docs/bitacora-ia.md.

## 8. Conclusiones y lecciones aprendidas
La seguridad debe incorporarse desde el inicio del desarrollo, desde las primeras decisiones de diseño y las primeras líneas de código, automatizar las revisiones permite evaluar cada cambio de manera constante y detectar problemas antes de que lleguen a etapas posteriores, las herramientas cumplen funciones complementarias: SAST revisa el código sin ejecutarlo, DAST prueba la aplicación en funcionamiento y el análisis del contenedor examina su configuración y sus componentes.

El proyecto también muestra que proteger el contenedor requiere reducir su superficie de ataque: usar una imagen base pequeña, evitar ejecutarlo como administrador y fijar la imagen por digest ayuda a controlar qué se construye y con qué componentes. Tambien, las contraseñas, los tokens y otras credenciales deben mantenerse fuera del código, los registros y el historial del repositorio, por ejemplo, si una credencial queda expuesta, debe revocarse y rotarse, borrarla del archivo no elimina las copias que conserva el historial.

 El triage permite distinguir fallas reales de falsos positivos y riesgos aceptados, cada excepción debe tener una justificación, un control compensatorio, una persona responsable y una fecha de revisión, por otra parte, los umbrales deben reflejar esas decisiones, y la compuerta debe detener los cambios que no cumplan la política, de esta forma,  se mantiene un criterio consistente y se evita que una vulnerabilidad nueva pase inadvertida.

Por último, el uso de datos de prueba y de herramientas de inteligencia artificial debe ser responsable, no se deben compartir credenciales ni datos personales con asistentes de IA, sus recomendaciones deben verificarse con pruebas, comandos y reportes, mantener evidencia de las decisiones, revisar las alertas nuevas y volver a escanear después de corregir ayuda a confirmar que los cambios funcionan y que los riesgos residuales siguen bajo seguimiento.

## Anexos
Enlaces a los artefactos `evidencia-seguridad-<n>` de las corridas inicial https://github.com/karlamm08/cenfopay-devsecops/actions/runs/43851518143  y final https://github.com/karlamm08/cenfopay-devsecops/actions/runs/47237475396.

## Anexos

**Anexo A. Configuración del pipeline.** Workflow de GitHub Actions: [`.github/workflows/devsecops.yml`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/.github/workflows/devsecops.yml).

**Anexo B. Comparativo de hallazgos.** [`docs/comparativo.md`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/docs/comparativo.md), generado a partir de los reportes normalizados de las corridas inicial y final.

**Anexo C. Análisis del contenedor y triage.** [`docs/inventario-imagen.md`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/docs/inventario-imagen.md) y [`docs/triage-hallazgos.md`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/docs/triage-hallazgos.md).

**Anexo D. Umbrales y riesgos residuales.** [`docs/umbrales-y-riesgo-residual.md`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/docs/umbrales-y-riesgo-residual.md).

**Anexo E. Gestión y rotación de secretos.** Evidencias de rotación y revocación: `reportes/evidencia-rotacion-20261203-020114.txt` y `reportes/evidencia-revocacion-20261203-020752.txt`. No se incluyen valores de contraseñas, tokens ni llaves.

**Anexo F. Uso de inteligencia artificial.** [`docs/bitacora-ia.md`](https://github.com/karlamm08/cenfopay-devsecops/blob/main/docs/bitacora-ia.md).

**Anexo G. Artefactos de GitHub Actions.** Corrida inicial: https://github.com/karlamm08/cenfopay-devsecops/actions/runs/43851518143  y artefacto `evidencia-seguridad-<n>`. Corrida final: [GitHub Actions, ejecución 47023163237](https://github.com/karlamm08/cenfopay-devsecops/actions/runs/47237475396) y artefacto `evidencia-seguridad-<n>`.