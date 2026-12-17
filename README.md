[![Build Status](https://github.com/ArduPilot/mavlink/workflows/Test%20and%20deploy/badge.svg)](https://github.com/ArduPilot/mavlink/actions?query=branch%3Amaster)

# MAVLink

MAVLink -- Micro Air Vehicle Message Marshalling Library.

MAVLink is a very lightweight, header-only message library for communication between drones and/or ground control stations. It consists primarily of message-set specifications for different systems ("dialects") defined in XML files, and Python tools that convert these into appropriate source code for [supported languages](https://mavlink.io/en/#supported_languages). There are additional Python scripts providing examples and utilities for working with MAVLink data.

> **Tip** MAVLink is very well suited for applications with very limited communication bandwidth. Its reference implementation in C is highly optimized for resource-constrained systems with limited RAM and flash memory. It is field-proven and deployed in many products where it serves as interoperability interface between components of different manufacturers.


## Key Links

* Development Website: https://ardupilot.org/dev/
* Source: [Mavlink Generator](https://github.com/ArduPilot/pymavlink)
* Discussion: [Discord Mavlink Channel](https://discord.com/channels/674039678562861068/728017546313466047)
* Discussion: [Discord pymavlink Channel](https://discord.com/channels/674039678562861068/930641827592306718)
* [Documentation/Website](https://mavlink.io/en/) (mavlink.io/en/)
* [Discussion/Support](https://mavlink.io/en/#support) (Slack)
* [Contributing](https://mavlink.io/en/contributing/contributing.html)


## License

The MAVLink message definition XML files in `message_definitions/` are made available under the MIT licence, as stated by the MAVLink project at https://mavlink.io/en/#license.

The MAVLink generator, in the `pymavlink` submodule, is licensed under the terms of the Lesser General Public License version 3 or later (LGPL-3.0-or-later) of the Free Software Foundation, apart from the generator sources whose header states the General Public License version 3 or later (GPL-3.0-or-later), such as `mavgen.py` and most `mavgen_<language>.py`; pymavlink's *COPYING* describes the split. `mavgenerate.py`, its graphical front-end, and the example `examples/linux/mavlink_udp.c` are under GPL-3.0-or-later, as their headers state.

The code the generator outputs, such as the C-language version of MAVLink, a header-only library, is MIT-licensed, copyright the ArduPilot project and the MAVLink project, under the exception for the generator output in *COPYING*. MAVLink can therefore be used without limits in any closed-source application without publishing the source code of the closed-source application.

See the *COPYING* file for more info.
