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