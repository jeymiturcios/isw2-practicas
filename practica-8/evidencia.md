# Práctica 8 · Integración continua y GitHub Pages

## Evidencia

- Run de GitHub Actions y captura del check verde pendientes del primer push.
- [URL prevista de GitHub Pages](https://jeymiturcios.github.io/isw2-practicas/), pendiente de publicación y verificación.

## ¿Qué corre el pipeline y qué agregaría después?

1. GitHub Actions inicia el workflow con cada push y al abrir, reabrir o actualizar un pull request.
2. El job prepara Node.js 22 en Ubuntu y ejecuta seis pruebas de la práctica 4 sobre el cálculo de mora.
3. También ejecuta cinco pruebas de la práctica 5 sobre el procesamiento de notas y sus validaciones.
4. Si falla una prueba, Node devuelve un código de salida distinto de cero y el job queda en rojo.
5. Agregaría ESLint para revisar el JavaScript y una prueba E2E que abra el índice publicado y compruebe sus enlaces.
