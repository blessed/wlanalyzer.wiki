Tasks:
***
CORE:
- [CORE] rehaul the protocol parser and analyzer to allow for stream analysis
- [CORE] implement dependency tracking among objects and messages

GUI:
- Prepare the main view of the analyzer window

OTHER:
- Add doxygen documentation to the code
- Include wayland XML protocol definition files since version 1.0 in the source tree

***
GUI Ideas:
- create a view similar to the view wireshark uses for packet representation
- create a grapical timeline with the functionality of displaying messages on the timeline
- create a graphical representation of a dependency directed graph between wayland objects