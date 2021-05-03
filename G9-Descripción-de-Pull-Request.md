## Objetivos

  * Escribir una descripción de PR que comunique correctamente los cambios realizados a la base de código. 

## Creación de PR

Al crear un nuevo PR, la sección de "Descripción" se va a pre llenar con el siguiente template. 

```md
#### ¿Qué hace este PR?

#### ¿Cómo debería ser probado manualmente?

#### ¿Algún background que desees proveer? 

#### ¿Cuáles son los tickets relevantes? 

Usa el formato: SIGLAS-XX (ejemplo SNLX-99)

#### Screenshots

#### Preguntas

#### Checklist

**Assignees:**
- [ ] Añadí la documentación necesaria, si es necesario. 
- [ ] Agregué tests para probar que mi código funciona
- [ ] Revisé PRs existentes antes de publicar el mío. 

**Reviewers:**
- [ ] La Inyección de dependencias es correcta.
- [ ] No se importan archivos de niveles superiores de la arquitectura. 
- [ ] Los nombres de variables, objetos, clases y demás son entendibles. 
- [ ] El CI/CD Pipeline pasa.
 
```

Para comunicar los cambios de manera correcta, es necesario que llenes la mayor cantidad de secciones de template. Tal vez hayan ocasiones en las que no se necesiten algunas, pero las que recomendamos llenar el 100% de las veces son: 
  * **¿Qué hace este PR?**: Nos permite saber la intención del cambio, con una descripción detallada de las nuevas funcionalidades o arreglos a defectos introducidos. 
  * **¿Cómo debería ser probado manualmente?**: Tal vez la sección más importante de la descripción. Permite a los inspectores del PR saber cómo verificar/validar los nuevos cambios. Sin esta sección, puede que los revisores inviertan tiempo de más investigando cómo probar de manera correcta el cambio. 
  * **¿Cuáles son los tickets relevantes?**:  Permite a los inspectores saber más a detalle el ticket relacionado al PR. Da acceso a los criterios de aceptación, modelos y diagramas de la solución. 
  * **Checklist**: Permite llevar un registro individual de la calidad en el nuevo cambio del código. 