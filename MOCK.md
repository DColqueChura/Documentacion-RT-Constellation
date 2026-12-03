# Desarrollo aislado mediante Mocks o Test Harnesses (arneses de prueba)

**Objetivo**: crear un entorno de prueba que permita verificar el comportamiento de rt-solver sin depender de otros componentes del sistema. 

## 1. "Mock Monitor" dentro de rt-solver 
Es un componente que simula el comportamiento del rt-monitor, permitiendo que rt-solver pueda ser probado de manera aislada. Este mock monitor genera una especificacion de prueba y se lo envia al rt-solver, el cual procesa la especificacion y genera una salida que es veredicto (pass/fail) y un log de salida en formato JSON, que es enviado de vuelta al mock monitor. El mock monitor luego analiza el log de salida y determina si la prueba fue exitosa o no.

    +-----------------------------------------------------------------------+
    |  DENTRO DEL REPO: rt-solver                                           |
    |                                                                       |
    |  [ Script de Prueba / Mock Monitor ]  (ej. test_harness.py)           |
    |     │                                         ▲                       |
    |     │ 1. Publica spec textual                 │ 4. Lee veredicto y    |
    |     │    (Py, SMT2 o SymPy)                   │    valida (assert)    |
    |     ▼                                         │                       |
    |  (Cola: analysis_tasks)                 (Cola: analysis_results)      |
    |     │                                         ▲                       |
    |     │ 2. Consume                              │ 3. Publica resultado  |
    |     ▼                                         │                       |
    |  [ RT-SOLVER (Tu servicio principal) ]                                |
    |     └──> Ejecuta Z3 / SymPy / Python exec()                           |
    +-----------------------------------------------------------------------+

## 2. Estructura de RT-Solver
El rt-solver es un servicio que recibe especificaciones de prueba, las procesa y genera resultados. La estructura básica del rt-solver es la siguiente:

    rt-solver/
    ├── rt_solver/
    │   ├── __init__.py
    │   ├── __main__.py (o rt_solver_sh.py)  # Punto de entrada CLI (igual al del monitor)[cite: 6, 9]
    │   ├── config.py                        # Configuraciones globales
    │   ├── rabbitmq_server_connections.py   # Conexión entrante (tasks) y saliente (results)[cite: 6]
    │   ├── solver.py                        # Bucle principal (hilo consumidor de tareas)
    │   └── evaluators/                      # Lógica pura migrada desde rt-monitor
    │       ├── py_evaluator.py              # Solo recibe spec, hace exec() y arma PyVerdict
    │       ├── smt2_evaluator.py            # Solo recibe spec, llama a Z3 y arma SMT2Verdict[cite: 4, 7]
    │       └── sympy_evaluator.py           # Solo recibe spec, llama a SymPy y arma SymPyVerdict[cite: 4, 7]
    ├── tests/                               # <-- AQUÍ VA LO QUE PIDIÓ EL PROFE
    │   ├── mock_monitor_sender.py           # Simula al monitor enviando specs de prueba
    │   ├── mock_monitor_receiver.py         # Simula _check_verdict() leyendo respuestas
    │   └── test_e2e_solver.py               # Script automatizado (ej. con pytest) que corre todo
    ├── pyproject.toml
    └── README.md

## 3. Flujo de prueba
Debe cumplir 3 pasos sencillos para validar que el rt-solver funciona:

1. **Inyección de casos de prueba** (El falso Monitor): 
    
    Un script que se conecta a RabbitMQ y publica mensajes con especificaciones de texto "hardcodeadas" (escritas a mano para probar). 
    Por ejemplo:
    - Caso Python (format: "py"): Envía el texto "x = 5\ny = 10\nresult = (x + y == 15)\n". Espera recibir un PyVerdict con PASS.   
    - Caso Python Fallido: Envía "x = 5\nresult = (x > 10)\n". Espera recibir un PyVerdict con FAIL y además un segundo mensaje con el header type: "counterexample" (tal como hace hoy py_property_evaluator.py)[cite: 7].
    - Caso SMT2 (format: "smt2"): Envía una fórmula simple en lenguaje SMT-LIB2 para que Z3 la resuelva y devuelva PASS (SAT), FAIL (UNSAT) o MIGHT_FAIL (UNKNOWN).
