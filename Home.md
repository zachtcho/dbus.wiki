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

<table class="mointable">
        <tr>
            <td><strong>A...</strong>  </td>
            <td><strong>is identified by a(n)...</strong>  </td>
            <td><strong>which looks like...</strong>  </td>
            <td><strong>and is chosen by...</strong></td>
        </tr>
        <tr>
            <td>Bus  </td>
            <td>address  </td>
            <td><code>unix:path=/var/run/dbus/system_bus_socket</code>  </td>
            <td>system configuration</td>
        </tr>
        <tr>
            <td>Connection  </td>
            <td>bus name  </td>
            <td><code>:34-907</code> (<em>unique</em>) or <code>com.mycompany.TextEditor</code> (<em>well-known</em>)  </td>
            <td>D-Bus (<em>unique</em>) or the owning program (<em>well-known</em>)</td>
        </tr>
        <tr>
            <td>Object  </td>
            <td>path  </td>
            <td><code>/com/mycompany/TextFileManager</code>  </td>
            <td>the owning program</td>
        </tr>
        <tr>
            <td><em>Interface</em>  </td>
            <td><em>interface name</em>  </td>
            <td><code>org.freedesktop.Hal.Manager</code>  </td>
            <td><em>the owning program</em></td>
        </tr>
        <tr>
            <td>Member  </td>
            <td>member name  </td>
            <td><code>ListNames</code>  </td>
            <td>the owning program</td>
        </tr>
</table>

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