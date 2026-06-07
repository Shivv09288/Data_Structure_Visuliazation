# Sorting Visualizer - Flask Application

A web-based educational platform to visualize and understand various sorting algorithms, searching algorithms, and data structures in real-time.

## Features

### Sorting Algorithms
- **Bubble Sort** - Simple comparison-based sorting algorithm
- **Insertion Sort** - Builds sorted array one item at a time
- **Merge Sort** - Divide-and-conquer sorting algorithm

### Searching Algorithms
- **Linear Search** - Sequential search through array elements
- **Binary Search** - Efficient search on sorted arrays

### Data Structures
- **Stack** - Last In, First Out (LIFO) data structure visualization
- **Queue** - First In, First Out (FIFO) data structure visualization

### Advanced Algorithms
- **N-Queens** - Classic backtracking algorithm visualization

## Project Structure

```
Sorting_Vizulizer_flask/
├── app.py                 # Flask backend application
├── static/                # Static assets
│   ├── styles.css         # Global CSS styling
│   ├── sorting.js         # Sorting algorithms visualization
│   ├── binary_search.js   # Binary search visualization
│   ├── linear_search.js   # Linear search visualization
│   ├── stack.js           # Stack data structure visualization
│   ├── queue.js           # Queue data structure visualization
│   ├── nqueens.js         # N-Queens algorithm visualization
│   └── *.png              # Algorithm screenshots
├── templates/             # HTML templates
│   ├── index.html         # Home page
│   ├── sorting.html       # Sorting algorithms page
│   ├── binary_search.html # Binary search page
│   ├── linear_search.html # Linear search page
│   ├── stack.html         # Stack visualization page
│   ├── queue.html         # Queue visualization page
│   ├── nqueens.html       # N-Queens visualization page
│   └── aboutus.html       # About page
└── README.md              # This file
```

## Prerequisites

- Python 3.7+
- Flask
- Modern web browser (Chrome, Firefox, Safari, Edge)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Sorting_Vizulizer_flask
   ```

2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install flask
   ```

## Usage

1. **Run the Flask application**
   ```bash
   python app.py
   ```

2. **Open your browser** and navigate to:
   ```
   http://localhost:5000
   ```

3. **Explore visualizations:**
   - Select an algorithm or data structure from the homepage
   - Watch step-by-step visualization of how the algorithm works
   - Adjust array sizes and speeds (if available) to see different scenarios

## How It Works

- **Backend (app.py):** Implements sorting, searching, and algorithm logic using Python. Generates step-by-step states of the algorithm for visualization.

- **Frontend (HTML/CSS/JavaScript):** Renders visual representations of algorithms with animations showing each step of execution.

- **Communication:** Flask routes handle requests and return JSON data containing algorithm steps, which are then animated in the browser.

## Key Routes

| Route | Description |
|-------|-------------|
| `/` | Home page with algorithm selection |
| `/sorting` | Sorting algorithms visualization |
| `/binary-search` | Binary search visualization |
| `/linear-search` | Linear search visualization |
| `/stack` | Stack data structure visualization |
| `/queue` | Queue data structure visualization |
| `/nqueens` | N-Queens problem visualization |
| `/about` | Information about the application |

## Learning Objectives

This tool helps learners understand:
- How sorting algorithms compare and arrange elements
- How search algorithms locate elements in data
- How data structures organize and manage elements
- The time complexity and efficiency of different algorithms
- Step-by-step execution of complex algorithms

## Customization

- **Modify animation speed:** Adjust JavaScript timing in the respective JS files
- **Change colors:** Modify `styles.css` for custom theme
- **Add algorithms:** Extend `app.py` with new algorithm implementations and corresponding HTML/JS files

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

This project is open-source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests for bug fixes or new features.

## Author

Created as an educational tool for visualizing algorithms and data structures.

---

**Happy Learning!** 🚀
