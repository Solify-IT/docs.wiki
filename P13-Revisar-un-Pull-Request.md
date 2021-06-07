# P13

## Objetivos

  * Verificar los cambios del Pull Request (PR).
  * Medir el estado de calidad del código que se quiere incorporar a través de defectos.

## Involucrados
  * Revisores del PR (miembros del equipo).
  * Dueño del PR.

## Entradas

  * Pull Request

## Etapas y descripciones

<table>
  <thead>
    <tr>
      <th>Etapa</th>
      <th>Actividad</th>
      <th>Encargado</th>
      <th>Práctica del CMMI</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan=3>Pre revisión.</td>
        <td>
          De acuerdo al checklist del dueño del PR definido al escribir la descripción o en su defecto con la <a href="https://github.com/Solify-IT/docs/wiki/Checklist-de-c%C3%B3digo-departamental"> checklist de código departamental</a>, realiza la verificación de los ítems escritos de acuerdo a la Si algo no se encuentra presente, registra el defecto en el Defect Log actual y corrige a la brevedad. 
        </td>
        <td rowspan=3>Autor del PR.</td>
        <td>VER1.1, M&A2.1, M&A2.3</td>
    </tr>
    <tr>
        <td>
          Determina qué entorno de verificación será usado en estas revisiones. Los entornos pueden estar en Heroku (el enlace se deberá proveer en la descripción del PR) o en local (con instrucciones de cómo probar y verificar los cambios en la descripción).
        </td>
        <td>VER2.1, CM2.1</td>
    </tr>
    <tr>
        <td>
          Comunica con el equipo de trabajo que tienes un PR listo para revisión. Solicita a mínimo 2 compañeros que realicen la revisión de tu PR. Asigna a los revisores en el PR, en la sección de "Reviewers (Revisores)".
        </td>
        <td>VER2.2</td>
    </tr>
    <tr>
      <td rowspan=5>Revisión estática</td>
      <td>Lee la descripción del PR para saber más sobre los nuevos cambios a línea base del producto de trabajo. En la descripción encontrarás el enlace al ticket con los criterios de aceptación, entre más datos.</td>
        <td rowspan=11>Team member.</td>
      <td>VER1.3, VER2.1</td>
    </tr>
    <tr>
      <td>Para identificar los componentes relacionados, revisa la pestaña "Files Changed (Archivos cambiados)" del Pull Request. Los archivos marcados con rojo y/o verde son los que necesitan una revisión.</td>
      <td>VER1.1</td>
    </tr>
    <tr>
      <td>Abre el ticket relacionado al PR (el enlace debería estar en la descripción del PR, en la sección de "tickets relevantes".), entiende los criterios de aceptación y cualquier diagrama o modelo proporcionado en el ticket, servirán para realizar la verificación del cambio.</td>
      <td>VER1.1</td>
    </tr>
    <tr>
      <td>Realiza una revisión del código de acuerdo al checklist propuesto por el encargado del PR en la descripción del mismo. Si algo se cumple, marca la casilla correspondiente. Realicen esto en parejas para mejorar la detección de defectos. Registra cualquier defecto en el Defect Log.</td>
      <td>VER1.2, M&A2.1, M&A2.3</td>
    </tr>
    <tr>
      <td>Si hay modelos del código presentes en el ticket, verifica que estén implementados de manera correcta.</td>
      <td>VER2.2, VER3.1</td>
    </tr>
    <tr>
      <td rowspan=3>Revisión con el cambio corriendo.</td>
      <td>Si el ambiente de verificación/validación es local, descarga los cambios, aplica migraciones y cualquier otra configuración establecida en la descripción del PR. Si el ambiente es en la nube, solamente abre el link proporcionado.</td>
      <td>VER1.2, RD 3.4, RD 3.5, CM2.1</td>
    </tr>
    <tr>
      <td>Verifica que los criterios de aceptación estén presentes y se cumplan. Si alguno no se cumple, registralo en el Defect Log actual.</td>
      <td>VER3.1, RD 3.4, RD 3.5, M&A2.1, M&A2.3</td>
    </tr>
    <tr>
      <td>Verifica que los modelos de interfaz gráfica se cumplan. Si alguno no se cumple, registralo en el Defect Log actual.</td>
      <td>VER3.1, RD 3.4, RD 3.5</td>
    </tr>
    <tr>
      <td rowspan=3>Post revisión.</td>
        <td>
          Si encontraste defectos o crees que la solición no satisface las necesidades del socio formador, solicita cambios en el PR para que sean atendidos por el dueño a la brevedad, comunicando los defectos registrados en el Defect Log. Puedes revisar el <a href="https://github.com/Solify-IT/docs/wiki/P18-Gestionar-m%C3%A9tricas">Proceso para gestionar métricas</a> si es necesario.
        </td>
        <td>VER3.2, VER2.3, RD 3.3, M&A2.4</td>
    </tr>
    <tr>
        <td>
         Analiza las <a href="https://github.com/Solify-IT/docs/wiki/G20-Gesti%C3%B3n-de-m%C3%A9tricas-de-defectos"> métricas sobre defectos</a> semanalmente para tener suficientes datos que permitan la toma de decisiones a partir de los resultados obtenidos. Puedes revisar el <a href="https://github.com/Solify-IT/docs/wiki/P18-Gestionar-m%C3%A9tricas">Proceso para gestionar métricas</a> si es necesario. También, consulta la guía de análisis de defectos.
        </td>
        <td>VER3.2, VER2.3, RD 3.4, M&A2.4</td>
    </tr>
    <tr>
        <td>
         Si no se encontraron defectos, aprueba los cambios del PR para poder hacer merge y hacer deploy a staging (si aplica). 
        </td>
        <td>M&A2.4</td>
    </tr>
  </tbody>
</table>

## Salidas

  * Posible aprobación de PR.
  * Posibles cambios solicitados al PR. 
  * Posibles nuevas entradas al Defect Log.

## Referencias

- [Proceso para gestionar métricas](https://github.com/Solify-IT/docs/wiki/P18-Gestionar-m%C3%A9tricas)
- [Bitácora de defectos - Soolers](https://docs.google.com/spreadsheets/d/1MVEE5b19y5CxzQJxFSf31RyKIn8mhyHfYt4_y15_M5A/edit#gid=1880816928)
- [Bitácora de defectos - Snorlax](https://docs.google.com/spreadsheets/d/1x022IPg3fytUQ_NxFjkgHFoTU2oBt1hXvNUFo9ZFTHs/edit#gid=848731056)

## Cambios

- 07/06/2021 - Cambiar el enfoque de realizar análisis en cada revisión a que sea revisión semanal.
- 07/06/2021 - Se agrega el link para la checklist de código departamental.
- 03/06/2021 - Se añaden referencias a RD.
- 21/05/2021 - Se añaden detalles para el entorno de validación.
