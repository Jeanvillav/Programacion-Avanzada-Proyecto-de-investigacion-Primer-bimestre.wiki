## Programación Concurrente en Go

Integrantes del grupo:
- Jean Álvarez
- Sebastían Mendieta 
- Jean Villavicencio

Lenguaje de programación asignado: Go

## Introducción

En este proyecto de investigación sobre programación concurrente en diferentes lenguajes de programación, nos enfocaremos en analizar cómo Go implementa la programación concurrente en comparación con el modelo basado en Threads utilizado en Java.

El objetivo principal de este trabajo es explorar y comprender el modelo de programación concurrente de Go, así como identificar las similitudes y diferencias con el enfoque tradicional de Java. Además, nos proponemos investigar las técnicas y mecanismos que Go ofrece para facilitar la comunicación y colaboración entre tareas concurrentes, así como para prevenir problemas comunes en programación concurrente, como las condiciones de carrera, los bloqueos, los bloqueos de progreso, la inversión de prioridad y la escasez de recursos.

A lo largo de este proyecto, examinaremos detalladamente cómo Go aborda la concurrencia, desde los conceptos fundamentales hasta las prácticas avanzadas. Mediante la comparación y el contraste del enfoque de programación concurrente de Go con el modelo de Threads de Java, buscamos identificar las fortalezas y debilidades de Go en términos de concurrencia.

Este trabajo combinará la investigación teórica con ejemplos prácticos en Go, con el objetivo de proporcionar una visión integral de cómo se maneja la programación concurrente en este lenguaje. Al finalizar, esperamos haber adquirido un mayor entendimiento de las estrategias y técnicas utilizadas en Go para abordar la concurrencia y haber generado un recurso útil para otros desarrolladores interesados en este tema.

## Modelo de programación concurrente en Go

En Go, el modelo de programación concurrente se basa en dos conceptos fundamentales: goroutines y canales.

### Goroutines

Las goroutines son funciones ligeras que se ejecutan concurrentemente. A diferencia de los hilos de Java, las goroutines son muy eficientes y se pueden crear fácilmente. Go utiliza un scheduler para administrar las goroutines, lo que permite una concurrencia a gran escala sin los problemas asociados con los hilos pesados.

Para crear una goroutine en Go, se utiliza la palabra clave `go` seguida de una llamada a función. Por ejemplo:

```go
func main() {
	go fmt.Println("hello from goroutine") // Creamos una goroutine
	fmt.Println("hello from main")
	time.Sleep(100 * time.Millisecond) // Pausa breve para dar tiempo a la goroutine a ejecutarse
}

```

En este ejemplo, se crea una goroutine que imprime "hello from goroutine", mientras que la función principal imprime "hello from main".

La llamada a `time.Sleep(100 * time.Millisecond)` da al scheduler tiempo para asegurarse de que la goroutine pueda ejecutarse antes de que el programa principal termine.

### Canales

Los canales son mecanismos de comunicación entre goroutines. Permiten enviar y recibir datos de manera síncrona o asíncrona. Los canales actúan como tuberías que conectan goroutines entre sí.

Para crear un canal en Go, se utiliza la palabra clave `make` seguida del tipo de datos que transportarán. Por ejemplo:

```go
c := make(chan string)
```

Aquí hemos creado un canal, en donde `chan` es una palabra clave que se utiliza para declarar un tipo de dato que representa un canal.

Para enviar datos a un canal, se utiliza el operador `<-` junto con el nombre del canal. Por ejemplo:

```go
c <- "hello"
```

Esto enviará el valor "hello" al canal c.

Para recibir datos de un canal, también se utiliza el operador <-, pero en el lado derecho de una expresión de asignación. Por ejemplo:

```go
msg := <-c
```

## Ejemplo de uso 

```go
func main() {
	// Crear un canal para comunicación
	c := make(chan string)
	// Crear un canal para sincronización
	done := make(chan bool)

	// Goroutine receptora
	go func() {
		msg := <-c
		fmt.Println(msg)
		// Enviar una señal de finalización
		done <- true
	}()

	 // Enviar un mensaje al canal
	c <- "hello"

	// Esperar a que la goroutine receptora termine
	<-done
}

```

Este código crea un canal de cadenas, envía "hello" a través del canal y recibe el mensaje del canal, imprimiendo "hello".

### Comunicación y colaboración entre goroutines

Go proporciona varias formas de comunicación y colaboración entre goroutines, incluyendo:

* Canales: como se mencionó anteriormente, los canales permiten enviar y recibir datos entre goroutines.
* Mutexes: Go proporciona mutexes (mutual exclusion) para sincronizar el acceso a recursos compartidos.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

var (
	counter int
	mu      sync.Mutex // Mutex para proteger el acceso a counter
)

func increment() {
	mu.Lock() // Bloquea el mutex para asegurar exclusión mutua
	counter++
	mu.Unlock() // Desbloquea el mutex para permitir el acceso a otras goroutines
}

func main() {
	go increment()
	go increment()

	time.Sleep(time.Second)
	fmt.Println("Counter:", counter)
}

```

* WaitGroups: WaitGroups permiten a las goroutines esperar a que otras goroutines completen sus tareas.

```go
package main

import (
	"fmt"
	"sync"
)

var (
	counter int
	mu      sync.Mutex
	wg      sync.WaitGroup
)

func increment() {
	defer wg.Done() // Asegura que wg.Done() se llame al final de la función

	mu.Lock() 
	counter++
	mu.Unlock() 
}

func main() {
	wg.Add(2) // Indica que estamos esperando a que dos goroutines terminen

	go increment() 
	go increment() 

	wg.Wait() // Espera a que ambas goroutines terminen

	fmt.Println("Counter:", counter) 
}

```

### Ventajas y desventajas

El modelo de programación concurrente de Go ofrece varias ventajas, incluyendo:

* Eficiencia: las goroutines son muy ligeras y se pueden crear fácilmente, lo que permite una concurrencia a gran escala.
* Simplicidad: el modelo de canales y goroutines es fácil de entender y utilizar.
* Flexibilidad: Go proporciona varias formas de comunicación y colaboración entre goroutines.

Sin embargo, el modelo de Go también tiene algunas desventajas, como:

* Aprendizaje: el modelo de concurrencia de Go puede ser difícil de aprender para los desarrolladores sin experiencia previa.
* Error handling: Go no proporciona un mecanismo de manejo de errores integrado para la concurrencia.

## Prevención de problemas comunes en programación concurrente en Go

En Go, se han implementado diversas características y prácticas para prevenir y mitigar los problemas comunes asociados con la programación concurrente, como las condiciones de carrera, los bloqueos, los bloqueos de progreso, la inversión de prioridad y la escasez de recursos. A continuación, se detallan algunas de las estrategias utilizadas en Go para abordar estos problemas:

### 1. Evitar condiciones de carrera

Go aborda las condiciones de carrera mediante el uso de canales para la comunicación entre goroutines. Al utilizar canales para enviar y recibir datos, se evita la necesidad de compartir memoria entre goroutines, lo que reduce significativamente las posibilidades de condiciones de carrera.

### 2. Prevención de deadlock

Para prevenir deadlock, Go proporciona primitivas de sincronización como mutexes y canales. Al utilizar estas primitivas de manera adecuada y evitar bloqueos innecesarios, se puede reducir la posibilidad de deadlock en programas concurrentes en Go.

### 3. Evitar livelock

Go fomenta el uso de select statements en canales para evitar livelock. El uso de select permite a las goroutines seleccionar de múltiples canales, lo que evita que una goroutine se bloquee indefinidamente esperando en un solo canal.

Un livelock es una situación en la que dos o más goroutines (hilos de ejecución) se bloquean mutuamente, pero siguen consumiendo ciclos de CPU, impidiendo que el programa avance, siempre están cambiando sus estados debido a las acciones del otro. Entran en un ciclo de cambio de estado y no pueden continuar. 

Esto puede ocurrir cuando los goroutines intentan adquirir recursos en un orden diferente.
Estrategia para evitar livelocks:

- Asegurarnos de que los goroutines adquieran los recursos en el mismo orden.

- Utilizar un mecanismo de backoff aleatorio cuando un goroutine no puede adquirir un recurso.

```go
import (
	"fmt"//funciones de entrada/salida como Println
	"math/rand"
	"sync"//Proporciona primitivas de sincronización como WaitGroup
	"time"
)

func main() {
	rand.Seed(time.Now().UnixNano())
	wg := sync.WaitGroup{}
	wg.Add(2)

	resource1 := make(chan struct{}, 1)
	resource1 <- struct{}{}
	resource2 := make(chan struct{}, 1)
	resource2 <- struct{}{}
	// Goroutine 1
	go func() {
		defer wg.Done()
		for i := 0; i < 5; i++ {//La goroutine intentará adquirir ambos recursos hasta 5 veces.
			for {
				select {
				case <-resource1:// Intentar adquirir resource1
					select {
					case <-resource2:// Intentar adquirir resource2
						fmt.Println("Goroutine 1 adquirió ambos recursos")
						resource1 <- struct{}{} // Liberar resource1
						resource2 <- struct{}{} // Liberar resource2
						return
					default:
						fmt.Println("Goroutine 1 liberando resource1")
						resource1 <- struct{}{}//Si resource2 no está disponible, libera resource1
					}
				default:
					fmt.Println("Goroutine 1 esperando")
					time.Sleep(time.Duration(rand.Intn(100)) * time.Millisecond)// Esperar antes de reintentar
				}
			}
		}
	}()//Cierra la declaración de la goroutine

	// Goroutine 2
	go func() {
		defer wg.Done()
		for i := 0; i < 5; i++ {
			for {
				select {
				case <-resource2:// Intentar adquirir resource2
					select {
					case <-resource1: // Intentar adquirir resource1
						fmt.Println("Goroutine 2 adquirió ambos recursos")
						resource2 <- struct{}{}// Liberar resource2
						resource1 <- struct{}{}// Liberar resource1
						return
					default:
						fmt.Println("Goroutine 2 liberando resource2")
						resource2 <- struct{}{} // Liberar resource2
					}
				default:
					fmt.Println("Goroutine 2 esperando")
					time.Sleep(time.Duration(rand.Intn(100)) * time.Millisecond)// Esperar antes de reintentar
				}
			}
		}
	}()

	wg.Wait() // Esperar a que las goroutines terminen
}
```

### 4. Mitigación de resource starvation

Para mitigar la escasez de recursos, Go ofrece mecanismos como WaitGroups y context para controlar y coordinar la ejecución de goroutines. Estos mecanismos ayudan a garantizar que las goroutines se ejecuten de manera equitativa y no se queden esperando indefinidamente por recursos.

La escasez de recursos ocurre cuando un goroutine no puede avanzar debido a la falta de recursos disponibles, como memoria, CPU o canales.

Estrategias para evitar la escasez de recursos:

- Limita el número de goroutines en ejecución simultánea.
- Utiliza un pool de goroutines para reutilizar los goroutines en lugar de crearlos y destruirlos constantemente.

```go
import (
	"fmt"
	"sync" // Paquete que proporciona primitivas de sincronización como WaitGroup
)

func main() {
	const maxWorkers = 10 // Definimos el número máximo de workers permitidos

	jobs := make(chan int, 100) // Creamos un canal de trabajos con un buffer de tamaño 100

	wg := sync.WaitGroup{} // Creamos una instancia de WaitGroup

	// Iniciamos un bucle para crear maxWorkers goroutines (hilos de trabajo)
	for i := 0; i < maxWorkers; i++ {
		wg.Add(1) // Incrementamos el contador interno de WaitGroup en 1
		// Creamos una nueva goroutine
		go func() {
			defer wg.Done() // Se llamará a wg.Done() cuando la goroutine termine
			// Bucle infinito para procesar trabajos
			for job := range jobs {
				fmt.Printf("Trabajador %d procesando trabajo %d\n", i, job)
			}
		}()
	}

	// Enviamos 100 trabajos al canal de trabajos
	for i := 0; i < 100; i++ {
		jobs <- i
	}

	close(jobs) // Cerramos el canal de trabajos para indicar que no se enviarán más trabajos

	wg.Wait() // Esperamos a que todas las goroutines terminen su ejecución
}
```

### 5. Prevención de priority inversion

Go aborda la inversión de prioridad mediante el uso de primitivas de sincronización como mutexes y semáforos. Al gestionar cuidadosamente el acceso a recursos compartidos y evitar bloqueos prolongados, se puede prevenir la inversión de prioridad en programas concurrentes en Go.

La inversión de prioridad ocurre cuando un goroutine de alta prioridad se bloquea esperando un recurso que está siendo utilizado por un goroutine de baja prioridad.

Estrategia para evitar la inversión de prioridad:

- Utiliza un mutex con prioridad heredada (priority inheritance) para asegurar que el goroutine de baja prioridad hereda la prioridad del goroutine de alta prioridad mientras mantiene el mutex bloqueado.

```go
import (
	"fmt"
	"sync" // Paquete que proporciona primitivas de sincronización como Mutex y WaitGroup
)

func main() {
	// Crear una instancia de Mutex
	mutex := sync.Mutex{}

	// Definir una función para la tarea de alta prioridad
	highPriorityTask := func() {
		// Adquirir el Mutex antes de ejecutar la sección crítica
		mutex.Lock()
		// Diferir la liberación del Mutex al final de la función
		defer mutex.Unlock()
		fmt.Println("Tarea de alta prioridad en ejecución")
	}

	// Definir una función para la tarea de baja prioridad
	lowPriorityTask := func() {
		// Adquirir el Mutex antes de ejecutar la sección crítica
		mutex.Lock()
		// Diferir la liberación del Mutex al final de la función
		defer mutex.Unlock()
		fmt.Println("Tarea de baja prioridad en ejecución")
	}

	// Crear una instancia de WaitGroup
	wg := sync.WaitGroup{}
	// Agregar dos goroutines a WaitGroup
	wg.Add(2)

	// Iniciar una goroutine para ejecutar la tarea de baja prioridad
	go func() {
		// Diferir la llamada a wg.Done() al final de la goroutine
		defer wg.Done()
		lowPriorityTask()
	}()

	// Iniciar una goroutine para ejecutar la tarea de alta prioridad
	go func() {
		// Diferir la llamada a wg.Done() al final de la goroutine
		defer wg.Done()
		highPriorityTask()
	}()

	// Esperar a que ambas goroutines finalicen
	wg.Wait()
}
```


En resumen, Go ofrece un conjunto de herramientas y prácticas que ayudan a los desarrolladores a escribir programas concurrentes seguros y eficientes. Al comprender y aplicar correctamente estas técnicas, es posible evitar los problemas comunes asociados con la programación concurrente y desarrollar software robusto y confiable en Go.

### Fuentes: 
https://github.com/FuenRob/Tour-de-Go/blob/main/9.Concurrencia.md

https://www.tutorialesprogramacionya.com/goya/detalleconcepto.php?codigo=40&inicio=30&punto=40

https://coffeebytes.dev/es/go-introduccion-a-las-goroutines-y-concurrencia/

