# Práctica 8 · Integración continua y GitHub Pages

## Evidencia

- Run verde de GitHub Actions: [CI en main](https://github.com/jeymiturcios/isw2-practicas/actions/runs/47543653519) (check **Pruebas de prácticas 4 y 5**).

  ![Run verde de GitHub Actions](run-verde.png)

- URL pública (GitHub Pages, desde `main` / raíz): <https://jeymiturcios.github.io/isw2-practicas/>
- Branch protection en `main`: exige que el check **Pruebas de prácticas 4 y 5** pase y que la rama esté al día antes de fusionar.

## ¿Qué corre el pipeline y qué agregaría después?

1. GitHub Actions inicia el workflow con cada push y al abrir, reabrir o actualizar un pull request.
2. El job prepara Node.js 22 en Ubuntu y ejecuta seis pruebas de la práctica 4 sobre el cálculo de mora.
3. También ejecuta siete pruebas de la práctica 5 sobre el procesamiento de notas y sus validaciones.
4. Si falla una prueba, Node devuelve un código de salida distinto de cero y el job queda en rojo.
5. Agregaría ESLint para revisar el JavaScript y una prueba E2E que abra el índice publicado y compruebe sus enlaces.
