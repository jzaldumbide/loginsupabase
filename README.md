🔐 Login con Ionic Angular Standalone y Supabase

Desarrollo de Aplicaciones Móviles

Aplicación de ejemplo para implementar autenticación de usuarios utilizando Ionic Framework, Angular Standalone y Supabase.

Este proyecto permite comprender cómo integrar una aplicación móvil con un servicio de autenticación en la nube.

🎯 Objetivos de aprendizaje

Al finalizar esta práctica, el estudiante podrá:

1. Crear un proyecto Ionic utilizando Angular Standalone.
2. Configurar un proyecto en Supabase.
3. Conectar una aplicación Ionic con Supabase.
4. Implementar registro de usuarios.
5. Implementar inicio de sesión mediante correo y contraseña.
6. Consultar la sesión del usuario autenticado.
7. Cerrar sesión.
8. Comprender el funcionamiento de los servicios y la autenticación en Angular.

⸻

1. Tecnologías utilizadas

Tecnología	Descripción
Ionic	Framework para desarrollar aplicaciones móviles híbridas
Angular	Framework para desarrollar interfaces web
TypeScript	Lenguaje utilizado para implementar la lógica
Supabase	Plataforma backend basada en PostgreSQL
Supabase Auth	Servicio de autenticación de usuarios
Capacitor	Permite ejecutar aplicaciones Ionic en Android e iOS

¿Qué es Supabase?

Supabase es una plataforma Backend as a Service (BaaS) que proporciona diferentes servicios para desarrollar aplicaciones.

Entre sus principales características se encuentran:

* Base de datos PostgreSQL.
* Autenticación de usuarios.
* Almacenamiento de archivos.
* APIs.
* Funciones del lado del servidor.
* Servicios en tiempo real.

En este proyecto utilizaremos principalmente Supabase Authentication.

⸻

2. Arquitectura de la aplicación

La aplicación utiliza una arquitectura cliente-servidor.

┌───────────────────────────────┐
│       Aplicación Ionic        │
│                               │
│     Angular Standalone        │
│                               │
│  ┌─────────────────────────┐  │
│  │      Login Page         │  │
│  └────────────┬────────────┘  │
│               │               │
│  ┌────────────▼────────────┐  │
│  │    Servicio Angular     │  │
│  │       Supabase          │  │
│  └────────────┬────────────┘  │
└───────────────┼───────────────┘
                │
                │ HTTPS
                ▼
┌───────────────────────────────┐
│           Supabase            │
│                               │
│      Authentication           │
│                               │
│         PostgreSQL            │
└───────────────────────────────┘

¿Cómo funciona?

1. El usuario ingresa su correo electrónico y contraseña.
2. Angular recibe los datos del formulario.
3. La aplicación invoca un servicio de autenticación.
4. El servicio envía la solicitud a Supabase.
5. Supabase verifica las credenciales.
6. Si son correctas, devuelve una sesión.
7. La aplicación permite acceder a las funcionalidades protegidas.

Importante: La validación de credenciales se realiza en Supabase, no directamente en la aplicación móvil.

⸻

3. Requisitos previos

Antes de comenzar, instalar:

* Node.js.
* npm.
* Ionic CLI.
* Visual Studio Code.
* Git.

Verificar las instalaciones:

node --version
npm --version
ionic --version
git --version

Si Ionic CLI no está instalado:

npm install -g @ionic/cli

⸻

4. Descargar el proyecto

Clonar el repositorio:

git clone https://github.com/jzaldumbide/loginsupabase.git

Ingresar al directorio:

cd loginsupabase

Instalar dependencias:

npm install

Ejecutar la aplicación:

ionic serve

Por defecto, la aplicación estará disponible en:

http://localhost:8100

Para que la autenticación funcione, también será necesario configurar las credenciales de Supabase utilizadas por el proyecto.

⸻

5. Crear una aplicación desde cero

Si deseamos reproducir el ejercicio, podemos comenzar creando un nuevo proyecto.

ionic start loginsupabase blank --type=angular-standalone

Ingresar al directorio:

cd loginsupabase

Ejecutar:

ionic serve

Esto creará una aplicación Ionic con Angular y componentes Standalone.

¿Qué significa Standalone?

Angular Standalone permite desarrollar componentes sin necesidad de declararlos dentro de un NgModule.

Ejemplo:

import { Component } from '@angular/core';
import { IonContent, IonHeader } from '@ionic/angular/standalone';
@Component({
  selector: 'app-home',
  standalone: true,
  imports: [
    IonContent,
    IonHeader
  ],
  templateUrl: './home.page.html'
})
export class HomePage {}

Los componentes utilizados deben importarse explícitamente.

⸻

6. Crear un proyecto en Supabase

Paso 1. Crear una cuenta

Ingresar a la plataforma Supabase y crear una cuenta.

Paso 2. Crear un proyecto

Seleccionar:

New Project

Configurar:

* Nombre del proyecto.
* Organización.
* Contraseña de la base de datos.
* Región del servidor.

Esperar a que Supabase termine de aprovisionar el proyecto.

Paso 3. Obtener las credenciales

En el panel del proyecto, buscar la configuración de API.

Necesitamos:

Project URL
Publishable Key

La URL tendrá una estructura similar a:

https://xxxxxxxx.supabase.co

La clave pública tendrá un formato similar a:

sb_publishable_xxxxxxxxx

Estas credenciales permitirán conectar nuestra aplicación con Supabase.

Seguridad: Nunca colocar la clave service_role ni una clave secreta de Supabase en una aplicación Ionic. Las claves publicables están diseñadas para clientes, pero no sustituyen las políticas de seguridad de la base de datos.

⸻

7. Configurar autenticación

En Supabase ingresar a:

Authentication → Providers → Email

Verificar que esté habilitada la autenticación mediante correo electrónico.

Supabase permite trabajar con:

* Correo y contraseña.
* Enlaces mágicos.
* Códigos OTP.
* Proveedores externos, como Google.

Para esta práctica utilizaremos correo y contraseña.

Confirmación de correo

Supabase puede solicitar que los usuarios confirmen su correo electrónico antes de iniciar sesión.

Para probar el flujo completo, se recomienda mantener habilitada la confirmación de correo.

⸻

8. Instalar Supabase en Ionic

Ejecutar:

npm install @supabase/supabase-js

Esta librería proporciona los métodos necesarios para comunicarse con Supabase.

Entre ellos:

supabase.auth.signUp()
supabase.auth.signInWithPassword()
supabase.auth.getUser()
supabase.auth.getSession()
supabase.auth.signOut()

⸻

9. Configurar la conexión

Crear el archivo:

src/environments/environment.ts

Contenido:

export const environment = {
  production: false,
  supabaseUrl: 'https://TU-PROYECTO.supabase.co',
  supabaseKey: 'TU_PUBLISHABLE_KEY'
};

Reemplazar los valores por las credenciales del proyecto.

En un proyecto real, verificar que los archivos de configuración de producción y desarrollo utilicen las credenciales correctas.

⸻

10. Crear el servicio de Supabase

Generar el servicio:

ionic generate service services/supabase

Esto creará un servicio Angular.

Archivo:

src/app/services/supabase.service.ts

Implementación de referencia:

import { Injectable } from '@angular/core';
import {
  createClient,
  SupabaseClient
} from '@supabase/supabase-js';
import { environment } from
  '../../environments/environment';
@Injectable({
  providedIn: 'root'
})
export class SupabaseService {
  private supabase: SupabaseClient;
  constructor() {
    this.supabase = createClient(
      environment.supabaseUrl,
      environment.supabaseKey
    );
  }
  async registrar(
    email: string,
    password: string
  ) {
    return await this.supabase.auth.signUp({
      email,
      password
    });
  }
  async login(
    email: string,
    password: string
  ) {
    return await this.supabase.auth.signInWithPassword({
      email,
      password
    });
  }
  async obtenerUsuario() {
    return await this.supabase.auth.getUser();
  }
  async obtenerSesion() {
    return await this.supabase.auth.getSession();
  }
  async logout() {
    return await this.supabase.auth.signOut();
  }
}

Explicación del servicio

@Injectable

Permite que Angular administre el servicio mediante inyección de dependencias.

@Injectable({
  providedIn: 'root'
})

Esto permite compartir una misma instancia del servicio en la aplicación.

createClient()

Inicializa la comunicación con Supabase.

this.supabase = createClient(
  environment.supabaseUrl,
  environment.supabaseKey
);

signUp()

Registra un nuevo usuario.

this.supabase.auth.signUp({
  email,
  password
});

signInWithPassword()

Permite autenticar un usuario existente.

this.supabase.auth.signInWithPassword({
  email,
  password
});

getUser()

Consulta el usuario autenticado y valida su identidad con el servidor de autenticación.

getSession()

Recupera la información de la sesión disponible en el cliente.

No debe utilizarse por sí solo como mecanismo de autorización para operaciones sensibles.

signOut()

Finaliza la sesión del usuario.

⸻

11. Crear la página de Login

Generar una página:

ionic generate page pages/login

En una aplicación Standalone, verificar que el componente importe los elementos Ionic que utiliza.

Ejemplo de lógica:

import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import {
  IonContent,
  IonItem,
  IonInput,
  IonButton
} from '@ionic/angular/standalone';
import { SupabaseService } from
  '../../services/supabase.service';
@Component({
  selector: 'app-login',
  standalone: true,
  imports: [
    FormsModule,
    IonContent,
    IonItem,
    IonInput,
    IonButton
  ],
  templateUrl: './login.page.html'
})
export class LoginPage {
  email = '';
  password = '';
  constructor(
    private supabaseService: SupabaseService
  ) {}
  async iniciarSesion() {
    const { data, error } =
      await this.supabaseService.login(
        this.email,
        this.password
      );
    if (error) {
      console.error(error.message);
      return;
    }
    console.log(
      'Usuario autenticado:',
      data.user
    );
  }
}

Interfaz HTML

Archivo:

login.page.html
<ion-content class="ion-padding">
  <h1>Iniciar sesión</h1>
  <ion-item>
    <ion-input
      label="Correo electrónico"
      labelPlacement="stacked"
      type="email"
      [(ngModel)]="email">
    </ion-input>
  </ion-item>
  <ion-item>
    <ion-input
      label="Contraseña"
      labelPlacement="stacked"
      type="password"
      [(ngModel)]="password">
    </ion-input>
  </ion-item>
  <ion-button
    expand="block"
    (click)="iniciarSesion()">
    Ingresar
  </ion-button>
</ion-content>

¿Qué hace ngModel?

La directiva:

[(ngModel)]="email"

permite realizar una vinculación bidireccional entre el formulario y una propiedad del componente.

Cuando el usuario escribe en el campo, Angular actualiza automáticamente la variable email.

⸻

12. Registrar usuarios

Para registrar un usuario se utiliza:

async registrarUsuario() {
  const { data, error } =
    await this.supabaseService.registrar(
      this.email,
      this.password
    );
  if (error) {
    console.error(error.message);
    return;
  }
  console.log(
    'Registro procesado:',
    data.user
  );
}

Si la confirmación de correo está habilitada, el usuario deberá confirmar su dirección antes de iniciar sesión.

Un registro exitoso no siempre implica que exista una sesión activa.

⸻

13. Cerrar sesión

Para cerrar sesión:

async cerrarSesion() {
  const { error } =
    await this.supabaseService.logout();
  if (error) {
    console.error(error.message);
    return;
  }
  console.log('Sesión cerrada');
}

Supabase elimina la sesión activa del cliente según el alcance configurado para el cierre de sesión.

⸻

14. Flujo completo de autenticación

              INICIO
                │
                ▼
       Pantalla de Login
                │
                ▼
      Ingresar credenciales
                │
                ▼
      Servicio de Supabase
                │
                ▼
       Supabase Auth
                │
                ▼
      ¿Credenciales válidas?
           /          \
         NO            SÍ
         │              │
         ▼              ▼
    Mostrar error   Crear sesión
         │              │
         ▼              ▼
       Login        Página privada
                        │
                        ▼
                   Cerrar sesión
                        │
                        ▼
                       Login

⸻

15. Conceptos importantes

Autenticación

Proceso mediante el cual una aplicación verifica la identidad de un usuario.

Ejemplo:

Correo: estudiante@ejemplo.com
Contraseña: ********

Autorización

Proceso que determina qué operaciones puede realizar un usuario autenticado.

Ejemplo:

Usuario normal:
- Consultar información.
Administrador:
- Consultar información.
- Crear registros.
- Eliminar registros.

Autenticación y autorización son procesos diferentes.

Sesión

Representa el estado de autenticación de un usuario.

Supabase utiliza tokens para administrar las sesiones.

JWT

JSON Web Token es un formato de token que permite transportar información verificable.

Supabase utiliza tokens de acceso para autenticar solicitudes.

⸻

16. Seguridad

Para desarrollar aplicaciones seguras:

1. No almacenar contraseñas manualmente.
2. No incluir claves secretas en el código cliente.
3. Validar los datos ingresados.
4. Gestionar correctamente los errores.
5. Proteger las rutas privadas.
6. Utilizar políticas Row Level Security (RLS) en las tablas.
7. Utilizar HTTPS.
8. Verificar la identidad y los permisos en el backend.

Importante: Ocultar una página mediante Angular no garantiza que los datos estén protegidos.

La autorización debe aplicarse también en Supabase mediante políticas de acceso.

⸻

17. Actividad práctica

Objetivo

Extender la aplicación de autenticación implementando nuevas funcionalidades.

Parte 1. Registro

Implementar una pantalla que permita registrar usuarios utilizando:

* Correo electrónico.
* Contraseña.
* Confirmación de contraseña.

Parte 2. Login

Implementar validaciones para:

* Campos obligatorios.
* Formato de correo.
* Contraseña vacía.
* Credenciales incorrectas.

Parte 3. Página privada

Crear una página que muestre:

Bienvenido
Usuario:
estudiante@ejemplo.com
[ Cerrar sesión ]

La página solamente deberá estar disponible para usuarios autenticados.

Parte 4. Persistencia

Verificar qué sucede cuando:

1. El usuario inicia sesión.
2. Actualiza la aplicación.
3. Cierra y vuelve a abrir la aplicación.
4. Cierra sesión.

Explicar cómo se administra la sesión.

Parte 5. Investigación

Responder:

1. ¿Qué diferencia existe entre autenticación y autorización?
2. ¿Qué es un JWT?
3. ¿Qué información devuelve signInWithPassword()?
4. ¿Para qué sirve getSession()?
5. ¿Cuál es la diferencia entre getUser() y getSession()?
6. ¿Por qué no debemos almacenar contraseñas directamente en PostgreSQL?
7. ¿Qué es Row Level Security?
8. ¿Qué ventajas ofrece Supabase frente a desarrollar un backend de autenticación desde cero?

⸻

18. Entregables

Los estudiantes deberán entregar:

* Repositorio GitHub con el código fuente.
* Aplicación funcional.
* Registro de usuarios.
* Inicio y cierre de sesión.
* Página privada.
* README con instrucciones.
* Capturas de funcionamiento.
* Respuestas a las preguntas de investigación.

⸻

19. Recursos

Repositorio del ejercicio

https://github.com/jzaldumbide/loginsupabase

Documentación oficial

Supabase:

https://supabase.com/docs

Supabase Auth:

https://supabase.com/docs/guides/auth

Ionic:

https://ionicframework.com/docs

Angular:

https://angular.dev

⸻

Autor

Juan Pablo Zaldumbide

Desarrollo de Aplicaciones Móviles

Escuela Politécnica Nacional — Ecuador
