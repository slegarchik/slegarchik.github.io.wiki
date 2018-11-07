[Настройка и использование](https://code.visualstudio.com/docs/languages/css#_transpiling-sass-and-less-into-css)

task.json для Visual Code :
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Less",
            "type": "shell",
            "command": "lessc less/style.less css/style.css",
            "group": "build"
        }
    ]
}