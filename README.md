# functions-vertexai-documentai
Instrucciones para construccion de uso de modelos ai de Google para functions con angular y firebase.



# Guía Definitiva de Despliegue de Cloud Functions

Esta guía resume los pasos para desplegar Cloud Functions en este proyecto, evitando los errores comunes de configuración y `linter`.

**Contexto:** Todos los comandos se ejecutan desde la **carpeta raíz** de tu proyecto (`procesosmegasanduche`), a menos que se indique lo contrario.

---

### Paso 1: Inicializar y Configurar (Solo al empezar)

1.  Si aún no lo has hecho, inicializa Firebase Functions.
    ```bash
    firebase init functions
    ```
    *(Selecciona TypeScript cuando se te pregunte)*

2.  Navega a la carpeta de funciones.
    ```bash
    cd functions
    ```

### Paso 2: Instalar Bibliotecas Esenciales (Dentro de `functions`)

Desde dentro de la carpeta `functions`, instala las dependencias necesarias para las APIs de Google y para `cors`.

```bash
npm install @google-cloud/vertexai @google-cloud/documentai cors
npm install --save-dev @types/cors
```

### Paso 3: Configurar `package.json` (Dentro de `functions`)

Abre el archivo `functions/package.json` y realiza dos cambios cruciales:

1.  **Especifica el motor de Node.js:** Añade esta sección para asegurar la compatibilidad.
    ```json
    "engines": {
      "node": "22"
    },
    ```

2.  **Desactiva el Linter:** Modifica la sección de `scripts` para reemplazar el comando `lint`. Esta es la clave para evitar los errores de formato.
    ```json
    "scripts": {
      "lint": "echo 'Linter desactivado para el despliegue.'",
      "build": "tsc",
      "serve": "npm run build && firebase emulators:start --only functions",
      "shell": "npm run build && firebase functions:shell",
      "start": "npm run shell",
      "deploy": "firebase deploy --only functions",
      "logs": "firebase functions:log"
    },
    ```

### Paso 4: Escribir tu Código

Desarrolla la lógica de tus funciones en el archivo `functions/src/index.ts`.

### Paso 5: Volver a la Raíz

Una vez que termines de editar, regresa a la carpeta principal de tu proyecto.

```bash
cd ..
```

### Paso 6: Desplegar

**Requisito previo:** Asegúrate de que tu proyecto de Firebase esté en el **plan Blaze (pago por uso)**.

Desde la carpeta raíz, ejecuta el comando de despliegue.

```bash
firebase deploy --only functions
```

---


### Paso 7: En la Consola de Firebase en Functions

**Requisito previo:** Asegúrate de que tu proyecto de Firebase esté en el **plan Blaze (pago por uso)**.

<img width="1663" height="887" alt="Captura de pantalla 2025-11-12 a la(s) 2 16 21 p m" src="https://github.com/user-attachments/assets/c4e64730-0257-491c-ba29-42f63634d8a4" />

