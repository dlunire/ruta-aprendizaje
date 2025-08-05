# RUTA DE APRENDIZAJE

Ruta de aprendizaje

---

## 🧠 RUTA DE APRENDIZAJE: SISTEMAS DE AUTÓMATAS Y ANÁLISIS SINTÁCTICO (PROFESIONAL)

> 🏁 **Objetivo final**: Diseñar e implementar un *analizador sintáctico completo* en Rust desde cero, usando bases matemáticas rigurosas.

---

### 🔹 FASE 1: Fundamentos de Teoría de Autómatas

**Objetivo**: Entender el formalismo matemático que sustenta los autómatas.

#### 1.1. Lógica Formal y Teoría de Conjuntos

* Qué es una proposición, predicado, lógica proposicional.
* Conjuntos: operaciones, potencias, producto cartesiano.
* Funciones y relaciones.
* Noción de cardinalidad finita/infinita.

> Recomendación: Revisión de Álgebra de Conjuntos. Puedes repasar esto en 1-2 días si ya tienes experiencia previa con estructuras de datos.

#### 1.2. Alfabetos, Cadenas y Lenguajes

* Definición formal de un **alfabeto Σ**
* Cadenas (strings) y operaciones con ellas (longitud, concatenación, reversa)
* Lenguaje como subconjunto de Σ\*
* Operaciones entre lenguajes: unión, intersección, complemento, concatenación, estrella de Kleene (L\*)

#### 1.3. Autómatas Finitos Deterministas (DFA)

* Definición formal del DFA: (Q, Σ, δ, q₀, F)
* Diagramas de estados
* Implementación paso a paso de un DFA en Rust
* Validación de cadenas contra reglas formales (ej: correos, enteros, tokens)

#### 1.4. Autómatas No Deterministas (NFA)

* Diferencia con DFA
* Conversión NFA → DFA
* Implementación del simulador de NFA en Rust
* Expresiones regulares y NFA

#### 1.5. Expresiones Regulares (RegEx)

* Definición algebraica (sin usar sintaxis como `/abc/`)
* Expresiones → Autómatas → Lenguaje reconocido
* Árbol de derivación para RegEx

---

### 🔹 FASE 2: Gramáticas Formales y Lenguajes

**Objetivo**: Modelar lenguajes con gramáticas que permitan analizarlos y construir árboles sintácticos.

#### 2.1. Jerarquía de Chomsky

* Tipos de gramáticas: 0, 1, 2, 3
* Lenguajes regulares vs lenguajes libres de contexto
* Relación con los analizadores léxicos y sintácticos

#### 2.2. Gramáticas Libres de Contexto (CFG)

* Definición formal: G = (V, Σ, R, S)
* Árboles de derivación
* Ambigüedad
* Eliminación de recursión izquierda
* Gramáticas LL y LR

#### 2.3. Diseño de un parser manual

* Parser descendente recursivo (manual)
* Implementación en Rust: expresiones aritméticas y árboles de sintaxis
* Tokens: `number`, `+`, `*`, `(`, `)`, etc.

---

### 🔹 FASE 3: Análisis Léxico y Sintáctico

**Objetivo**: Construir una herramienta que **lea código fuente**, lo divida en tokens y genere un **árbol sintáctico válido**.

#### 3.1. Análisis Léxico (Lexer)

* Tabla de símbolos
* Tipos de tokens (keywords, operadores, identificadores)
* Implementación de Lexer en Rust usando automatas finitos
* Tokenización de expresiones reales

#### 3.2. Analizador Sintáctico (Parser)

* LL(1), LR(0), SLR(1), LALR(1): introducción práctica
* Árbol de sintaxis abstracta (AST)
* Implementación de un parser recursivo manual
* Ejemplo: aritmética, asignaciones, expresiones booleanas

#### 3.3. Errores y recuperación

* Estrategias de recuperación
* Diagnóstico de errores léxicos vs sintácticos

---

### 🔹 FASE 4: Proyecto Real en Rust

**Objetivo**: Aplicar todo para construir tu propio **mini-parser DSL o lenguaje embebido**.

#### Proyecto sugerido:

✅ Lexer + Parser para una gramática propia tipo:

```text
let nombre = "David";
if nombre == "David" {
    print("Hola");
}
```

Implementación modular en Rust:

* Lexer: extrae tokens
* Parser: genera AST
* Evaluador: ejecuta instrucciones (opcional)

---

## 📚 Recursos recomendados

### Libros

* *Introduction to Automata Theory, Languages, and Computation* — Hopcroft, Motwani, Ullman
* *Compilers: Principles, Techniques, and Tools* (Dragon Book)
* *Programming Rust* — Jim Blandy

### Cursos

* **MIT OpenCourseWare** – *Automata, Computability, and Complexity*
* **Stanford – Compilers**
* **Rust by Example** – Oficial de Rust
