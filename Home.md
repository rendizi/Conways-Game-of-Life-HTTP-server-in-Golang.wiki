Welcome to the Conways-Game-of-Life-HTTP-server-in-Golang wiki!

# Get's started
The first thing you may ask is how to actually launch it? After downloading and unzipping the file, you need to open "cmd/life/main.go" and run it. Once launched, you can send requests to 127.0.0.1:8081/nextstate .

To change the width and height of the playing field, change the width and height values ​​in the mainWithExitCode function located in main.go

To change the colors of the cells, go to http/server/handler/handler.go and change the color values ​​in the String() function. Here are examples of colors::
* Red- 🟥
* Orange- 🟧
* Yellow- 🟨
* Green- 🟩
* Blue- 🟦
* Purple- 🟪
* Brown- 🟫

