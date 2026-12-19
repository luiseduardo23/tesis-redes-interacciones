# Privacidad y replicacion

## Datos que no deben publicarse

No deben agregarse al repositorio:

- Archivos `discussion.csv`, `discussion.xlsx`, `logs_*.csv` o `logs_*.xlsx` originales.
- Archivos `wiki_event_log.csv` originales.
- Respuestas individuales a encuestas.
- Evidencias que puedan mostrar nombres, correos o identificadores internos.
- Cualquier archivo que permita relacionar `P1`, `P2`, ... con una persona real.
- Texto completo de mensajes o comentarios cuando no se haya revisado su contenido.

Los archivos privados pueden compartirse por correo o mediante una carpeta privada con permisos limitados. Si se conserva un mapeo entre participantes reales e identificadores pseudonimos, este debe permanecer fuera del repositorio y de las copias publicadas.

## Datos publicos procesados

Los archivos de `data/processed/` contienen unicamente aristas y pesos. El objetivo es permitir el estudio reproducible de las redes sin publicar informacion personal.

Las columnas tienen el siguiente significado:

- `from`: nodo fuente, participante o pagina pseudonimizado.
- `to`: nodo destino, participante o pagina pseudonimizado.
- `weight`: numero de interacciones agregadas en el enlace.

## Replicacion

1. Use los registros originales obtenidos por un canal privado.
2. Conserve la tabla original sin modificar en un directorio externo.
3. Ejecute los cuadernos o scripts en `code/`.
4. Confirme que los resultados contienen solo identificadores pseudonimos antes de exportarlos.
5. Compare los CSV procesados con los archivos de `data/processed/`.
6. No publique nombres completos, IDs de Moodle ni marcas de tiempo que no sean necesarias para el estudio.
