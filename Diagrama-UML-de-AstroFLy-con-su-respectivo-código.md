
[DiagramaAstroFly.pdf](https://github.com/user-attachments/files/34052260/DiagramaAstroFly.pdf)

@startuml
skinparam classAttributeIconSize 0

package vista {
    class VentanaInicioSesion {
        - campoUsuario: JTextField
        - campoContrasena: JPasswordField
        + validarCredenciales(): void
        + abrirVentanaJuego(): void
    }
    class VentanaRanking {
        - tablaRanking: JTable
        + cargarDatosRanking(): void
    }
    class VentanaJuego {
        - controlador: ControladorJuego
        - jugador: Jugador
        - labelMultiplicador: JLabel
        - labelSaldo: JLabel
        - botonAccion: JButton
        - temporizador: Timer
        -imagenFondo:Image
        -labelAnimacion:JLabel
        -gifVuelo:ImageIcon
        -gifGanador:ImageIcon
        -gifPerdedor:ImageIcon
        + VentanaJuego(jugador: Jugador, controlador: ControladorJuego)
        - inicializarComponentes(): void
        - manejarClicBoton(): void
    }
}

package operaciones {
    class MotorChoque {
        + generarPuntoChoque(): double
    }
    enum EstadoJuego {
        ESPERA
        VUELO
        CHOQUE
    }
    class ControladorJuego {
        - jugadorActual: Jugador
        - motor: MotorChoque
        - apuestaActual: Apuesta
        - multiplicadorEnPantalla: double
        -puntoChoqueOculto:double
        - estado: EstadoJuego
        + iniciarRonda(montoApostado: double): boolean
        + procesarTickTimer(): void
        + evaluarRetiro(): void
        + getEstado(): EstadoJuego
        +getMultiplicadorEnPantalla():double
    }
}

package datos {
    class Jugador {
        - nombre: String
        - saldo: double
        + apostar(monto: double): boolean
        + agregarGanancia(monto: double): void
        + getSaldo(): double
        + getNombre(): String
    }
    class Apuesta {
        - montoApostado: double
        -multiplicadorRetiro:double
        -ganada:boolean
        +Apuesta(montoApostado):double
        + calcularPremio(): double
        + resolverComoGanada(multiplicadorActual: double): void
    }
}

package datos.dto {
    class JugadorDTO {
        - nombre: String
        - saldo: double
        - contrasena: String
        + getNombre(): String
        + getSaldo(): double
        + getContrasena(): String
    }
}

package datos.dao {
    interface JugadorDAO {
        + guardarJugador(jugador: JugadorDTO): void
        + obtenerJugador(nombre: String): JugadorDTO
        + validarLogin(nombre: String, contrasena: String): boolean
        + obtenerRanking(): List<JugadorDTO>
    }
    class JugadorDAOImpl {
        - conexionBD: Connection
        + guardarJugador(jugador: JugadorDTO): void
        + obtenerJugador(nombre: String): JugadorDTO
        + validarLogin(nombre: String, pass: String): boolean
        + obtenerRanking(): List<JugadorDTO>
    }
}

' Relaciones del sistema ampliado
VentanaInicioSesion --> JugadorDAO : "Consulta credenciales"
VentanaRanking --> JugadorDAO : "Obtiene top jugadores"
VentanaInicioSesion ..> VentanaJuego : "Abre tras iniciar  sesion"
VentanaJuego --> ControladorJuego : "Envía acciones"
ControladorJuego --> Jugador : "Modifica estado"
ControladorJuego --> MotorChoque : "Pide límite"
ControladorJuego --> Apuesta : "Gestiona ronda"
JugadorDAOImpl ..|> JugadorDAO : "Implementa"
JugadorDAO ..> JugadorDTO : "Transporta"
ControladorJuego ..> JugadorDAO : "Guarda progreso"

@enduml