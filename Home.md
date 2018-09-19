Welcome to the dbus wiki!

### https://en.wikipedia.org/wiki/D-Bus

mechanism
specification
library

libdbus
sd-bus

system bus
session bus


### https://www.freedesktop.org/wiki/Software/dbus/

### http://dbus.freedesktop.org/doc/dbus-specification.html

* The **base D-Bus protocol**
* the primary intended application of the protocol is the **D-Bus message bus** that accepts connections from multiple other applications, and forwards messages among them.

### https://www.freedesktop.org/wiki/IntroductionToDBus/

Addressing
Let's just recap how your program gets all the way from not even being connected to a bus, to finding a method it wants to call or a signal it wants to listen for. Apart from the interface, which as we've seen can usually be omitted, each of these steps is a matter of identifying something that will be needed in the next step:

A...	is identified by a(n)...	which looks like...	and is chosen by...
Bus	address	unix:path=/var/run/dbus/system_bus_socket	system configuration
Connection	bus name	:34-907 (unique) or com.mycompany.TextEditor (well-known)	D-Bus (unique) or the owning program (well-known)
Object	path	/com/mycompany/TextFileManager	the owning program
Interface	interface name	org.freedesktop.Hal.Manager	the owning program
Member	member name	ListNames	the owning program
Most of these identifiers are also structured as paths themselves: parts of addresses may be; well-known bus names are; object paths are; and interface names are, too. This gets confusing sometimes, especially since related names are often chosen to look very similar--a connection org.freedesktop.Hal may provide an object /org/freedesktop/Hal/Manager that implements an interface org.freedesktop.Hal.Manager. The use of slashes in some identifiers and dots in others also takes some getting used to.

### http://dbus.freedesktop.org/doc/dbus-tutorial.html

* A **library**, libdbus
* A **message bus daemon** executable, built on libdbus
* ** Wrapper libraries or bindings** based on particular application frameworks

* Native Objects: programming framework probably defines
* **Object Paths**: looks like a filesystem path /org/kde/kspread/sheets/3/cells/4/5 . Namespacing object paths is smart, by starting them with the components of a domain name you own (e.g. /org/kde).
* Methods and Signals
* **Interfaces**: a simple namespaced string, something like org.freedesktop.Introspectable
* Proxies
* **Bus Names**:  the bus daemon assigns application a unique connection name; additional well-known names... specify that to own this name, an application should have an object at the path /com/mycompany/TextFileManager supporting the interface org.freedesktop.FileHandler.
* Addresses

### https://dbus.freedesktop.org/doc/dbus-python/tutorial.html
### https://en.wikibooks.org/wiki/Python_Programming/Dbus