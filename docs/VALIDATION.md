# Validacion reproducible

Los tres cuadernos y los dos scripts de procesamiento fueron probados contra copias privadas de los registros originales.

Resultados verificados:

- Los cuatro CSV generados coinciden con los archivos publicados en `data/processed/`.
- La red Wiki participante-participante tiene 63 enlaces despues de retirar P1.
- El cuaderno de foros se ejecuto con exito.
- El cuaderno de Wiki se ejecuto con exito tras reemplazar `DataFrame.append`, eliminado en Pandas 2.x.
- El cuaderno de construccion y analisis se ejecuto con exito tras actualizar importaciones de IPython y NetworkX.

Los registros privados no se almacenaron ni copiaron al repositorio.
