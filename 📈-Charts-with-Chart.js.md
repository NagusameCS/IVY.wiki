# 📈 Charts with Chart.js

This guide explains how to create charts using the Chart.js integration in IVYSTUDY markdown files.

## Basic Syntax

Charts are created using a special code block with the `chart` identifier:

````markdown
```chart
{
    "type": "bar",
    "data": {
        "labels": ["Label 1", "Label 2"],
        "datasets": [{
            "label": "Dataset Name",
            "data": [10, 20]
        }]
    }
}
```
````

## Chart Types

### Bar Chart
````markdown
```chart
{
    "type": "bar",
    "data": {
        "labels": ["Jan", "Feb", "Mar", "Apr"],
        "datasets": [{
            "label": "Sales",
            "data": [65, 59, 80, 81],
            "backgroundColor": [
                "rgba(76, 175, 80, 0.5)",
                "rgba(33, 150, 243, 0.5)",
                "rgba(255, 152, 0, 0.5)",
                "rgba(233, 30, 99, 0.5)"
            ]
        }]
    },
    "options": {
        "scales": {
            "y": {
                "beginAtZero": true
            }
        }
    }
}
```
````

### Line Chart
````markdown
```chart
{
    "type": "line",
    "data": {
        "labels": ["Week 1", "Week 2", "Week 3", "Week 4"],
        "datasets": [{
            "label": "Progress",
            "data": [10, 25, 45, 70],
            "borderColor": "rgb(76, 175, 80)",
            "tension": 0.1
        }]
    }
}
```
````

### Pie Chart
````markdown
```chart
{
    "type": "pie",
    "data": {
        "labels": ["Red", "Blue", "Yellow"],
        "datasets": [{
            "data": [300, 50, 100],
            "backgroundColor": [
                "rgb(255, 99, 132)",
                "rgb(54, 162, 235)",
                "rgb(255, 205, 86)"
            ]
        }]
    }
}
```
````

### Doughnut Chart
````markdown
```chart
{
    "type": "doughnut",
    "data": {
        "labels": ["A", "B", "C", "D"],
        "datasets": [{
            "data": [30, 20, 25, 25],
            "backgroundColor": [
                "rgb(76, 175, 80)",
                "rgb(33, 150, 243)",
                "rgb(255, 152, 0)",
                "rgb(233, 30, 99)"
            ]
        }]
    }
}
```
````

## Advanced Features

### Multiple Datasets
````markdown
```chart
{
    "type": "line",
    "data": {
        "labels": ["Jan", "Feb", "Mar", "Apr"],
        "datasets": [
            {
                "label": "Dataset 1",
                "data": [65, 59, 80, 81],
                "borderColor": "rgb(76, 175, 80)"
            },
            {
                "label": "Dataset 2",
                "data": [28, 48, 40, 19],
                "borderColor": "rgb(33, 150, 243)"
            }
        ]
    }
}
```
````

### Custom Styling
````markdown
```chart
{
    "type": "bar",
    "data": {
        "labels": ["A", "B", "C"],
        "datasets": [{
            "label": "Custom Style",
            "data": [10, 20, 30],
            "backgroundColor": "rgba(76, 175, 80, 0.5)",
            "borderColor": "rgb(76, 175, 80)",
            "borderWidth": 2,
            "borderRadius": 5,
            "hoverBackgroundColor": "rgba(76, 175, 80, 0.7)"
        }]
    },
    "options": {
        "plugins": {
            "title": {
                "display": true,
                "text": "Custom Chart Title"
            }
        }
    }
}
```
````

## Configuration Options

### Common Options
```javascript
"options": {
    "responsive": true,
    "maintainAspectRatio": true,
    "scales": {
        "y": {
            "beginAtZero": true,
            "title": {
                "display": true,
                "text": "Value"
            }
        },
        "x": {
            "title": {
                "display": true,
                "text": "Category"
            }
        }
    },
    "plugins": {
        "title": {
            "display": true,
            "text": "Chart Title"
        },
        "legend": {
            "position": "top",
            "display": true
        },
        "tooltip": {
            "enabled": true
        }
    }
}
```

### Data Labels Plugin
The charts automatically include the ChartDataLabels plugin. To customize data labels:

````markdown
```chart
{
    "type": "bar",
    "data": {
        "labels": ["A", "B", "C"],
        "datasets": [{
            "data": [10, 20, 30]
        }]
    },
    "options": {
        "plugins": {
            "datalabels": {
                "color": "#666",
                "anchor": "end",
                "align": "top",
                "offset": 4,
                "font": {
                    "weight": "bold"
                }
            }
        }
    }
}
```
````

## Best Practices

1. **Colors**: Use consistent colors for better visual hierarchy
2. **Labels**: Keep labels short and clear
3. **Data**: Avoid overcrowding charts with too much data
4. **Responsiveness**: Charts are automatically responsive
5. **Dark Mode**: Charts automatically adapt to dark mode

## Examples for Common Uses

### Academic Progress Tracker
````markdown
```chart
{
    "type": "line",
    "data": {
        "labels": ["Test 1", "Test 2", "Test 3", "Final"],
        "datasets": [{
            "label": "Class Average",
            "data": [75, 78, 82, 85],
            "borderColor": "rgb(76, 175, 80)",
            "fill": false
        }]
    },
    "options": {
        "scales": {
            "y": {
                "min": 0,
                "max": 100
            }
        }
    }
}
```
````

### Distribution of Grades
````markdown
```chart
{
    "type": "pie",
    "data": {
        "labels": ["A", "B", "C", "D", "F"],
        "datasets": [{
            "data": [30, 25, 20, 15, 10],
            "backgroundColor": [
                "rgb(76, 175, 80)",
                "rgb(33, 150, 243)",
                "rgb(255, 152, 0)",
                "rgb(233, 30, 99)",
                "rgb(158, 158, 158)"
            ]
        }]
    }
}
```
````

---

# 🧬 Diagrams with Mermaid.js


## Basic Syntax

Diagrams are created using a code block with the `mermaid` identifier:

````markdown
```mermaid
graph TD
    A[Start] --> B[End]
```
````

## Flowchart Diagrams

### Basic Flowchart
````markdown
```mermaid
graph TD
    A[Start] --> B[Process]
    B --> C{Decision}
    C -->|Yes| D[Result 1]
    C -->|No| E[Result 2]
```
````

### Flowchart Shapes
````markdown
```mermaid
graph TD
    A[Square Box] --> B(Rounded Box)
    B --> C{Diamond}
    C --> D((Circle))
    D --> E>Asymmetric]
    E --> F[/Parallelogram/]
```
````

## Sequence Diagrams

### Basic Sequence
````markdown
```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Hello Bob
    B->>A: Hi Alice
```
````

### Advanced Sequence
````markdown
```mermaid
sequenceDiagram
    participant S as Student
    participant T as Teacher
    S->>T: Ask Question
    activate T
    T-->>S: Think about answer
    deactivate T
    Note over S,T: Interaction
```
````

## Class Diagrams

### Basic Class
````markdown
```mermaid
classDiagram
    class Animal {
        +name: string
        +age: int
        +makeSound()
    }
```
````

### Class Relationships
````markdown
```mermaid
classDiagram
    Animal <|-- Dog
    Animal <|-- Cat
    Animal : +name
    Animal : +makeSound()
    class Dog{
        +bark()
    }
    class Cat{
        +meow()
    }
```
````

## State Diagrams

### Simple State
````markdown
```mermaid
stateDiagram-v2
    [*] --> Still
    Still --> Moving
    Moving --> Still
    Moving --> Crash
    Crash --> [*]
```
````

## Gantt Charts

### Project Timeline
````markdown
```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    section Planning
    Research    :2024-01-01, 30d
    Design      :2024-02-01, 20d
    section Development
    Coding      :2024-03-01, 45d
```
````

## Pie Charts

### Simple Pie
````markdown
```mermaid
pie
    title Distribution
    "A" : 45
    "B" : 35
    "C" : 20
```
````

## ER Diagrams

### Database Schema
````markdown
```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : enrolls
    STUDENT {
        string id
        string name
    }
    ENROLLMENT {
        string course_id
        date date
    }
```
````

## Journey Diagrams

### User Journey
````markdown
```mermaid
journey
    title User Journey
    section Login
        Open website: 5: User
        Enter credentials: 3: User
        Submit form: 4: User
    section Dashboard
        View data: 5: User
```
````

## Best Practices

1. **Clarity**: Keep diagrams simple and focused
2. **Layout**: Use proper spacing and alignment
3. **Labels**: Use clear, concise text
4. **Direction**: Choose appropriate diagram flow (TD = top-down, LR = left-right)
5. **Comments**: Add comments for complex diagrams

## Tips for Complex Diagrams

### Subgraphs
````markdown
```mermaid
graph TD
    subgraph Process A
        A1[Step 1] --> A2[Step 2]
    end
    subgraph Process B
        B1[Step 1] --> B2[Step 2]
    end
    A2 --> B1
```
````

### Styling
````markdown
```mermaid
graph TD
    A[Start] --> B[Process]
    style A fill:#f9f,stroke:#333,stroke-width:4px
    style B fill:#bbf,stroke:#333,stroke-width:2px
```
````

## Examples for Common Uses

### Learning Flow
````markdown
```mermaid
graph LR
    A[Concept] --> B[Practice]
    B --> C[Assessment]
    C -->|Pass| D[Next Topic]
    C -->|Fail| B
```
````

### Problem-Solving Process
````markdown
```mermaid
graph TD
    A[Problem] --> B{Understand?}
    B -->|Yes| C[Plan Solution]
    B -->|No| D[Research]
    D --> B
    C --> E[Implement]
    E --> F[Test]
    F -->|Pass| G[Complete]
    F -->|Fail| C
```
````
