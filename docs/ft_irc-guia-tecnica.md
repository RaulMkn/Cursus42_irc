# ft_irc — Guía técnica completa

Cómo funciona `ircserv` de principio a fin, por qué está diseñado así, qué C++98 usa y cómo cumple cada punto del subject (v11.0).

> Basada en el código actual de `src/` e `inc/`: el commit `2fa318b` más las correcciones de [§13](#13-revisión-correcciones-aplicadas-y-pendientes). Todo lo que se afirma sobre el comportamiento se ha comprobado compilando el código y lanzando pruebas reales por socket (detalle en [§11.4](#114-qué-se-ha-comprobado-y-qué-no)). Cada diagrama se muestra aquí como imagen estática y tiene su versión interactiva en GitHub Pages.

## Resumen

- `ircserv` es un servidor IRC de un solo hilo: un único `poll()` vigila el socket de escucha y a todos los clientes.
- El código está partido en dos mitades que solo se conocen a través de tres ficheros: `Client.hpp` (estado compartido), `ICommandHandler.hpp` (red → protocolo) e `IServerContext.hpp` (protocolo → red).
- La red (`Server`) convierte bytes sueltos en líneas completas y vacía las colas de salida. El protocolo (`CommandHandler` + `Channel`) interpreta cada línea y se limita a encolar respuestas.
- Están todos los comandos que pide el subject (`PASS`, `NICK`, `USER`, `JOIN`, `PRIVMSG`, `KICK`, `INVITE`, `TOPIC`, `MODE i/t/k/o/l`) y algunos extra (`CAP`, `PING`, `PART`, `NOTICE`, `QUIT`).
- 0 leaks con `leaks --atExit` y 0 avisos de ASan/UBSan en las pruebas.
- La revisión encontró seis fallos, dos de ellos visibles con un cliente real: los mensajes para otros clientes se quedaban en cola ([§13.1](#131-los-mensajes-para-otros-clientes-se-quedan-en-cola)) y los reenvíos no llevaban el `:` inicial ([§13.2](#132-falta-el--inicial-en-los-mensajes-reenviados)). Los seis están corregidos y probados; §13 explica cada uno con el antes y el después. Siguen pendientes las respuestas a comandos que irssi envía por su cuenta ([§13.7](#137-compatibilidad-con-irssi)) y algunos detalles menores ([§13.8](#138-detalles-menores)).

## Índice

1. [IRC en cinco minutos](#1-irc-en-cinco-minutos)
2. [Mapa del proyecto](#2-mapa-del-proyecto)
3. [Arranque: main.cpp](#3-arranque-maincpp)
4. [La capa de red: Server](#4-la-capa-de-red-server)
5. [El objeto compartido: Client](#5-el-objeto-compartido-client)
6. [La capa de protocolo: CommandHandler](#6-la-capa-de-protocolo-commandhandler)
7. [Canales y modos: Channel](#7-canales-y-modos-channel)
8. [Recorridos completos](#8-recorridos-completos)
9. [Decisiones de arquitectura](#9-decisiones-de-arquitectura)
10. [C++98 para quien viene de Java](#10-c98-para-quien-viene-de-java)
11. [Errores, memoria y leaks](#11-errores-memoria-y-leaks)
12. [Requisitos del subject uno a uno](#12-requisitos-del-subject-uno-a-uno)
13. [Revisión: correcciones aplicadas y pendientes](#13-revisión-correcciones-aplicadas-y-pendientes)
14. [Chuleta para la defensa](#14-chuleta-para-la-defensa)
15. [Índice de diagramas](#15-índice-de-diagramas)

---

## 1. IRC en cinco minutos

IRC (Internet Relay Chat) es un protocolo de chat en texto plano sobre TCP. Lo definen la [RFC 1459](https://datatracker.ietf.org/doc/html/rfc1459) y la [RFC 2812](https://datatracker.ietf.org/doc/html/rfc2812); la referencia práctica más usada hoy es [Modern IRC](https://modern.ircdocs.horse/). Un cliente (irssi, HexChat, `nc`) abre una conexión TCP con el servidor y ambos se mandan **líneas** de texto.

### 1.1 Formato de una línea

```
mensaje     = [ ":" prefijo ESPACIO ] COMANDO [ parámetros ] CRLF
prefijo     = servidor  |  nick [ "!" user ] [ "@" host ]
parámetros  = *( ESPACIO medio ) [ ESPACIO ":" trailing ]
```

- Cada línea termina en `\r\n` (CRLF) y mide como mucho **512 bytes** contando el CRLF.
- El **prefijo** dice quién origina el mensaje. Los clientes no lo envían; el servidor siempre lo añade cuando reenvía.
- El último parámetro puede llevar espacios si empieza por `:` (el *trailing*).
- Las respuestas **numéricas** son códigos de tres cifras: `001` bienvenida, `4xx` errores, `3xx` información.

Los tres tipos de línea que verás en este proyecto:

```
Cliente → servidor   PRIVMSG #42 :hola a todos
Numérica             :irc.42madrid 001 alice :Welcome to the Internet Relay Network alice!alice@127.0.0.1
Reenvío              :alice!alice@127.0.0.1 PRIVMSG #42 :hola a todos
```

### 1.2 Registro de una conexión

Antes de poder usar el servidor, el cliente se registra. irssi manda algo así:

```
CAP LS 302                     ← negociación de capacidades IRCv3 (aquí no hay ninguna)
PASS hunter2                   ← contraseña del servidor (argv[2])
NICK alice                     ← apodo único
USER alice 0 * :Alice Liddell  ← usuario y nombre real
                               → el servidor responde 001, 002, 003 y 004
```

### 1.3 Canales, operadores y modos

- Un **canal** es una sala cuyo nombre empieza por `#`. Se crea con el primer `JOIN` y desaparece cuando se queda vacío.
- Quien crea el canal es su **operador** (se muestra como `@alice`). Los operadores pueden expulsar (`KICK`), invitar (`INVITE`), cambiar el tema (`TOPIC`) y los modos (`MODE`).
- Modos que pide el subject: `i` solo con invitación, `t` solo los operadores cambian el topic, `k` contraseña del canal, `o` dar o quitar operador, `l` límite de usuarios.

### 1.4 Lo que el subject no pide

No hay que programar un cliente ni comunicación servidor‑servidor. Solo un servidor que un cliente real (el de referencia) pueda usar como si fuera un servidor oficial, limitado a las funciones de arriba.

---

## 2. Mapa del proyecto

| Fichero | Mitad | Qué contiene |
|---|---|---|
| `src/main.cpp` | arranque | Valida argumentos, instala señales, crea `Server` y `CommandHandler` |
| `inc/Server.hpp`, `src/Server.cpp` | Parte 1 · red | Socket de escucha, único `poll()`, `accept`, `recv`, `send` y bajas. Implementa `IServerContext` |
| `inc/Client.hpp`, `src/Client.cpp` | compartido | fd y host, estado de registro, nick/user, canales, buffers de entrada y salida, cierre pedido |
| `inc/ICommandHandler.hpp` | contrato red → protocolo | `execute(client, line)` y `onClientDisconnect(client)` |
| `inc/IServerContext.hpp` | contrato protocolo → red | `findClientByNick`, `isNickInUse`, `getPassword`, `getServerName` |
| `inc/CommandHandler.hpp`, `src/CommandHandler.cpp` | Parte 2 · protocolo | Parseo, registro, comandos y permisos. Es dueño de los `Channel` |
| `inc/Channel.hpp`, `src/Channel.cpp` | Parte 2 · protocolo | Miembros, operadores, invitados, topic, modos y `broadcast` |
| `inc/Numerics.hpp` | Parte 2 | `enum Numeric` con los códigos (001, 461, 482…) |
| `Makefile` | — | Compila `ircserv` con `c++ -Wall -Wextra -Werror -std=c++98` |

Quién incluye a quién es la clave del diseño: `Server.cpp` incluye `Client.hpp` e `ICommandHandler.hpp`, nunca `CommandHandler.hpp`. `CommandHandler.cpp` incluye `Client.hpp`, `Channel.hpp`, `IServerContext.hpp` y `Numerics.hpp`, nunca `Server.hpp`. Solo `main.cpp` conoce las dos clases concretas y las conecta.

![Clases, interfaces y propiedad de la memoria](img/irc-ownership.png)

[Diagrama interactivo: clases, interfaces y memoria](https://RaulMkn.github.io/Cursus42_irc/docs/irc-ownership.html) · fuente [`irc-ownership.architecture.json`](irc-ownership.architecture.json)

El contrato entre las dos mitades (qué escribe cada capa y por dónde pasan los datos) ya estaba documentado en [`client-contract.md`](client-contract.md):

![Contrato Client entre red y protocolo](img/irc-client-contract.png)

[Diagrama interactivo: contrato Client](https://RaulMkn.github.io/Cursus42_irc/docs/irc-client-contract.html) · fuente [`irc-client-contract.architecture.json`](irc-client-contract.architecture.json)

### 2.1 El Makefile

```make
SRCS := $(wildcard $(SRC_DIR)/*.cpp)
OBJS := $(patsubst $(SRC_DIR)/%.cpp,$(OBJ_DIR)/%.o,$(SRCS))
DEPS := $(OBJS:.o=.d)

$(NAME): $(OBJS)
	@$(CXX) $(CXXFLAGS) $(OBJS) -o $(NAME)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp | $(OBJ_DIR)
	@$(CXX) $(CXXFLAGS) $(INCFLAGS) -MMD -MP -c $< -o $@

-include $(DEPS)
```

- `patsubst` transforma `src/Server.cpp` en `obj/Server.o`.
- `-MMD -MP` hace que el compilador escriba un `.d` con las cabeceras de cada `.cpp`. Con `-include $(DEPS)`, tocar `Client.hpp` recompila solo los `.cpp` que lo incluyen.
- `| $(OBJ_DIR)` es un prerrequisito *order‑only*: crea la carpeta si falta, pero que cambie su fecha no fuerza a recompilar.
- No hay relink: `$(NAME)` solo se vuelve a enlazar si cambia algún `.o`. Comprobado: el segundo `make` responde ``make: Nothing to be done for `all'``.
- Ojo con `$(wildcard ...)`: ver [§13.8](#138-detalles-menores).

---

## 3. Arranque: main.cpp

```cpp
int	main(int argc, char **argv)
{
	/* 1. argumentos: ./ircserv <port> <password> */
	if (argc != 3) { ... return (1); }
	if (!parsePort(argv[1], port)) { ... return (1); }
	std::string	password(argv[2]);
	if (password.empty()) { ... return (1); }

	/* 2. señales */
	std::signal(SIGINT, handleSignal);
	std::signal(SIGTERM, handleSignal);
	std::signal(SIGPIPE, SIG_IGN);

	/* 3. objetos en la pila y bucle */
	try
	{
		Server			server(port, password);
		CommandHandler	handler(server);

		server.setCommandHandler(handler);
		server.run();
	}
	catch (const std::exception &e)
	{
		std::cerr << "Fatal: " << e.what() << std::endl;
		return (1);
	}
	return (0);
}
```

(Extracto simplificado de `src/main.cpp:43`.)

**Validación del puerto** (`parsePort`, `src/main.cpp:25`). Rechaza la cadena vacía y cualquier carácter que no sea un dígito, así que `-1`, `+80`, `80a` o ` 80` fallan. Después convierte con `std::strtol` y exige el rango 1–65535. Un número enorme desborda a `LONG_MAX` y también queda fuera de rango.

**Señales.**
- `SIGINT` (Ctrl+C) y `SIGTERM` llaman a `handleSignal`, que solo hace `Server::requestStop()`, es decir, `_running = false`. Un manejador de señal debe hacer lo mínimo; el apagado real lo hacen los destructores al salir de `run()`.
- `SIGPIPE` se ignora. Si un cliente cierra y el servidor hace `send()` sobre ese socket, el sistema enviaría `SIGPIPE`, que por defecto **mata el proceso**. Ignorándola, `send()` devuelve `-1` y el servidor da de baja al cliente.

**Construcción y destrucción.** `server` y `handler` son objetos en la pila (no hay `new`).
- `CommandHandler handler(server)` recibe el `Server` como `IServerContext &`: el protocolo solo ve la interfaz.
- `server.setCommandHandler(handler)` guarda `&handler` como `ICommandHandler *`: la red solo ve la interfaz.
- Al salir del bloque `try`, por fin de `run()` o por una excepción, C++ destruye en orden inverso: primero `handler` (borra todos los `Channel`) y después `server` (cierra los fds y borra los `Client`). Ese orden importa: los `Channel` guardan punteros a `Client`, pero ningún destructor de `Channel` los usa, así que no se toca memoria liberada.

**Errores de arranque.** Si `bind()` falla porque el puerto está ocupado, `setupListenSocket()` lanza `std::runtime_error`. La pila se deshace, `~Server` cierra el socket que llegó a abrirse y `main` imprime `Fatal: bind() failed (port in use?)` y sale con 1.

---

## 4. La capa de red: Server

`Server` tiene tres responsabilidades: abrir el socket de escucha, ejecutar el único bucle `poll()` y ser el dueño de los objetos `Client`. No interpreta ni un byte de IRC.

```cpp
/* [0] = socket de escucha, [1..n] = clientes */
std::vector<struct pollfd>	_pollFds;
/* fd → Client creado en el heap */
std::map<int, Client *>		_clients;
/* prestado: el objeto vive en main() */
ICommandHandler				*_handler;
/* lo pone a false el manejador de señal */
static volatile bool		_running;
```

### 4.1 Socket de escucha

`setupListenSocket()` (`src/Server.cpp:75`):

| Llamada | Para qué |
|---|---|
| `socket(AF_INET, SOCK_STREAM, 0)` | Socket TCP sobre IPv4 |
| `setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, ...)` | Permite reiniciar el servidor en el mismo puerto sin esperar a que caduque el `TIME_WAIT` |
| `fcntl(fd, F_SETFL, O_NONBLOCK)` | Modo no bloqueante. Es la única forma de `fcntl` que el subject permite en macOS |
| `memset` + `sockaddr_in` | Dirección: `AF_INET`, `INADDR_ANY` (todas las interfaces) y el puerto |
| `htonl(INADDR_ANY)`, `htons(_port)` | Pasan los números al orden de bytes de red (big‑endian) |
| `bind()` | Asocia el socket a `0.0.0.0:<port>` |
| `listen(fd, SOMAXCONN)` | Lo convierte en socket de escucha con la cola máxima del sistema |
| `addPollFd(_listenFd, POLLIN)` | Lo mete en `_pollFds[0]`. Nunca se borra, así que siempre ocupa el índice 0 |

Cualquier fallo lanza `std::runtime_error` y el servidor no llega a arrancar.

### 4.2 `struct pollfd`

```cpp
struct pollfd { int fd; short events; short revents; };
```

- `events` lo rellena el programa: qué quiere vigilar (`POLLIN` para leer, `POLLOUT` para escribir).
- `revents` lo rellena el kernel al volver de `poll()`: qué ha pasado (`POLLIN`, `POLLOUT`, `POLLERR`, `POLLHUP`, `POLLNVAL`).
- `poll(&_pollFds[0], _pollFds.size(), -1)` funciona porque `std::vector` guarda sus elementos contiguos en memoria, como un array de C.

### 4.3 El bucle `run()`

```cpp
while (_running)
{
	refreshPollEvents();

	int	ready = poll(&_pollFds[0], _pollFds.size(), -1);

	if (ready < 0)
	{
		if (errno == EINTR)
			continue ;
		break ;
	}
	for (std::size_t i = _pollFds.size(); i-- > 0; )
	{
		short	revents = _pollFds[i].revents;
		int		fd = _pollFds[i].fd;

		if (revents == 0)
			continue ;
		if (_pollFds[i].fd == _listenFd)
		{
			if (revents & POLLIN)
				acceptNewClient();
			continue ;
		}
		if (revents & (POLLERR | POLLHUP | POLLNVAL))
		{
			disconnectClient(i, "Connection error");
			continue ;
		}
		if (revents & POLLOUT)
			handleWrite(i);
		if (i < _pollFds.size() && _pollFds[i].fd == fd
			&& (revents & POLLIN))
			handleRead(i);
	}
}
```

(`src/Server.cpp:141`.)

![Una vuelta del bucle poll()](img/irc-poll-loop.png)

[Diagrama interactivo: una vuelta de poll()](https://RaulMkn.github.io/Cursus42_irc/docs/irc-poll-loop.html) · fuente [`irc-poll-loop.workflow.json`](irc-poll-loop.workflow.json)

Paso a paso:

0. **`refreshPollEvents()`** (`src/Server.cpp:124`) recalcula los `events` de todos los clientes: `POLLIN` siempre y `POLLOUT` si tienen salida pendiente. Hace falta porque un `PRIVMSG` de alice puede encolar salida para bob sin que bob haya tenido ningún evento ([§13.1](#131-los-mensajes-para-otros-clientes-se-quedan-en-cola)).
1. **`poll(..., -1)`** duerme sin gastar CPU hasta que algún fd tenga un evento. El timeout `-1` significa "sin límite".
2. **`EINTR`**. Si llega Ctrl+C mientras duerme, `poll()` vuelve con `-1` y `errno == EINTR`. Se hace `continue` y el `while` comprueba `_running`, que ya es `false`. Mirar `errno` aquí está permitido: el subject solo prohíbe usarlo tras `recv`/`send`.
3. **Recorrido hacia atrás.** `disconnectClient(i)` hace `_pollFds.erase(begin() + i)`, que desplaza una posición a la izquierda todo lo que hay detrás de `i`. Como lo que hay detrás ya se ha procesado en esta vuelta, nadie se salta. Recorriendo hacia delante, el elemento `i + 1` caería en `i` y se quedaría sin atender.
4. **Socket de escucha.** Está en el índice 0, así que se atiende el último. Los clientes nuevos se añaden al final del vector con `revents = 0` y no se procesan hasta la siguiente vuelta.
5. **Errores de socket** (`POLLERR`, `POLLHUP`, `POLLNVAL`): baja directa.
6. **`POLLOUT` antes que `POLLIN`**: primero sale lo pendiente y luego se lee lo nuevo.
7. **`i < _pollFds.size() && _pollFds[i].fd == fd`**: si `handleWrite()` acaba de dar de baja al cliente `i`, ese hueco puede estar vacío (era el último) u ocupado por otro cliente que se ha desplazado. En los dos casos no se llama a `handleRead()` ([§13.6](#136-índice-desplazado-tras-handlewrite)).

Que se usen índices y no referencias a elementos del vector también es deliberado: `push_back()` puede realojar el vector e invalidar cualquier puntero o referencia a sus elementos, mientras que un índice sigue siendo válido.

### 4.4 `acceptNewClient()`

```cpp
int	fd = accept(_listenFd, reinterpret_cast<struct sockaddr *>(&addr), &len);

if (fd < 0)
	return ;
std::string	host = inet_ntoa(addr.sin_addr);
/* si setNonBlocking() lanza: close(fd) y return */
setNonBlocking(fd);
_clients[fd] = new Client(fd, host);
addPollFd(fd, POLLIN);
```

(Extracto simplificado de `src/Server.cpp:190`.)

- **Un `accept()` por cada `POLLIN`.** Si hay varias conexiones esperando, `poll()` vuelve a marcar el socket de escucha en la siguiente vuelta, porque es *level‑triggered*: avisa mientras quede algo pendiente. Así ningún `accept()` se hace sin que `poll()` lo haya autorizado ([§13.4](#134-accept-en-bucle-hasta-que-falla)).
- `inet_ntoa` convierte la IP a texto (`"127.0.0.1"`), que se usa como host en el prefijo `nick!user@host`.
- El cliente empieza vigilando solo `POLLIN`.

### 4.5 Lectura: `handleRead()` y `dispatchLines()`

```cpp
char	buf[1024];
ssize_t	n = recv(fd, buf, sizeof(buf), 0);

if (n <= 0)
	return (disconnectClient(index, "Connection closed"));
/* dispatchLines(): while (extractLine(line)) _handler->execute(*client, line); */
if (!client->appendToReadBuffer(buf, static_cast<std::size_t>(n)))
	client->markForClose("Input line too long");
else
	dispatchLines(*client);
if (client->isMarkedForClose() && !client->hasPendingOutput())
	return (disconnectClient(index, client->getQuitReason()));
updatePollEvents(index);
```

(`src/Server.cpp:225`.)

- Un solo `recv()` por cada `POLLIN`, a un buffer de 1024 bytes en la pila.
- `n == 0` significa que el cliente cerró la conexión y `n < 0` que hubo un error. En ambos casos hay baja, **sin mirar `errno`**: así lo exige el subject.
- Los bytes se acumulan en el `Client` y se ejecutan solo las líneas completas. Un `recv()` puede producir cero, una o varias líneas.
- Si algún comando pidió cerrar (`QUIT`, `PASS` incorrecta) y no queda nada que enviar, la baja es inmediata. Si queda algo (el `464` de la contraseña, por ejemplo), se espera a enviarlo.

### 4.6 Escritura: `handleWrite()` y `updatePollEvents()`

```cpp
ssize_t	n = send(fd, out.c_str(), out.size(), 0);

if (n <= 0)
	return (disconnectClient(index, "Write error"));
client->consumeWriteBuffer(static_cast<std::size_t>(n));
```

(`src/Server.cpp:247`.)

- `send()` puede aceptar **menos bytes de los pedidos**, por ejemplo si el cliente lee despacio y el buffer del kernel está lleno. Por eso se borran solo los `n` bytes enviados y el resto sale en otra vuelta. Así se cubre el caso de "low bandwidth" del subject.
- `updatePollEvents(i)` (`src/Server.cpp:112`) deja `events = POLLIN` y añade `POLLOUT` solo si ese cliente tiene salida pendiente. Pedir `POLLOUT` siempre sería un error: un socket casi siempre se puede escribir, así que `poll()` volvería al instante en cada vuelta y el servidor ocuparía el 100 % de la CPU.
- `handleRead()` y `handleWrite()` llaman a `updatePollEvents()` para su propio fd, pero un comando puede encolar salida para **otros** clientes (un `PRIVMSG` a un canal, un `KICK`, un `QUIT`). Por eso `refreshPollEvents()` repasa todos los clientes antes de cada `poll()`: es lo que hace que bob reciba el mensaje de alice sin tener que enviar nada ([§13.1](#131-los-mensajes-para-otros-clientes-se-quedan-en-cola)).

### 4.7 Baja: `disconnectClient()`

Orden real de `src/Server.cpp:276`:

1. Si el cliente no estaba marcado, se marca con el motivo (`markForClose(reason)`).
2. **`_handler->onClientDisconnect(*client)`**: el protocolo avisa `QUIT` a sus canales y borra el puntero de todas sus estructuras, invitaciones incluidas.
3. `delete client` y `_clients.erase(fd)`.
4. `close(fd)`.
5. `_pollFds.erase(_pollFds.begin() + index)`.

El paso 2 debe ir antes del 3. Los `Channel` guardan `Client *`; si se hiciera `delete` sin avisar, el siguiente `broadcast()` a ese canal escribiría en memoria liberada.

Aquí no hay ningún `send()`. Los cierres ordenados (`QUIT`, `PASS` incorrecta, línea > 512) solo llegan a `disconnectClient()` cuando `handleRead()` o `handleWrite()` comprueban que la salida está vacía, y en los caminos de error (`recv`/`send` ≤ 0, `POLLERR`, `POLLHUP`) el cliente ya ha cerrado o perdido la conexión. Así, todo `send()` del servidor ocurre tras un `POLLOUT` ([§13.3](#133-send-sin-pollout-en-disconnectclient)).

### 4.8 `IServerContext`: lo que la red ofrece al protocolo

- `findClientByNick(nick)` recorre `_clients` comparando en minúsculas, porque los nicks no distinguen mayúsculas (RFC). Es O(n), suficiente para el tamaño de este servidor. Devuelve un puntero **prestado**: el protocolo lo usa y no lo libera nunca.
- `isNickInUse(nick)` es `findClientByNick(nick) != 0`.
- `getPassword()` devuelve `argv[2]` y `getServerName()` devuelve `"irc.42madrid"`, el prefijo de todas las numéricas.

---

## 5. El objeto compartido: Client

`Client` es la única estructura que conocen las dos mitades. No contiene ni una llamada a sockets ni una regla de IRC: solo estado y buffers.

| Campo | Escribe | Para qué |
|---|---|---|
| `const int _fd`, `const std::string _host` | constructor | Identidad de red, inmutable |
| `_state` | Parte 2 | `HANDSHAKE` → `PASS_OK` → `REGISTERED` |
| `_nick`, `_user`, `_realname` | Parte 2 | Identidad IRC |
| `std::set<std::string> _channels` | Parte 2 | Nombres de los canales en los que está |
| `_readBuffer` | Parte 1 | Bytes recibidos todavía sin `\n` |
| `_writeBuffer` | Parte 2 encola, Parte 1 consume | Respuestas pendientes de `send()` |
| `_markedForClose`, `_quitReason` | ambas | Cierre pedido y su motivo |

El `Client` guarda **nombres** de canal, no `Channel *`. Así no hay referencias cruzadas entre los dos tipos de objeto: el canal apunta al cliente, pero el cliente solo conoce un texto.

### 5.1 Buffer de entrada: de bytes a líneas

```cpp
bool	Client::appendToReadBuffer(const char *data, std::size_t len)
{
	_readBuffer.append(data, len);
	if (_readBuffer.find('\n') == std::string::npos
		&& _readBuffer.size() > MAX_MESSAGE_LEN)
	{
		_readBuffer.clear();
		return (false);
	}
	return (true);
}

bool	Client::extractLine(std::string &out)
{
	std::string::size_type	pos;

	while ((pos = _readBuffer.find('\n')) != std::string::npos)
	{
		out.assign(_readBuffer, 0, pos);
		_readBuffer.erase(0, pos + 1);
		if (!out.empty() && out[out.size() - 1] == '\r')
			out.erase(out.size() - 1);
		if (!out.empty())
			return (true);
	}
	out.clear();
	return (false);
}
```

(`src/Client.cpp:122` y `:134`.)

- Se corta por `\n` y se quita el `\r` previo si lo hay. Así funcionan igual los clientes reales (`\r\n`) y un `nc` sin `-C` (solo `\n`).
- Las líneas vacías se descartan, como pide la RFC, así que `execute()` nunca recibe una línea vacía.
- **Límite de 512 bytes.** Si se acumulan más de 512 bytes sin ningún `\n`, el buffer se vacía y el cliente se marca para cierre (`"Input line too long"`). Evita que un cliente que nunca manda salto de línea haga crecer la memoria sin límite. Una línea completa más larga que 512 sí se acepta; el consumo sigue acotado porque cada `recv()` lee como mucho 1024 bytes.

Ejemplo con un comando partido en cuatro `recv()`:

| Llega por `recv()` | `_readBuffer` después | `extractLine()` entrega |
|---|---|---|
| `PRI` | `PRI` | nada |
| `VMSG #c` | `PRIVMSG #c` | nada |
| ` :hola\r\nPI` | `PI` (tras extraer) | `PRIVMSG #c :hola` |
| `NG x\r\n` | vacío | `PING x` |

Es exactamente la prueba del subject con `nc -C` y Ctrl+D (`com^Dman^Dd`): `com`, `comman` y por fin `command\r\n`, que se ejecuta una sola vez. Como ese cliente no está registrado, la respuesta es `451 ERR_NOTREGISTERED`.

### 5.2 Buffer de salida

```cpp
void	Client::enqueue(const std::string &msg)
{
	_writeBuffer += msg;
	if (msg.size() < 2 || msg.compare(msg.size() - 2, 2, "\r\n") != 0)
		_writeBuffer += "\r\n";
}
```

- `enqueue()` añade el CRLF si falta, así que el protocolo escribe `client.enqueue(":irc.42madrid 001 bob :Welcome")` sin preocuparse del terminador, y nunca lo duplica.
- `hasPendingOutput()`, `peekWriteBuffer()` y `consumeWriteBuffer(n)` los usa solo la red: mirar qué hay, enviar y borrar lo enviado. Si `send()` acepta 700 de 1000 bytes, quedan 300 y `POLLOUT` sigue activo.

### 5.3 Cierre pedido y prefijo

- `markForClose(reason)` no cierra nada. Marca al cliente y guarda el motivo; si se llama dos veces, gana el primer motivo. La red lo cierra cuando su salida está vacía.
- `prefix()` devuelve `nick!user@host`, con `*` y `unknown` mientras falten datos. `CommandHandler` le antepone el `:` al construir cada reenvío (`":" + client.prefix() + " PRIVMSG ..."`), porque ese `:` es parte del formato del mensaje y no del prefijo ([§13.2](#132-falta-el--inicial-en-los-mensajes-reenviados)).

![De bytes TCP a comando IRC y vuelta](img/irc-data-path.png)

[Diagrama interactivo: de bytes a comando y vuelta](https://RaulMkn.github.io/Cursus42_irc/docs/irc-data-path.html) · fuente [`irc-data-path.dataflow.json`](irc-data-path.dataflow.json)

---

## 6. La capa de protocolo: CommandHandler

`CommandHandler` implementa `ICommandHandler`. Recibe líneas ya completas, las parsea, aplica las reglas de IRC y responde **siempre** con `enqueue()`. Nunca toca un socket. Es el dueño de los canales:

```cpp
/* el Server, visto solo a través de la interfaz */
IServerContext						&_context;
/* nombre → Channel creado en el heap */
std::map<std::string, Channel *>	_channels;
```

### 6.1 Parseo: `tokenize()`

`src/CommandHandler.cpp:26`:

1. Salta los espacios iniciales.
2. El comando es la primera palabra, pasada a mayúsculas: `join` y `JOIN` son lo mismo.
3. Después, palabra a palabra. Si una empieza por `:`, todo lo que queda de línea (sin los dos puntos) es el último parámetro.

| Línea recibida | `command` | `params` |
|---|---|---|
| `PRIVMSG #42 :hola a todos` | `PRIVMSG` | `["#42", "hola a todos"]` |
| `join #42` | `JOIN` | `["#42"]` |
| `USER bob 0 * :Bob Esponja` | `USER` | `["bob", "0", "*", "Bob Esponja"]` |
| `MODE #42 +kl clave 10` | `MODE` | `["#42", "+kl", "clave", "10"]` |
| `TOPIC #42 :` | `TOPIC` | `["#42", ""]` (borra el topic) |
| `   NICK    bob  ` | `NICK` | `["bob"]` |

### 6.2 Respuestas numéricas: `numericReply()`

```
":" + servidor + " " + código de 3 cifras + " " + nick (o "*") + " " + texto
```

`numericReply(ERR_NEEDMOREPARAMS, client, "JOIN :Not enough parameters")` produce `:irc.42madrid 461 alice JOIN :Not enough parameters`. El código se rellena con ceros (`1` → `001`) y se usa `*` mientras el cliente no tiene nick (`451 * :You have not registered`).

### 6.3 Despacho: `execute()`

```cpp
tokenize(line, command, params);
if (command == "PASS")
	cmdPass(client, params);
else if (command == "NICK")
	cmdNick(client, params);
/* ... USER, CAP, PING, QUIT ... */
else if (!client.isRegistered())
	client.enqueue(numericReply(ERR_NOTREGISTERED, client, ":You have not registered"));
else if (command == "JOIN")
	cmdJoin(client, params);
/* ... PART, PRIVMSG, NOTICE, TOPIC, KICK, INVITE, MODE ... */
else
	client.enqueue(numericReply(ERR_UNKNOWNCOMMAND, client, command + " :Unknown command"));
```

(`src/CommandHandler.cpp:82`.) El orden de la cadena **es** el control de acceso: los seis comandos que van antes de `!client.isRegistered()` valen en cualquier estado y el resto exige `REGISTERED`. Por eso un cliente sin registrar recibe `451` incluso para un comando que no existe.

Se usa `if/else` porque en C++ `switch` solo acepta enteros, no `std::string`. La alternativa está en [§9](#9-decisiones-de-arquitectura).

### 6.4 Registro

![Vida de una conexión](img/irc-client-lifecycle.png)

[Diagrama interactivo: vida de una conexión](https://RaulMkn.github.io/Cursus42_irc/docs/irc-client-lifecycle.html) · fuente [`irc-client-lifecycle.lifecycle.json`](irc-client-lifecycle.lifecycle.json)

| Función | Qué hace | Errores |
|---|---|---|
| `cmdPass` (`:200`) | Contraseña correcta: `HANDSHAKE` → `PASS_OK` | 462 ya registrado · 461 sin parámetro · 464 incorrecta + `markForClose("Bad password")` |
| `cmdNick` (`:217`) | Sin registrar: guarda el nick e intenta completar el registro. Registrado: cambia el nick y anuncia `NICK :nuevo` a él y a sus canales | 431 vacío · 432 inválido · 433 en uso |
| `isValidNick` (`:127`) | 1–9 caracteres, no empieza por dígito, solo letras, dígitos y `` -_[]{}\`^\| `` | — |
| `cmdUser` (`:254`) | `user = params[0]`, `realname = params[3]` e intenta completar | 462 ya registrado · 461 menos de 4 parámetros |
| `maybeCompleteRegistration` (`:144`) | En `PASS_OK` y con nick y user: pasa a `REGISTERED` y encola 001–004 | — |
| `cmdCap` (`:268`) | `CAP LS` → `CAP * LS :` (lista vacía). irssi ve que no hay capacidades y sigue | — |
| `cmdPing` (`:274`) | `:irc.42madrid PONG irc.42madrid :<token>`. Sin PONG, los clientes acaban desconectando por timeout | — |
| `cmdQuit` (`:282`) | `markForClose(motivo)`; la red cierra en cuanto la salida queda vacía | — |

Como `maybeCompleteRegistration()` se llama desde `NICK` y desde `USER`, da igual cuál llegue antes. La comprobación de nick en uso no distingue mayúsculas y cuenta también a los clientes que aún no han terminado de registrarse. `PASS` sí tiene que ir primero: ver [§13.8](#138-detalles-menores).

Salida real del registro:

```
alice > PASS pw
alice > NICK alice
alice > USER alice 0 * :Alice
alice < :irc.42madrid 001 alice :Welcome to the Internet Relay Network alice!alice@127.0.0.1
alice < :irc.42madrid 002 alice :Your host is irc.42madrid, running ft_irc
alice < :irc.42madrid 003 alice :This server was created today
alice < :irc.42madrid 004 alice irc.42madrid ft_irc-1.0 o itkol
```

El `004` anuncia los modos soportados: `o` de usuario e `itkol` de canal.

### 6.5 Canales y mensajes

**`cmdJoin`** (`:291`). Comprobaciones, en este orden:

| Comprobación | Si falla |
|---|---|
| Hay parámetro | 461 |
| El nombre empieza por `#` | 403 |
| Ya es miembro | se ignora, sin respuesta |
| `+i` y no está invitado | 473 |
| `+k` y la clave no coincide | 475 |
| `+l` y el canal está lleno | 471 |

Si todo pasa: `getOrCreateChannel()`, `addMember()`, `client.addChannel()` y `clearInvite()` (la invitación se gasta). Si el canal es nuevo, el creador pasa a operador. Después se difunde `JOIN` a todos los miembros, incluido el que entra, y se le envía `331`/`332` (topic), `353` (lista de nicks con `@` para los operadores) y `366`.

![JOIN y modos de canal](img/irc-join-modes.png)

[Diagrama interactivo: JOIN y modos de canal](https://RaulMkn.github.io/Cursus42_irc/docs/irc-join-modes.html) · fuente [`irc-join-modes.workflow.json`](irc-join-modes.workflow.json)

**`cmdPart`** (`:352`). 461, 403 o 442 si no es miembro. El motivo por defecto es el nick. Llama a `removeClientFromChannel()`, que difunde `PART` a todos (incluido quien se va) y borra el canal si se queda vacío.

**`cmdPrivmsg`** (`:373`).
- 411 si no hay destinatario y 412 si no hay texto.
- Destino `#canal`: 403 si no existe, 404 si el emisor no es miembro y, si todo va bien, `broadcast(línea, &client)`, a todos **menos** al emisor.
- Destino nick: 401 si no existe; si existe, `recipient->enqueue(línea)`.

**`cmdNotice`** (`:406`). Mismos caminos que `PRIVMSG`, pero nunca responde con errores: la RFC lo prohíbe para que dos bots no se queden contestándose avisos en bucle.

### 6.6 Comandos de operador

**`cmdTopic`** (`:432`). 461, 403 y 442. Sin segundo parámetro responde `331` o `332`. Con él: si el canal es `+t` y el emisor no es operador, 482; si no, guarda el topic y difunde `TOPIC`. `TOPIC #c :` lo borra.

**`cmdKick`** (`:464`). 461 con menos de 2 parámetros, 403, 442 si quien expulsa no está en el canal, 482 si no es operador y 441 si el expulsado no está. El motivo por defecto es el nick de quien expulsa. Usa `removeClientFromChannel(*target, ...)` con el mensaje `KICK`, que llega a todos, incluido el expulsado.

**`cmdInvite`** (`:495`). 461, 401 si el nick no existe, 403, 442 si quien invita no es miembro, 482 si el canal es `+i` y quien invita no es operador, 443 si el invitado ya está. Si todo va bien: `channel->invite(target)`, `341` para quien invita y `INVITE <nick> :<canal>` para el invitado.

**`cmdMode`** (`:527`). 461 con menos de 2 parámetros, 403 si el canal no existe y 482 si no es operador. Después recorre la cadena de modos carácter a carácter con dos variables: `adding` (vale `true` tras `+` y `false` tras `-`) y `argIndex` (siguiente parámetro por consumir).

| Letra | Con `+` | Con `-` | Parámetro |
|---|---|---|---|
| `i` | `setInviteOnly(true)` | `setInviteOnly(false)` | — |
| `t` | `setTopicRestricted(true)` | `setTopicRestricted(false)` | — |
| `k` | `setKey(param)` | `clearKey()` | solo con `+`; si falta, la letra se ignora |
| `l` | `setLimit(atoi(param))` | `clearLimit()` | solo con `+`; si falta, la letra se ignora |
| `o` | `addOperator(target)` | `removeOperator(target)` | siempre; el nick debe ser miembro |
| otra | `472 ERR_UNKNOWNMODE` | | — |

Al final, si se aplicó algo, difunde los cambios a todo el canal. `MODE #room -i+kl secreto 2` se difunde como `MODE #room -i+k+l secreto 2`.

### 6.7 Bajas desde el protocolo

```cpp
void	CommandHandler::onClientDisconnect(Client &client)
{
	std::set<std::string>						channels = client.getChannels();
	std::set<std::string>::const_iterator		it;
	std::map<std::string, Channel *>::iterator	ch;
	std::string									announcement = ":" + client.prefix()
		+ " QUIT :" + client.getQuitReason();

	for (ch = _channels.begin(); ch != _channels.end(); ++ch)
		ch->second->clearInvite(&client);
	for (it = channels.begin(); it != channels.end(); ++it)
	{
		Channel	*channel = findChannel(*it);

		if (channel)
			removeClientFromChannel(client, *channel, announcement);
	}
}
```

(`src/CommandHandler.cpp:635`.) Hace dos cosas:

1. **Borra al cliente de las invitaciones de todos los canales**, también de los que no es miembro. Las invitaciones guardan `Client *`; si se quedaran, un `Client` nuevo creado en la misma dirección heredaría la invitación ([§13.5](#135-invitaciones-con-punteros-colgantes)). Este bucle no borra canales, así que recorrer `_channels` directamente es seguro.
2. **Lo saca de sus canales avisando `QUIT`.** Aquí `channels` es una **copia** del set del cliente, no una referencia. `removeClientFromChannel()` llama a `client.removeChannel(name)`, que borra un elemento del set original. Si el bucle recorriera el original, `it` apuntaría a un nodo ya borrado: es un iterador invalidado y usarlo es comportamiento indefinido. Con la copia, el bucle es seguro.

```cpp
void	CommandHandler::removeClientFromChannel(Client &client, Channel &channel,
			const std::string &leaveMessage)
{
	std::string	name = channel.getName();

	channel.broadcast(leaveMessage);
	channel.removeMember(&client);
	client.removeChannel(name);
	if (channel.empty())
	{
		_channels.erase(name);
		delete &channel;
	}
}
```

(`src/CommandHandler.cpp:183`.) `name` se copia al principio porque, después de `delete &channel`, el `std::string` que vive dentro del canal ya no existe. `PART`, `KICK` y `QUIT` pasan por esta misma función, así que hay un solo sitio donde un canal puede morir.

### 6.8 Numéricas que usa el servidor

| Código | Nombre | Cuándo |
|---|---|---|
| 001–004 | `RPL_WELCOME` … `RPL_MYINFO` | Registro completado |
| 331 / 332 | `RPL_NOTOPIC` / `RPL_TOPIC` | `JOIN` y `TOPIC` sin parámetro |
| 341 | `RPL_INVITING` | `INVITE` correcto |
| 353 / 366 | `RPL_NAMREPLY` / `RPL_ENDOFNAMES` | Lista de miembros tras `JOIN` |
| 401 | `ERR_NOSUCHNICK` | `PRIVMSG` o `INVITE` a un nick inexistente |
| 403 | `ERR_NOSUCHCHANNEL` | Canal inexistente o nombre sin `#` |
| 404 | `ERR_CANNOTSENDTOCHAN` | `PRIVMSG` a un canal sin ser miembro |
| 411 / 412 | `ERR_NORECIPIENT` / `ERR_NOTEXTTOSEND` | `PRIVMSG` incompleto |
| 421 | `ERR_UNKNOWNCOMMAND` | Comando desconocido, ya registrado |
| 431 / 432 / 433 | `ERR_NONICKNAMEGIVEN` / `ERR_ERRONEUSNICKNAME` / `ERR_NICKNAMEINUSE` | `NICK` |
| 441 / 442 / 443 | `ERR_USERNOTINCHANNEL` / `ERR_NOTONCHANNEL` / `ERR_USERONCHANNEL` | `KICK`, `PART`, `TOPIC`, `INVITE` |
| 451 | `ERR_NOTREGISTERED` | Comando antes de registrarse |
| 461 | `ERR_NEEDMOREPARAMS` | Faltan parámetros |
| 462 | `ERR_ALREADYREGISTRED` | `PASS` o `USER` tras registrarse |
| 464 | `ERR_PASSWDMISMATCH` | Contraseña incorrecta (y cierre) |
| 471 / 473 / 475 | `ERR_CHANNELISFULL` / `ERR_INVITEONLYCHAN` / `ERR_BADCHANNELKEY` | `JOIN` bloqueado por `+l` / `+i` / `+k` |
| 472 | `ERR_UNKNOWNMODE` | Letra de modo desconocida |
| 482 | `ERR_CHANOPRIVSNEEDED` | Acción de operador sin serlo |

---

## 7. Canales y modos: Channel

`Channel` es estado puro: no contiene reglas. Quién puede hacer qué lo decide `CommandHandler`.

```cpp
std::string			_name;
std::string			_topic;

/* miembros; _operators es un subconjunto; _invited solo cuenta con +i */
std::set<Client *>	_members;
std::set<Client *>	_operators;
std::set<Client *>	_invited;

/* modos: +i, +t, +k (con su clave) y +l (con su límite) */
bool				_inviteOnly;
bool				_topicRestricted;
bool				_hasKey;
std::string			_key;
bool				_hasLimit;
std::size_t			_limit;
```

- **`std::set<Client *>`**: no admite duplicados, busca, inserta y borra en O(log n) e identifica a cada cliente por su dirección, que es única **mientras el objeto vive**. Cuando muere, esa dirección se puede reutilizar, así que hay que quitarla de los tres sets, invitaciones incluidas ([§13.5](#135-invitaciones-con-punteros-colgantes)).
- `removeMember()` también lo borra de `_operators`: quien sale pierde la `@`.
- `broadcast(msg, exclude = 0)` hace `enqueue(msg)` a cada miembro salvo `exclude`. `JOIN`, `PART`, `KICK`, `TOPIC`, `MODE` y `QUIT` llegan a todos, autor incluido, que así ve confirmada su acción. `PRIVMSG` y `NOTICE` excluyen al emisor, que si no vería su propio mensaje dos veces.
- **Vida del objeto**: `new Channel` en `getOrCreateChannel()` con el primer `JOIN` y `delete` en `removeClientFromChannel()` cuando se vacía, o en `~CommandHandler()` al apagar.

---

## 8. Recorridos completos

![Registro, JOIN y PRIVMSG](img/irc-session.png)

[Diagrama interactivo: registro, JOIN y PRIVMSG](https://RaulMkn.github.io/Cursus42_irc/docs/irc-session.html) · fuente [`irc-session.sequence.json`](irc-session.sequence.json)

Las salidas de esta sección son reales, capturadas con el código actual. Las líneas de los observadores (por ejemplo, la de bob cuando alice cambia un modo) se han leído sin que ese cliente enviara nada.

### 8.1 Un PRIVMSG de alice a #42, por dentro

1. alice escribe; irssi envía `PRIVMSG #42 :hola\r\n`.
2. `poll()` marca `POLLIN` en el fd de alice → `handleRead()` → `recv()` → `appendToReadBuffer()`.
3. `extractLine()` devuelve `PRIVMSG #42 :hola` → `_handler->execute(alice, línea)`, una llamada virtual que llega a `CommandHandler::execute()`.
4. `tokenize()` da `PRIVMSG` y `["#42", "hola"]` → `cmdPrivmsg()` comprueba que `#42` existe y que alice es miembro.
5. Construye `línea = ":" + client.prefix() + " PRIVMSG " + target + " :" + text` y llama a `channel->broadcast(línea, &alice)`, que hace `enqueue()` en el `_writeBuffer` de cada miembro menos alice.
6. Antes del siguiente `poll()`, `refreshPollEvents()` ve que bob tiene salida pendiente y le activa `POLLOUT`.
7. `poll()` devuelve `POLLOUT` en el fd de bob → `handleWrite()` → `send()` → `consumeWriteBuffer(n)`. bob ve `:alice!alice@127.0.0.1 PRIVMSG #42 :hola`.

### 8.2 Canal nuevo

```
alice > JOIN #room
alice < :alice!alice@127.0.0.1 JOIN :#room
alice < :irc.42madrid 331 alice #room :No topic is set
alice < :irc.42madrid 353 alice = #room :@alice
alice < :irc.42madrid 366 alice #room :End of /NAMES list
```

### 8.3 Operadores y modos

```
bob   > MODE #room +i
bob   < :irc.42madrid 482 bob #room :You're not channel operator
alice > MODE #room +i
alice < :alice!alice@127.0.0.1 MODE #room +i
bob   > JOIN #room
bob   < :irc.42madrid 473 bob #room :Cannot join channel (+i)
alice > INVITE bob #room
alice < :irc.42madrid 341 alice bob #room
bob   < :alice!alice@127.0.0.1 INVITE bob :#room
bob   > JOIN #room
bob   < :bob!bob@127.0.0.1 JOIN :#room
bob   < :irc.42madrid 353 bob = #room :@alice bob
alice < :bob!bob@127.0.0.1 JOIN :#room
alice > MODE #room -i+kl secreto 2
bob   < :alice!alice@127.0.0.1 MODE #room -i+k+l secreto 2
carol > JOIN #room
carol < :irc.42madrid 475 carol #room :Cannot join channel (+k)
carol > JOIN #room secreto
carol < :irc.42madrid 471 carol #room :Cannot join channel (+l)
alice > MODE #room +t
bob   < :alice!alice@127.0.0.1 MODE #room +t
bob   > TOPIC #room :cambio
bob   < :irc.42madrid 482 bob #room :You're not channel operator
alice > TOPIC #room :sala de pruebas
bob   < :alice!alice@127.0.0.1 TOPIC #room :sala de pruebas
alice > MODE #room +o bob
bob   < :alice!alice@127.0.0.1 MODE #room +o bob
bob   > KICK #room alice :fuera
alice < :bob!bob@127.0.0.1 KICK #room alice :fuera
alice > PRIVMSG #room :hola
alice < :irc.42madrid 404 alice #room :Cannot send to channel
```

Para abreviar se han omitido las líneas `331` y `366` de cada `JOIN` y, salvo en el primer `MODE`, la copia que recibe el propio autor de cada `MODE`, `TOPIC` o `KICK`.

### 8.4 Errores de registro y de comando

```
dave  > JOIN #room                       (sin registrarse)
dave  < :irc.42madrid 451 * :You have not registered
dave  > PASS mala
dave  < :irc.42madrid 464 * :Password incorrect
        (el servidor cierra la conexión tras enviar el 464)
carol > NICK bob
carol < :irc.42madrid 433 carol bob :Nickname is already in use
carol > NICK 9abc
carol < :irc.42madrid 432 carol 9abc :Erroneous nickname
carol > FOO bar
carol < :irc.42madrid 421 carol FOO :Unknown command
alice > PRIVMSG nadie :hola
alice < :irc.42madrid 401 alice nadie :No such nick/channel
```

### 8.5 QUIT y corte abrupto

```
eve   > QUIT :hasta luego
        (el servidor cierra la conexión de eve)
carol < :eve!eve@127.0.0.1 QUIT :hasta luego

        (bob cierra su nc de golpe)
alice < :bob!bob@127.0.0.1 QUIT :Connection error
```

- **QUIT**: `cmdQuit()` marca el cliente → `handleRead()` ve que está marcado y sin salida pendiente → `disconnectClient()` → `onClientDisconnect()` difunde `QUIT` en sus canales → `delete` → `close()`.
- **Corte abrupto** (Ctrl+C en `nc`, caída de red): `recv()` devuelve 0 o `poll()` marca `POLLHUP`, y se sigue el mismo camino con el motivo `Connection closed` o `Connection error`. El servidor sigue vivo.

---

## 9. Decisiones de arquitectura

| # | Decisión | Por qué | Coste o alternativa |
|---|---|---|---|
| 1 | **Un hilo y un único `poll()`** (bucle de eventos) | `fork` está prohibido y los hilos no están entre las funciones permitidas. Con un hilo no hace falta ningún lock: nunca hay dos sitios tocando el mismo `Client` o `Channel` a la vez | Ninguna operación puede bloquear; de ahí los buffers |
| 2 | **Dos mitades unidas por interfaces** | `Server` depende de `ICommandHandler`, no de `CommandHandler`, y al revés con `IServerContext`. Se pudieron desarrollar en paralelo (lo refleja el historial de commits) y cada mitad se prueba con un stub; [`client-contract.md`](client-contract.md) §8 lo hace con `Client fake(-1, "localhost")` | Una llamada virtual por línea, despreciable |
| 3 | **Escritura diferida**: el protocolo encola, la red envía | Un cliente lento nunca bloquea a los demás y un `broadcast` a N miembros cuesta N concatenaciones. Solo se llama a `send()` cuando `poll()` dice que el kernel admite más | Hay que pedir `POLLOUT` para todo cliente con salida, no solo para el del evento: lo hace `refreshPollEvents()` ([§13.1](#131-los-mensajes-para-otros-clientes-se-quedan-en-cola)) |
| 4 | **Cierre diferido** con `markForClose()` | El último mensaje (el `464`, por ejemplo) llega antes del cierre, y `close()` solo existe en un sitio de la red | — |
| 5 | **Un dueño por objeto** | `Server` crea y borra los `Client`; `CommandHandler`, los `Channel`. El resto guarda punteros prestados o nombres, y cada `new` tiene un único camino hasta su `delete` | Hay que limpiar los punteros prestados en la baja, invitaciones incluidas ([§13.5](#135-invitaciones-con-punteros-colgantes)) |
| 6 | **`Client` guarda nombres de canal, no punteros** | No hay referencias cruzadas `Client` ↔ `Channel` ni un segundo conjunto de punteros que se pueda quedar colgando | Una búsqueda en el mapa por nombre |
| 7 | **Índices y recorrido inverso** sobre `_pollFds` | `push_back` puede realojar el vector y `erase` desplaza elementos; los índices y el orden inverso lo hacen seguro | Tras una baja dentro de la misma vuelta hay que comprobar que el fd del índice no ha cambiado ([§13.6](#136-índice-desplazado-tras-handlewrite)) |
| 8 | **`POLLOUT` solo con salida pendiente** | Pedirlo siempre convierte `poll()` en una espera activa al 100 % de CPU | — |
| 9 | **Límite de 512 bytes sin `\n`** | Un cliente malicioso no puede hacer crecer la memoria sin fin | Una línea completa de más de 512 bytes se tolera |
| 10 | **Nicks sin distinguir mayúsculas** | Lo pide la RFC: `Bob` y `bob` son el mismo nick | Búsqueda O(n) con `toLower` |
| 11 | **El canal muere al quedarse vacío** | Sin memoria acumulada por canales abandonados; es lo que hacen los servidores reales | — |
| 12 | **Excepciones solo en el arranque** | Un error de un comando es una numérica, un error de una conexión es una baja y un error de arranque es una excepción. Dentro del bucle no se lanza nada en el funcionamiento normal | — |
| 13 | **`if/else` en `execute()`** | Explícito, fácil de leer con 14 comandos, y el orden codifica el control de registro | Escala mejor una tabla `std::map<std::string, void (CommandHandler::*)(Client &, const std::vector<std::string> &)>` |
| 14 | **Contenedores** | `vector<pollfd>` porque `poll()` necesita un array contiguo, `map<int, Client *>` para ir de fd a cliente, `map<string, Channel *>` para ir de nombre a canal y `set<Client *>` para pertenencia sin duplicados | — |

---

## 10. C++98 para quien viene de Java

### 10.1 Cabeceras, fuentes y declaraciones adelantadas

- El `.hpp` **declara** (qué métodos hay) y el `.cpp` **define** (qué hacen). En Java todo vive en el `.java`.
- `#include` copia el texto del fichero. Las *include guards* evitan definir la clase dos veces si se incluye por dos caminos:

```cpp
#ifndef SERVER_HPP
# define SERVER_HPP
/* ... */
#endif
```

- `class Client;` en `Server.hpp` es una **declaración adelantada**: basta para usar `Client *` o `Client &` sin incluir `Client.hpp`. Compila más rápido y evita includes circulares. Java lo resuelve solo con `import`.
- Los métodos se definen fuera con el operador de ámbito `::` (`void Server::run(void)`). La clase termina en `};`, con punto y coma.

### 10.2 Constructores y listas de inicialización

```cpp
Client::Client(int fd, const std::string &host) :
	_fd(fd),
	_host(host),
	_state(HANDSHAKE),
	_markedForClose(false)
{
}
```

- La lista que va tras los `:` inicializa los atributos **antes** de entrar en el cuerpo.
- Los atributos `const` (`_fd`, `_host`) y las referencias (`IServerContext &_context` en `CommandHandler`) **solo** se pueden inicializar ahí. Se parece a un campo `final` de Java, pero más estricto: asignarlo en el cuerpo es un error de compilación.
- Lo que no aparece en la lista se construye por defecto (`std::string` vacío). Los tipos primitivos (`int`, `bool`, `std::size_t`) **no** se ponen a 0 solos, al contrario que en Java. Por eso `Channel` inicializa a mano `_inviteOnly(false)`, `_limit(0)`, etc.

### 10.3 Referencias y punteros

| Sintaxis | Qué es | Cuándo se usa aquí |
|---|---|---|
| `Client &client` | Referencia: alias, nunca nula, no se puede redirigir | Parámetros que siempre existen (`execute(Client &client, ...)`) |
| `Client *client` | Puntero: puede ser nulo (`0`, en C++98 no hay `nullptr`) y cambiar de destino | Contenedores y "puede no haber cliente" (`findClientByNick` devuelve `0`) |
| `const std::string &s` | Referencia constante | Pasar sin copiar y sin modificar. Un `std::string` por valor se copiaría entero |
| `p->metodo()` / `obj.metodo()` | Acceso por puntero / por objeto o referencia | `client->enqueue(...)`, `client.enqueue(...)` |
| `&x` / `*it` | Dirección de `x` / lo que hay detrás del iterador o puntero | `channel->addMember(&client)`, `(*it)->enqueue(msg)` |

En Java casi todo es "una referencia que puede ser `null`". C++ separa los dos casos y el tipo dice cuál es.

### 10.4 Métodos `const`

`bool isRegistered(void) const;` promete que el método no modifica el objeto. Solo los métodos `const` se pueden llamar sobre un `const Client &`; por eso `numericReply(int, const Client &, ...)` puede usar `getNick()` pero no `setNick()`. Java no tiene equivalente.

### 10.5 `static`, en sus cuatro sentidos

- **Atributo de clase**: `static volatile bool _running;` se declara en la clase y se define una vez en un `.cpp` (`volatile bool Server::_running = false;`). Equivale a un campo `static` de Java.
- **Constante de clase**: `static const std::size_t MAX_MESSAGE_LEN = 512;`, más `const std::size_t Client::MAX_MESSAGE_LEN;` en `Client.cpp`. Esa definición hace falta si alguna vez se enlaza la constante a una referencia.
- **Método de clase**: `Server::requestStop()` no tiene `this`, así que se puede llamar desde el manejador de señal, que es una función de C.
- **Función de fichero**: `static bool parsePort(...)` en `main.cpp` solo es visible en ese fichero, como un helper privado.
- (Bonus) **Variable local estática**: `static const std::string special = ...;` en `isValidNick` se construye una sola vez, en la primera llamada.

### 10.6 Interfaces: clases abstractas y `virtual`

```cpp
class ICommandHandler
{
	public:
		virtual ~ICommandHandler(void) {}
		virtual void	execute(Client &client, const std::string &line) = 0;
		virtual void	onClientDisconnect(Client &client) = 0;
};

class CommandHandler : public ICommandHandler { /* ... */ };
```

- `= 0` declara un método **virtual puro** (abstracto). Una clase con alguno no se puede instanciar: es el equivalente de una `interface` de Java.
- `: public ICommandHandler` equivale a `implements ICommandHandler`.
- En Java todos los métodos son virtuales; en C++ solo los marcados con `virtual`. Gracias a eso, `_handler->execute(...)` sobre un `ICommandHandler *` ejecuta `CommandHandler::execute`.
- **Destructor virtual**: si alguien hiciera `delete` a través de un puntero a la interfaz, se ejecutaría también el destructor de la clase concreta. Aquí nadie lo hace, pero es la regla segura para cualquier clase con métodos virtuales.

### 10.7 Clases no copiables

```cpp
private:
	Server(const Server &other);
	Server	&operator=(const Server &other);
```

Si no los declaras, C++ genera por su cuenta un constructor de copia y un operador de asignación. Copiar un `Server` duplicaría su fd y sus punteros, y al destruir las dos copias se harían dos `close()` y dos `delete` de lo mismo. Declarando esos dos métodos `private` y sin definirlos, cualquier copia es un error de compilación o de enlace. En C++11 se escribiría `= delete`, que en C++98 no existe. Las cuatro clases (`Server`, `Client`, `Channel`, `CommandHandler`) lo hacen. En Java no existe el problema: asignar un objeto copia la referencia, nunca el objeto.

### 10.8 `explicit`, argumentos por defecto y `enum`

- `explicit Channel(const std::string &name);` impide conversiones implícitas como `Channel c = std::string("#42");`.
- `Server(unsigned short port, const std::string &password, const std::string &name = "irc.42madrid");` y `broadcast(msg, Client *exclude = 0)` usan argumentos por defecto, que en Java se harían con sobrecargas.
- `enum State { HANDSHAKE, PASS_OK, REGISTERED };` dentro de `Client` se usa como `Client::REGISTERED`. Un `enum` de C++98 es solo un entero con nombre: no tiene métodos ni existe `enum class`. `Numerics.hpp` da valores explícitos (`ERR_NEEDMOREPARAMS = 461`) y lo usa como tabla de constantes.

### 10.9 Memoria: `new`/`delete`, pila y destructores

- No hay recolector de basura. `new Client(fd, host)` reserva en el heap y llama al constructor; `delete client` llama al destructor y libera. Cada `new` necesita exactamente un `delete`.
- Los objetos en la pila (`Server server(...)` en `main`) se destruyen solos al salir de su bloque, en orden inverso a su creación. El destructor funciona como un `close()` garantizado: `~Server()` cierra los fds y `~CommandHandler()` borra los canales. A este patrón se le llama RAII.
- `delete &channel;` libera a partir de la dirección de una referencia. Es válido porque ese `Channel` se creó con `new`.

### 10.10 STL

| C++98 | Java aproximado | Uso aquí |
|---|---|---|
| `std::string` | `StringBuilder` (es mutable) | Buffers, nicks, líneas |
| `std::vector<T>` | `ArrayList<T>` | `_pollFds`, con memoria contigua |
| `std::map<K, V>` | `TreeMap<K, V>` (ordenado) | `_clients`, `_channels` |
| `std::set<T>` | `TreeSet<T>` | Miembros, operadores, invitados, canales de un cliente |

- **Iteradores**: `for (it = m.begin(); it != m.end(); ++it)` con `it->first` (clave) e `it->second` (valor). En métodos `const` se usa `const_iterator`.
- **`operator[]` en un `map` inserta** la clave si no existe, con valor nulo. En Java `get()` no modifica nada. Por eso `disconnectClient()` hace `_clients.count(fd) ? _clients[fd] : 0`.
- `find()` devuelve `end()` si no encuentra: `_members.find(c) != _members.end()` es el `contains()` de Java. `std::string::npos` es el `-1` de `indexOf()`.
- **Invalidación de iteradores**: borrar el elemento al que apunta un iterador lo deja inválido. Java lanzaría `ConcurrentModificationException`; C++ no avisa y el resultado es comportamiento indefinido. Por eso `onClientDisconnect()` recorre una copia ([§6.7](#67-bajas-desde-el-protocolo)).

### 10.11 Casts y excepciones

- `static_cast<std::size_t>(n)`: conversión entre tipos relacionados, aquí de `ssize_t` a `size_t` después de comprobar que `n > 0`.
- `reinterpret_cast<struct sockaddr *>(&addr)`: reinterpreta la memoria como otro tipo. Hace falta porque la API de sockets de C recibe un `sockaddr` genérico.
- `static_cast<char>(std::toupper(static_cast<unsigned char>(c)))`: pasar un `char` negativo (una tilde, por ejemplo) a `toupper` es comportamiento indefinido, así que primero se convierte a `unsigned char`.
- `throw std::runtime_error("...")` y `catch (const std::exception &e)`: se captura por referencia constante (sin copia y conservando el tipo real). No hay excepciones *checked*: la firma de una función no dice si lanza.

### 10.12 Modismos del código

- **`return (client.enqueue(...));` en una función `void`**: C++ permite devolver una expresión `void` desde una función `void`. Es "haz esto y sal" en una línea; el estándar de C no lo permite.
- **`for (std::size_t i = n; i-- > 0; )`**: bucle inverso con índice sin signo. `i >= 0` sería siempre cierto con `size_t`, que al bajar de 0 da la vuelta a un número enorme. `i-- > 0` compara y después decrementa.
- **`std::ostringstream oss; oss << code;`**: de entero a texto, porque C++98 no tiene `std::to_string`.
- **`volatile`**: obliga al compilador a releer `_running` de memoria en cada vuelta, porque lo cambia un manejador de señal.
- **Cabeceras C++** (`<cstdlib>`, `<cstring>`, `<csignal>`, `<cerrno>`) en lugar de `<stdlib.h>` y compañía, como pide el subject. `<sys/socket.h>` y similares no tienen versión C++.
- **Referencia a un miembro de un objeto que se va a borrar**: `disconnectClient(index, client->getQuitReason())` pasa una referencia a `_quitReason`. Dentro, después de `delete client`, `reason` queda colgando. Hoy no se usa después del `delete`, así que es correcto, pero frágil: un log con `reason` tras el `delete` leería memoria liberada.

---

## 11. Errores, memoria y leaks

### 11.1 Tres niveles de error

| Nivel | Ejemplos | Tratamiento |
|---|---|---|
| Arranque | puerto ocupado, `socket()` falla, argumentos inválidos | Mensaje y `exit 1`. Las excepciones se capturan en `main` y los destructores cierran lo que se llegó a abrir |
| Comando | faltan parámetros, sin permiso, canal inexistente | Numérica 4xx. El cliente sigue conectado |
| Conexión | `recv`/`send` ≤ 0, `POLLERR`/`POLLHUP`, PASS incorrecta, línea > 512 | Baja ordenada de ese cliente. El servidor sigue |

Además, `SIGPIPE` está ignorada, `EINTR` se trata y un `std::bad_alloc` (sin memoria) sube hasta `main`, que apaga ordenadamente: no hay crash, pero el servidor se para ([§13.8](#138-detalles-menores)).

### 11.2 Por qué no hay leaks

| Objeto | `new` | `delete` |
|---|---|---|
| `Client` | `acceptNewClient()` | `disconnectClient()` o `~Server()` |
| `Channel` | `getOrCreateChannel()` | `removeClientFromChannel()` al vaciarse o `~CommandHandler()` |

- Los buffers son `std::string` y se liberan solos.
- Cada fd aceptado se cierra en `disconnectClient()` o en `~Server()`; el de escucha, en `~Server()`. Si `fcntl` falla justo después de `accept`, se hace `close(fd)` en el momento.
- Punteros colgando: `onClientDisconnect()` se ejecuta antes del `delete` y quita al cliente de los miembros y operadores de sus canales y de las invitaciones de todos ([§13.5](#135-invitaciones-con-punteros-colgantes)).

### 11.3 Comprobar leaks en macOS

```bash
cd ~/42/irc && make
cat > /tmp/ent.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict><key>com.apple.security.get-task-allow</key><true/></dict></plist>
EOF
codesign -s - -f --entitlements /tmp/ent.plist ./ircserv
leaks --atExit -- ./ircserv 6667 hunter2
```

Conéctate desde otra terminal, prueba lo que quieras y pulsa Ctrl+C en la del servidor. Debe acabar con `0 leaks for 0 total leaked bytes.` Sin el `codesign`, `leaks` responde "not debuggable" y puede dar un 0 engañoso. En Linux: `valgrind --leak-check=full ./ircserv 6667 hunter2`.

### 11.4 Qué se ha comprobado y qué no

Comprobado en macOS arm64, sobre el código original (`2fa318b`) y otra vez sobre el código corregido:

- `make` con `-Wall -Wextra -Werror -std=c++98` sin avisos; el segundo `make` no reenlaza.
- Pruebas por socket con scripts de Python: registro, `JOIN`, `PRIVMSG` a canal y privado, comando fragmentado (incluida la prueba `com` + `man` + `d` del subject), `MODE +i/+t/+k/+l/+o`, `INVITE`, `KICK`, `TOPIC`, `PART`, `QUIT`, cambio de nick, `PASS` incorrecta, comando sin registrarse, nick en uso e inválido, comando desconocido, línea de más de 512 bytes y cierre abrupto.
- Con el código corregido, cada observador recibe `JOIN`, `PRIVMSG`, `MODE`, `TOPIC`, `KICK` y `QUIT` sin enviar nada, todos los reenvíos empiezan por `:` y una invitación no sobrevive a la desconexión del invitado (0 de 5 intentos).
- `leaks --atExit`: `0 leaks for 0 total leaked bytes` tras una sesión completa y Ctrl+C. Un programa de control con una fuga deliberada sí la detecta, así que la herramienta funciona.
- Compilación con `-fsanitize=address,undefined`: 0 informes en esas mismas pruebas.

No comprobado:

- irssi u otro cliente real, porque no está instalado en esta máquina. El `nc` interactivo con Ctrl+D se simuló con envíos separados, que en TCP producen el mismo efecto.
- valgrind y Linux.

---

## 12. Requisitos del subject uno a uno

✅ cumple · ⚠️ cumple con un matiz o riesgo enlazado

### II. Reglas generales

| Requisito | Dónde y cómo | Estado |
|---|---|---|
| No crashear nunca, ni sin memoria, ni salir de forma inesperada | `SIGPIPE` ignorada, `recv`/`send` ≤ 0 → baja, excepciones capturadas en `main`, 0 errores de ASan/UBSan | ⚠️ sin memoria se apaga ordenadamente ([§13.8](#138-detalles-menores)) |
| Makefile sin relink | `$(NAME): $(OBJS)` + `-MMD -MP` | ✅ |
| Reglas `$(NAME)`, `all`, `clean`, `fclean`, `re` | `Makefile` | ✅ |
| `c++ -Wall -Wextra -Werror` y C++98 | `CXX := c++`, `CXXFLAGS := -Wall -Wextra -Werror -std=c++98` | ✅ |
| Preferir cabeceras C++ | `<cstring>`, `<cstdlib>`, `<csignal>`, `<cerrno>` | ✅ |
| Sin librerías externas ni Boost | Solo STL y llamadas al sistema | ✅ |

### IV. Parte obligatoria

| Requisito | Dónde y cómo | Estado |
|---|---|---|
| Ejecutable `ircserv` | `NAME := ircserv` | ✅ |
| `./ircserv <port> <password>` | `main.cpp`: `argc == 3`, `parsePort` 1–65535, contraseña no vacía | ✅ |
| Solo funciones permitidas | `socket`, `setsockopt`, `fcntl`, `bind`, `listen`, `accept`, `inet_ntoa`, `htons`, `htonl`, `poll`, `recv`, `send`, `close`, `signal` + C++98 | ✅ |
| Ni cliente ni servidor‑servidor | No hay `connect` ni enlaces entre servidores | ✅ |
| Varios clientes a la vez sin colgarse | Un `poll()` con todos los fds, nada bloquea y `refreshPollEvents()` da `POLLOUT` a todo el que tenga salida | ✅ ([§13.1](#131-los-mensajes-para-otros-clientes-se-quedan-en-cola)) |
| Sin `fork` e I/O no bloqueante | Sin `fork`; `O_NONBLOCK` en escucha y clientes | ✅ |
| Un solo `poll()` para todo | `Server::run()`, `src/Server.cpp:145` | ✅ |
| Ningún `recv`/`send` sin `poll()` (nota 0) | Un `recv` por `POLLIN`, un `send` por `POLLOUT` y un `accept` por `POLLIN` del socket de escucha | ✅ ([§13.3](#133-send-sin-pollout-en-disconnectclient), [§13.4](#134-accept-en-bucle-hasta-que-falla)) |
| No decidir con `errno` tras `recv`/`send` (nota 0) | `n <= 0` → baja; `errno` solo para `EINTR` tras `poll()` | ✅ |
| El cliente de referencia conecta sin errores | Pensado para irssi; los reenvíos ya siguen el formato RFC | ⚠️ irssi recibe errores a comandos que envía por su cuenta ([§13.7](#137-compatibilidad-con-irssi)); sin probar con irssi aquí |
| TCP/IP v4 o v6 | `AF_INET` + `SOCK_STREAM` | ✅ |
| Autenticarse, nick, username | `PASS`, `NICK`, `USER` + máquina de estados | ✅ |
| Unirse a un canal | `JOIN` con 331/332, 353 y 366 | ✅ |
| Enviar y recibir mensajes privados | `PRIVMSG` a nick; llega al instante y con prefijo `:` | ✅ |
| Lo enviado a un canal llega a todos los demás | `broadcast(msg, emisor)` + `refreshPollEvents()` | ✅ |
| Operadores y usuarios normales | `_operators` en `Channel`; el creador es `@`; `MODE +o` | ✅ |
| `KICK` | `cmdKick`: 461/403/442/482/441 + difusión | ✅ |
| `INVITE` | `cmdInvite`: 341 + aviso al invitado; con `+i` solo operadores. La invitación se borra al entrar o al desconectarse | ✅ ([§13.5](#135-invitaciones-con-punteros-colgantes)) |
| `TOPIC` ver y cambiar | `cmdTopic`: 331/332; con `+t` solo operadores | ✅ |
| `MODE i` | `setInviteOnly`; `JOIN` → 473 | ✅ |
| `MODE t` | `setTopicRestricted`; `TOPIC` → 482 | ✅ |
| `MODE k` | `setKey`/`clearKey`; `JOIN` → 475 | ✅ |
| `MODE o` | `addOperator`/`removeOperator` | ✅ |
| `MODE l` | `setLimit`/`clearLimit`; `JOIN` → 471 | ✅ (no valida el número, [§13.8](#138-detalles-menores)) |
| Código limpio | Dos capas, contrato documentado, funciones cortas | ✅ |

### IV.2 Solo macOS

| Requisito | Dónde y cómo | Estado |
|---|---|---|
| `fcntl` solo como `fcntl(fd, F_SETFL, O_NONBLOCK)` | Única llamada, `src/Server.cpp:71` | ✅ |

### IV.3 Ejemplo de prueba

| Requisito | Dónde y cómo | Estado |
|---|---|---|
| Datos parciales (`com^Dman^Dd`) | Buffer por cliente + `extractLine()` ([§5.1](#51-buffer-de-entrada-de-bytes-a-líneas)) | ✅ probado |
| Bajo ancho de banda | `consumeWriteBuffer(n)` con envíos parciales ([§4.6](#46-escritura-handlewrite-y-updatepollevents)) | ✅ por diseño (no se ha simulado un cliente lento) |

### V. README

| Requisito | Estado |
|---|---|
| Primera línea en cursiva con los logins | ✅ (detalle en [§13.8](#138-detalles-menores)) |
| Secciones Description, Instructions y Resources con el uso de IA | ✅ |
| En inglés | ✅ |

### VI. Bonus

Transferencia de ficheros y bot: no implementados. Solo se evalúan si la parte obligatoria está perfecta.

---

## 13. Revisión: correcciones aplicadas y pendientes

Gravedad: 🔴 se notaba en la defensa · 🟠 riesgo de nota 0 o de seguridad · 🟡 robustez y detalles. Los puntos 13.1–13.6 ya están corregidos en el código y 13.7–13.8 siguen pendientes. Cada corrección incluye la salida real de antes y de después, por si el evaluador pregunta por qué el código es así.

| # | Fallo | Gravedad | Estado | Dónde |
|---|---|---|---|---|
| 13.1 | Mensajes para otros clientes en cola | 🔴 | ✅ corregido | `Server::refreshPollEvents()` |
| 13.2 | Falta el `:` inicial en los reenvíos | 🔴 | ✅ corregido | 10 líneas de `CommandHandler.cpp` |
| 13.3 | `send()` sin `POLLOUT` | 🟠 | ✅ corregido | `Server::disconnectClient()` |
| 13.4 | `accept()` en bucle | 🟠 | ✅ corregido | `Server::acceptNewClient()` |
| 13.5 | Invitaciones con punteros colgantes | 🟠 | ✅ corregido | `CommandHandler::onClientDisconnect()` |
| 13.6 | Índice desplazado tras `handleWrite()` | 🟡 | ✅ corregido | `Server::run()` |
| 13.7 | Errores ante comandos que irssi envía solo | 🟡 | pendiente | `cmdMode()`, `execute()` |
| 13.8 | Detalles menores | 🟡 | pendiente | varios |

### 13.1 Los mensajes para otros clientes se quedan en cola

🔴 ✅ Corregido. `updatePollEvents(i)` solo se llamaba para el fd que acababa de tener un evento. Cuando el `PRIVMSG` de alice se encolaba en el `_writeBuffer` de bob, nadie activaba `POLLOUT` en el `pollfd` de bob, así que `poll()` no despertaba por él y el mensaje esperaba hasta que bob hiciera algo. Afectaba a todo lo que se encola para otro cliente: `JOIN`, `PART`, `KICK`, `MODE`, `TOPIC`, `QUIT`, `INVITE` y `PRIVMSG`.

Antes:

```
alice > PRIVMSG #c :hola desde alice
bob     (1 s sin enviar nada: no recibe nada)
bob   > PING despertar
bob   < alice!alice@127.0.0.1 PRIVMSG #c :hola desde alice
bob   < :irc.42madrid PONG irc.42madrid :despertar
```

Corrección: un método nuevo, declarado en `inc/Server.hpp` y definido en `src/Server.cpp:124`, que `run()` llama al principio de cada vuelta (`src/Server.cpp:143`). Cuesta un recorrido O(n) por vuelta, irrelevante a este tamaño.

```cpp
/* Antes de cada poll(): cualquier Client con salida pendiente pide POLLOUT,
 * aunque esa salida la haya encolado OTRO cliente (broadcast, PRIVMSG...).
 * El indice 0 es siempre el socket de escucha. */
void	Server::refreshPollEvents(void)
{
	for (std::size_t i = 1; i < _pollFds.size(); ++i)
		updatePollEvents(i);
}
```

Después, sin que bob envíe nada:

```
alice > PRIVMSG #c :hola desde alice
bob   < :alice!alice@127.0.0.1 PRIVMSG #c :hola desde alice
```

### 13.2 Falta el `:` inicial en los mensajes reenviados

🔴 ✅ Corregido. `Client::prefix()` devuelve `nick!user@host` y `CommandHandler` lo concatenaba tal cual, así que salía `alice!alice@127.0.0.1 PRIVMSG #c :hola`. Según la gramática de la RFC ([§1.1](#11-formato-de-una-línea)), sin el `:` inicial no hay prefijo: el cliente lee `alice!alice@127.0.0.1` como si fuera el **comando**. Un cliente que siga la RFC no reconocería esos `JOIN`, `PRIVMSG` o `KICK`; con `nc` pasaba desapercibido porque lo lee una persona.

Corrección: el `:` se añade donde se construye cada reenvío y `prefix()` se queda como estaba, porque el `:` es parte del formato del mensaje y el `001` usa `prefix()` sin él. Son 10 líneas de `src/CommandHandler.cpp` (233, 322, 368, 383, 413, 461, 489, 524, 624 y 640), una por comando: `NICK`, `JOIN`, `PART`, `PRIVMSG`, `NOTICE`, `TOPIC`, `KICK`, `INVITE`, `MODE` y `QUIT`.

```diff
-	std::string	announcement = client.prefix() + " JOIN :" + name;
+	std::string	announcement = ":" + client.prefix() + " JOIN :" + name;
```

Después: `:alice!alice@127.0.0.1 PRIVMSG #c :hola desde alice`.

### 13.3 `send()` sin `POLLOUT` en `disconnectClient`

🟠 ✅ Corregido. `disconnectClient()` hacía un "último intento" de vaciar la salida:

```cpp
if (client->hasPendingOutput())
{
	const std::string	&out = client->peekWriteBuffer();
	send(fd, out.c_str(), out.size(), 0);
}
```

Ese `send()` se ejecutaba en caminos de error (`POLLERR`/`POLLHUP`, `recv` ≤ 0, `send` ≤ 0) en los que `poll()` no había marcado `POLLOUT` para ese fd. El subject castiga con un 0 cualquier `recv`/`send` que no pase por `poll()`, y un `grep send(` lo encontraba.

Corrección: el bloque se ha borrado. Encima de `disconnectClient()` (`src/Server.cpp:276`) hay ahora un comentario que explica por qué no hace falta ([§4.7](#47-baja-disconnectclient)). El `464` de una contraseña incorrecta sigue llegando antes del cierre: comprobado.

### 13.4 `accept()` en bucle hasta que falla

🟠 ✅ Corregido. El `while (true)` de `acceptNewClient()` llamaba a `accept()` hasta que fallaba por tener la cola vacía. Esa última llamada siempre fallaba y no la había autorizado `poll()`. La hoja de evaluación habitual de ft_irc comprueba que `poll()` se llama antes de cada `accept`, `recv` y `send`.

Corrección: un solo `accept()` por cada `POLLIN` del socket de escucha (`src/Server.cpp:190`; el código está en [§4.4](#44-acceptnewclient)). `poll()` es *level‑triggered*: si quedan conexiones esperando, vuelve a avisar en la siguiente vuelta.

### 13.5 Invitaciones con punteros colgantes

🟠 ✅ Corregido. `Channel::_invited` guarda `Client *`. `onClientDisconnect()` sacaba al cliente de los miembros y operadores de sus canales, pero no de los `_invited` de canales a los que fue invitado sin llegar a entrar. Ese puntero nunca se desreferenciaba (ni crash ni aviso de ASan), pero el sistema reutiliza direcciones: el siguiente `new Client` podía recibir exactamente la misma y heredar la invitación.

Antes:

```
alice > JOIN #s
alice > MODE #s +i
alice > INVITE bob #s
bob     se desconecta sin entrar
eve0  > JOIN #s                              (eve0 nunca fue invitada)
eve0  < eve0!eve0@127.0.0.1 JOIN :#s         ← entra en un canal +i
```

Corrección: al principio de `onClientDisconnect()` (`src/CommandHandler.cpp:635`; el código completo está en [§6.7](#67-bajas-desde-el-protocolo)):

```cpp
for (ch = _channels.begin(); ch != _channels.end(); ++ch)
	ch->second->clearInvite(&client);
```

Después: 5 de 5 intentos acaban en `473 ... :Cannot join channel (+i)`.

### 13.6 Índice desplazado tras handleWrite

🟡 ✅ Corregido. En `run()` la lectura solo estaba protegida por `i < _pollFds.size()`. Si `handleWrite()` daba de baja al cliente `i` y había otro detrás, ese otro pasaba a ocupar la posición `i`, y `handleRead(i)` se ejecutaba sobre el cliente equivocado con los `revents` del que se fue: su `recv()` no encontraría datos, devolvería `-1` y se daría de baja a un cliente inocente. Hace falta `POLLOUT` y `POLLIN` a la vez en un cliente que se está yendo; no se llegó a reproducir, pero era posible.

Corrección (`src/Server.cpp:161` y `:178`): se guarda el fd antes de atenderlo y se comprueba que sigue en esa posición.

```diff
 			short	revents = _pollFds[i].revents;
+			int		fd = _pollFds[i].fd;
 ...
-			if (i < _pollFds.size() && (revents & POLLIN))
+			if (i < _pollFds.size() && _pollFds[i].fd == fd
+				&& (revents & POLLIN))
 				handleRead(i);
```

### 13.7 Compatibilidad con irssi

🟡 Pendiente. irssi envía por su cuenta comandos que el servidor contesta con un error. Respuestas comprobadas con el código actual:

| irssi envía | Cuándo | El servidor responde |
|---|---|---|
| `MODE <tu-nick> +i` | Tras registrarse (se ve en este [issue de ZNC](https://github.com/znc/znc/issues/1829)) | `403 bob bob :No such channel` |
| `MODE #canal` | Al sincronizar el canal tras el `JOIN` ([ayuda de irssi](https://irssi.org/documentation/help/network/)) | `461 MODE :Not enough parameters` |
| `WHO #canal` | Igual | `421 WHO :Unknown command` |

No son crashes, pero aparecen como errores en la ventana de irssi, y el subject pide que el cliente de referencia conecte "without encountering any error". Recomendación:

- `MODE` cuyo destino no empieza por `#`: ignorarlo o responder `221 RPL_UMODEIS`.
- `MODE #canal` sin modos: responder `324 RPL_CHANNELMODEIS` con los modos activos (por ejemplo `+itk`).
- `WHO`: responder al menos `315 RPL_ENDOFWHO`.

Pruébalo con irssi antes de la defensa.

### 13.8 Detalles menores

🟡 Pendientes.

- **`PASS` después de `NICK` y `USER` no completa nunca el registro**: `maybeCompleteRegistration()` solo se llama desde `NICK` y `USER`. Los clientes reales mandan `PASS` primero; la solución es llamarla también al final de `cmdPass()`.
- **Listas separadas por comas**: `JOIN #a,#b` crea un único canal llamado `#a,#b`, y lo mismo pasa con varios destinos en `PRIVMSG` o `KICK`. El subject no lo pide e irssi solo las envía si el usuario las escribe.
- **Nombres de canal sensibles a mayúsculas** (`#Test` ≠ `#test`); la RFC dice que no deberían serlo.
- **`MODE +l` sin validar**: `+l abc` da 0 con `atoi` y nadie puede entrar; `+l -5` da un límite enorme. Conviene exigir un entero positivo.
- **Silencios en `MODE`**: `+o` a alguien que no es miembro se ignora sin avisar (debería ser 441), igual que `+k` o `+l` sin parámetro (461 sería más claro).
- **Cambio de nick**: quien comparte varios canales recibe el aviso una vez por canal, y `NICK Bob` siendo `bob` da 433 porque te encuentra a ti mismo.
- **`volatile bool _running`**: el tipo que el estándar garantiza para señales es `volatile sig_atomic_t` (de `<csignal>`). `bool` funciona en macOS y Linux, pero el correcto formalmente es el otro.
- **Sin memoria**: `std::bad_alloc` sube hasta `main` y apaga el servidor ordenadamente. No crashea, pero el subject también pide no salir de forma inesperada; capturar `bad_alloc` por cliente y dar de baja solo a ese sería más robusto.
- **`$(wildcard ...)` en el Makefile**: la Norma de 42 pide nombrar explícitamente todos los fuentes. Oficialmente no se aplica a C++, pero hay evaluadores que lo exigen.
- **Primera línea del README**: `&lt;ruortiz-&gt;` se ve como `<ruortiz->`. Los `<login>` del subject son marcadores; lo habitual es `by ruortiz-, rmakende`.

### 13.9 Cómo se comprobaron las correcciones

Las pruebas de [§11.4](#114-qué-se-ha-comprobado-y-qué-no) se pasaron primero sobre el código original, para reproducir cada fallo, y después sobre el código corregido. Resultados con las correcciones: cada observador recibe al instante y sin enviar nada, todos los reenvíos llevan `:`, 0 de 5 intentos se cuelan en el canal `+i`, `leaks --atExit` da 0 leaks y ASan/UBSan, 0 informes.

---

## 14. Chuleta para la defensa

Compilar dos veces (la segunda debe responder ``Nothing to be done for `all'``) y arrancar en la terminal 1:

```bash
cd ~/42/irc
make re && make
./ircserv 6667 hunter2
```

Conectar desde la terminal 2 (`-C` envía `\r\n` al final de cada línea):

```bash
nc -C 127.0.0.1 6667
```

En `nc`:

```
PASS hunter2
NICK bob
USER bob 0 * :Bob
JOIN #42
PRIVMSG #42 :hola
```

**Prueba de fragmentos del subject**: escribe `PRI`, Ctrl+D, `VMSG #42`, Ctrl+D, ` :partido` y Enter. El servidor ejecuta `PRIVMSG #42 :partido` una sola vez.

`grep` para responder rápido. El primero debe mostrar un único `poll()` (`src/Server.cpp:145`), el segundo solo el `EINTR` tras `poll()`, el tercero solo `fcntl(fd, F_SETFL, O_NONBLOCK)` y el cuarto exactamente un `accept` (en `acceptNewClient`), un `recv` (en `handleRead`) y un `send` (en `handleWrite`):

```bash
cd ~/42/irc
grep -n "poll(" src/*.cpp
grep -n "errno" src/*.cpp
grep -n "fcntl(" src/*.cpp
grep -n "recv(\|send(\|accept(" src/*.cpp
```

Preguntas típicas:

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué un solo `poll()`? | Un hilo atiende a todos reaccionando a eventos: sin `fork`, sin hilos y sin locks ([§4.3](#43-el-bucle-run)) |
| ¿Dónde se tratan los datos parciales? | `_readBuffer` + `extractLine()` ([§5.1](#51-buffer-de-entrada-de-bytes-a-líneas)) |
| ¿Y si `send()` envía la mitad? | `consumeWriteBuffer(n)` borra solo lo enviado y `POLLOUT` sigue activo ([§4.6](#46-escritura-handlewrite-y-updatepollevents)) |
| ¿Cómo evitas punteros colgando cuando alguien se va? | `onClientDisconnect()` antes del `delete` ([§4.7](#47-baja-disconnectclient), [§6.7](#67-bajas-desde-el-protocolo)) |
| ¿Por qué ignoras `SIGPIPE`? | Escribir en un socket cerrado mataría el proceso ([§3](#3-arranque-maincpp)) |
| ¿Quién es operador? | Quien crea el canal y quien recibe `+o` ([§6.5](#65-canales-y-mensajes), [§6.6](#66-comandos-de-operador)) |
| ¿Qué pasa con una línea de más de 512 bytes? | Si no trae `\n`, se vacía el buffer y se cierra la conexión ([§5.1](#51-buffer-de-entrada-de-bytes-a-líneas)) |

El plan de pruebas completo y más preguntas están en [`evaluation-guide.md`](evaluation-guide.md).

---

## 15. Índice de diagramas

| Diagrama | Tipo | Qué muestra | Fuente |
|---|---|---|---|
| [Contrato Client](https://RaulMkn.github.io/Cursus42_irc/docs/irc-client-contract.html) | arquitectura | Qué escribe cada capa y por dónde pasan los datos | [`irc-client-contract.architecture.json`](irc-client-contract.architecture.json) |
| [Clases y memoria](https://RaulMkn.github.io/Cursus42_irc/docs/irc-ownership.html) | arquitectura | Interfaces, herencia y quién hace cada `new`/`delete` | [`irc-ownership.architecture.json`](irc-ownership.architecture.json) |
| [Una vuelta de poll()](https://RaulMkn.github.io/Cursus42_irc/docs/irc-poll-loop.html) | workflow | Ramas del bucle: accept, lectura, escritura y baja | [`irc-poll-loop.workflow.json`](irc-poll-loop.workflow.json) |
| [De bytes a comando y vuelta](https://RaulMkn.github.io/Cursus42_irc/docs/irc-data-path.html) | dataflow | Fragmentos TCP → `_readBuffer` → `tokenize` → `broadcast` → `_writeBuffer` → `send` | [`irc-data-path.dataflow.json`](irc-data-path.dataflow.json) |
| [Registro, JOIN y PRIVMSG](https://RaulMkn.github.io/Cursus42_irc/docs/irc-session.html) | secuencia | Quién llama a quién en una sesión real | [`irc-session.sequence.json`](irc-session.sequence.json) |
| [Vida de una conexión](https://RaulMkn.github.io/Cursus42_irc/docs/irc-client-lifecycle.html) | ciclo de vida | `HANDSHAKE` → `PASS_OK` → `REGISTERED` → cierre | [`irc-client-lifecycle.lifecycle.json`](irc-client-lifecycle.lifecycle.json) |
| [JOIN y modos de canal](https://RaulMkn.github.io/Cursus42_irc/docs/irc-join-modes.html) | workflow | Orden de las comprobaciones `+i`, `+k`, `+l` y sus errores | [`irc-join-modes.workflow.json`](irc-join-modes.workflow.json) |

El visor interactivo (zoom, búsqueda, vistas guiadas y exportación) tiene los controles en inglés porque Archify no soporta el español en su interfaz; el contenido de los diagramas está en español. Las imágenes estáticas están en [`img/`](img/). Para regenerar un diagrama tras editar su JSON:

```bash
cd ~/42/.kiro/skills/archify
node bin/archify.mjs deliver workflow ~/42/irc/docs/irc-poll-loop.workflow.json ~/42/irc/docs/irc-poll-loop.html --quality showcase
```
