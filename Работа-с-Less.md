## Фичи
## Установка и настройка модуля Less в VsCode
https://code.visualstudio.com/docs/languages/css#_transpiling-sass-and-less-into-css

1. Устанавливаем [Node.js](https://nodejs.org/en/download/)
2. Через терминал VsCode устанавливаем модуль less
`npm install -g less`
3. Настраиваем компиляцию less-файла в css-файл

   **Ctrl+Shift+P > Tasks > Configure Tasks > Create tasks.json (Others)**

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
```
4. Создаем файл style.less в папке less
5. Для компиляции (обновления) less/style.less в css/style.css выполняем **Ctrl+Shift+B**