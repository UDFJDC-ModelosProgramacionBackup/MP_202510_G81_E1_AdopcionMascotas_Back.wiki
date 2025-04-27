<div align="center">
    <img src="https://imgur.com/I4KotLC.jpg" alt="Aves de Hermes Logo" width="200"/>
    <hr width="50%">
</div>

# Reglas de negocio

| **Entidad** | **Operacion** | **Regla** |
| ----------- | ------------- | --------- |
| Shelter | Create | -El refugio debe tener un nombre único <br> -El refugio debe tener un número de teléfono válido<br>-El refugio debe tener un correo electrónico válido |
| Pet | Create | - Para crear una mascota debe tener los siguientes atributos completos: _name_, _birthDate_, _gender_, _breed_, _size_, _behaviorProfile_, _vacineCard_ <br> - El atributo _Owner_ debe crearse vacío |
| Pet | Delete | Solo el usuario administrador puede eliminar una mascota |
| Pet | Update | No se pueden actualizar los siguientes atributos (excepto el administrador): _gender_, _birthDate_, _Id_ |
| VaccineCard | Create | Debe tener una unica mascota asociada |
| VaccineCard | Delete | Solo el usuario administrador puede eliminar una tarjeta de vacunación |
| Owner | Create | - Debe tener los siguientes datos completos: _name_, _lastName_, _identificationCard_, _phone_, _email_, _address_, _houseType_ <br> - El parametro identificationCard debe ser único |
| Owner | Delete | Solo el usuario con el rol de administrador puede eliminar |
| Owner |Update|El parametro identificationCard solo puede actualizarlos el usuario administrador|
| Veterinarian | Create | - Debe tener los siguientes datos completos: _name_, _lastName_, _phone_, _email_, _licenseNumber_, _speciality_ <br> - Debe tener al menos tener una disponibilidad |
| Veterinarian | Delete | Solo el usuario con el rol de administrador puede eliminar |
| Veterinarian | Update | El parametro licenseNumber solo puede ser actualizado por un usuario administrador |
| MedicalEvent | Create | - Debe tener una única mascota asociada <br> - El evento médico debe tener una fecha y hora asignadas <br> - Debe tener un veterinario asociado |
| MedicalEvent | Delete | Solo el usuario administrador puede eliminar un evento médico |
| MedicalEvent | Update | No se pueden actualizar los siguientes atributos (excepto el administrador): _date_, _pet_, _veterinarian_ |
| ShelterEvent | Create | - Debe tener una fecha y hora asignadas <br> - Debe tener un refugio asociado |
| ShelterEvent | Delete | Solo el usuario administrador puede eliminar un evento de refugio |
| ShelterEvent | Update | No se pueden actualizar los siguientes atributos (excepto el administrador): _date_, _shelter_ |
| ShelterArrival | Create | - Debe tener una única mascota asociada <br> - Debe tener un veterinario asociado |
| ShelterArrival | Delete | Solo el usuario administrador puede eliminar un evento de llegada al refugio |
| ShelterArrival | Update | No se pueden actualizar los siguientes atributos (excepto el administrador): _date_, _pet_, _veterinarian_ |
| Multimedia | Create | Debe tener un nombre, tipo y descripción asociados |
| Multimedia | Delete | Cualquiera puede eliminar un multimedia |
| Multimedia | Update | Cualquiera puede actualizar un multimedia |
| AdoptionAplication | Create | Debe tener asociado una mascota,una fecha de inicio, una fecha de finalazacion y un estado |
| AdoptionAplication | Update | No se pueden actualizar los siguientes atributos (excepto el administrador): _date_, _pet_, _owner_ |
| AdoptionAplication | Delete | Solo el usuario administrador puede eliminar la aplication a una adoption|
| AdoptionFollowUp | Create | - Debe tener un veterinario asociado <br> - Debe registrarse una descripción del seguimiento <br> - Debe indicarse la condición de la mascota |
| AdoptionFollowUp | Update | - Solo puede ser actualizado si el estado de seguimiento es 'OPEN' <br> - Solo el veterinario asignado puede actualizar la información |
| AdoptionFollowUp | Delete | - Solo el usuario con rol administrador puede eliminar un seguimiento de adopción |
| AdoptionTest | Create | - Debe tener un veterinario asociado <br> - Debe tener un adoptante asociado |
| AdoptionTest | Update | - Solo el veterinario asignado puede actualizar la información |
| AdoptionTest | Delete | - Solo el usuario con rol administrador puede eliminar un el test de adopción |