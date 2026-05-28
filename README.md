# estructura-# Actividad — OOP + Estructuras de Datos · C#

| Campo | Dato |
|---|---|
| Nombre | Carlos Padilla Torres |
| Grupo | 6ºB |
| Materia | POO |
| Fecha | 2026-05-28 |

## Puntaje opción múltiple
**8 / 12** (67%)

## Etapa 01 — Calentamiento

**1. Después de ejecutar las líneas A, B, C y D ¿cuántos elementos tiene la pila?**
Respuesta: 3 — ✖ Incorrecto

**2. ¿Qué imprime la línea E? (historial.Peek())**
Respuesta: Jugo naranja — ✔ Correcto

**3. ¿Cuántos elementos quedan en la pila después de la línea F? (historial.Pop())**
Respuesta: 0 — ✖ Incorrecto

**4. ¿Qué imprime la línea G? (historial.Count)**
Respuesta: 4 — ✖ Incorrecto

**5. ¿Qué imprime la línea H? (historial.Peek() después del Pop)**
Respuesta: Torta de jamón — ✔ Correcto

**6. Si declaras Stack<string> y llamas Push(42), ¿qué ocurre?**
Respuesta: Error de compilación — Stack<string> solo acepta textos — ✔ Correcto

## Etapa 02 — Stack en vivo

**1. Tienes una pila con: Torta (tope) → Agua → Tacos (fondo). Llamas Pop() dos veces. ¿Qué queda en la pila?**
Respuesta: Solo Tacos — ✔ Correcto

**2. ¿En qué orden imprime el foreach una pila con: A (tope) → B → C (fondo)?**
Respuesta: C, B, A — ✖ Incorrecto

**3. ¿Cuál es la DIFERENCIA real entre Peek() y Pop()?**
Respuesta: Peek() mira el tope sin quitarlo; Pop() lo quita y lo devuelve — ✔ Correcto

**4. ¿Qué error lanza C# si llamas Pop() en una pila vacía?**
Respuesta: InvalidOperationException — ✔ Correcto

**5. ¿Por qué Stack<T> es la estructura ideal para implementar Ctrl+Z?**
Respuesta: Porque siempre expone el último elemento agregado — LIFO coincide con 'deshacer lo más reciente' — ✔ Correcto

**6. ¿Cuál de estas declaraciones es correcta para una pila de números enteros?**
Respuesta: Stack<int> pila = new Stack<int>(); — ✔ Correcto

## Etapa 03 — Bugs

**Bug #1:**
si no tiene nada pop, va a borrar el primer elemento de la pila, se cambia pop por peek

Stack<string> pedidos = new Stack<string>();
pedidos.Push("Tacos");
pedidos.Push("Agua");

// Quiero VER el pedido más reciente sin quitarlo
string ultimo = pedidos.Peek();       // ← ¿está bien esto?
Console.WriteLine(ultimo);
Console.WriteLine(pedidos.Count);    // espera 2, obtiene 1

**Bug #2:**
Si se necesitan numeros se declara con Stack<int>

Stack<int> precios = new Stack<int>();

precios.Push(25);        // ← ¿qué pasa aquí?
precios.Push(40);
precios.Push(15);

Console.WriteLine(precios.Pop());

**Bug #3:**
la pila està vacìa, if(pila.Count > 0) {string x = pila.Pop(); }

siempre se verifica que la pila tenga datos y utilizar bien pop o peek



## Etapa 04 — Diseño

**Reto elegido:** 🎵 App de música — Lista de reproducción LIFO

**Solución:**
using System,
using System.Collection.Generetic;

class Program 

{
     static void Main()
    {
     Stack<string> canciones new= Stack<string>();

     cancion.Push("El papà de los pollitos");
     cancion.Push("La tatema");
     cancion.Push("La tartamuda");

     string cancion = pila.Peek();

**Reflexión:**
utilizamos push para llamar a las canciones agregas, y usamos peek para llamar la ultima cancion que agregamos
de-datoss
