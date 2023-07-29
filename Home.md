# FlowTutor
FlowTutor is a graphical programming environment designed to cater to the needs of students, particularly those who are new to programming. It offers an intuitive platform that allows users to learn and practice programming concepts using flowcharts. With FlowTutor, students can easily construct flowcharts by adding nodes to connection points, enabling them to create programs ranging from simple to moderately complex.

As students build their flowcharts, FlowTutor automatically generates the corresponding source code, providing a seamless transition from the visual representation to the underlying code. Additionally, FlowTutor includes a debugging functionality that allows users to execute their programs step-by-step, aiding in the identification and resolution of any errors or issues that may arise.

To enhance the learning experience, FlowTutor empowers educators by providing user-definable code snippets and templates. Teachers can customize the platform to suit their specific curriculum requirements and create exercises that make use of predefined code fragments. This flexibility enables the integration of custom input/output operations and other tailored exercises, allowing students to gain hands-on experience with real-world programming scenarios.

## Overview

![Overview](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/356cf5b2c47fdb95a5c145b36e5017144da9e849/screenshots/001-overview.png)

Upon startup, an empty program is created. It contains only the *main* function. For ease of use, the *stdio* header is included by default.

When no node is selected, preprocessor directives (e.g. #include and #define statements) are configured on the left-hand side. If a node is selected, the configuration of this specific node appears there.

The user creates a flowchart in the main drawing area in the middle of the window by clicking on the connection, where a new node is to be inserted.

FlowTutor automatically generates the corresponding source code in the section to the right.

Below the drawing area and source code are controls for compiling and running the program.

## Node types

### Declaration
![Declaration](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/002-declaration.png)

### Assignment
![Assignment](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/003-assignment.png)

### Conditional
![Conditional](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/004-conditional.png)

### For-loop
![For-loop](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/005-for-loop.png)

### While-loop
![While-loop](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/006-while-loop.png)

### Do-while-loop
![Do-while-loop](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/007-do-while-loop.png)

### Input
![Input](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/008-input.png)

### Output
![Output](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/009-output.png)

### Call
![Call](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/010-call.png)

### Code snippet
![Code snippet](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/011-code-snippet.png)

A code snippet node makes it possible to insert custom code fragments, that are not covered by the available nodes.

### Custom template
![Custom template](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/012-template.png)

Templates enable custom node types and are defined by configuration files in the template directory.

#### Template configuration

```json
{
    "label": "Open File",
    "shape_id": "data",
    "color": "(147, 171, 255)",
    "parameters": [
        {
            "name": "VAR_NAME",
            "label": "Name"
        },
        {
            "name": "FILE",
            "label": "File Path"
        },
        {
            "name": "MODE",
            "label": "Mode",
            "default": "r",
            "options": [
                "r",
                "r+",
                "w",
                "w+",
                "a",
                "a+"
            ]
        }
    ],
    "body": [
        "FILE *${VAR_NAME};",
        "${VAR_NAME} = fopen(${FILE}, \"${MODE}\");"
    ]
}
```
- label: The name of the node shown to the user.
- shape_id: The shape of the node. Can be one of the following:
    - data
    - process
    - preparation
    - decision
    - terminator
- color (optional): The color of the node, defined by its RGB values
- parameters: The user facing parameters, that can be changed when using the node. A parameter has the following properties:
    - name: The name that is referenced in the template body, to insert the argument.
    - label: The user facing label of the parameter.
    - default (optional): The default value of the parameter.
    - options (optional): A predifned list of values, that the parameter is constrained to. The user is presented with a dropdown.
- body: A single string or list of string of lines, that are inserted in the source code, for the template.
    - Parameters are inserted with the following pattern: `${VAR_NAME}`, where *VAR_NAME* is the name of a parameter.

## Functions
![Function definition](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/013-function-definition.png)

New functions are added with the plus symbol above the drawing area and can be called with a *call* node.

## Includes
![Includes](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/014-includes.png)

## Preprocessor Definitions
![Preprocessor Definitions](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/015-preprocessor-definitions.png)

## Type definitions
![Type definitions](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/016-type-definitions.png)

## Structures
![Structures](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/017-structures.png)

## Debugger
![Debugger](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/018-debugger.png)

### Break points
![Break points](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/019-break-points.png)

## Comments
![Comments](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/020-comment.png)

![Comment out](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/021-comment-out.png)

## File paths
![File paths](https://tea.iue.tuwien.ac.at/roessl/FlowTutor/raw/commit/54574dd7971f4311e9d0594953a12f740d60abee/screenshots/022-file-paths.png)

In the menubar under *Help* -> *Paths*, one can access a list of paths, that are used in the program. 




## Links

[Python to-do](Python-To-Do)