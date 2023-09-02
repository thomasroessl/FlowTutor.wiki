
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