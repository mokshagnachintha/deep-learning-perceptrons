# Getting Started with Deep Learning Perceptrons

Welcome! This guide will help you get up and running with the Deep Learning Perceptrons project in just a few minutes.

## Prerequisites

Before you begin, make sure you have the following installed on your system:

- **Python 3.7 or higher** - [Download Python](https://www.python.org/downloads/)
- **pip** - Usually comes with Python installation
- **Git** - [Download Git](https://git-scm.com/downloads)

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/mokshagnachintha/deep-learning-perceptrons.git
cd deep-learning-perceptrons
```

### Step 2: Create a Virtual Environment

It's best practice to create a virtual environment to keep dependencies isolated:

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows (Command Prompt):**
```cmd
python -m venv venv
venv\Scripts\activate
```

**On Windows (PowerShell):**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

This will install all required packages:
- numpy - Numerical computing
- pandas - Data manipulation
- matplotlib - Plotting
- seaborn - Statistical visualization
- scikit-learn - Machine learning
- mlxtend - ML extensions
- jupyter - Notebook environment

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Your browser will automatically open to `http://localhost:8888`. If it doesn't, copy and paste the URL from your terminal.

## Your First Tutorial

### Day 3: Perceptron Demo (Recommended Starting Point)

1. In Jupyter, navigate to `day3/perceptron-demo.ipynb`
2. Read the markdown cells to understand the concepts
3. Click the **Run** button (▶) to execute each cell one by one, or use **Cell → Run All**
4. Observe the outputs and visualizations
5. Try modifying parameters and re-running cells

**What you'll learn:**
- How to load and explore data with pandas
- Visualizing data distributions with seaborn
- Training a perceptron using scikit-learn
- Plotting decision boundaries
- Understanding model coefficients

### Day 4: Perceptron Trick

After completing Day 3, move to `day4/perceptron-trick.ipynb` to:
- Implement a perceptron from scratch
- Understand the perceptron learning algorithm
- Visualize how decision boundaries are learned
- Compare custom implementation with scikit-learn

### Day 5: Perceptron Loss Function

Finally, explore `day5/hinge-loss-perceptron.ipynb` to:
- Learn about loss functions
- Implement hinge loss
- Study advanced training techniques
- Understand convergence behavior

## Common Tasks

### Running a Specific Notebook

```bash
jupyter notebook day3/perceptron-demo.ipynb
```

### Using the Keyboard

In Jupyter notebook:
- `Shift + Enter` - Run the current cell
- `Ctrl + M + B` - Create a new cell below
- `Ctrl + M + A` - Create a new cell above
- `Ctrl + M + D` - Delete current cell
- `Ctrl + M + Y` - Change cell to code
- `Ctrl + M + M` - Change cell to markdown

### Stopping Jupyter

Press `Ctrl + C` in your terminal and confirm with `y`.

### Deactivate Virtual Environment

```bash
deactivate
```

## Troubleshooting

### Issue: "Command not found: python3"

**Solution:** Your Python installation might not be in your PATH. Try:
```bash
python -m venv venv
```

### Issue: "No module named 'jupyter'"

**Solution:** Make sure your virtual environment is activated and reinstall:
```bash
pip install --upgrade pip
pip install jupyter
```

### Issue: "Port 8888 is already in use"

**Solution:** Jupyter is already running. Either close the other instance or specify a different port:
```bash
jupyter notebook --port 8889
```

### Issue: Import errors in notebooks

**Solution:** Ensure all dependencies are installed:
```bash
pip install -r requirements.txt
```

Then restart the Jupyter kernel: **Kernel → Restart Kernel and Clear Output**

## Next Steps

1. **Complete the tutorials** in order (Day 3 → Day 4 → Day 5)
2. **Experiment** - Modify parameters and observe the effects
3. **Read the documentation** in each notebook for deeper understanding
4. **Explore the datasets** - Try loading different data
5. **Implement variations** - Try different activation functions or learning rates

## Help & Resources

- **Jupyter Documentation:** https://jupyter.org/
- **NumPy Guide:** https://numpy.org/doc/
- **Pandas Tutorial:** https://pandas.pydata.org/docs/
- **Scikit-learn:** https://scikit-learn.org/
- **Matplotlib:** https://matplotlib.org/

## Tips for Learning

- 📖 **Read the comments** in each notebook cell
- 🧪 **Experiment** by changing values and seeing what happens
- 📊 **Study the visualizations** to develop intuition
- ✍️ **Take notes** on key concepts
- 🔄 **Repeat tutorials** to reinforce learning

## What's Next?

Once you've completed these tutorials, explore:
- More complex datasets
- Multi-class classification
- Regularization techniques
- Neural network architectures
- Deep learning frameworks (TensorFlow, PyTorch)

---

**Happy Learning! 🎓**

If you have questions or run into issues, feel free to open an issue on GitHub!
