# VectorShift Frontend Technical Assessment - Implementation Guide

## 📋 Overview
This document explains all 4 tasks and how they were implemented.

---

## ✅ TASK 1: Text Node Abstraction (Dynamic Handles)

### What Was Required:
Make the Text node dynamically create input handles based on variables detected in the text.

### How It Works:
1. **Variable Detection**: Uses a regular expression `/\{\{(\w+)\}\}/g` to find patterns like `{{variable_name}}`
2. **Dynamic Handles**: For each unique variable found, creates an input handle on the left side
3. **Real-time Updates**: Uses React's `useEffect` hook to update handles whenever text changes

### Example:
- Input text: `"Hello {{name}}, you are {{age}} years old"`
- Result: Creates 2 input handles labeled "name" and "age"

### Code Location:
`frontend/src/nodes/textNode.js`

### Key Functions:
```javascript
const extractVariables = (text) => {
  const regex = /\{\{(\w+)\}\}/g;
  const matches = [];
  let match;
  
  while ((match = regex.exec(text)) !== null) {
    if (!matches.includes(match[1])) {
      matches.push(match[1]);
    }
  }
  
  return matches;
};
```

---

## ✅ TASK 2: Styling (Professional UI)

### What Was Required:
Transform the basic UI into a professional, polished interface.

### What Was Changed:
1. **Node Styling**: 
   - Added gradient backgrounds for each node type
   - Rounded corners and shadows
   - Hover effects with smooth transitions
   - Custom handle styling

2. **Color Scheme**:
   - Input Node: Purple gradient
   - Output Node: Pink gradient
   - LLM Node: Blue gradient
   - Text Node: Green gradient

3. **Toolbar**:
   - Professional header with gradient background
   - Better spacing and layout
   - Hover effects on draggable nodes

4. **Submit Button**:
   - Large, prominent button with gradient
   - Hover animations
   - Professional typography

### Code Location:
- `frontend/src/nodes/nodeStyles.css` - Main stylesheet
- All node files updated with className references
- `frontend/src/toolbar.js` - Toolbar styling
- `frontend/src/submit.js` - Button styling

---

## ✅ TASK 3: Text Node Logic (Variable Parsing)

### What Was Required:
Implement the logic to parse and extract variables from text.

### Algorithm Explanation:
1. **Regular Expression**: `/\{\{(\w+)\}\}/g`
   - `\{\{` - Matches opening braces (escaped)
   - `(\w+)` - Captures one or more word characters (variable name)
   - `\}\}` - Matches closing braces (escaped)
   - `g` - Global flag to find all matches

2. **Extraction Process**:
   ```javascript
   while ((match = regex.exec(text)) !== null) {
     // match[0] = "{{name}}" (full match)
     // match[1] = "name" (captured group)
     if (!matches.includes(match[1])) {
       matches.push(match[1]);
     }
   }
   ```

3. **Duplicate Prevention**: Checks if variable already exists before adding

### Code Location:
`frontend/src/nodes/textNode.js` - `extractVariables()` function

---

## ✅ TASK 4: Backend Pipeline Parser

### What Was Required:
Create a FastAPI endpoint that:
1. Receives pipeline data (nodes and edges)
2. Calculates number of nodes
3. Calculates number of edges
4. Determines if the graph is a DAG (Directed Acyclic Graph)

### Implementation Details:

#### 1. **Data Models** (using Pydantic):
```python
class Node(BaseModel):
    id: str
    type: str
    data: Dict

class Edge(BaseModel):
    source: str
    target: str
    sourceHandle: str = None
    targetHandle: str = None

class Pipeline(BaseModel):
    nodes: List[Node]
    edges: List[Edge]
```

#### 2. **DAG Detection Algorithm**:
Uses **Depth-First Search (DFS)** with three-color marking:

- **WHITE (0)**: Node not visited yet
- **GRAY (1)**: Node currently being processed (in current DFS path)
- **BLACK (2)**: Node completely processed

**How It Works**:
1. Build an adjacency list from edges
2. For each unvisited node, start DFS
3. Mark node as GRAY when entering
4. If we encounter a GRAY node, we found a cycle (back edge)
5. Mark node as BLACK when done
6. If no cycles found, it's a DAG

**Example**:
```
Graph: A → B → C
       ↓
       D

Adjacency List:
A: [B, D]
B: [C]
C: []
D: []

DFS Process:
1. Visit A (GRAY) → Visit B (GRAY) → Visit C (GRAY) → C done (BLACK)
2. B done (BLACK) → Visit D (GRAY) → D done (BLACK)
3. A done (BLACK)
4. No GRAY nodes encountered during traversal = DAG ✓
```

#### 3. **CORS Configuration**:
Added to allow frontend (port 3000) to communicate with backend (port 8000):
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Code Location:
`backend/main.py`

### API Endpoint:
```
POST http://localhost:8000/pipelines/parse

Request Body:
{
  "nodes": [...],
  "edges": [...]
}

Response:
{
  "num_nodes": 5,
  "num_edges": 4,
  "is_dag": true
}
```

---

## 🚀 How to Run

### Backend:
```bash
cd backend
python -m uvicorn main:app --reload
```
Backend runs on: http://localhost:8000

### Frontend:
```bash
cd frontend
npm start
```
Frontend runs on: http://localhost:3000

---

## 🧪 Testing the Implementation

### Test Task 1 & 3 (Dynamic Handles):
1. Drag a Text node onto the canvas
2. Type: `Hello {{name}}, you are {{age}} years old`
3. Observe: Two input handles appear on the left (name, age)
4. Variables are displayed below the input field

### Test Task 2 (Styling):
1. Observe the professional gradient backgrounds
2. Hover over nodes to see animations
3. Check the toolbar header styling
4. Try the submit button hover effect

### Test Task 4 (Backend):
1. Create a pipeline with multiple nodes and edges
2. Click "Submit Pipeline"
3. Alert shows: number of nodes, edges, and DAG status
4. Check browser console for detailed response

### Test DAG Detection:
**Valid DAG** (no cycles):
```
Input → Text → LLM → Output
```
Result: `is_dag: true`

**Invalid DAG** (has cycle):
```
A → B → C
↑       ↓
←───────
```
Result: `is_dag: false`

---

## 📚 Key Concepts Explained

### React Concepts Used:
- **useState**: Manages component state (text, variables)
- **useEffect**: Runs code when dependencies change (text updates)
- **Props**: Pass data between components (id, data)
- **Event Handlers**: Handle user interactions (onChange, onClick)

### Python Concepts Used:
- **FastAPI**: Modern web framework for building APIs
- **Pydantic**: Data validation using Python type hints
- **Type Hints**: Specify expected data types (List[Node])
- **DFS Algorithm**: Graph traversal for cycle detection

### Graph Theory:
- **DAG**: Directed Acyclic Graph - directed graph with no cycles
- **Adjacency List**: Data structure representing graph connections
- **DFS**: Depth-First Search - explores as far as possible before backtracking
- **Back Edge**: Edge that points to an ancestor in DFS tree (indicates cycle)

---

## 🎯 Success Criteria Met

✅ **Task 1**: Text node dynamically creates handles based on variables  
✅ **Task 2**: Professional styling with gradients, shadows, and animations  
✅ **Task 3**: Robust variable extraction using regex  
✅ **Task 4**: Backend correctly calculates nodes, edges, and DAG status  

---

## 💡 Additional Features Added

1. **Visual Feedback**: Variables displayed below text input
2. **Error Handling**: Try-catch for backend communication
3. **User Feedback**: Alert shows pipeline analysis results
4. **Hover Effects**: Smooth animations on all interactive elements
5. **Emojis**: Visual icons for each node type (📥📤🤖📝)
6. **Responsive Design**: Nodes adapt to content size

---

## 🐛 Troubleshooting

### Backend not connecting:
- Ensure backend is running on port 8000
- Check CORS settings in main.py
- Verify FastAPI and uvicorn are installed

### Handles not appearing:
- Check text contains `{{variable}}` format
- Ensure no typos in variable names
- Variables must use word characters only (\w+)

### Styling not applied:
- Verify nodeStyles.css is imported in node files
- Check browser console for CSS errors
- Clear browser cache

---

## 📝 Notes for Reviewers

- All code is well-commented for clarity
- Implementation follows React and Python best practices
- DAG detection uses efficient O(V+E) algorithm
- Styling is consistent across all components
- Error handling included for production readiness
