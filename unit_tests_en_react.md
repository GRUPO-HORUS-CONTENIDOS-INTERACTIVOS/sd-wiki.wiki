# Unit Tests en React

Usamos [Jest](https://jestjs.io/) como testing framework.

Usamos [Testing Library](https://testing-library.com/) como herramienta utilitaria para testear componentes UI.

En Jest cada archivo de test es un `test suite`, que sería un conjunto de `test cases`. Cada uno de los tests dentro del archivo es un `test case`.


### Antes que nada

```shell
npm install
```

### Ejecutar todos los tests

```shell
npm test
```

### Ejecutar un solo test suite

Por ejemplo para el test suite
`src\components\interactive\exercises\match\Match.test.js`
```shell
npm test Match
```

Si es que el nombre se machea con varios test suites, como por ejemplo
`src\components\interactive\exercises\cite\Cite.test.js` y 
`src\components\interactive\exercises\invertedCite\InvertedCite.test.js`
entonces se puede desempatar usando expresiones regulares.

```shell
npm test \bCite
```

### Ejecutar un solo test case

```shell
npm test -- --testNamePattern="In exercise with input as integer ignores accents as default"
```

Así como al ejecutar el test suite se puede usar expresiones regulares.

### Ejecutar usando IntelliJ (recomendado)

Para ejecutar todos los tests se puede configurar el runner https://www.jetbrains.com/help/idea/running-unit-tests-on-jest.html

Para ejecutar un solo test suite

![3256948401-intellij-run-jest-from-file](https://user-images.githubusercontent.com/130503134/235758598-27bc0834-ae73-4851-9999-cfe5490d3f4d.png)

Para ejecutar un solo test case

![3163675415-intellij-run-jest-from-test-case](https://user-images.githubusercontent.com/130503134/235758788-e6fec612-e4a2-4cdd-bf50-a3f6a3105fcf.png)

En cualquiera de estos casos se tiene la opción para correr en modo debug.


### Ejecutar usando VSCode (recomendado)

Abrir `Extensions Marketplace` presionando `Ctrl+Shift+X` e instalar `Jest` de `Orta`.

Abrir `Extension Settings` del plugin y habilitar el `Debug Mode`

![2785162127-vscode-jest-configure-plugin](https://user-images.githubusercontent.com/130503134/235758848-7f6aedbd-1167-45a6-888e-dfa5533c96d8.png)

Los tests se ejecutan automáticamente cuando se guardan los cambios en los archivos.

Si un test falla aparece un botón encima del test fallido para ejecutar ese test en modo debug.

![3124615637-vscode-jest-debug](https://user-images.githubusercontent.com/130503134/235758922-8f7e720c-d523-4ec6-82c1-92d97e097dcb.png)

### Convenciones al escribir los tests

Llamamos `test subject` al sujeto del test. Van a ser los componentes a testear en la mayoría de los casos.

El `test suite` tiene que tener el mismo nombre que el componente pero con extensión `.test.js`.

El `test suite` tiene que estar en la misma carpeta que el componente.

```
src\components\interactive\exercises\cite\Cite.js
src\components\interactive\exercises\cite\Cite.test.js
```

Usamos la función `describe` para describir la funcionalidad o el `feature` del `test subject`.

Usamos la función `it` para describir cada uno de los `test cases` de ese `feature`.

```javascript
// archivo Cite.test.js
describe('hide bullets', () => {
  it('shows bullets by default', () => {
    ...
  })
  it('shows bullets if show_bullets is false', () => {
    ...
  })
  it('hides bullets if show_bullets is true', () => {
    ...
  })
})
```

Esta esta forma de escribir usando `describe` e `it` proviene de `Behaviour Driven Development` donde se escriben escenarios en términos de comportamiento que nos ayudan a escribir escenarios más concisos y más separados de detalles de implementación. Por ejemplo uno de los tests del ejemplo de arriba se puede leer
```
I'm testing "Cite"
I'm "describing" the feature "Hide Bullets"
"It" (that feature) "shows bullets if show_bullets is true"
```

Contraejemplos

```javascript
describe('hide bullets', () => {
  // No usar palabras como check o validate.
  // Describir simplemente el test case, lo que vas a hacer con el feature 
  // del test subject y de lo que se espera, y NO lo que el test tiene que hacer.
  it('check if it shows bullets by default', () => {
    ...
  })
  // Usar it para describir al test subject
  it('the component shows bullets if show_bullets is false', () => {
    ...
  })
})
```