@startuml
actor Usuario
actor Administrador

Usuario --> (Registrar Ingresos)
Usuario --> (Registrar Gastos)
Usuario --> (Visualizar Balance)
Usuario --> (Generar Informes)
Administrador --> (Gestionar Usuarios)
@enduml

@startuml
class Cuenta {
  - id: int
  - nombre: string
  - saldo: float
  + depositar(monto: float): void
  + retirar(monto: float): void
}

class Transaccion {
  - id: int
  - fecha: date
  - monto: float
  - tipo: string
  + procesar(): void
}

class Categoria {
  - id: int
  - nombre: string
}

Cuenta "1" -- "*" Transaccion
Transaccion "*" -- "1" Categoria
@enduml


@startuml
actor Usuario
participant Sistema
participant BaseDeDatos

Usuario -> Sistema: Registrar Ingreso
Sistema -> BaseDeDatos: Insertar Transaccion
BaseDeDatos --> Sistema: Confirmacion
Sistema --> Usuario: Transaccion Registrada
@enduml



@startuml
start
:Inicio;
:Seleccionar Cuenta;
:Ingresar Monto;
:Seleccionar Categoria;
:Confirmar Transaccion;
if (Transaccion Exitosa) then (sí)
  :Registrar en Base de Datos;
else (no)
  :Mostrar Error;
endif
:Fin;
stop
@enduml

