# Deep Learning Perceptrons

A comprehensive educational resource for learning perceptron fundamentals and neural network basics. Part of the 100 Days of Deep Learning learning journey.

## Overview

This project contains interactive Jupyter notebooks demonstrating core concepts in deep learning, with a focus on perceptron algorithms, training mechanisms, and loss functions. Perfect for beginners looking to understand the foundations of neural networks.

## Key Topics

- **Day 3: Perceptron Demo** - Understanding perceptron basics and scikit-learn implementation
- **Day 4: Perceptron Trick** - Manual perceptron implementation and gradient descent
- **Day 5: Perceptron Loss Function** - Hinge loss and advanced training techniques

## Features

✨ Interactive Jupyter notebooks with executable code  
📊 Real-world dataset examples (placement prediction)  
🎓 Progressive learning path from basics to advanced concepts  
📈 Visualization of decision boundaries and classification  
🔬 Both scikit-learn and custom implementations  

## Quick Start

### Prerequisites

- Python 3.7+
- pip or conda package manager
- Jupyter Notebook

### Installation

```bash
# Clone the repository
git clone https://github.com/mokshagnachintha/deep-learning-perceptrons.git
cd deep-learning-perceptrons

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Notebooks

```bash
# Start Jupyter
jupyter notebook

# open your browser and navigate to http://localhost:8888
# Then select any notebook to explore
```

## Project Structure

```
deep-learning-perceptrons/
├── day3/
│   ├── perceptron-demo.ipynb         # Scikit-learn perceptron basics
│   ├── placement.csv                 # Sample dataset
│   └── readme.md
├── day4/
│   ├── perceptron-trick.ipynb        # Custom perceptron implementation
│   └── readme.md
├── day5 - Perceptron Loss Function/
│   ├── hinge-loss-perceptron.ipynb   # Advanced loss function concepts
│   └── readme.md
├── requirements.txt
├── README.md
├── LICENSE
├── GETTING_STARTED.md
├── CONTRIBUTING.md
└── .gitignore
```

## Installation Details

### Required Packages

- **numpy** - Numerical computing
- **pandas** - Data manipulation
- **matplotlib** - Visualization
- **seaborn** - Statistical visualization
- **scikit-learn** - Machine learning algorithms
- **mlxtend** - ML extensions for visualization
- **jupyter** - Interactive notebooks

See `requirements.txt` for specific versions.

## Tutorials & Use Cases

### Tutorial 1: Basic Perceptron Classification
Learn how perceptrons work by classifying a simple binary dataset. Day 3's notebook demonstrates loading data, training, and visualizing decision boundaries.

### Tutorial 2: Custom Implementation
Build your own perceptron from scratch in Day 4 and understand the mathematics behind the algorithm, including the perceptron trick for weight updates.

### Tutorial 3: Loss Functions & Training
Explore hinge loss functions in Day 5 to understand how different loss functions affect model training and convergence.

## Use Cases

- **Educational** - Perfect for students learning neural networks
- **Interviews** - Prepare for machine learning interviews
- **Research** - Understand perceptron behavior and limitations
- **Prototyping** - Quick experiments with fundamental algorithms

## Learning Path

1. Start with `day3/perceptron-demo.ipynb` for an overview
2. Progress to `day4/perceptron-trick.ipynb` to implement from scratch
3. Finish with `day5/hinge-loss-perceptron.ipynb` for advanced concepts

## Results & Outputs

Each notebook includes:
- Data exploration and visualization
- Model training and evaluation
- Decision boundary plots
- Weight coefficients and intercepts
- Performance metrics

## Dependencies & Troubleshooting

### Common Issues

**ImportError: No module named 'sklearn'**
```bash
pip install scikit-learn
```

**ImportError: No module named 'mlxtend'**
```bash
pip install mlxtend
```

**Jupyter kernel issues**
```bash
pip install --upgrade jupyter
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Resources

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Neural Networks Basics](https://en.wikipedia.org/wiki/Perceptron)
- [YouTube Course](https://www.youtube.com/watch?v=X7iIKPoZ0Sw)

## Author

Created as part of the 100 Days of Deep Learning learning challenge.

## Star This Project

If you find this resource helpful, please consider giving it a ⭐ on GitHub!

---

**Happy Learning! 🚀**
