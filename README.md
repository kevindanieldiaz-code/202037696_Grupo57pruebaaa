# Proyecto Tarea 5 — Grupo 57 · Lenguajes Interpretados (202037696)

**Rol de trabajo: Líder de Integración.** Prototipo didáctico de cuatro
ejercicios anteriores, integrados en un sistema modular Python.

## Archivos y fuentes aportadas

| Módulo | Ejercicio |
|---|---|
| registros.py | Tarea 3: mapa Eastron SDM630 |
| alertas.py | Tarea 4: búsqueda de 30.000 lecturas y sobrecorriente |
| caudal.py | Tarea 2: control simulado de caudal WIKA |
| eficiencia.py | Ejercicio Python: TypeError en factor de potencia |
| main.py | Menú único para las cuatro simulaciones |
| pruebas.py | 18 pruebas de comportamiento y validación |
| rendimiento.py | Medición reproducible con tiempo de CPU |
| .github/workflows/pruebas.yml | Pruebas automáticas en GitHub Actions |

## Instrucciones

Instalar Python 3.11 o superior. No necesita bibliotecas externas.
Desde la carpeta del repositorio, ejecutar:

    python main.py
    python pruebas.py
    python rendimiento.py

Consulte también CONTRIBUTING.md, docs/INTEGRACION.md,
docs/PEP8_Y_RIESGOS.md y docs/REVISION_TECNICA_GRUPO57.md.

## Precisión académica y advertencias

Los cuatro procesos ilustran sistemas distintos y NO se presentan como
un controlador físico unificado. Los umbrales son ilustrativos. La alarma
de corriente en 25 A es independiente de la pertenencia al historial;
las consultas con set requieren precalcular un índice que consume RAM.

La medición debe reproducirse en Google Colab con el mismo número de
registros y repeticiones. NO se ha demostrado implementación industrial.

## Cambios necesarios para cumplir la guía

Grupo confirmado: **57**. Este repositorio ya es público.
Su nombre contiene el sufijo provisional `pruebaaa`; en **Settings →
General → Repository name** debe cambiarse a `202037696_Grupo57`. El grupo debe publicar el enlace
en el foro UNAD, aportar los códigos originales de sus integrantes y
guardar capturas reales del foro, commits, Contributors y coevaluación.
No se atribuyen commits de una sola cuenta a otros estudiantes.

> **Nota de trazabilidad:** este repositorio nuevo se pobló desde el
> prototipo elaborado previamente en `HOLLAAA`. Sus commits nuevos
> registran la importación, no aportes independientes de compañeros.
