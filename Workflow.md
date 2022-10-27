```mermaid
flowchart TB
    Docker{Docker Container}

    subgraph Javascript [Javascript]
        subgraph TypeScript
            Node.js(Node.js) --> Express(Express)
            TypeGoose(TypeGoose)
        end
    end

    subgraph NoSQL
        MongoDB(MongoDB) --> Mongoose(Mongoose) --> TypeGoose(TypeGoose)
    end

    subgraph requestTools [API / HTTP Test Requests Tools]
        Poostman(Poostman)
        Insomnia(Insomnia)
    end

    Javascript --> Docker
    NoSQL --> Docker

graph LR
    A[Square Rect] -- Link text --> B((Circle))
    A --> C(Round Rect)
    B --> D{Rhombus}
    C --> D
```