# Project Details
In this document we will show the details of how we have worked, the issues we have dealt with and the restructuring.

---

## Objetivos
- [ ] Módulo de *Multilanguages*
> Conseguir que la aplicación sea multilenguaje, dependiendo del idioma del OS.
- Idiomas Disponibles:
  - es_ES
  - en_US

- [ ] Módulo de Login con *Email/Password*.
> Este módulo permitirá acceder al aplicación con una cuenta de correo eléctronico y contraseña.

- [ ] Módulo de Login con Google Account.
> Este módulo permitirá acceder al aplicación con una cuenta de Google.

- [ ] Módulo de MultiPerfil.
> Este módulo permitirá a un usuario tener más de un perfil para gestionar a diferentes personas. Este módulo será muy útil para familias que tengan a más de una persona diabetica.

- [ ] Módulo de Lectura por NFC.
> Este módulo gestionará la lectura de la parte *hardware* y obtendrá la información del nivel de glucosa.

- [ ] Módulo de Estadistica e Historial.
> Este módulo servirá para poder tener un control e historial de los niveles de glucosa.

- [ ] Módulo de Automatización y configuración de reglas.
> Este módulo consiste en una serie de configuraciones y reglas establecidas por el propio usuario con la finalidad de que la aplicación pueda, a partir del dato leído por NFC, indicar que cantidad de insulina se debe de añadir la persona.

---

## Sprint 1

### Specifications
In this sprint we maked the next funcionalities:

* Project Structure.
* Installation of necesary libraries.
* Authentication configure with Firebase.
* Multilanguage configure.
* Screens:
  - Login Screen
  - Home Screen
  - Reader Screen
  - *Navigation Menu*
  
### Wireframes 
<p align="center">
  <img src="https://github.com/LexFTW/CAD/blob/develop/assets/images/Wireframes.png" />
</p>

### Incidences
During Sprint 1, we had certain incidents that have caused us to have to look for other ways and restructure
certain aspects of the application so that it does not in any way affect to a large extent the objectives set:

* Google has not compatibility with Expo CLI and not permit do login with a Gmail user. We decide replace Google Login for Facebook Login

